<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const yieldRotation = ref({
    blockName: 'Block TT 2007',
    pyHeader: '2025',
    ytdHeader: '2026 YTD',
    yieldPy: '—',
    yieldYtd: '—',
    vsBudgetPy: '—',
    vsBudgetYtd: '—',
    planRounds: 24,
    roundsPy: '—',
    roundsYtd: '—'
})

const requiredMarks = [
    { fieldName: 'Cf Iii6 PY Header', target: 'Detail', description: 'Dynamic previous year label' },
    { fieldName: 'Cf Iii6 YTD Header', target: 'Detail', description: 'Dynamic current YTD label' },
    { fieldName: 'AGG(Cf Iii6 Yield PY (t/ha))', target: 'Measure', description: 'Previous year yield (t/ha)' },
    { fieldName: 'AGG(Cf Iii6 Yield YTD (t/ha))', target: 'Measure', description: 'Current YTD yield (t/ha)' },
    { fieldName: 'AGG(Cf Iii6 Yield vs Budget PY)', target: 'Measure', description: 'Previous year achievement vs budget' },
    { fieldName: 'AGG(Cf Iii6 Yield vs Budget YTD)', target: 'Measure', description: 'Current YTD achievement vs budget' },
    { fieldName: 'AGG(Cf Iii6 Harvest Rounds PY)', target: 'Measure', description: 'Previous year harvest rounds' },
    { fieldName: 'AGG(Cf Iii6 Harvest Rounds YTD)', target: 'Measure', description: 'Current YTD harvest rounds' }
]

let worksheet = null
let eventHandler = null

function parseNumber(val) {
    if (val === null || val === undefined || val === '') return null
    const num = Number(val)
    return Number.isFinite(num) ? num : null
}

function formatYield(val) {
    const num = parseNumber(val)
    if (num === null) return '—'
    return num.toFixed(2)
}

function formatPercent(val) {
    const num = parseNumber(val)
    if (num === null) return '—'
    return `${(num * 100).toFixed(1)}%`
}

function formatRounds(val) {
    const num = parseNumber(val)
    if (num === null) return '—'
    return Number.isInteger(num) ? String(num) : num.toFixed(1)
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())

    const blockIdx = colNames.findIndex(c => /kode petak|subblok|blok|block|name/i.test(c))
    const pyHeaderIdx = colNames.findIndex(c => /py header/i.test(c))
    const ytdHeaderIdx = colNames.findIndex(c => /ytd header/i.test(c))
    const yieldPyIdx = colNames.findIndex(c => /yield py/i.test(c))
    const yieldYtdIdx = colNames.findIndex(c => /yield ytd/i.test(c))
    const budgetPyIdx = colNames.findIndex(c => /vs budget py/i.test(c))
    const budgetYtdIdx = colNames.findIndex(c => /vs budget ytd/i.test(c))
    const roundsPyIdx = colNames.findIndex(c => /harvest rounds py/i.test(c))
    const roundsYtdIdx = colNames.findIndex(c => /harvest rounds ytd/i.test(c))

    const row = data[0] || []
    const getRaw = (idx) => (idx >= 0 && row[idx] ? (row[idx].value ?? row[idx].formattedValue ?? null) : null)
    const getStr = (idx) => (idx >= 0 && row[idx] ? String(row[idx].formattedValue ?? row[idx].value ?? '').trim() : '')

    const blockVal = getStr(blockIdx) || 'Block TT 2007'
    const pyHeaderVal = getStr(pyHeaderIdx) || 'PY'
    const ytdHeaderVal = getStr(ytdHeaderIdx) || 'YTD'

    yieldRotation.value = {
        blockName: blockVal,
        pyHeader: pyHeaderVal,
        ytdHeader: ytdHeaderVal,
        yieldPy: formatYield(getRaw(yieldPyIdx)),
        yieldYtd: formatYield(getRaw(yieldYtdIdx)),
        vsBudgetPy: formatPercent(getRaw(budgetPyIdx)),
        vsBudgetYtd: formatPercent(getRaw(budgetYtdIdx)),
        planRounds: 24,
        roundsPy: formatRounds(getRaw(roundsPyIdx)),
        roundsYtd: formatRounds(getRaw(roundsYtdIdx))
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
    <PluginLayout :loading="loading" :error="error" title="BMP Score TM">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/bb-vi" />

        <div v-else
            class="bg-white p-3 shadow-2xs grid grid-rows-[auto_1fr] w-full h-full border border-[#006D65] rounded-md">
            <div class="flex items-center space-x-2 mb-2">
                <span class="bg-[#00463E] text-white text-[9px] font-black px-2 py-0.5 rounded-full">Yield</span>
                <h4 class="text-xs font-black text-[#00463E]">Yield &amp; Rotation (t/ha)</h4>
            </div>
            <div class="border border-[#E2E8F0] rounded overflow-hidden">
                <table class="w-full text-left border-collapse text-[9px]">
                    <thead class="bg-[#00463E] text-white">
                        <tr>
                            <th class="p-1.5 font-bold w-[40%]">{{ yieldRotation.blockName }}</th>
                            <th class="p-1.5 font-bold text-center">{{ yieldRotation.pyHeader }}</th>
                            <th class="p-1.5 font-bold text-center">{{ yieldRotation.ytdHeader }}</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-[#E2E8F0]">
                        <tr>
                            <td class="p-1.5 text-slate-800 font-medium">Yield (t/ha)</td>
                            <td class="p-1.5 text-center text-slate-600">{{ yieldRotation.yieldPy }}</td>
                            <td class="p-1.5 text-center font-black text-[#006D65]">{{ yieldRotation.yieldYtd }}</td>
                        </tr>
                        <tr>
                            <td class="p-1.5 text-slate-800 font-medium">Yield vs budget</td>
                            <td class="p-1.5 text-center text-slate-600">{{ yieldRotation.vsBudgetPy }}</td>
                            <td class="p-1.5 text-center font-black text-[#006D65]">{{ yieldRotation.vsBudgetYtd }}</td>
                        </tr>
                        <tr>
                            <td class="p-1.5 text-slate-800 font-medium">Harvest rounds (plan {{
                                yieldRotation.planRounds }})</td>
                            <td class="p-1.5 text-center text-slate-600">{{ yieldRotation.roundsPy }}</td>
                            <td class="p-1.5 text-center font-black text-[#006D65]">{{ yieldRotation.roundsYtd }}</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </PluginLayout>
</template>