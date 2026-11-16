<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const meta = ref({
    estate: null,
    block: null,
    blockType: 'Non-BMP',
    plantingYear: null,
    area: null,
    plantStatus: null,
    soilType: null,
    topography: null,
    trees: null,
    density: null,
    score: null,
    template: 'TM – Sandy',
    badge: 'Non-BMP · comparison'
})

const requiredMarks = [
    { fieldName: 'Nama Estate', target: 'Dimension', description: 'Estate name' },
    { fieldName: 'Nama Block / Kode Block', target: 'Dimension', description: 'Block identification' },
    { fieldName: 'Cf Bmp Score', target: 'Measure', description: 'BMP evaluation score percentage' }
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
    const estateIdx = colNames.findIndex(c => /estate/i.test(c))
    const blockIdx = colNames.findIndex(c => /block/i.test(c))
    const scoreIdx = colNames.findIndex(c => /score|bmp score/i.test(c))
    const areaIdx = colNames.findIndex(c => /area|luas/i.test(c))
    const soilIdx = colNames.findIndex(c => /soil/i.test(c))
    const topoIdx = colNames.findIndex(c => /topography/i.test(c))
    const plantingIdx = colNames.findIndex(c => /planting|year/i.test(c))
    const statusIdx = colNames.findIndex(c => /status|plant status/i.test(c))
    const treesIdx = colNames.findIndex(c => /trees|pokok/i.test(c))
    const densityIdx = colNames.findIndex(c => /density/i.test(c))

    const row = data[0] || []
    const estateVal = estateIdx >= 0 && row[estateIdx] ? (row[estateIdx].formattedValue ?? row[estateIdx].value) : '—'
    const blockVal = blockIdx >= 0 && row[blockIdx] ? (row[blockIdx].formattedValue ?? row[blockIdx].value) : '—'
    const scoreVal = scoreIdx >= 0 && row[scoreIdx] ? Number(row[scoreIdx].value ?? row[scoreIdx].formattedValue) : 0
    const areaVal = areaIdx >= 0 && row[areaIdx] ? Number(row[areaIdx].value ?? row[areaIdx].formattedValue) : 0

    meta.value = {
        estate: estateVal,
        block: blockVal,
        blockType: 'Non-BMP',
        plantingYear: plantingIdx >= 0 && row[plantingIdx] ? (row[plantingIdx].formattedValue ?? row[plantingIdx].value) : '—',
        area: formatNumber(areaVal, 1),
        plantStatus: statusIdx >= 0 && row[statusIdx] ? (row[statusIdx].formattedValue ?? row[statusIdx].value) : '—',
        soilType: soilIdx >= 0 && row[soilIdx] ? (row[soilIdx].formattedValue ?? row[soilIdx].value) : '—',
        topography: topoIdx >= 0 && row[topoIdx] ? (row[topoIdx].formattedValue ?? row[topoIdx].value) : '—',
        trees: treesIdx >= 0 && row[treesIdx] ? (row[treesIdx].formattedValue ?? row[treesIdx].value) : '—',
        density: densityIdx >= 0 && row[densityIdx] ? (row[densityIdx].formattedValue ?? row[densityIdx].value) : '—',
        score: formatNumber(scoreVal, 1),
        template: 'TM – Sandy',
        badge: 'Non-BMP · comparison'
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
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/nbb-i" />

        <div v-else class="bg-white p-4 shadow-2xs flex flex-row items-center justify-between w-full h-full">
            <div class="flex flex-row items-center gap-2 text-[10px] flex-1">
                <div class="flex-1">
                    <span class="text-slate-400 block text-[9px]">Estate</span>
                    <strong class="text-slate-900 text-[13px] font-black">{{ meta.estate ?? '—' }}</strong>
                </div>
                <div class="flex-[2]">
                    <span class="text-slate-400 block text-[9px]">Block</span>
                    <div class="flex items-center space-x-1.5">
                        <strong class="text-slate-900 text-[13px] font-black">{{ meta.block ?? '—' }}</strong>
                        <span class="bg-[#00463E] text-white text-[8px] font-extrabold px-1.5 py-0.2 rounded">{{
                            meta.blockType }}</span>
                    </div>
                </div>
                <div class="flex-1">
                    <span class="text-slate-400 block text-[9px]">Year of Planting</span>
                    <strong class="text-slate-900 text-[11px] font-bold">{{ meta.plantingYear ?? '—' }}</strong>
                </div>
                <div class="flex-1">
                    <span class="text-slate-400 block text-[9px]">Area (ha)</span>
                    <strong class="text-slate-900 text-[11px] font-bold">{{ meta.area ?? '—' }}</strong>
                </div>
                <div class="flex-1">
                    <span class="text-slate-400 block text-[9px]">Plant Status</span>
                    <strong class="text-slate-900 text-[11px] font-bold">{{ meta.plantStatus ?? '—' }}</strong>
                </div>
                <div class="flex-1">
                    <span class="text-slate-400 block text-[9px]">Soil Type</span>
                    <strong class="text-slate-900 text-[11px] font-bold">{{ meta.soilType ?? '—' }}</strong>
                </div>
                <div class="flex-1">
                    <span class="text-slate-400 block text-[9px]">Topography</span>
                    <strong class="text-slate-900 text-[11px] font-bold">{{ meta.topography ?? '—' }}</strong>
                </div>
                <div class="flex-1">
                    <span class="text-slate-400 block text-[9px]">No of Trees</span>
                    <strong class="text-slate-900 text-[11px] font-bold">{{ meta.trees ?? '—' }}</strong>
                </div>
                <div class="flex-1">
                    <span class="text-slate-400 block text-[9px]">Tree Density</span>
                    <strong class="text-slate-900 text-[11px] font-bold">{{ meta.density ?? '—' }}</strong>
                </div>
            </div>

            <div class="text-right flex flex-col items-end pl-4 border-l border-[#E2E8F0]">
                <span class="text-slate-400 text-[9px] font-bold">Score</span>
                <span class="text-2xl font-black text-[#EF4444] leading-none">{{ meta.score ? meta.score + '%' : '—'
                }}</span>
            </div>

            <div class="bg-[#00463E]/10 border border-[#006D65]/30 rounded-md p-2 text-center ml-4 min-w-[140px]">
                <span class="text-[8px] font-bold text-slate-500 uppercase block tracking-tight">TEMPLATE LOADED</span>
                <strong class="text-xs font-black text-[#006D65] block">{{ meta.template }}</strong>
                <span
                    class="bg-[#00463E] text-white text-[8px] font-extrabold px-2 py-0.5 rounded-full inline-block mt-0.5">{{
                        meta.badge }}</span>
            </div>
        </div>
    </PluginLayout>
</template>