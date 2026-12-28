<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const regionBreakdown = ref([
    { name: 'Sumatra', total: null, highCount: null, highPct: null, highDiff: null, midCount: null, midPct: null, midDiff: null, lowCount: null, lowPct: null, lowDiff: null, highBar: 0, midBar: 0, lowBar: 0 },
    { name: 'Kalimantan', total: null, highCount: null, highPct: null, highDiff: null, midCount: null, midPct: null, midDiff: null, lowCount: null, lowPct: null, lowDiff: null, highBar: 0, midBar: 0, lowBar: 0 }
])

const requiredMarks = [
    { fieldName: 'Cf Region', target: 'Dimension', description: 'Region name (Sumatra / Kalimantan)' },
    { fieldName: 'Cf I5 High Count', target: 'Measure', description: 'Count of estates in High category' },
    { fieldName: 'Cf I5 Mid Count', target: 'Measure', description: 'Count of estates in Mid category' },
    { fieldName: 'Cf I5 Low Count', target: 'Measure', description: 'Count of estates in Low category' }
]

let worksheet = null
let eventHandler = null

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const regionIdx = colNames.findIndex(c => /region|cf region|region standard/i.test(c))
    const highIdx = colNames.findIndex(c => /high count|cf i5 high/i.test(c))
    const midIdx = colNames.findIndex(c => /mid count|cf i5 mid/i.test(c))
    const lowIdx = colNames.findIndex(c => /low count|cf i5 low/i.test(c))
    const totalIdx = colNames.findIndex(c => /total|estates/i.test(c))

    const sumatraData = { high: null, mid: null, low: null, total: null, diffHigh: null, diffMid: null, diffLow: null }
    const kalimantanData = { high: null, mid: null, low: null, total: null, diffHigh: null, diffMid: null, diffLow: null }

    data.forEach(row => {
        const getVal = (idx) => {
            if (idx < 0 || !row[idx]) return null
            const raw = row[idx].value !== undefined ? row[idx].value : row[idx].formattedValue
            const num = Number(raw)
            return !isNaN(num) ? num : null
        }

        const regVal = regionIdx >= 0 && row[regionIdx] ? String(row[regionIdx].formattedValue ?? row[regionIdx].value).trim().toLowerCase() : ''

        // Filter out null, empty, or regions other than Sumatra/Kalimantan
        if (!regVal || regVal === 'null' || regVal === 'undefined' || (!regVal.includes('sumatera') && !regVal.includes('kalimantan'))) {
            return
        }

        const h = getVal(highIdx)
        const m = getVal(midIdx)
        const l = getVal(lowIdx)
        const t = getVal(totalIdx)

        const target = regVal.includes('kalimantan') ? kalimantanData : sumatraData
        if (h !== null) target.high = h
        if (m !== null) target.mid = m
        if (l !== null) target.low = l
        if (t !== null) target.total = t
    })

    const buildRegionObj = (name, d) => {
        const total = d.total !== null ? d.total : ((d.high !== null || d.mid !== null || d.low !== null) ? (Number(d.high || 0) + Number(d.mid || 0) + Number(d.low || 0)) : null)
        const highCount = d.high
        const midCount = d.mid
        const lowCount = d.low

        let highPct = null, midPct = null, lowPct = null, highBar = 0, midBar = 0, lowBar = 0

        if (total && total > 0) {
            highPct = highCount !== null ? Math.round((highCount / total) * 100) : null
            midPct = midCount !== null ? Math.round((midCount / total) * 100) : null
            lowPct = lowCount !== null ? Math.max(0, 100 - (highPct || 0) - (midPct || 0)) : null
            highBar = highPct || 0
            midBar = midPct || 0
            lowBar = lowPct || 0
        }

        return {
            name,
            total,
            highCount,
            highPct,
            highDiff: d.diffHigh,
            midCount,
            midPct,
            midDiff: d.diffMid,
            lowCount,
            lowPct,
            lowDiff: d.diffLow,
            highBar,
            midBar,
            lowBar
        }
    }

    regionBreakdown.value = [
        buildRegionObj('Sumatra', sumatraData),
        buildRegionObj('Kalimantan', kalimantanData)
    ]
}

