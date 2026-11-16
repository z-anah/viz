<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const aciAssessment = ref({
    score: 0.0,
    target: 90,
    status: 'Pending',
    lastAssessment: '—',
    assessor: 'A&CI Assistant',
    weightLabel: '40% of Crop Mgmt',
    weightSub: '≈ 8.4% of final score',
    contribution: '0.0 of 40 pts'
})

const requiredMarks = [
    { fieldName: 'Cf Aci Score', target: 'Measure', description: 'A&CI score value' },
    { fieldName: 'Cf Aci Target', target: 'Measure', description: 'Target score threshold' },
    { fieldName: 'Cf Aci Contribution', target: 'Measure', description: 'Calculated point contribution' }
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
    const scoreIdx = colNames.findIndex(c => /aci score|score/i.test(c))
    const targetIdx = colNames.findIndex(c => /aci target|target/i.test(c))
    const contribIdx = colNames.findIndex(c => /aci contribution|contribution/i.test(c))
    const statusIdx = colNames.findIndex(c => /status/i.test(c))
    const dateIdx = colNames.findIndex(c => /date|assessment|tanggal/i.test(c))
    const assessorIdx = colNames.findIndex(c => /assessor|name/i.test(c))

    const row = data[0] || []
    const scoreVal = scoreIdx >= 0 && row[scoreIdx] ? Number(row[scoreIdx].value ?? row[scoreIdx].formattedValue) : 70.0
    const targetVal = targetIdx >= 0 && row[targetIdx] ? Number(row[targetIdx].value ?? row[targetIdx].formattedValue) : 90
    const contribVal = contribIdx >= 0 && row[contribIdx] ? Number(row[contribIdx].value ?? row[contribIdx].formattedValue) : (scoreVal * 0.4)
    const statusVal = statusIdx >= 0 && row[statusIdx] ? (row[statusIdx].formattedValue ?? row[statusIdx].value) : (scoreVal >= targetVal ? 'On Track' : 'Behind')
    const dateVal = dateIdx >= 0 && row[dateIdx] ? (row[dateIdx].formattedValue ?? row[dateIdx].value) : '28 Aug 2026'
    const assessorVal = assessorIdx >= 0 && row[assessorIdx] ? (row[assessorIdx].formattedValue ?? row[assessorIdx].value) : 'A&CI Assistant'

    aciAssessment.value = {
        score: formatNumber(scoreVal, 1),
        target: formatNumber(targetVal, 0),
        status: statusVal,
        lastAssessment: dateVal,
        assessor: assessorVal,
        weightLabel: '40% of Crop Mgmt',
        weightSub: '≈ 8.4% of final score',
        contribution: `${formatNumber(contribVal, 1)} of 40 pts`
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
            class="bg-white p-3 shadow-2xs grid grid-rows-[auto_1fr] w-full h-full bg-white border border-[#006D65] rounded-md">
            <div class="flex items-center space-x-2 mb-2">
                <span class="bg-[#00463E] text-white text-[9px] font-black px-2 py-0.5 rounded-full">A&amp;CI</span>
                <h4 class="text-xs font-black text-[#00463E]">BMP Assessment (A&amp;CI Assistant)</h4>
            </div>
            <div class="flex flex-row items-center justify-between gap-3 flex-1">
                <div class="w-1/3 border-r border-[#E2E8F0] pr-2">
                    <span class="text-[9px] text-slate-500 block">Block score (Aug)</span>
                    <div class="text-2xl font-black text-[#F59E0B] my-0.5">{{ aciAssessment.score }} <span
                            class="text-xs font-normal text-slate-400">/ 100</span></div>
                    <div class="text-[9px] font-bold text-[#F59E0B] mt-1">Status: {{ aciAssessment.status }}</div>
                </div>
                <div class="w-1/3 border-r border-[#E2E8F0] px-2 flex flex-col justify-center">
                    <div class="flex justify-between text-[9px] text-slate-500 mb-1">
                        <span>Score vs target ({{ aciAssessment.target }})</span>
                    </div>
                    <div class="relative w-full bg-[#D1FAE5] h-3 rounded-full overflow-hidden my-1">
                        <div class="absolute top-0 left-0 h-full bg-[#F59E0B] rounded-full"
                            :style="{ width: aciAssessment.score + '%' }"></div>
                        <div class="absolute top-0 bottom-0 w-0.5 bg-black z-10"
                            :style="{ left: aciAssessment.target + '%' }"></div>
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