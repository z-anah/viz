<script setup>
import { ref, computed, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const aciAssessment = ref({
    score: null,
    target: 90,
    status: 'No data',
    periodLabel: 'Nov',
    lastAssessment: '—',
    assessor: 'A&CI Assistant',
    weightLabel: '40% of Crop Mgmt',
    weightSub: '≈ 8.4% of final score',
    contribution: '0.0 of 40 pts'
})

const requiredMarks = [
    { fieldName: 'AGG(Cf Iii5 Block Score)', target: 'Measure', description: 'A&CI block score (0–100)' },
    { fieldName: 'SUM(Cf Iii5 Target Score)', target: 'Measure', description: 'Target score threshold' },
    { fieldName: 'AGG(Cf Iii5 Status)', target: 'Dimension / Measure', description: 'Assessment status' },
    { fieldName: 'Prm Bulan', target: 'Detail / Parameter', description: 'Selected month parameter' }
]

const scoreDisplay = computed(() => {
    return aciAssessment.value.score !== null && Number.isFinite(aciAssessment.value.score)
        ? aciAssessment.value.score.toFixed(1)
        : '—'
})

const scoreBarWidth = computed(() => {
    if (aciAssessment.value.score === null || !Number.isFinite(aciAssessment.value.score)) return '0%'
    const clamped = Math.max(0, Math.min(100, aciAssessment.value.score))
    return `${clamped}%`
})

const targetMarkerLeft = computed(() => {
    const targetNum = Number(aciAssessment.value.target)
    const clamped = Number.isFinite(targetNum) ? Math.max(0, Math.min(100, targetNum)) : 90
    return `${clamped}%`
})

const isOnTrack = computed(() => {
    if (aciAssessment.value.score === null) return false
    return aciAssessment.value.score >= Number(aciAssessment.value.target || 90)
})

let worksheet = null
let eventHandler = null

function parseNumber(val) {
    if (val === null || val === undefined || val === '') return null
    const num = Number(val)
    return Number.isFinite(num) ? num : null
}

function formatMonthLabel(rawDate) {
    if (!rawDate) return '—'
    const dateObj = new Date(rawDate)
    if (Number.isNaN(dateObj.getTime())) return String(rawDate)
    return dateObj.toLocaleString('en-US', { month: 'short', timeZone: 'UTC' })
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const scoreIdx = colNames.findIndex(c => /block score|aci score|score/i.test(c))
    const targetIdx = colNames.findIndex(c => /target score|aci target|target/i.test(c))
    const contribIdx = colNames.findIndex(c => /contribution/i.test(c))
    const statusIdx = colNames.findIndex(c => /status/i.test(c))
    const dateIdx = colNames.findIndex(c => /prm bulan|date|assessment|tanggal/i.test(c))
    const assessorIdx = colNames.findIndex(c => /assessor|name/i.test(c))

    const row = data[0] || []
    const getRaw = (idx) => (idx >= 0 && row[idx] ? (row[idx].value ?? row[idx].formattedValue ?? null) : null)
    const getStr = (idx) => (idx >= 0 && row[idx] ? String(row[idx].formattedValue ?? row[idx].value ?? '').trim() : '')

    const scoreVal = parseNumber(getRaw(scoreIdx))
    const targetVal = parseNumber(getRaw(targetIdx)) ?? 90
    const contribVal = parseNumber(getRaw(contribIdx))
    const statusVal = getStr(statusIdx) || (scoreVal === null ? 'No data' : (scoreVal >= targetVal ? 'On Track' : 'Behind'))
    const rawDate = getRaw(dateIdx)
    const dateVal = getStr(dateIdx) || '—'
    const assessorVal = getStr(assessorIdx) || 'A&CI Assistant'

    const computedContrib = contribVal !== null
        ? contribVal
        : (scoreVal !== null ? scoreVal * 0.4 : 0)

    aciAssessment.value = {
        score: scoreVal,
        target: Math.round(targetVal),
        status: statusVal,
        periodLabel: formatMonthLabel(rawDate),
        lastAssessment: dateVal,
        assessor: assessorVal,
        weightLabel: '40% of Crop Mgmt',
        weightSub: '≈ 8.4% of final score',
        contribution: `${computedContrib.toFixed(1)} of 40 pts`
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
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/bb-v" />

        <div v-else
            class="bg-white p-3 shadow-2xs grid grid-rows-[auto_1fr] w-full h-full border border-[#006D65] rounded-md">
            <div class="flex items-center space-x-2 mb-2">
                <span class="bg-[#00463E] text-white text-[9px] font-black px-2 py-0.5 rounded-full">A&amp;CI</span>
                <h4 class="text-xs font-black text-[#00463E]">BMP Assessment (A&amp;CI Assistant)</h4>
            </div>
            <div class="flex flex-row items-center justify-between gap-3 flex-1">
                <div class="w-1/3 border-r border-[#E2E8F0] pr-2">
                    <span class="text-[9px] text-slate-500 block">Block score ({{ aciAssessment.periodLabel }})</span>
                    <div class="text-2xl font-black my-0.5"
                        :class="aciAssessment.score === null ? 'text-slate-400' : (isOnTrack ? 'text-[#10B981]' : 'text-[#F59E0B]')">
                        {{ scoreDisplay }} <span class="text-xs font-normal text-slate-400">/ 100</span>
                    </div>
                    <div class="text-[9px] font-bold mt-1"
                        :class="aciAssessment.score === null ? 'text-slate-400' : (isOnTrack ? 'text-[#10B981]' : 'text-[#F59E0B]')">
                        Status: {{ aciAssessment.status }}
                    </div>
                </div>
                <div class="w-1/3 border-r border-[#E2E8F0] px-2 flex flex-col justify-center">
                    <div class="flex justify-between text-[9px] text-slate-500 mb-1">
                        <span>Score vs target ({{ aciAssessment.target }})</span>
                    </div>
                    <div class="relative w-full bg-[#D1FAE5] h-3 rounded-full overflow-hidden my-1">
                        <div class="absolute top-0 left-0 h-full rounded-full"
                            :class="isOnTrack ? 'bg-[#10B981]' : 'bg-[#F59E0B]'" :style="{ width: scoreBarWidth }">
                        </div>
                        <div class="absolute top-0 bottom-0 w-0.5 bg-black z-10" :style="{ left: targetMarkerLeft }">
                        </div>
                    </div>
                    <div class="flex justify-between text-[8px] text-slate-400 px-0.5">
                        <span>Last assessment: {{ aciAssessment.lastAssessment }}</span>
                        <span class="font-bold text-slate-700">{{ aciAssessment.target }}</span>
                    </div>
                    <div class="text-[8px] text-slate-500 mt-0.5">Assessor: {{ aciAssessment.assessor }}</div>
                </div>
                <div class="w-1/3 flex flex-col justify-between text-[10px] pl-2">
                    <div>
                        <span class="text-[8px] text-slate-400 block">Weight</span>
                        <div class="font-black text-[#00463E]">{{ aciAssessment.weightLabel }}</div>
                        <div class="text-[8px] text-slate-500">{{ aciAssessment.weightSub }}</div>
                    </div>
                    <div class="mt-2">
                        <span class="text-[8px] text-slate-400 block">Contribution</span>
                        <div class="font-black text-[#00463E]">{{ aciAssessment.contribution }}</div>
                    </div>
                </div>
            </div>
        </div>
    </PluginLayout>
</template>