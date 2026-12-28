<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const kpi = ref({
    bmpScore: null,
    sumatraScore: null,
    kalimantanScore: null,
    sumatraMoM: null,
    kalimantanMoM: null,
    momOverall: null
})

const requiredMarks = [
    { fieldName: 'Cf Bmp Score', target: 'Measure', description: 'Overall BMP Score' },
    { fieldName: 'Cf Sumatra Score', target: 'Measure', description: 'Sumatra Regional Score' },
    { fieldName: 'Cf Kalimantan Score', target: 'Measure', description: 'Kalimantan Regional Score' },
    { fieldName: 'Cf Sumatra MoM', target: 'Measure', description: 'Sumatra MoM change' },
    { fieldName: 'Cf Kalimantan MoM', target: 'Measure', description: 'Kalimantan MoM change' },
    { fieldName: 'Cf Mom Overall', target: 'Measure', description: 'Overall MoM change in pp' }
]

let worksheet = null
let eventHandler = null

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())

    const bmpIdx = colNames.findIndex(c => /cf bmp score|bmp score/i.test(c))
    const sumatraIdx = colNames.findIndex(c => /cf sumatra score|sumatra score/i.test(c))
    const kalimantanIdx = colNames.findIndex(c => /cf kalimantan score|kalimantan score/i.test(c))
    const sumatraMomIdx = colNames.findIndex(c => /cf sumatra mom|sumatra mom/i.test(c))
    const kalimantanMomIdx = colNames.findIndex(c => /cf kalimantan mom|kalimantan mom/i.test(c))
    const momOverallIdx = colNames.findIndex(c => /cf mom overall|mom overall|mom/i.test(c))

    if (data[0]) {
        const row = data[0]
        const getVal = (idx) => (idx >= 0 && row[idx] ? Number(row[idx].value ?? row[idx].formattedValue) : null)

        const bmp = getVal(bmpIdx)
        const sumatra = getVal(sumatraIdx)
        const kalimantan = getVal(kalimantanIdx)
        const sumMom = getVal(sumatraMomIdx)
        const kalMom = getVal(kalimantanMomIdx)
        const overallMom = getVal(momOverallIdx)

        kpi.value = {
            bmpScore: bmp !== null && !isNaN(bmp) ? Number((bmp > 1 ? bmp : bmp * 100).toFixed(1)) : null,
            sumatraScore: sumatra !== null && !isNaN(sumatra) ? Number((sumatra > 1 ? sumatra : sumatra * 100).toFixed(1)) : null,
            kalimantanScore: kalimantan !== null && !isNaN(kalimantan) ? Number((kalimantan > 1 ? kalimantan : kalimantan * 100).toFixed(1)) : null,
            sumatraMoM: sumMom !== null && !isNaN(sumMom) ? Number(sumMom.toFixed(1)) : null,
            kalimantanMoM: kalMom !== null && !isNaN(kalMom) ? Number(kalMom.toFixed(1)) : null,
            momOverall: overallMom !== null && !isNaN(overallMom) ? Number(overallMom.toFixed(1)) : null
        }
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
    <PluginCardLayout :loading="loading" :error="error" title="BMP Score TM" bgClass="bg-white text-slate-800">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-i" />

        <div v-else
            class="bg-white p-2 shadow-2xs flex flex-col justify-between gap-1 w-full h-full min-h-0 min-w-0 overflow-visible">
            <div class="text-[11px] font-bold text-[#00463E] uppercase tracking-tight">BMP Score TM</div>
            <div class="flex flex-wrap items-center justify-between gap-x-2 gap-y-1 min-w-0">
                <span
                    class="text-[clamp(1rem,5vh,1.375rem)] leading-none font-extrabold text-[#F59E0B] tracking-tight whitespace-nowrap">
                    {{ kpi.bmpScore !== null ? kpi.bmpScore + '%' : '—' }}
                </span>
                <div class="text-right space-y-0.5 text-[9px] font-bold min-w-0">
                    <div class="text-[#000000] whitespace-nowrap">
                        Sumatra
                        <span class="font-black text-[#006D65] ml-1">{{ kpi.sumatraScore !== null ? kpi.sumatraScore +
                            '%' : '—' }}</span>
                        <span :class="[kpi.sumatraMoM < 0 ? 'text-[#EF4444]' : 'text-[#10B981]', 'text-[8px] ml-0.5']"
                            v-if="kpi.sumatraMoM !== null">
                            <i :class="[kpi.sumatraMoM < 0 ? 'fas fa-caret-down' : 'fas fa-caret-up']"></i> {{
                                Math.abs(kpi.sumatraMoM) }}
                        </span>
                    </div>
                    <div class="text-[#000000] whitespace-nowrap">
                        Kalimantan
                        <span class="font-black text-[#006D65] ml-1">{{ kpi.kalimantanScore !== null ?
                            kpi.kalimantanScore + '%' : '—' }}</span>
                        <span
                            :class="[kpi.kalimantanMoM < 0 ? 'text-[#EF4444]' : 'text-[#10B981]', 'text-[8px] ml-0.5']"
                            v-if="kpi.kalimantanMoM !== null">
                            <i :class="[kpi.kalimantanMoM < 0 ? 'fas fa-caret-down' : 'fas fa-caret-up']"></i> {{
                                Math.abs(kpi.kalimantanMoM) }}
                        </span>
                    </div>
                </div>
            </div>
            <div class="pt-1 border-t border-[#E2E8F0] flex items-center min-w-0">
                <span
                    :class="[kpi.momOverall < 0 ? 'bg-[#FEE2E2] text-[#EF4444]' : 'bg-[#D1FAE5] text-[#10B981]', 'text-[9px] font-bold px-1.5 py-0.5 rounded-full whitespace-nowrap']"
                    v-if="kpi.momOverall !== null">
                    <i :class="[kpi.momOverall < 0 ? 'fas fa-caret-down' : 'fas fa-caret-up']"></i> {{
                        Math.abs(kpi.momOverall) }} pp MoM
                </span>
                <span class="text-[9px] font-bold text-slate-400" v-else>—</span>
            </div>
        </div>
    </PluginCardLayout>
</template>