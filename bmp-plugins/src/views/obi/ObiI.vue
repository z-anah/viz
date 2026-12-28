<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const immatureKpi = ref({
    bmpScore: 0.0,
    sumatraScore: 0.0,
    kalimantanScore: 0.0,
    sumatraMoM: '0.0',
    kalimantanMoM: '0.0',
    momOverall: '0.0'
})

const requiredMarks = [
    { fieldName: 'Cf Bmp Score', target: 'Measure', description: 'Overall BMP TBM score percentage' },
    { fieldName: 'Cf Sumatra Score', target: 'Measure', description: 'Sumatra regional score' },
    { fieldName: 'Cf Kalimantan Score', target: 'Measure', description: 'Kalimantan regional score' }
]

let worksheet = null
let eventHandler = null

function formatNumber(val, decimals = 1) {
    const num = Number(val)
    if (isNaN(num)) return '0.0'
    return num.toFixed(decimals)
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const bmpIdx = colNames.findIndex(c => /bmp score|score/i.test(c))
    const sumatraIdx = colNames.findIndex(c => /sumatra/i.test(c))
    const kalimantanIdx = colNames.findIndex(c => /kalimantan/i.test(c))
    const momIdx = colNames.findIndex(c => /mom|overall|variance/i.test(c))

    const row = data[0] || []
    const bmpVal = bmpIdx >= 0 && row[bmpIdx] ? Number(row[bmpIdx].value ?? row[bmpIdx].formattedValue) * 100 : 87.9
    const sumVal = sumatraIdx >= 0 && row[sumatraIdx] ? Number(row[sumatraIdx].value ?? row[sumatraIdx].formattedValue) * 100 : 90.8
    const kalVal = kalimantanIdx >= 0 && row[kalimantanIdx] ? Number(row[kalimantanIdx].value ?? row[kalimantanIdx].formattedValue) : 79.7
    const momVal = momIdx >= 0 && row[momIdx] ? Number(row[momIdx].value ?? row[momIdx].formattedValue) * 100 : 1.8

    immatureKpi.value = {
        bmpScore: formatNumber(bmpVal, 1),
        sumatraScore: formatNumber(sumVal, 1),
        kalimantanScore: formatNumber(kalVal, 1),
        sumatraMoM: '2.0',
        kalimantanMoM: '1.2',
        momOverall: formatNumber(momVal, 1)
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
    <PluginCardLayout :loading="loading" :error="error" title="BMP Score TM" bgClass="bg-white text-slate-800">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-i" />
        <div v-else
            class="bg-white p-2 shadow-2xs flex flex-col justify-between gap-1 w-full h-full min-h-0 min-w-0 overflow-visible">
            <div class="text-[11px] font-bold text-[#00463E] uppercase tracking-tight">BMP Score TM</div>
            <div class="flex flex-wrap items-center justify-between gap-x-2 gap-y-1 min-w-0">
                <span
                    class="text-[clamp(1rem,5vh,1.375rem)] leading-none font-extrabold text-[#F59E0B] tracking-tight whitespace-nowrap">
                    {{ immatureKpi.bmpScore }}%
                </span>
                <div class="text-right space-y-0.5 text-[9px] font-bold min-w-0">
                    <div class="text-[#000000] whitespace-nowrap">
                        Sumatra
                        <span class="font-black text-[#006D65] ml-1">{{ immatureKpi.sumatraScore }}%</span>
                        <span :class="[immatureKpi.sumatraMoM < 0 ? 'text-[#EF4444]' : 'text-[#10B981]', 'text-[8px] ml-0.5']">
                            <i :class="[immatureKpi.sumatraMoM < 0 ? 'fas fa-caret-down' : 'fas fa-caret-up']"></i> {{
                                Math.abs(immatureKpi.sumatraMoM) }}
                        </span>
                    </div>
                    <div class="text-[#000000] whitespace-nowrap">
                        Kalimantan
                        <span class="font-black text-[#006D65] ml-1">{{ immatureKpi.kalimantanScore }}%</span>
                        <span
                            :class="[immatureKpi.kalimantanMoM < 0 ? 'text-[#EF4444]' : 'text-[#10B981]', 'text-[8px] ml-0.5']">
                            <i :class="[immatureKpi.kalimantanMoM < 0 ? 'fas fa-caret-down' : 'fas fa-caret-up']"></i> {{
                                Math.abs(immatureKpi.kalimantanMoM) }}
                        </span>
                    </div>
                </div>
            </div>
            <div class="pt-1 border-t border-[#E2E8F0] flex items-center min-w-0">
                <span
                    :class="[immatureKpi.momOverall < 0 ? 'bg-[#FEE2E2] text-[#EF4444]' : 'bg-[#D1FAE5] text-[#10B981]', 'text-[9px] font-bold px-1.5 py-0.5 rounded-full whitespace-nowrap']">
                    <i :class="[immatureKpi.momOverall < 0 ? 'fas fa-caret-down' : 'fas fa-caret-up']"></i> {{
                        Math.abs(immatureKpi.momOverall) }} pp MoM
                </span>
            </div>
        </div>
    </PluginCardLayout>
</template>