async function refreshTableauData() {
    if (!worksheet) return
    try {
        const table = await worksheet.getSummaryDataAsync()
        processTableauData(table)
        loading.value = false
        error.value = ''
    } catch (err) {
        const errMsg = err?.message || err?.toString() || 'Unknown error'
        error.value = `Error loading Tableau data: ${errMsg}`
        loading.value = false
    }
}

onMounted(async () => {
    await nextTick()

    const hasTableauExtensions = typeof window !== 'undefined' &&
        window.tableau?.extensions &&
        typeof window.tableau.extensions.initializeAsync === 'function'

    if (!hasTableauExtensions) {
        isTableauMode.value = false
        loading.value = false
        error.value = ''
        return
    }

    try {
        isTableauMode.value = true
        await window.tableau.extensions.initializeAsync()
        await new Promise(resolve => setTimeout(resolve, 500))

        const dashboard = window.tableau.extensions.dashboardContent?.dashboard
        if (dashboard) {
            const worksheets = dashboard.worksheets
            worksheet = worksheets.find(w => w.name === window.tableau.extensions.settings.get('worksheet')) || worksheets[0]
        }
        if (!worksheet && window.tableau.extensions.worksheetContent) {
            worksheet = window.tableau.extensions.worksheetContent.worksheet
        }

        if (worksheet) {
            eventHandler = () => refreshTableauData()
            worksheet.addEventListener(window.tableau.TableauEventType.SummaryDataChanged, eventHandler)
            await refreshTableauData()
        } else {
            throw new Error('No Tableau worksheet connected.')
        }
    } catch (err) {
        isTableauMode.value = false
        error.value = ''
    }
})

onBeforeUnmount(() => {
    if (worksheet && eventHandler && window.tableau?.TableauEventType) {
        worksheet.removeEventListener(window.tableau.TableauEventType.SummaryDataChanged, eventHandler)
    }
})
</script>

<template>
    <PluginCardLayout :loading="loading" :error="error" title="High / Mid / Low by Region · TBM"
        bgClass="bg-white text-slate-800">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-v" />

        <div v-else class="obm-root p-4">

            <h3 class="text-[11px] font-bold text-[#00463E] uppercase">
                HIGH / MID / LOW BY REGION &middot; TBM
            </h3>
            <div class="obm-regions">
                <div v-for="reg in regionBreakdown" :key="reg.name" class="obm-region">
                    <div class="obm-region-name">{{ reg.name }}</div>
                    <div class="obm-boxes">
                        <!-- High Box -->
                        <div class="obm-box obm-box-high">
                            <span class="obm-count obm-count-high">
                                {{ reg.highCount !== null ? reg.highCount : '-' }}/{{ reg.total !== null ? reg.total : '-' }}
                            </span>
                            <span class="obm-pct">
                                {{ reg.highPct !== null ? reg.highPct + '%' : '-' }}
                            </span>
                            <span class="obm-diff"
                                :class="reg.highDiff && reg.highDiff.startsWith('-') ? 'obm-neg' : 'obm-pos'"
                                v-if="reg.highDiff">
                                {{ reg.highDiff }}
                            </span>
                        </div>
                        <!-- Mid Box -->
                        <div class="obm-box obm-box-mid">
                            <span class="obm-count obm-count-mid">
                                {{ reg.midCount !== null ? reg.midCount : '-' }}/{{ reg.total !== null ? reg.total : '-' }}
                            </span>
                            <span class="obm-pct">
                                {{ reg.midPct !== null ? reg.midPct + '%' : '-' }}
                            </span>
                            <span class="obm-diff"
                                :class="reg.midDiff && reg.midDiff.startsWith('-') ? 'obm-neg' : 'obm-pos'"
                                v-if="reg.midDiff">
                                {{ reg.midDiff }}
                            </span>
                        </div>
                        <!-- Low Box -->
                        <div class="obm-box obm-box-low">
                            <span class="obm-count obm-count-low">
                                {{ reg.lowCount !== null ? reg.lowCount : '-' }}/{{ reg.total !== null ? reg.total : '-' }}
                            </span>
                            <span class="obm-pct">
                                {{ reg.lowPct !== null ? reg.lowPct + '%' : '-' }}
                            </span>
                            <span class="obm-diff"
                                :class="reg.lowDiff && reg.lowDiff.startsWith('-') ? 'obm-neg' : 'obm-pos'"
                                v-if="reg.lowDiff">
                                {{ reg.lowDiff }}
                            </span>
                        </div>
                    </div>

                    <div class="obm-bar">
                        <div :style="{ width: reg.highBar + '%', backgroundColor: '#10B981' }"></div>
                        <div :style="{ width: reg.midBar + '%', backgroundColor: '#F59E0B' }"></div>
                        <div :style="{ width: reg.lowBar + '%', backgroundColor: '#EF4444' }"></div>
                    </div>
                </div>
            </div>
        </div>
    </PluginCardLayout>
