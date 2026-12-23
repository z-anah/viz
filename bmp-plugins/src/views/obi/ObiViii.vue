<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const emptyOverview = () => ({
    totalArea: null,
    totalEstates: null,
    reportMonth: null,
    lastUpdated: null,
    monthsLoaded: null,
    delayedEstates: null,
    plannedArea: null,
    comparisonBasis: null
})
const overviewData = ref(emptyOverview())

const columnNames = {
    totalArea: 'AGG(Cf I9 Total Area)',
    totalEstates: 'AGG(Cf I9 Total Estates)',
    reportMonth: 'Prm Bulan',
    totalTanamHa: 'SUM(Luas Tanam Ha)'
}

const requiredMarks = Object.values(columnNames).map(fieldName => ({ fieldName }))

let worksheet = null
let eventHandler = null
let parameter = null
let parameterHandler = null
let refreshVersion = 0

function formatMonthName(dateObj) {
    return dateObj.toLocaleString('en-US', { month: 'short', timeZone: 'UTC' })
}

function numberValue(value) {
    if (value === null || value === undefined || (typeof value === 'string' && value.trim() === '')) return null
    const number = Number(value)
    return Number.isFinite(number) ? number : null
}

function formatArea(value) {
    return value === null ? '-' : `${value.toLocaleString(undefined, { maximumFractionDigits: 0 })} ha`
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (!data[0]) {
        overviewData.value = emptyOverview()
        return
    }

    const findColIdx = name => columns.findIndex(c => (c.fieldName ?? c.caption) === name)

    const areaIdx = findColIdx(columnNames.totalArea)
    const estatesIdx = findColIdx(columnNames.totalEstates)
    const monthIdx = findColIdx(columnNames.reportMonth)
    const tanamIdx = findColIdx(columnNames.totalTanamHa)

    const row = data[0]

    const getVal = idx => {
        const cell = idx >= 0 ? row[idx] : null
        if (!cell) return null
        return 'value' in cell ? cell.value : cell.formattedValue
    }

    const areaVal = numberValue(getVal(areaIdx))
    const estatesVal = numberValue(getVal(estatesIdx))
    const monthVal = getVal(monthIdx)
    const tanamVal = numberValue(getVal(tanamIdx))

    let formattedMonth = null
    let monthsLoadedStr = null
    let comparisonStr = null

    if (monthVal) {
        const d = new Date(monthVal)
        if (!Number.isNaN(d.getTime())) {
            formattedMonth = d.toLocaleString('en-US', { month: 'short', year: 'numeric', timeZone: 'UTC' })
            const year = d.getUTCFullYear()
            const month = d.getUTCMonth()
            const previousMonth = formatMonthName(new Date(Date.UTC(year, month - 1, 1)))
            const twoMonthsAgo = formatMonthName(new Date(Date.UTC(year, month - 2, 1)))
            monthsLoadedStr = `${twoMonthsAgo} · ${previousMonth} · ${formatMonthName(d)}`
            comparisonStr = `MoM vs ${previousMonth}`
        }
    }

    overviewData.value = {
        ...emptyOverview(),
        totalArea: areaVal,
        totalEstates: estatesVal,
        reportMonth: formattedMonth,
        monthsLoaded: monthsLoadedStr,
        plannedArea: tanamVal,
        comparisonBasis: comparisonStr
    }
}

async function refreshTableauData() {
    if (!worksheet) return
    const version = ++refreshVersion
    try {
        const table = await worksheet.getSummaryDataAsync()
        if (version !== refreshVersion) return
        processTableauData(table)
        loading.value = false
        error.value = ''
    } catch (err) {
        if (version !== refreshVersion) return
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
            parameter = await worksheet.findParameterAsync(columnNames.reportMonth)
            if (parameter) {
                parameterHandler = () => refreshTableauData()
                parameter.addEventListener(window.tableau.TableauEventType.ParameterChanged, parameterHandler)
            }
            await refreshTableauData()
        } else {
            throw new Error('No Tableau worksheet connected.')
        }
    } catch (err) {
        error.value = `Error connecting to Tableau: ${err?.message || String(err)}`
        loading.value = false
    }
})

onBeforeUnmount(() => {
    refreshVersion++
    if (worksheet && eventHandler && window.tableau?.TableauEventType) {
        worksheet.removeEventListener(window.tableau.TableauEventType.SummaryDataChanged, eventHandler)
    }
    if (parameter && parameterHandler && window.tableau?.TableauEventType) {
        parameter.removeEventListener(window.tableau.TableauEventType.ParameterChanged, parameterHandler)
    }
})
</script>


<template>
    <PluginLayout :loading="loading" :error="error" title="BMP TBM · Immature blocks"
        bgClass="bg-[#F8FAFC] text-slate-800">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-ix" />

        <div class="flex flex-wrap items-center justify-between gap-2 text-xs text-slate-700 flex-shrink-0 px-1 pt-1">
            <div class="font-bold text-[13px] tracking-tight text-[#000000]">
                Executive Overview · {{ overviewData.reportMonth ?? '-' }} (MTD) · {{ overviewData.comparisonBasis ??
                    '-' }}
            </div>
            <div class="flex flex-wrap items-center gap-2 text-[11px]">
                <div class="bg-[#F8FAFC] border border-[#E2E8F0] px-3 py-1 rounded text-slate-600 shadow-2xs">
                    Last updated: <strong class="text-slate-900 font-black">{{ overviewData.lastUpdated ?? '-'
                        }}</strong>
                </div>
                <div class="bg-[#F8FAFC] border border-[#E2E8F0] px-3 py-1 rounded text-slate-600 shadow-2xs">
                    Months loaded: <strong class="text-slate-900 font-black">{{ overviewData.monthsLoaded ?? '-'
                        }}</strong>
                </div>
                <div class="bg-[#F8FAFC] border border-[#E2E8F0] px-3 py-1 rounded text-slate-600 shadow-2xs">
                    Delayed estates: <strong class="text-slate-900 font-black">{{ overviewData.delayedEstates ?? '-'
                        }}</strong>
                </div>
                <div class="bg-[#F8FAFC] border border-[#E2E8F0] px-3 py-1 rounded text-slate-600 shadow-2xs">
                    Planned BMP area: <strong class="text-slate-900 font-black">{{ formatArea(overviewData.plannedArea)
                        }}</strong>
                </div>
            </div>
        </div>

        <div
            class="bg-[#00463E] text-white rounded flex flex-wrap items-center justify-between gap-1 shadow-xs flex-shrink-0 px-3">
            <h2 class="text-[13px] font-black tracking-wide uppercase">BMP TBM · Immature blocks</h2>
            <span class="text-[11px] font-semibold tracking-wide text-slate-100">
                {{ overviewData.totalEstates ?? '-' }} estates ·
                {{ formatArea(overviewData.totalArea) }} ·
                BMP scoring · vegetative output · GIS heatmap
            </span>
        </div>
    </PluginLayout>
</template>