<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const meta = ref({
    estate: '—',
    block: '—',
    year: '—',
    area: '—',
    status: '—',
    soil: '—',
    soilBadge: '—',
    topo: '—',
    trees: '—',
    density: '—',
    score: '0.0',
    template: 'TM',
    badge: 'SAR-treated'
})

const requiredMarks = [
    { fieldName: 'Nama Estate', target: 'Parameter/Dimension', description: 'Selected estate name' },
    { fieldName: 'Blok', target: 'Parameter/Dimension', description: 'Selected block identifier' },
    { fieldName: 'Prm Bulan', target: 'Parameter', description: 'Selected reporting month' },
    { fieldName: 'Tahun Tanam', target: 'Dimension', description: 'Year of planting' },
    { fieldName: 'SUM(Luas Tanam Ha)', target: 'Measure', description: 'Planted area in hectares' },
    { fieldName: 'Jenis Tanah', target: 'Dimension', description: 'Soil type' },
    { fieldName: 'Cf III1 Status Tanaman', target: 'Dimension', description: 'Normalized plant status' },
    { fieldName: 'Topografi', target: 'Dimension', description: 'Topography' },
    { fieldName: 'SUM(Jumlah Pokok)', target: 'Measure', description: 'Number of trees' },
    { fieldName: 'SUM(Kepadatan Pokok per Ha)', target: 'Measure', description: 'Tree density per Ha' },
    { fieldName: 'AGG(Cf I1 Bmp Score)', target: 'Measure', description: 'BMP score' }
]

let worksheet = null
let eventHandler = null
const parameterListeners = []

function findColumnIndex(columns, targetName) {
    const exactIdx = columns.findIndex(c => (c.fieldName ?? c.caption) === targetName)
    if (exactIdx >= 0) return exactIdx

    const normalizedTarget = targetName.toLowerCase().replace(/_/g, ' ').trim()
    return columns.findIndex(c => {
        const name = String(c.fieldName ?? c.caption ?? '').toLowerCase().replace(/_/g, ' ').trim()
        return name === normalizedTarget || name.includes(normalizedTarget)
    })
}

function isNullCell(cell) {
    if (!cell) return true
    const raw = cell.value !== undefined ? cell.value : cell.formattedValue
    if (raw === null || raw === undefined) return true
    const str = String(raw).trim().toLowerCase()
    return str === '' || str === '%null%' || str === 'null'
}

function parseNumericCell(cell) {
    if (isNullCell(cell)) return null
    const raw = cell.value !== undefined ? cell.value : cell.formattedValue
    if (typeof raw === 'number') return Number.isFinite(raw) ? raw : null
    const normalized = String(raw).trim().replace(/\s+/g, '')
    const num = Number(normalized)
    if (Number.isFinite(num)) return num
    const commaAsDecimal = Number(normalized.replace(/\./g, '').replace(',', '.'))
    return Number.isFinite(commaAsDecimal) ? commaAsDecimal : null
}

function collectUniqueValues(rows, colIdx) {
    if (colIdx < 0) return []
    const list = []
    const seen = new Set()
    rows.forEach(row => {
        const cell = row[colIdx]
        if (isNullCell(cell)) return
        const str = String(cell.formattedValue ?? cell.value).trim()
        if (!str) return
        const key = str.toUpperCase()
        if (!seen.has(key)) {
            seen.add(key)
            list.push(str)
        }
    })
    return list
}

