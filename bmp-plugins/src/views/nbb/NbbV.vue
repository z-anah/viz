<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const comparisonData = ref([
    { kpi: 'Score (Input 70% + Output 30%)', bmp: '0.0%', nonBmp: '0.0%', diff: '0.0 pp' },
    { kpi: 'Input score (activities)', bmp: '0.0%', nonBmp: '0.0%', diff: '0.0 pp' },
    { kpi: 'Yield YTD (t/ha)', bmp: '0.00', nonBmp: '0.00', diff: '0.00' },
    { kpi: 'Yield vs budget', bmp: '0.0%', nonBmp: '0.0%', diff: '0.0 pp' },
    { kpi: 'Yield vs BBC', bmp: '0.0%', nonBmp: '0.0%', diff: '0.0 pp' }
])

const requiredMarks = [
    { fieldName: 'Cf Bmp Score', target: 'Measure', description: 'BMP evaluation score' },
    { fieldName: 'Cf Yield Ytd', target: 'Measure', description: 'Yield YTD productivity' },
    { fieldName: 'Cf Real Vs Budget', target: 'Measure', description: 'Real vs budget achievement' }
]

let worksheet = null
let eventHandler = null

function formatNumber(val, decimals = 2) {
    const num = Number(val)
    if (isNaN(num)) return '0.00'
    return num.toFixed(decimals)
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const kpiIdx = colNames.findIndex(c => /kpi|metric|name/i.test(c))
    const bmpIdx = colNames.findIndex(c => /bmp/i.test(c))
    const nonBmpIdx = colNames.findIndex(c => /non.?bmp/i.test(c))
    const diffIdx = colNames.findIndex(c => /diff|variance/i.test(c))

    if (data.length >= 5) {
        comparisonData.value = data.slice(0, 5).map((row, idx) => {
            const defaultKpis = [
                'Score (Input 70% + Output 30%)',
                'Input score (activities)',
                'Yield YTD (t/ha)',
                'Yield vs budget',
                'Yield vs BBC'
            ]
            const kpi = kpiIdx >= 0 && row[kpiIdx] ? (row[kpiIdx].formattedValue ?? row[kpiIdx].value) : defaultKpis[idx]
            const bmp = bmpIdx >= 0 && row[bmpIdx] ? (row[bmpIdx].formattedValue ?? row[bmpIdx].value) : '0%'
            const nonBmp = nonBmpIdx >= 0 && row[nonBmpIdx] ? (row[nonBmpIdx].formattedValue ?? row[nonBmpIdx].value) : '0%'
            const diff = diffIdx >= 0 && row[diffIdx] ? (row[diffIdx].formattedValue ?? row[diffIdx].value) : '0'

            return { kpi, bmp, nonBmp, diff }
        })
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
    <PluginLayout :loading="loading" :error="error" title="BMP Score TM" bgClass="bg-white">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/nbb-v" />

        <div v-else class="bg-white p-1 shadow-2xs grid grid-rows-[auto_1fr] w-full h-full">
            <div class="flex items-center justify-between mb-2">
                <h4 class="text-xs font-black text-[#00463E]">BMP vs Non-BMP &middot; same weights</h4>
                <span class="text-[9px] text-slate-500 italic">match: TT 2007 &middot; Sandy &middot; same
                    topography</span>
            </div>
            <div class="border border-[#E2E8F0] rounded overflow-hidden overflow-y-auto">
                <table class="w-full text-left border-collapse text-[10px]">
                    <thead class="bg-[#00463E] text-white sticky top-0">
                        <tr>
                            <th class="p-1.5 font-bold w-[45%]">KPI</th>
                            <th class="p-1.5 font-bold">BMP &middot; TT 2007</th>
                            <th class="p-1.5 font-bold">Non-BMP &middot; TT 2007</th>
                            <th class="p-1.5 font-bold">BMP &minus; Non-BMP</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-[#E2E8F0]">
                        <tr v-for="row in comparisonData" :key="row.kpi" class="hover:bg-[#F8FAFC]">
                            <td class="p-1.5 text-slate-800 font-medium">{{ row.kpi }}</td>
                            <td class="p-1.5 font-black text-[#006D65]">{{ row.bmp }}</td>
                            <td class="p-1.5 font-black text-slate-700">{{ row.nonBmp }}</td>
                            <td class="p-1.5 font-black text-[#10B981]">{{ row.diff }}</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </PluginLayout>
</template>