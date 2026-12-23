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

        <div v-else class="bg-white p-4 shadow-2xs flex flex-col justify-between w-full h-full overflow-hidden">
            <h3 class="text-[11px] font-bold text-[#00463E] uppercase mb-1.5">HIGH / MID / LOW BY REGION &middot; TBM
            </h3>
            <div class="space-y-3 my-1">
                <div v-for="reg in regionBreakdown" :key="reg.name" class="space-y-2">
                    <div class="text-[10px] font-bold text-[#00463E]">{{ reg.name }}</div>
                    <div class="grid grid-cols-3 gap-2">
                        <!-- High Box -->
                        <div class="flex items-center justify-between bg-[#D1FAE5] p-2 rounded border border-[#10B981]">
                            <span class="text-xs font-black text-[#006D65]">
                                {{ reg.highCount !== null ? reg.highCount : '-' }}/{{ reg.total !== null ? reg.total :
                                    '-' }}
                            </span>
                            <span class="text-[9px] text-slate-600" style="margin-left: 0.35rem;">
                                {{ reg.highPct !== null ? reg.highPct + '%' : '-' }}
                            </span>
                            <span class="text-[10px] font-bold"
                                :class="[reg.highDiff && reg.highDiff.startsWith('-') ? 'text-[#EF4444]' : 'text-[#10B981]']"
                                v-if="reg.highDiff">
                                {{ reg.highDiff }}
                            </span>
                        </div>
                        <!-- Mid Box -->
                        <div class="flex items-center justify-between bg-[#FEF3C7] p-2 rounded border border-[#F59E0B]">
                            <span class="text-xs font-black text-[#B45309]">
                                {{ reg.midCount !== null ? reg.midCount : '-' }}/{{ reg.total !== null ? reg.total : '-'
                                }}
                            </span>
                            <span class="text-[9px] text-slate-600" style="margin-left: 0.35rem;">
                                {{ reg.midPct !== null ? reg.midPct + '%' : '-' }}
                            </span>
                            <span class="text-[10px] font-bold"
                                :class="[reg.midDiff && reg.midDiff.startsWith('-') ? 'text-[#EF4444]' : 'text-[#10B981]']"
                                v-if="reg.midDiff">
                                {{ reg.midDiff }}
                            </span>
                        </div>
                        <!-- Low Box -->
                        <div class="flex items-center justify-between bg-[#FEE2E2] p-2 rounded border border-[#EF4444]">
                            <span class="text-xs font-black text-[#B91C1C]">
                                {{ reg.lowCount !== null ? reg.lowCount : '-' }}/{{ reg.total !== null ? reg.total : '-'
                                }}
                            </span>
                            <span class="text-[9px] text-slate-600" style="margin-left: 0.35rem;">
                                {{ reg.lowPct !== null ? reg.lowPct + '%' : '-' }}
                            </span>
                            <span class="text-[10px] font-bold"
                                :class="[reg.lowDiff && reg.lowDiff.startsWith('-') ? 'text-[#EF4444]' : 'text-[#10B981]']"
                                v-if="reg.lowDiff">
                                {{ reg.lowDiff }}
                            </span>
                        </div>
                    </div>

                    <div
                        class="w-full bg-[#F8FAFC] h-2 rounded-md overflow-hidden flex border border-[#E2E8F0] mt-2 mb-4">
                        <div class="h-2" :style="{ width: reg.highBar + '%', backgroundColor: '#10B981' }"></div>
                        <div class="h-2" :style="{ width: reg.midBar + '%', backgroundColor: '#F59E0B' }"></div>
                        <div class="h-2" :style="{ width: reg.lowBar + '%', backgroundColor: '#EF4444' }"></div>
                    </div>
                </div>
            </div>
        </div>
    </PluginCardLayout>
</template>