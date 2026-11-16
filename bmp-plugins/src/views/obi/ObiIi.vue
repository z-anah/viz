<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const vegetativeData = ref({
    pcs: '—',
    rl: '—',
    la: '—'
})

const requiredMarks = [
    { fieldName: 'Cf Vegetative Pcs', target: 'Measure', description: 'PCS parameter score' },
    { fieldName: 'Cf Vegetative Rl', target: 'Measure', description: 'RL parameter score' },
    { fieldName: 'Cf Vegetative La', target: 'Measure', description: 'LA parameter score' }
]

let worksheet = null
let eventHandler = null

function formatNumber(val, decimals = 1) {
    const num = Number(val)
    if (isNaN(num)) return '—'
    return num.toFixed(decimals)
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const pcsIdx = colNames.findIndex(c => /pcs/i.test(c))
    const rlIdx = colNames.findIndex(c => /rl/i.test(c))
    const laIdx = colNames.findIndex(c => /la/i.test(c))

    const row = data[0] || []
    const pcsVal = pcsIdx >= 0 && row[pcsIdx] ? Number(row[pcsIdx].value ?? row[pcsIdx].formattedValue) : NaN
    const rlVal = rlIdx >= 0 && row[rlIdx] ? Number(row[rlIdx].value ?? row[rlIdx].formattedValue) : NaN
    const laVal = laIdx >= 0 && row[laIdx] ? Number(row[laIdx].value ?? row[laIdx].formattedValue) : NaN

    vegetativeData.value = {
        pcs: !isNaN(pcsVal) ? formatNumber(pcsVal, 1) : '—',
        rl: !isNaN(rlVal) ? formatNumber(rlVal, 1) : '—',
        la: !isNaN(laVal) ? formatNumber(laVal, 1) : '—'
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
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obi-ii" />

        <div v-else class="bg-white p-4 shadow-2xs flex flex-col justify-between w-full h-full">
            <div class="text-[11px] font-bold text-[#00463E] uppercase tracking-tight mb-1">Output &middot; Vegetative
                (TBM)</div>
            <div class="flex flex-row gap-1.5 my-1 text-center items-center">
                <div class="flex-1 bg-[#F8FAFC] p-1.5 rounded border border-[#E2E8F0]">
                    <div class="text-[9px] font-bold text-[#00463E]">PCS &middot; 35%</div>
                    <div class="text-base font-black text-slate-700 my-0.5">{{ vegetativeData.pcs }}</div>
                </div>
                <div class="flex-1 bg-[#F8FAFC] p-1.5 rounded border border-[#E2E8F0]">
                    <div class="text-[9px] font-bold text-[#00463E]">RL &middot; 35%</div>
                    <div class="text-base font-black text-slate-700 my-0.5">{{ vegetativeData.rl }}</div>
                </div>
                <div class="flex-1 bg-[#F8FAFC] p-1.5 rounded border border-[#E2E8F0]">
                    <div class="text-[9px] font-bold text-[#00463E]">LA &middot; 30%</div>
                    <div class="text-base font-black text-slate-700 my-0.5">{{ vegetativeData.la }}</div>
                </div>
            </div>
            <div class="text-[8px] text-[#00463E]/60">Measured at 24 months &middot; data integration required (R&amp;D)
            </div>
        </div>
    </PluginCardLayout>
</template>