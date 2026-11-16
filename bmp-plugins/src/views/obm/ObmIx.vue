<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const overview = ref({
    reportMonth: 'Aug 2026',
    lastUpdated: '—',
    monthsLoaded: '—',
    delayedEstates: '—',
    estateCount: '—',
    plannedArea: '—'
})

const requiredMarks = [
    { fieldName: 'Cf Total Estate Count', target: 'Measure', description: 'Total estate count' },
    { fieldName: 'Cf TBM Area', target: 'Measure', description: 'Planned BMP/TBM area in hectares' },
    { fieldName: 'Cf At Risk Estate Count', target: 'Measure', description: 'Delayed or at-risk estate count' },
    { fieldName: 'Periode', target: 'Dimension', description: 'Loaded month number (6, 7, 8)' },
    { fieldName: 'Year of Source Update Date', target: 'Dimension', description: 'Source data update year' }
]

let worksheet = null
let eventHandler = null

function getColumnNames(table) {
    return (table.columns || []).map(column =>
        String(column.fieldName || column.caption || '').toLowerCase().trim()
    )
}

function cellValue(row, index) {
    if (index < 0 || !row[index]) return null
    return row[index].value ?? row[index].formattedValue ?? null
}

function numberValue(value) {
    const parsed = Number(value)
    return Number.isFinite(parsed) ? parsed : null
}

function formatMonth(value) {
    const month = numberValue(value)
    if (month === null || !Number.isInteger(month) || month < 1 || month > 12) return null
    return ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'][month - 1]
}

function formatDate(value) {
    if (!value) return '—'
    if (/^\d{4}$/.test(String(value))) return String(value)
    const date = new Date(value)
    if (Number.isNaN(date.getTime())) return String(value)
    return date.toLocaleDateString('en-GB', {
        day: 'numeric',
        month: 'short',
        year: 'numeric'
    })
}

function processTableauData(table) {
    const columns = getColumnNames(table)
    const rows = table.data || []
    if (rows.length === 0) {
        throw new Error('The connected worksheet returned no overview data.')
    }

    const estateCountIdx = columns.findIndex(name => /cf total estate count/.test(name))
    const areaIdx = columns.findIndex(name => /cf tbm area/.test(name))
    const delayedIdx = columns.findIndex(name => /cf at risk estate count/.test(name))
    const periodIdx = columns.findIndex(name => /^periode$|month|period/.test(name))
    const updateIdx = columns.findIndex(name => /year of source update date|source update date|update date/.test(name))
    const reportMonthIdx = columns.findIndex(name => /prm report month|report month/.test(name))

    const periods = new Set()
    const updateDates = []
    let estateCount = null
    let plannedArea = null
    let delayedEstates = null
    let reportMonth = null

    rows.forEach(row => {
        const period = cellValue(row, periodIdx)
        const month = formatMonth(period)
        if (month) periods.add(month)

        const updateDate = cellValue(row, updateIdx)
        if (updateDate) updateDates.push(updateDate)

        estateCount ??= numberValue(cellValue(row, estateCountIdx))
        plannedArea ??= numberValue(cellValue(row, areaIdx))
        delayedEstates ??= numberValue(cellValue(row, delayedIdx))
        reportMonth ??= cellValue(row, reportMonthIdx)
    })

    if (!reportMonth) reportMonth = overview.value.reportMonth

    overview.value = {
        reportMonth: String(reportMonth),
        lastUpdated: updateDates.length ? formatDate(updateDates.sort().at(-1)) : '—',
        monthsLoaded: periods.size ? [...periods].sort((a, b) => {
            const monthOrder = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']
            return monthOrder.indexOf(a) - monthOrder.indexOf(b)
        }).join(' · ') : '—',
        delayedEstates: delayedEstates === null ? '—' : String(delayedEstates),
        estateCount: estateCount === null ? '—' : String(estateCount),
        plannedArea: plannedArea === null ? '—' : `${Number(plannedArea.toFixed(1))} ha`
    }
}

async function refreshTableauData() {
    if (!worksheet) return
    try {
        processTableauData(await worksheet.getSummaryDataAsync())
        loading.value = false
        error.value = ''
    } catch (err) {
        error.value = `Error loading Tableau data: ${err?.message || String(err)}`
        loading.value = false
    }
}

onMounted(async () => {
    await nextTick()

    const hasTableauExtensions = typeof window !== 'undefined' &&
        window.tableau?.extensions &&
        typeof window.tableau.extensions.initializeAsync === 'function'

    if (!hasTableauExtensions) {
        loading.value = false
        return
    }

    try {
        isTableauMode.value = true
        await window.tableau.extensions.initializeAsync()
        const dashboard = window.tableau.extensions.dashboardContent?.dashboard
        const settingWorksheet = window.tableau.extensions.settings?.get('worksheet')

        if (dashboard) {
            worksheet = dashboard.worksheets.find(item => item.name === settingWorksheet) || dashboard.worksheets[0]
        }
        if (!worksheet && window.tableau.extensions.worksheetContent) {
            worksheet = window.tableau.extensions.worksheetContent.worksheet
        }
        if (!worksheet) throw new Error('No Tableau worksheet connected.')

        eventHandler = () => refreshTableauData()
        worksheet.addEventListener(window.tableau.TableauEventType.SummaryDataChanged, eventHandler)
        await refreshTableauData()
    } catch (err) {
        isTableauMode.value = false
        error.value = `Error connecting to Tableau: ${err?.message || String(err)}`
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
    <PluginLayout :loading="loading" :error="error" title="BMP TBM · Immature blocks"
        bgClass="bg-[#F8FAFC] text-slate-800">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-ix" />

        <div class="flex flex-wrap items-center justify-between gap-2 text-xs text-slate-700 flex-shrink-0 px-1 pt-1">
            <div class="font-bold text-[13px] tracking-tight text-[#000000]">
                Executive Overview · {{ overview.reportMonth }} (MTD) · MoM vs Jul
            </div>
            <div class="flex flex-wrap items-center gap-2 text-[11px]">
                <div class="bg-[#F8FAFC] border border-[#E2E8F0] px-3 py-1 rounded text-slate-600">
                    Last updated: <strong class="text-slate-900 font-black">{{ overview.lastUpdated }}</strong>
                </div>
                <div class="bg-[#F8FAFC] border border-[#E2E8F0] px-3 py-1 rounded text-slate-600">
                    Months loaded: <strong class="text-slate-900 font-black">{{ overview.monthsLoaded }}</strong>
                </div>
                <div class="bg-[#F8FAFC] border border-[#E2E8F0] px-3 py-1 rounded text-slate-600">
                    Delayed estates: <strong class="text-slate-900 font-black">{{ overview.delayedEstates
                        }}</strong>
                </div>
                <div class="bg-[#F8FAFC] border border-[#E2E8F0] px-3 py-1 rounded text-slate-600">
                    Planned BMP area: <strong class="text-slate-900 font-black">{{ overview.plannedArea }}</strong>
                </div>
            </div>
        </div>

        <div
            class="bg-[#00463E] text-white rounded flex flex-wrap items-center justify-between gap-1 shadow-xs flex-shrink-0 px-3">
            <h2 class="text-[13px] font-black tracking-wide uppercase">BMP TBM · Immature blocks</h2>
            <span class="text-[11px] font-semibold tracking-wide text-slate-100">
                {{ overview.estateCount }} estates · {{ overview.plannedArea }} · BMP scoring · vegetative output ·
                GIS heatmap
            </span>
        </div>
    </PluginLayout>
</template>
