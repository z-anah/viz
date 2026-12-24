<script setup>
import { ref, computed, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const activities = ref([])

const requiredMarks = [
    { fieldName: 'Kategori', target: 'Dimension', description: 'Activity category' },
    { fieldName: 'Aktivitas', target: 'Dimension', description: 'Activity name' },
    { fieldName: 'AGG(Cf Iii3 Weight (%))', target: 'Measure', description: 'Weight proportion (W %)' },
    { fieldName: 'AGG(Cf Iii3 Plan YTD)', target: 'Measure', description: 'Planned target YTD' },
    { fieldName: 'AGG(Cf Iii3 Real YTD)', target: 'Measure', description: 'Realization YTD' },
    { fieldName: 'AGG(Cf Iii3 Ach YTD (%))', target: 'Measure', description: 'Achievement YTD (%)' },
    { fieldName: 'AGG(Cf Iii3 Ach Annual (%))', target: 'Measure', description: 'Achievement Annual (%)' },
    { fieldName: 'AGG(Cf Iii3 Score)', target: 'Measure', description: 'Weighted score' },
    { fieldName: 'AGG(Cf Iii3 Status)', target: 'Measure', description: 'Status label' }
]

let worksheet = null
let eventHandler = null

function toNumber(val) {
    if (val === null || val === undefined || val === '') return null
    const num = Number(val)
    return Number.isFinite(num) ? num : null
}

function formatNumber(val, decimals = 1) {
    const num = toNumber(val)
    if (num === null) return '—'
    return num.toFixed(decimals)
}

function formatPercent(val) {
    const num = toNumber(val)
    if (num === null) return '—'
    return `${Math.round(num * 100)}%`
}

function formatLabel(raw) {
    if (!raw) return '—'
    return String(raw)
        .replace(/_/g, ' ')
        .toLowerCase()
        .replace(/\b\w/g, char => char.toUpperCase())
}

function getAchColor(val) {
    const num = toNumber(val)
    if (num === null || num === 0) return 'text-slate-400'
    if (num >= 1) return 'text-[#10B981]'
    return 'text-[#F59E0B]'
}

function getStatusColor(status) {
    const s = String(status || '').toLowerCase()
    if (s.includes('no realization')) return 'text-[#EF4444]'
    if (s.includes('on')) return 'text-[#10B981]'
    return 'text-[#F59E0B]'
}

const groupedActivities = computed(() => {
    const map = new Map()
    for (const row of activities.value) {
        const key = row.kategori || 'OTHER'
        if (!map.has(key)) {
            map.set(key, {
                kategori: formatLabel(key),
                rows: [],
                totalWeight: 0,
                totalScore: 0
            })
        }
        const group = map.get(key)
        group.rows.push(row)
        if (row.weightNum !== null) group.totalWeight += row.weightNum
        if (row.scoreNum !== null) group.totalScore += row.scoreNum
    }

    return Array.from(map.values()).map(group => ({
        ...group,
        groupScorePct: group.totalWeight > 0
            ? `${((group.totalScore / group.totalWeight) * 100).toFixed(1)}%`
            : '—'
    }))
})

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    activities.value = []
    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())

    const actIdx = colNames.findIndex(c => c === 'aktivitas' || /aktivitas/i.test(c))
    const katIdx = colNames.findIndex(c => c === 'kategori' || /kategori/i.test(c))
    const weightIdx = colNames.findIndex(c => /weight/i.test(c))
    const planIdx = colNames.findIndex(c => /plan ytd/i.test(c))
    const realIdx = colNames.findIndex(c => /real ytd/i.test(c))
    const achYtdIdx = colNames.findIndex(c => /ach ytd/i.test(c))
    const achAnnualIdx = colNames.findIndex(c => /ach annual/i.test(c))
    const scoreIdx = colNames.findIndex(c => /score/i.test(c))
    const statusIdx = colNames.findIndex(c => /status/i.test(c))

    const getCell = (row, idx) => (idx >= 0 && row[idx] ? row[idx] : null)
    const getRawVal = (row, idx) => {
        const cell = getCell(row, idx)
        if (!cell) return null
        return cell.value ?? cell.formattedValue ?? null
    }
    const getStrVal = (row, idx) => {
        const cell = getCell(row, idx)
        if (!cell) return ''
        return String(cell.formattedValue ?? cell.value ?? '').trim()
    }

    data.forEach(row => {
        const rawAktivitas = getStrVal(row, actIdx) || 'Unnamed Activity'
        const rawKategori = getStrVal(row, katIdx) || 'OTHER'
        const weightNum = toNumber(getRawVal(row, weightIdx))
        const planNum = toNumber(getRawVal(row, planIdx))
        const realNum = toNumber(getRawVal(row, realIdx))
        const achYtdNum = toNumber(getRawVal(row, achYtdIdx))
        const achAnnualNum = toNumber(getRawVal(row, achAnnualIdx))
        const scoreNum = toNumber(getRawVal(row, scoreIdx))
        const status = getStrVal(row, statusIdx) || 'No realization'

        activities.value.push({
            key: `${rawKategori}-${rawAktivitas}`,
            kategori: rawKategori,
            activity: formatLabel(rawAktivitas),
            weightNum,
            w: formatNumber(weightNum, 1),
            plan: formatNumber(planNum, 1),
            real: formatNumber(realNum, 1),
            achYtd: formatPercent(achYtdNum),
            achYtdColor: getAchColor(achYtdNum),
            achAnnual: formatPercent(achAnnualNum),
            achAnnualColor: getAchColor(achAnnualNum),
            scoreNum,
            score: formatNumber(scoreNum, 1),
            status,
            statusColor: getStatusColor(status)
        })
    })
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
    <PluginLayout :loading="loading" :error="error" title="Plan vs Realization YTD & Annual" bgClass="bg-white">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/bb-iii" />

        <div v-else class="bg-white shadow-2xs flex flex-col w-full h-full">
            <div class="border border-[#E2E8F0] rounded-md overflow-hidden flex-1 overflow-y-auto">
                <table class="w-full table-fixed text-left border-collapse text-[8px]">
                    <thead class="bg-[#00463E] text-white sticky top-0 z-10">
                        <tr>
                            <th class="p-2 font-bold">Activity</th>
                            <th class="p-2 font-bold text-center w-[7%]">W %</th>
                            <th class="p-2 font-bold text-center w-[9%]">Plan</th>
                            <th class="p-2 font-bold text-center w-[9%]">Real</th>
                            <th class="p-2 font-bold text-center w-[10%]">Ach. YTD</th>
                            <th class="p-2 font-bold text-center w-[11%]">Ach. Annual</th>
                            <th class="p-2 font-bold text-center w-[8%]">Score</th>
                            <th class="p-2 font-bold text-center w-[12%]">Status</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-[#E2E8F0]">
                        <tr v-if="groupedActivities.length === 0">
                            <td colspan="8" class="p-4 text-center text-slate-400">
                                No data received from Tableau worksheet.
                            </td>
                        </tr>
                        <template v-for="group in groupedActivities" :key="group.kategori">
                            <tr class="bg-[#F1F5F9]">
                                <td colspan="6" class="p-2 font-bold text-[#00463E]">
                                    {{ group.kategori }}
                                </td>
                                <td class="p-2 text-center font-bold text-[#00463E]">
                                    {{ group.groupScorePct }}
                                </td>
                                <td class="p-2"></td>
                            </tr>
                            <tr v-for="row in group.rows" :key="row.key" class="hover:bg-[#F8FAFC]">
                                <td class="p-2 pl-4 text-slate-800 font-medium">
                                    <div class="truncate" :title="row.activity">{{ row.activity }}</div>
                                </td>
                                <td class="p-2 text-center text-slate-600">{{ row.w }}</td>
                                <td class="p-2 text-center text-slate-600">{{ row.plan }}</td>
                                <td class="p-2 text-center text-slate-600">{{ row.real }}</td>
                                <td class="p-2 text-center font-bold" :class="row.achYtdColor">{{ row.achYtd }}</td>
                                <td class="p-2 text-center font-bold" :class="row.achAnnualColor">{{ row.achAnnual }}
                                </td>
                                <td class="p-2 text-center text-slate-700">{{ row.score }}</td>
                                <td class="p-2 text-center font-bold" :class="row.statusColor">{{ row.status }}</td>
                            </tr>
                        </template>
                    </tbody>
                </table>
            </div>
        </div>
    </PluginLayout>
</template>