<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const distribution = ref({
    high: 6,
    mid: 2,
    low: 0,
    total: 8,
    highDiff: '+1',
    midDiff: '-1',
    lowDiff: '±0'
})

const requiredMarks = [
    { fieldName: 'Cf Distribution Category', target: 'Dimension', description: 'Performance tier classification' },
    { fieldName: 'Cf Bmp Score', target: 'Measure', description: 'BMP evaluation score percentage' }
]

let worksheet = null
let eventHandler = null

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const catIdx = colNames.findIndex(c => /category|tier|distribution/i.test(c))
    const countIdx = colNames.findIndex(c => /count|estate|value/i.test(c))

    let high = 0, mid = 0, low = 0

    data.forEach(row => {
        const cat = catIdx >= 0 && row[catIdx] ? String(row[catIdx].formattedValue ?? row[catIdx].value) : ''
        const val = countIdx >= 0 && row[countIdx] ? Number(row[countIdx].value ?? row[countIdx].formattedValue) : 1

        if (/high/i.test(cat)) high = val
        else if (/mid/i.test(cat)) mid = val
        else if (/low/i.test(cat)) low = val
    })

    const total = high + mid + low

    distribution.value = {
        high,
        mid,
        low,
        total: total > 0 ? total : 8,
        highDiff: '+1',
        midDiff: '-1',
        lowDiff: '±0'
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
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obi-iii" />

        <div v-else class="bg-white p-4 shadow-2xs flex flex-col justify-between w-full h-full">
            <div class="text-[11px] font-bold text-[#00463E] uppercase tracking-tight">Distribution TBM (estates)</div>
            <div class="grid grid-cols-3 gap-2 my-1 text-center items-center">
                <div class="bg-[#D1FAE5] p-1 rounded border border-[#10B981]">
                    <div class="text-[10px] font-bold text-[#00463E]">High</div>
                    <div class="text-lg font-black text-[#006D65] leading-none">{{ distribution.high }}<span
                            class="text-[10px] text-[#00463E]/70 font-normal">/{{ distribution.total }}</span></div>
                    <div class="text-[8px] text-[#00463E]/70 mt-0.5">{{ distribution.highDiff }} vs Jul</div>
                </div>
                <div class="bg-[#FEF3C7] p-1 rounded border border-[#F59E0B]">
                    <div class="text-[10px] font-bold text-[#F59E0B]">Mid</div>
                    <div class="text-lg font-black text-[#F59E0B] leading-none">{{ distribution.mid }}<span
                            class="text-[10px] text-[#00463E]/70 font-normal">/{{ distribution.total }}</span></div>
                    <div class="text-[8px] text-[#00463E]/70 mt-0.5">{{ distribution.midDiff }} vs Jul</div>
                </div>
                <div class="bg-[#FEE2E2] p-1 rounded border border-[#EF4444]">
                    <div class="text-[10px] font-bold text-[#EF4444]">Low</div>
                    <div class="text-lg font-black text-[#EF4444] leading-none">{{ distribution.low }}<span
                            class="text-[10px] text-[#00463E]/70 font-normal">/{{ distribution.total }}</span></div>
                    <div class="text-[8px] text-[#00463E]/70 mt-0.5">{{ distribution.lowDiff }} vs Jul</div>
                </div>
            </div>
            <div class="text-[8px] text-[#00463E]/60">Same thresholds as TM (proposed)</div>
        </div>
    </PluginCardLayout>
</template>