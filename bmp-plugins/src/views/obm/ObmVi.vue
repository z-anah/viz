<script setup>
import { computed, ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import Chart from 'chart.js/auto'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const chartDataValues = ref({
    labels: [],
    datasets: []
})
const hasChartData = computed(() => chartDataValues.value.labels.length > 0 && chartDataValues.value.datasets.length > 0)
// Give each category enough width so all labels and bars stay readable; the wrapper scrolls horizontally.
const chartMinWidth = computed(() => {
    const count = chartDataValues.value.labels.length
    return count > 12 ? `${count * 40}px` : '100%'
})

const columnNames = {
    label: 'Cf I6 Period Label',
    actual: 'AGG(Cf I6 Yield Actual YTD)',
    budget: 'AGG(Cf I6 Yield Budget YTD)'
}

const requiredMarks = Object.values(columnNames).map(fieldName => ({ fieldName }))

const chartCanvas = ref(null)
let chartInstance = null
let worksheet = null
let eventHandler = null

const monthOrder = {
    Jan: 1, Feb: 2, Mar: 3, Apr: 4, May: 5, Jun: 6,
    Jul: 7, Aug: 8, Sep: 9, Oct: 10, Nov: 11, Dec: 12
}

function formatYield(value) {
    if (value === null || value === undefined || isNaN(value)) return '—'
    return Number(value).toFixed(1)
}

async function renderChart() {
    await nextTick()

    if (chartInstance) {
        chartInstance.destroy()
        chartInstance = null
    }

    if (!chartCanvas.value) return

    const maxValue = chartDataValues.value.datasets.reduce(
        (max, dataset) => dataset.data.reduce(
            (datasetMax, value) => (value !== null && value !== undefined ? Math.max(datasetMax, value) : datasetMax),
            max
        ),
        0
    )
    const yStep = 5
    const yMax = hasChartData.value && maxValue > 0 ? (Math.floor(maxValue / yStep) + 1) * yStep : 20

    chartInstance = new Chart(chartCanvas.value, {
        type: 'bar',
        plugins: [{
            id: 'actualValueLabels',
            afterDatasetsDraw(chart) {
                const datasetIndex = chart.data.datasets.findIndex(dataset => dataset.label === 'Actual')
                if (datasetIndex < 0 || !chart.isDatasetVisible(datasetIndex)) return

                const dataset = chart.data.datasets[datasetIndex]
                const { ctx, chartArea } = chart
                ctx.save()
                ctx.font = '8px sans-serif'
                ctx.fillStyle = '#334155'
                ctx.textAlign = 'center'
                ctx.textBaseline = 'middle'
                chart.getDatasetMeta(datasetIndex).data.forEach((bar, index) => {
                    const value = dataset.data[index]
                    if (value === null || value === undefined || isNaN(value)) return
                    const labelY = bar.y + (value < 0 ? 6 : -6)
                    ctx.fillText(formatYield(value), bar.x, Math.max(chartArea.top + 4, Math.min(chartArea.bottom - 4, labelY)))
                })
                ctx.restore()
            }
        }],
        data: {
            labels: chartDataValues.value.labels,
            datasets: chartDataValues.value.datasets
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                legend: {
                    display: false
                },
                tooltip: {
                    callbacks: {
                        label: (context) => {
                            const val = context.raw
                            return `${context.dataset.label}: ${val !== null && val !== undefined && !isNaN(val) ? `${Number(val).toFixed(2)} t/ha` : '—'}`
                        }
                    }
                }
            },
            scales: {
                y: {
                    beginAtZero: true,
                    max: yMax,
                    ticks: {
                        font: { size: 8 },
                        stepSize: yStep,
                        callback: (value) => value
                    },
                    grid: { color: '#F1F5F9' }
                },
                x: {
                    ticks: { font: { size: 8 }, maxRotation: 0, minRotation: 0, autoSkip: false },
                    grid: { display: false }
                }
            }
        }
    })
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    chartDataValues.value = { labels: [], datasets: [] }

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())

    const labelColIdx = colNames.findIndex(c => /period label/i.test(c))
    const actualColIdx = colNames.findIndex(c => /yield actual/i.test(c))
    const budgetColIdx = colNames.findIndex(c => /yield budget/i.test(c))

    const rawRows = []

    data.forEach(row => {
        const rawLabel = labelColIdx >= 0 && row[labelColIdx]
            ? String(row[labelColIdx].formattedValue ?? row[labelColIdx].value ?? '').trim()
            : ''
        if (!rawLabel) return

        const actualRaw = actualColIdx >= 0 && row[actualColIdx] ? (row[actualColIdx].value ?? row[actualColIdx].formattedValue) : null
        const budgetRaw = budgetColIdx >= 0 && row[budgetColIdx] ? (row[budgetColIdx].value ?? row[budgetColIdx].formattedValue) : null

        const actual = actualRaw !== null && actualRaw !== '' && !isNaN(Number(actualRaw)) ? Number(actualRaw) : null
        const budget = budgetRaw !== null && budgetRaw !== '' && !isNaN(Number(budgetRaw)) ? Number(budgetRaw) : null

        const upper = rawLabel.toUpperCase()
        const parts = rawLabel.split(/\s+/)
        const monthShort = parts[parts.length - 1] || ''
        const regPrefix = upper.includes('SUM') ? 'SUM' : (upper.includes('KAL') ? 'KAL' : upper.slice(0, 3))
        const regRank = regPrefix === 'SUM' ? 0 : (regPrefix === 'KAL' ? 1 : 2)

        rawRows.push({
            labelKey: `${regPrefix} ${monthShort}`,
            regRank,
            monthNum: monthOrder[monthShort] || 99,
            actual,
            budget
        })
    })

    rawRows.sort((a, b) => {
        if (a.regRank !== b.regRank) return a.regRank - b.regRank
        return a.monthNum - b.monthNum
    })

    const labels = rawRows.map(r => r.labelKey)
    const budgetData = rawRows.map(r => r.budget)
    const actualData = rawRows.map(r => r.actual)

    chartDataValues.value = {
        labels,
        datasets: [
            {
                label: 'Budget',
                data: budgetData,
                backgroundColor: '#CBD5E1',
                barPercentage: 0.8,
                categoryPercentage: 0.9
            },
            {
                label: 'Actual',
                data: actualData,
                backgroundColor: '#006D65',
                barPercentage: 0.8,
                categoryPercentage: 0.9
            }
        ]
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
    if (chartInstance) {
        chartInstance.destroy()
    }
})
</script>

