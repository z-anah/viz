<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const topRiskEstates = ref([])

const requiredMarks = [
    { fieldName: 'Nama Estate', target: 'Dimension / Detail', description: 'Estate level granularity (required for Top 10 rows)' },
    { fieldName: 'AGG(Cf V1 Score)', target: 'Measure', description: 'BMP TM score per estate (INPUT_KNOWN_SCORE_PCT)' },
    { fieldName: 'AGG(Cf V1 Risk Point)', target: 'Measure / Detail', description: 'Lowest driver metric indicator' },
    { fieldName: 'AGG(Cf V1 Nutrient Score)', target: 'Measure / Detail', description: 'NUTRIENT_SCORE_PCT driver score' },
    { fieldName: 'AGG(Cf V1 Input Coverage)', target: 'Measure / Detail', description: 'INPUT_COVERAGE_PCT driver score' },
    { fieldName: 'AGG(Cf V1 Known Contribution)', target: 'Measure / Detail', description: 'INPUT_KNOWN_CONTRIBUTION_PCT driver score' }
]

let worksheet = null
let eventHandler = null

function parseNumber(val) {
    if (val === null || val === undefined || val === '') return null
    const num = Number(val)
    return Number.isFinite(num) ? num : null
}

function normalizeScore(raw) {
    const num = parseNumber(raw)
    if (num === null) return null
    return num > 0 && num <= 1 ? Number((num * 100).toFixed(1)) : Number(num.toFixed(1))
}

function deriveRiskPoint(explicitRisk, nutrient, coverage, contribution) {
    const trimmed = String(explicitRisk || '').trim()

    // If all three drivers are null, always show 'No Driver Data'
    if (nutrient === null && coverage === null && contribution === null) {
        return trimmed && trimmed.toLowerCase() !== 'null' ? trimmed : 'No Driver Data'
    }

    // Recompute using non-null drivers so null doesn't beat real 0s (e.g. SAHARA)
    const n = nutrient ?? Number.POSITIVE_INFINITY
    const c = coverage ?? Number.POSITIVE_INFINITY
    const k = contribution ?? Number.POSITIVE_INFINITY

    if (n <= c && n <= k) return 'Nutrient Gap'
    if (c <= k) return 'Low Input Coverage'
    return 'Low Known Contribution'
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) {
        topRiskEstates.value = []
        return
    }

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())

    const estateColIdx = colNames.findIndex(c => /nama_estate|nama estate|kode_estate|estate/i.test(c))
    const scoreColIdx = colNames.findIndex(c => /cf v1 score\b/i.test(c)) !== -1
        ? colNames.findIndex(c => /cf v1 score\b/i.test(c))
        : colNames.findIndex(c => /score|bmp/i.test(c) && !/nutrient|coverage|contribution|manuring|workforce|oms/i.test(c))
    const riskColIdx = colNames.findIndex(c => /risk point|risk|driver/i.test(c))
    const nutrientIdx = colNames.findIndex(c => /nutrient score|nutrient/i.test(c))
    const coverageIdx = colNames.findIndex(c => /input coverage|coverage/i.test(c))
    const contributionIdx = colNames.findIndex(c => /known contribution|contribution/i.test(c))

    const getRaw = (row, idx) => (idx >= 0 && row[idx] ? (row[idx].value ?? row[idx].formattedValue ?? null) : null)
    const getStr = (row, idx) => (idx >= 0 && row[idx] ? String(row[idx].formattedValue ?? row[idx].value ?? '').trim() : '')

    const estateMap = new Map()

    data.forEach((row) => {
        const estate = estateColIdx >= 0 ? getStr(row, estateColIdx) : ''
        if (!estate) return

        const score = normalizeScore(getRaw(row, scoreColIdx))
        const nutrient = parseNumber(getRaw(row, nutrientIdx))
        const coverage = parseNumber(getRaw(row, coverageIdx))
        const contribution = parseNumber(getRaw(row, contributionIdx))
        const risk = deriveRiskPoint(getStr(row, riskColIdx), nutrient, coverage, contribution)

        // Exclude rows with no score and no driver data so they don't crowd out real Top 10 estates
        if (score === null && risk === 'No Driver Data') return

        estateMap.set(estate, {
            estate,
            score,
            scoreDisplay: score !== null ? score.toFixed(1) : '—',
            risk
        })
    })

    const rows = Array.from(estateMap.values())
    rows.sort((a, b) => {
        if (a.score === null && b.score === null) return 0
        if (a.score === null) return 1
        if (b.score === null) return -1
        return a.score - b.score
    })

    topRiskEstates.value = rows.slice(0, 10)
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
            worksheet = worksheets.find(w => w.name === 'V1') ||
                worksheets.find(w => w.name === window.tableau.extensions.settings.get('worksheet')) ||
                worksheets[0]
        }
        if (!worksheet && window.tableau.extensions.worksheetContent) {
            worksheet = window.tableau.extensions.worksheetContent.worksheet
        }

        if (worksheet) {
            eventHandler = () => refreshTableauData()
            worksheet.addEventListener(window.tableau.TableauEventType.SummaryDataChanged, eventHandler)
            await refreshTableauData()
        } else {
            throw new Error("No Tableau worksheet connected (looking for 'V1').")
        }
    } catch (err) {
        const errMsg = err?.message || err?.toString() || 'Unknown error'
        error.value = `Error initializing Tableau extension: ${errMsg}`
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
    <PluginCardLayout :loading="loading" :error="error" title="Top 10 Risk Estate" bgClass="bg-white text-slate-800">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/ga-i" />

        <div v-else class="bg-white p-4 shadow-2xs flex flex-col justify-between w-full h-full overflow-hidden">
            <div>
                <h3 class="text-xs font-black text-slate-800 uppercase tracking-wide mb-3">Top 10 Risk Estate</h3>
                <div class="border border-[#E2E8F0] rounded overflow-hidden">
                    <table class="w-full text-left border-collapse text-[10px]">
                        <thead class="bg-[#F8FAFC] text-slate-600 border-b border-[#E2E8F0]">
                            <tr>
                                <th class="p-2 font-bold w-[40%]">Estate</th>
                                <th class="p-2 font-bold text-center">Score</th>
                                <th class="p-2 font-bold text-center">Risk Point</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-[#E2E8F0]">
                            <tr v-if="topRiskEstates.length === 0">
                                <td colspan="3" class="p-4 text-center text-slate-400">
                                    No scored estate data received from Tableau worksheet 'V1'.
                                </td>
                            </tr>
                            <tr v-for="item in topRiskEstates" :key="item.estate" class="hover:bg-[#F8FAFC]">
                                <td class="p-2 font-bold text-slate-800">{{ item.estate }}</td>
                                <td class="p-2 text-center font-bold"
                                    :class="item.score === null ? 'text-slate-400' : 'text-[#EF4444]'">
                                    {{ item.scoreDisplay }}
                                </td>
                                <td class="p-2 text-center text-slate-600">{{ item.risk }}</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <div class="text-[8px] text-slate-400 italic mt-2">
                Score = BMP TM score (actual). Risk Point = lowest driver from system data (Nutrient Score, Input
                Coverage, Known Contribution).
            </div>
        </div>
    </PluginCardLayout>
</template>