function formatScorePct(rawScore) {
    if (rawScore === null || rawScore === undefined || !Number.isFinite(rawScore)) return '0.0'
    const pct = Math.abs(rawScore) <= 1 && rawScore !== 0 ? rawScore * 100 : rawScore
    return pct.toFixed(1)
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const estateColIdx = findColumnIndex(columns, 'Nama Estate') >= 0
        ? findColumnIndex(columns, 'Nama Estate')
        : findColumnIndex(columns, 'Nama Estate')
    const blockColIdx = findColumnIndex(columns, 'Blok') >= 0
        ? findColumnIndex(columns, 'Blok')
        : findColumnIndex(columns, 'Blok')
    const yearColIdx = findColumnIndex(columns, 'Tahun Tanam')
    const areaColIdx = findColumnIndex(columns, 'SUM(Luas Tanam Ha)') >= 0
        ? findColumnIndex(columns, 'SUM(Luas Tanam Ha)')
        : findColumnIndex(columns, 'Area')
    const soilColIdx = findColumnIndex(columns, 'Jenis Tanah')
    const statusColIdx = findColumnIndex(columns, 'Cf III1 Status Tanaman') >= 0
        ? findColumnIndex(columns, 'Cf III1 Status Tanaman')
        : findColumnIndex(columns, 'Status Tanaman')
    const topoColIdx = findColumnIndex(columns, 'Topografi')
    const treesColIdx = findColumnIndex(columns, 'SUM(Jumlah Pokok)')
    const densityColIdx = findColumnIndex(columns, 'SUM(Kepadatan Pokok per Ha)')
    const scoreColIdx = findColumnIndex(columns, 'AGG(Cf I1 Bmp Score)') >= 0
        ? findColumnIndex(columns, 'AGG(Cf I1 Bmp Score)')
        : findColumnIndex(columns, 'Score')
    const templateColIdx = findColumnIndex(columns, 'Template')

    const estates = collectUniqueValues(data, estateColIdx)
    const blocks = collectUniqueValues(data, blockColIdx)
    const years = collectUniqueValues(data, yearColIdx)
    const statuses = collectUniqueValues(data, statusColIdx)
    const soils = collectUniqueValues(data, soilColIdx)
    const topos = collectUniqueValues(data, topoColIdx)
    const templates = collectUniqueValues(data, templateColIdx)

    let totalArea = null
    let totalTrees = null
    let totalDensity = null
    let latestScore = null

    data.forEach(row => {
        const areaNum = areaColIdx >= 0 ? parseNumericCell(row[areaColIdx]) : null
        if (areaNum !== null) {
            totalArea = (totalArea ?? 0) + areaNum
        }

        const treesNum = treesColIdx >= 0 ? parseNumericCell(row[treesColIdx]) : null
        if (treesNum !== null) {
            totalTrees = (totalTrees ?? 0) + treesNum
        }

        const densityNum = densityColIdx >= 0 ? parseNumericCell(row[densityColIdx]) : null
        if (densityNum !== null) {
            totalDensity = densityNum
        }

        const scoreNum = scoreColIdx >= 0 ? parseNumericCell(row[scoreColIdx]) : null
        if (scoreNum !== null) {
            latestScore = scoreNum
        }
    })

    if (totalDensity === null && totalTrees !== null && totalArea && totalArea > 0) {
        totalDensity = totalTrees / totalArea
    }

    const soilStr = soils.length > 0 ? soils.join(', ') : '—'
    const statusStr = statuses.length > 0 ? statuses.join(', ') : '—'
    const topoStr = topos.length > 0 ? topos.join(', ') : '—'

    meta.value = {
        estate: estates.length > 0 ? estates.join(', ') : '—',
        block: blocks.length > 0 ? blocks.join(', ') : '—',
        year: years.length > 0 ? years.join(', ') : '—',
        area: totalArea !== null ? totalArea.toFixed(2) : '—',
        status: statusStr,
        soil: soilStr,
        soilBadge: soilStr !== '—' ? 'Sandy' : '—',
        topo: topoStr,
        trees: totalTrees !== null ? Math.round(totalTrees).toLocaleString() : '—',
        density: totalDensity !== null ? totalDensity.toFixed(1) : '—',
        score: formatScorePct(latestScore),
        template: templates.length > 0 ? templates.join(', ') : (statusStr !== '—' ? statusStr : 'TM'),
        badge: 'SAR-treated'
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

async function attachParameterListeners(dashboard) {
    if (!dashboard || typeof dashboard.getParametersAsync !== 'function' || !window.tableau?.TableauEventType) {
        return
    }
    try {
        const parameters = await dashboard.getParametersAsync()
        for (const param of parameters) {
            const listener = () => refreshTableauData()
            param.addEventListener(window.tableau.TableauEventType.ParameterValueChanged, listener)
            parameterListeners.push({ param, listener })
        }
    } catch {
        // Ignore if parameter access is restricted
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
            await attachParameterListeners(dashboard)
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
    for (const { param, listener } of parameterListeners) {
        if (param && listener && window.tableau?.TableauEventType) {
            param.removeEventListener(window.tableau.TableauEventType.ParameterValueChanged, listener)
        }
    }
    parameterListeners.length = 0
})
</script>

<template>
    <PluginLayout :loading="loading" :error="error" title="Estate Block BMP Metadata" bgClass="text-slate-800">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/bb-i" />

        <div v-else class="shadow-2xs flex items-center justify-between w-full h-full overflow-hidden">
            <div class="flex flex-1 text-[10px] space-x-2">
                <div class="flex-[2]">
                    <span class="text-slate-400 block text-[9px]">Estate</span>
                    <strong class="text-slate-900 text-[13px] font-black">{{ meta.estate }}</strong>
                </div>
                <div class="flex flex-2">
                    <div class="flex-1">
                        <span class="text-slate-400 block text-[9px]">Block</span>
                        <strong class="text-slate-900 text-[13px] font-black">{{ meta.block }}</strong>
                    </div>
                    <div class="flex-1">
                        <span class="text-slate-400 block text-[9px]">YOP</span>
                        <strong class="text-slate-900 text-[11px] font-bold">{{ meta.year }}</strong>
                    </div>
                    <div class="flex-1">
                        <span class="text-slate-400 block text-[9px]">Area</span>
                        <strong class="text-slate-900 text-[11px] font-bold">{{ meta.area }}</strong>
                    </div>
                    <div class="flex-1">
                        <span class="text-slate-400 block text-[9px]">PS</span>
                        <strong class="text-slate-900 text-[11px] font-bold">{{ meta.status }}</strong>
                    </div>
                </div>
                <div class="flex-1">
                    <span class="text-slate-400 block text-[9px]">Soil Type</span>
                    <div class="flex items-center space-x-1">
                        <strong class="text-slate-900 text-[11px] font-bold">{{ meta.soil }}</strong>
                        <span v-if="meta.soilBadge !== '—'"
                            class="bg-[#F59E0B] text-white text-[8px] font-extrabold px-1.5 py-0.2 rounded-full">{{
                                meta.soilBadge }}</span>
                    </div>
                </div>
                <div class="flex-1">
                    <span class="text-slate-400 block text-[9px]">Topography</span>
                    <strong class="text-slate-900 text-[11px] font-bold">{{ meta.topo }}</strong>
                </div>
                <div class="flex-1">
                    <span class="text-slate-400 block text-[9px]">No of Trees</span>
                    <strong class="text-slate-900 text-[11px] font-bold">{{ meta.trees }}</strong>
                </div>
                <div class="flex-1">
                    <span class="text-slate-400 block text-[9px]">Tree Density</span>
                    <strong class="text-slate-900 text-[11px] font-bold">{{ meta.density }}</strong>
                </div>
            </div>

            <div class="text-right flex flex-col items-end pl-2 border-l border-[#E2E8F0]">
                <span class="text-slate-400 text-[9px] font-bold">BMP Score</span>
                <span class="text-2xl font-black text-[#EF4444] leading-none">{{ meta.score }}%</span>
            </div>

            <div class="bg-[#D1FAE5] border border-[#10B981]/30 rounded-md p-2 text-center ml-3 min-w-[140px]">
                <span class="text-[8px] font-bold text-slate-500 uppercase block tracking-tight">TEMPLATE LOADED</span>
                <strong class="text-xs font-black text-[#006D65] block">{{ meta.template }}</strong>
                <span
                    class="bg-[#F59E0B] text-white text-[8px] font-extrabold px-2 py-0.5 rounded-full inline-block mt-0.5">{{
                        meta.badge }}</span>
            </div>
        </div>
    </PluginLayout>
</template>