<template>
    <PluginCardLayout :loading="loading" :error="error" title="TM Yield YTD · Actual vs Budget" bgClass="bg-white">
        <!-- Reusable Required Marks Component for Fallback/Standalone Mode -->
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-vi" />

        <!-- Active Tableau Mode View -->
        <div v-else class="flex flex-col justify-between h-full w-full p-4 box-border overflow-hidden">
            <div class="flex items-center justify-between mb-2 min-w-0">
                <h3 class="text-[11px] font-bold text-[#00463E] uppercase">
                    TM Yield YTD · Actual vs Budget (t/ha)
                </h3>
            </div>
            <div class="flex items-center justify-center space-x-4 mb-2 min-w-0">
                <div class="flex items-center text-[10px] font-medium text-slate-700">
                    <span class="w-2.5 h-2.5 bg-[#CBD5E1] mr-1 inline-block rounded-xs"></span>Budget
                </div>
                <div class="flex items-center text-[10px] font-medium text-slate-700">
                    <span class="w-2.5 h-2.5 bg-[#006D65] mr-1 inline-block rounded-xs"></span>Actual
                </div>
            </div>

            <div class="flex-1 relative min-h-0 w-full h-full overflow-x-auto">
                <div class="relative h-full" :style="{ minWidth: chartMinWidth }">
                    <canvas ref="chartCanvas"></canvas>
                </div>
            </div>
        </div>
    </PluginCardLayout>
</template>