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
    label: 'Cf I8 Region Area Label',
    achievement: 'AGG(Cf I8 Yield Achievement vs Budget (%))',
    actualYtd: 'AGG(Cf I8 Yield Actual YTD)',
    budgetYtd: 'AGG(Cf I8 Yield Budget YTD)'
}

const requiredMarks = [
    { fieldName: columnNames.label, target: 'Detail', description: 'Region-Area label (e.g. SUM-1)' },
    { fieldName: columnNames.achievement, target: 'Measure', description: 'Achievement vs Budget ratio' },
    { fieldName: columnNames.actualYtd, target: 'Measure', description: 'Yield YTD actual (t/ha)' },
    { fieldName: columnNames.budgetYtd, target: 'Measure', description: 'Budget YTD (t/ha)' }
]

const chartCanvas = ref(null)
let chartInstance = null
let worksheet = null
let eventHandler = null

function normalizeLabel(raw) {
    const str = String(raw || '').trim()
    if (!str) return ''
    const upper = str.toUpperCase()
    if (upper.includes('BELUM_DIPETAKAN')) return ''

    const regionPrefix = upper.startsWith('KAL') ? 'KAL' : (upper.startsWith('SUM') ? 'SUM' : upper.split('-')[0])
    const areaMatch = upper.match(/AREA\s*(\d+)/)
    if (areaMatch) {
        return `${regionPrefix}-${areaMatch[1]}`
    }
    return str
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
            (datasetMax, value) => (value !== null && value !== undefined && !isNaN(value) ? Math.max(datasetMax, value) : datasetMax),
            max
        ),
        0
    )
    const yMax = hasChartData.value && maxValue > 0 ? Math.max(1.2, Math.ceil(maxValue * 10) / 10 + 0.1) : 1

    const valueLabelPlugin = {
        id: 'valueLabels',
        afterDatasetsDraw(chart) {
            const { ctx } = chart
            chart.data.datasets.forEach((dataset, datasetIndex) => {
                const meta = chart.getDatasetMeta(datasetIndex)
                meta.data.forEach((bar, index) => {
                    const val = dataset.data[index]
                    if (val === null || val === undefined || isNaN(val)) return
                    ctx.save()
                    ctx.font = '8px sans-serif'
                    ctx.fillStyle = '#334155'
                    ctx.textAlign = 'center'
                    ctx.textBaseline = 'bottom'
                    ctx.fillText(`${Math.round(val * 100)}%`, bar.x, bar.y - 2)
                    ctx.restore()
                })
            })
        }
    }

    chartInstance = new Chart(chartCanvas.value, {
        type: 'bar',
        plugins: [valueLabelPlugin],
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
                            return `${context.dataset.label}: ${val !== null && val !== undefined && !isNaN(val) ? (val * 100).toFixed(1) + '%' : '—'}`
                        }
                    }
                }
            },
            scales: {
                y: {
                    beginAtZero: hasChartData.value,
                    max: hasChartData.value ? yMax : 1,
                    ...(hasChartData.value ? {} : { min: 0.5, ticks: { stepSize: 0.25 } }),
                    ticks: {
                        font: { size: 8 },
                        callback: (value) => (value * 100).toFixed(0) + '%'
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

    const labelColIdx = colNames.findIndex(c => /region area label/i.test(c))
    const achievementColIdx = colNames.findIndex(c => /achievement vs budget/i.test(c))
    const actualColIdx = colNames.findIndex(c => /yield actual ytd/i.test(c))
    const budgetColIdx = colNames.findIndex(c => /yield budget ytd/i.test(c))

    const rows = []

    data.forEach(row => {
        const rawLabel = labelColIdx >= 0 && row[labelColIdx]
            ? (row[labelColIdx].formattedValue ?? row[labelColIdx].value)
            : null
        const label = normalizeLabel(rawLabel)
        if (!label) return

        const achRaw = achievementColIdx >= 0 && row[achievementColIdx]
            ? (row[achievementColIdx].value ?? row[achievementColIdx].formattedValue)
            : null
        const actualRaw = actualColIdx >= 0 && row[actualColIdx]
            ? (row[actualColIdx].value ?? row[actualColIdx].formattedValue)
            : null
        const budgetRaw = budgetColIdx >= 0 && row[budgetColIdx]
            ? (row[budgetColIdx].value ?? row[budgetColIdx].formattedValue)
            : null

        let achievement = achRaw !== null && achRaw !== '' && !isNaN(Number(achRaw)) ? Number(achRaw) : null
        const actual = actualRaw !== null && actualRaw !== '' && !isNaN(Number(actualRaw)) ? Number(actualRaw) : null
        const budget = budgetRaw !== null && budgetRaw !== '' && !isNaN(Number(budgetRaw)) ? Number(budgetRaw) : null

        if (achievement === null && actual !== null && budget !== null && budget !== 0) {
            achievement = actual / budget
        }

        const [reg, areaNum] = label.split('-')
        const regRank = reg === 'SUM' ? 0 : (reg === 'KAL' ? 1 : 2)
        const areaRank = Number(areaNum) || 99

        rows.push({ label, regRank, areaRank, achievement })
    })

    rows.sort((a, b) => {
        if (a.regRank !== b.regRank) return a.regRank - b.regRank
        if (a.areaRank !== b.areaRank) return a.areaRank - b.areaRank
        return a.label.localeCompare(b.label)
    })

    chartDataValues.value = {
        labels: rows.map(r => r.label),
        datasets: [
            {
                label: 'Yield vs Budget YTD (%)',
                data: rows.map(r => r.achievement),
                backgroundColor: '#006D65',
                barPercentage: 0.65,
                categoryPercentage: 0.7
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
    <PluginCardLayout :loading="loading" :error="error" title="Yield vs Budget YTD per Region–Area" bgClass="bg-white">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-viii" />

        <div v-else class="flex flex-col justify-between h-full w-full p-4 box-border overflow-hidden">
            <div class="flex items-center justify-between mb-2 min-w-0">
                <h3 class="text-[11px] font-bold text-[#00463E] uppercase">
                    Yield vs Budget YTD per Region–Area
                </h3>
            </div>

            <div class="flex-1 relative min-h-0 w-full h-full overflow-x-auto">
                <div class="relative h-full" :style="{ minWidth: chartMinWidth }">
                    <canvas ref="chartCanvas"></canvas>
                </div>
            </div>
        </div>
    </PluginCardLayout>
</template>