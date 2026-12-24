<script setup>
import { computed, ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import Chart from 'chart.js/auto'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const SHORT_MONTHS = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']

const trendSeries = ref({
    labels: [],
    high: [],
    mid: [],
    low: []
})

const hasChartData = computed(() => trendSeries.value.labels.length > 0)

const columnNames = {
    month: 'MONTH(Bulan)',
    estate: 'Nama Estate',
    score: 'AGG(Cf II7 Estate Month Score)',
    tier: 'AGG(Cf II7 Score Tier)',
    highCount: 'AGG(Cf II7 High Count)',
    midCount: 'AGG(Cf II7 Mid Count)',
    lowCount: 'AGG(Cf II7 Low Count)',
    paramMonth: 'Prm Bulan'
}

const requiredMarks = [
    { fieldName: columnNames.month, target: 'Dimension', description: 'Month dimension (e.g., Jun, Jul, Aug)' },
    { fieldName: columnNames.estate, target: 'Dimension', description: 'Estate dimension for estate counts' },
    { fieldName: columnNames.score, target: 'Measure', description: 'Estate month score' },
    { fieldName: columnNames.tier, target: 'Dimension', description: 'Score tier (High/Mid/Low)' },
    { fieldName: columnNames.paramMonth, target: 'Parameter', description: 'Selected reporting month' }
]

const chartCanvas = ref(null)
let chartInstance = null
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

function parseMonthInfo(rawDate) {
    if (!rawDate) return null
    const str = String(rawDate).trim()
    let year = null
    let monthIdx = null

    const isoMatch = str.match(/^(\d{4})-(\d{2})/)
    if (isoMatch) {
        year = Number(isoMatch[1])
        monthIdx = Number(isoMatch[2]) - 1
    } else {
        const parsed = new Date(str)
        if (!Number.isNaN(parsed.getTime())) {
            year = parsed.getUTCFullYear()
            monthIdx = parsed.getUTCMonth()
        }
    }

    if (year === null || monthIdx === null || monthIdx < 0 || monthIdx > 11) return null
    return {
        key: `${year}-${String(monthIdx + 1).padStart(2, '0')}`,
        shortLabel: SHORT_MONTHS[monthIdx]
    }
}

async function renderChart() {
    await nextTick()

    if (chartInstance) {
        chartInstance.destroy()
        chartInstance = null
    }

    if (!chartCanvas.value || !hasChartData.value) return

    const segmentLabelsPlugin = {
        id: 'stackedSegmentLabels',
        afterDatasetsDraw(chart) {
            const { ctx } = chart
            chart.data.datasets.forEach((dataset, datasetIndex) => {
                const meta = chart.getDatasetMeta(datasetIndex)
                meta.data.forEach((bar, index) => {
                    const val = dataset.data[index]
                    if (val === null || val === undefined || val <= 0) return

                    const barTop = Math.min(bar.y, bar.base)
                    const barHeight = Math.abs(bar.base - bar.y)
                    if (barHeight < 9) return

                    const centerY = barTop + barHeight / 2
                    ctx.save()
                    ctx.font = 'bold 8px sans-serif'
                    ctx.fillStyle = '#FFFFFF'
                    ctx.textAlign = 'center'
                    ctx.textBaseline = 'middle'
                    ctx.fillText(String(Math.round(val)), bar.x, centerY)
                    ctx.restore()
                })
            })
        }
    }

    const maxTotal = Math.max(
        10,
        ...trendSeries.value.labels.map((_, idx) =>
            (trendSeries.value.high[idx] || 0) +
            (trendSeries.value.mid[idx] || 0) +
            (trendSeries.value.low[idx] || 0)
        )
    )
    const suggestedMax = Math.ceil(maxTotal / 5) * 5

    chartInstance = new Chart(chartCanvas.value, {
        type: 'bar',
        plugins: [segmentLabelsPlugin],
        data: {
            labels: trendSeries.value.labels,
            datasets: [
                {
                    label: 'High',
                    data: trendSeries.value.high,
                    backgroundColor: '#4A8F62',
                    barThickness: 28,
                    maxBarThickness: 36
                },
                {
                    label: 'Mid',
                    data: trendSeries.value.mid,
                    backgroundColor: '#DCA932',
                    barThickness: 28,
                    maxBarThickness: 36
                },
                {
                    label: 'Low',
                    data: trendSeries.value.low,
                    backgroundColor: '#C6533A',
                    barThickness: 28,
                    maxBarThickness: 36
                }
            ]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            animation: false,
            plugins: {
                legend: {
                    display: false
                },
                tooltip: {
                    enabled: true,
                    mode: 'index',
                    intersect: false
                }
            },
            scales: {
                x: {
                    stacked: true,
                    grid: { display: false },
                    border: { color: '#94A3B8' },
                    ticks: {
                        color: '#475569',
                        font: { size: 8 }
                    }
                },
                y: {
                    stacked: true,
                    beginAtZero: true,
                    suggestedMax,
                    border: { display: false },
                    grid: {
                        color: '#E2E8F0',
                        lineWidth: 0.75
                    },
                    ticks: {
                        stepSize: 5,
                        color: '#64748B',
                        font: { size: 8 }
                    }
                }
            }
        }
    })
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    trendSeries.value = { labels: [], high: [], mid: [], low: [] }

    if (data.length === 0) return

    const monthColIdx = findColumnIndex(columns, columnNames.month)
    const estateColIdx = findColumnIndex(columns, columnNames.estate)
    const scoreColIdx = findColumnIndex(columns, columnNames.score)
    const tierColIdx = findColumnIndex(columns, columnNames.tier)
    const highColIdx = findColumnIndex(columns, columnNames.highCount)
    const midColIdx = findColumnIndex(columns, columnNames.midCount)
    const lowColIdx = findColumnIndex(columns, columnNames.lowCount)

    const byMonth = new Map()

    data.forEach(row => {
        const monthRaw = monthColIdx >= 0 && !isNullCell(row[monthColIdx])
            ? (row[monthColIdx].value ?? row[monthColIdx].formattedValue)
            : null
        const mInfo = parseMonthInfo(monthRaw)
        const key = mInfo ? mInfo.key : 'unknown'
        const label = mInfo ? mInfo.shortLabel : (monthRaw ? String(monthRaw).trim() : '—')

        if (!byMonth.has(key)) {
            byMonth.set(key, {
                key,
                label,
                high: null,
                mid: null,
                low: null,
                estatesByTier: {
                    high: new Set(),
                    mid: new Set(),
                    low: new Set()
                }
            })
        }
        const entry = byMonth.get(key)

        const hNum = highColIdx >= 0 ? parseNumericCell(row[highColIdx]) : null
        const mNum = midColIdx >= 0 ? parseNumericCell(row[midColIdx]) : null
        const lNum = lowColIdx >= 0 ? parseNumericCell(row[lowColIdx]) : null

        if (hNum !== null || mNum !== null || lNum !== null) {
            entry.high = (entry.high ?? 0) + (hNum ?? 0)
            entry.mid = (entry.mid ?? 0) + (mNum ?? 0)
            entry.low = (entry.low ?? 0) + (lNum ?? 0)
            return
        }

        const scoreNum = scoreColIdx >= 0 ? parseNumericCell(row[scoreColIdx]) : null
        const tierRaw = tierColIdx >= 0 && !isNullCell(row[tierColIdx])
            ? String(row[tierColIdx].formattedValue ?? row[tierColIdx].value).trim().toLowerCase()
            : ''

        let tier = tierRaw
        if ((!tier || tier === 'none' || tier === 'null') && scoreNum !== null) {
            const pct = Math.abs(scoreNum) <= 1 ? scoreNum * 100 : scoreNum
            if (pct >= 80) tier = 'high'
            else if (pct >= 75) tier = 'mid'
            else tier = 'low'
        }

        if (tier === 'high' || tier === 'mid' || tier === 'medium' || tier === 'low') {
            const normTier = tier === 'medium' ? 'mid' : tier
            const estateVal = estateColIdx >= 0 && !isNullCell(row[estateColIdx])
                ? String(row[estateColIdx].formattedValue ?? row[estateColIdx].value).trim()
                : `__row_${Math.random()}`
            entry.estatesByTier[normTier].add(estateVal)
        }
    })

    const sorted = Array.from(byMonth.values()).sort((a, b) => a.key.localeCompare(b.key))

    trendSeries.value = {
        labels: sorted.map(m => m.label),
        high: sorted.map(m => m.high ?? m.estatesByTier.high.size),
        mid: sorted.map(m => m.mid ?? m.estatesByTier.mid.size),
        low: sorted.map(m => m.low ?? m.estatesByTier.low.size)
    }
}

async function refreshTableauData() {
    if (!worksheet) return
    try {
        const table = await worksheet.getSummaryDataAsync()
        processTableauData(table)
        loading.value = false
        await renderChart()
        error.value = ''
    } catch (err) {
        trendSeries.value = { labels: [], high: [], mid: [], low: [] }
        error.value = `Error loading Tableau data: ${err?.message || String(err)}`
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
        await new Promise(resolve => setTimeout(resolve, 400))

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
            throw new Error('No Tableau worksheet connected.')
        }
    } catch (err) {
        isTableauMode.value = false
        trendSeries.value = { labels: [], high: [], mid: [], low: [] }
        error.value = ''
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
    if (chartInstance) {
        chartInstance.destroy()
    }
})
</script>