</template>

<style scoped>
/* Sizes scale with the plugin's own box (cqmin/cqh/cqw), so content fits any Tableau zone. */
.obm-root {
    container-type: size;
    box-sizing: border-box;
    display: flex;
    flex-direction: column;
    width: 100%;
    height: 100%;
    min-width: 0;
    min-height: 0;
    overflow: hidden;
    background: #ffffff;
    color: #1e293b;
}

.obm-title {
    flex: none;
    margin: 0 0 2cqh;
    font-weight: 700;
    color: #00463e;
    text-transform: uppercase;
    line-height: 1.2;
}

/* Regions sit at the bottom; any extra height becomes space between title and regions. */
.obm-regions {
    flex: 0 1 auto;
    min-height: 0;
    margin-top: auto;
    display: flex;
    flex-direction: column;
    gap: 2.5cqh;
}

.obm-region {
    flex: 0 1 auto;
    min-height: 0;
    display: flex;
    flex-direction: column;
    gap: 1.2cqh;
}

.obm-region-name {
    flex: none;
    font-size: clamp(8px, 4.5cqmin, 12px);
    font-weight: 700;
    color: #00463e;
    line-height: 1.2;
}

/* Boxes scale with the zone height but never exceed 64px. */
.obm-boxes {
    flex: none;
    height: clamp(22px, 16cqh, 44px);
    min-height: 0;
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 2cqmin;
}

.obm-box {
    min-width: 0;
    min-height: 0;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    align-content: center;
    gap: 0.5cqmin 1cqmin;
    padding: 2cqmin;
    border-radius: 4px;
    border: 1px solid;
    overflow: hidden;
}

.obm-box-high {
    background: #d1fae5;
    border-color: #10b981;
}

.obm-box-mid {
    background: #fef3c7;
    border-color: #f59e0b;
}

.obm-box-low {
    background: #fee2e2;
    border-color: #ef4444;
}

.obm-count {
    font-size: clamp(8px, 4.5cqmin, 14px);
    font-weight: 900;
    white-space: nowrap;
}

.obm-count-high {
    color: #006d65;
}

.obm-count-mid {
    color: #b45309;
}

.obm-count-low {
    color: #b91c1c;
}

.obm-pct {
    font-size: clamp(7px, 3.5cqmin, 11px);
    color: #475569;
    white-space: nowrap;
}

.obm-diff {
    font-size: clamp(7px, 3.5cqmin, 11px);
    font-weight: 700;
    white-space: nowrap;
}

.obm-pos {
    color: #10b981;
}

.obm-neg {
    color: #ef4444;
}

.obm-bar {
    flex: none;
    display: flex;
    width: 100%;
    height: clamp(4px, 2.5cqmin, 10px);
    margin-top: 0.5cqh;
    border: 1px solid #e2e8f0;
    border-radius: 6px;
    overflow: hidden;
    background: #f8fafc;
}

.obm-bar>div {
    height: 100%;
}
</style>