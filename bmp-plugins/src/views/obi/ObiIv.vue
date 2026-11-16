<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const immatureRegionBreakdown = ref([
    { name: 'Sumatra', total: 6, highCount: 5, highPct: 83, midCount: 1, midPct: 17, lowCount: 0, lowPct: 0, highBar: 83, midBar: 17, lowBar: 0 },
    { name: 'Kalimantan', total: 2, highCount: 1, highPct: 50, midCount: 1, midPct: 50, lowCount: 0, lowPct: 0, highBar: 50, midBar: 50, lowBar: 0 }
])

const requiredMarks = [
    { fieldName: 'Cf Region', target: 'Dimension', description: 'Regional classification (Sumatra / Kalimantan)' },
    { fieldName: 'Cf Distribution Category', target: 'Dimension', description: 'Performance tier (High / Mid / Low)' },
    { fieldName: 'Cf Bmp Score', target: 'Measure', description: 'BMP evaluation score' }
]

let worksheet = null
let eventHandler = null

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const regIdx = colNames.findIndex(c => /region/i.test(c))
    const catIdx = colNames.findIndex(c => /category|tier|distribution/i.test(c))
    const countIdx = colNames.findIndex(c => /count|value/i.test(c))

    const regionMap = {}

    data.forEach(row => {
        const regName = regIdx >= 0 && row[regIdx] ? String(row[regIdx].formattedValue ?? row[regIdx].value) : 'Unknown'
        const cat = catIdx >= 0 && row[catIdx] ? String(row[catIdx].formattedValue ?? row[catIdx].value) : ''
        const val = countIdx >= 0 && row[countIdx] ? Number(row[countIdx].value ?? row[countIdx].formattedValue) : 1

        if (!regionMap[regName]) {
            regionMap[regName] = { high: 0, mid: 0, low: 0 }
        }

        if (/high/i.test(cat)) regionMap[regName].high += val
        else if (/mid/i.test(cat)) regionMap[regName].mid += val
        else if (/low/i.test(cat)) regionMap[regName].low += val
    })

    const result = []
    for (const [name, counts] of Object.entries(regionMap)) {
        const total = counts.high + counts.mid + counts.low
        const highPct = total > 0 ? Math.round((counts.high / total) * 100) : 0
        const midPct = total > 0 ? Math.round((counts.mid / total) * 100) : 0
        const lowPct = total > 0 ? Math.round((counts.low / total) * 100) : 0

        result.push({
            name,
            total,
            highCount: counts.high,
            highPct,
            midCount: counts.mid,
            midPct,
            lowCount: counts.low,
            lowPct,
            highBar: highPct,
            midBar: midPct,
            lowBar: lowPct
        })
    }

    if (result.length > 0) {
        immatureRegionBreakdown.value = result
    }
}

async function refreshTableauData() {
    if (!worksheet) return
    try {
        const table = await worksheet.getSummaryDataAsync()
        processTableauData(table)
        loading.value = false
        error.value = ''
    } catch (err) {
        error.value = `Error loading Tableau data: ${err?.message || err}`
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
        await new Promise(resolve => setTimeout(resolve, 300))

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
            loading.value = false
        }
    } catch (err) {
        isTableauMode.value = false
        loading.value = false
    }
})

onBeforeUnmount(() => {
    if (worksheet && eventHandler && window.tableau?.TableauEventType) {
        worksheet.removeEventListener(window.tableau.TableauEventType.SummaryDataChanged, eventHandler)
    }
})
</script>

<template>
    <PluginCardLayout :loading="loading" :error="error" title="BMP Score TM" bgClass="bg-white">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obi-iv" />

        <div v-else class="bg-white p-4 shadow-2xs flex flex-col justify-between w-full h-full">
            <h3 class="text-[11px] font-bold text-[#00463E] uppercase mb-1">High / Mid / Low by Region &middot; TBM</h3>
            <div class="grid grid-rows-2 gap-1.5 my-1 items-center">
                <div v-for="reg in immatureRegionBreakdown" :key="reg.name" class="grid grid-rows-2 gap-0.5">
                    <div class="flex justify-between text-[10px] font-bold text-[#00463E]">
                        <span>{{ reg.name }}</span>
                        <span class="font-normal text-slate-600">
                            <strong class="text-[#10B981]">{{ reg.highCount }}/{{ reg.total }}</strong> {{ reg.highPct
                            }}% &nbsp;
                            <strong class="text-[#F59E0B]">{{ reg.midCount }}/{{ reg.total }}</strong> {{ reg.midPct }}%
                            &nbsp;
                            <strong class="text-[#EF4444]">{{ reg.lowCount }}/{{ reg.total }}</strong> {{ reg.lowPct }}%
                        </span>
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