<template>
    <PluginCardLayout :loading="loading" :error="error" title="BMP Score TM per Region–Area" bgClass="bg-white">
        <!-- Reusable Required Marks Component for Fallback/Standalone Mode -->
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-vii" />

        <!-- Active Tableau Mode View -->
        <div v-else class="flex flex-col justify-between h-full w-full p-4 box-border overflow-hidden">
            <div class="flex items-center justify-between mb-2 min-w-0">
                <h3 class="text-[11px] font-bold text-[#00463E] uppercase">
                    Distribution Trend · TBM estates
                </h3>
            </div>

            <div class="flex items-center justify-center gap-3 py-0.5 text-[8px] text-[#475569] flex-shrink-0">
                <span class="inline-flex items-center gap-1 leading-none">
                    <span class="w-1.5 h-1.5 inline-block bg-[#4A8F62]"></span>
                    <span>High</span>
                </span>
                <span class="inline-flex items-center gap-1 leading-none">
                    <span class="w-1.5 h-1.5 inline-block bg-[#DCA932]"></span>
                    <span>Mid</span>
                </span>
                <span class="inline-flex items-center gap-1 leading-none">
                    <span class="w-1.5 h-1.5 inline-block bg-[#C6533A]"></span>
                    <span>Low</span>
                </span>
            </div>



            <div v-if="hasChartData" class="flex-1 min-h-0 relative w-full">
                <canvas ref="chartCanvas"></canvas>
            </div>
            <div v-else class="flex-1 flex items-center justify-center text-[8px] text-slate-400">
                —
            </div>
        </div>
    </PluginCardLayout>
</template>

<!-- <template>
    <PluginCardLayout :loading="loading" :error="error" title="Distribution Trend · TBM estates"
        bgClass="bg-white text-slate-800">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-ii-vii" />

        <div v-else class="bg-white p-1.5 flex flex-col w-full h-full overflow-hidden select-none">
            <div class="text-[9px] font-bold text-[#1E293B] tracking-tight leading-tight flex-shrink-0">
                Distribution Trend · TBM estates
            </div>

            <div class="flex items-center justify-center gap-3 py-0.5 text-[8px] text-[#475569] flex-shrink-0">
                <span class="inline-flex items-center gap-1 leading-none">
                    <span class="w-1.5 h-1.5 inline-block bg-[#4A8F62]"></span>
                    <span>High</span>
                </span>
                <span class="inline-flex items-center gap-1 leading-none">
                    <span class="w-1.5 h-1.5 inline-block bg-[#DCA932]"></span>
                    <span>Mid</span>
                </span>
                <span class="inline-flex items-center gap-1 leading-none">
                    <span class="w-1.5 h-1.5 inline-block bg-[#C6533A]"></span>
                    <span>Low</span>
                </span>
            </div>

            <div v-if="hasChartData" class="flex-1 min-h-0 relative w-full">
                <canvas ref="chartCanvas"></canvas>
            </div>
            <div v-else class="flex-1 flex items-center justify-center text-[8px] text-slate-400">
                —
            </div>
        </div>
    </PluginCardLayout>
</template> -->