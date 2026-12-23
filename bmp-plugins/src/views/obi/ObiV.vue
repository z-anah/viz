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

const columnNames = {
    area: 'Area',
    region: 'Cf Region Standardized',
    month: 'MONTH(Bulan)',
    score: 'AGG(Cf I7 BMP Score Area)'
}

const requiredMarks = Object.values(columnNames).map(fieldName => ({ fieldName }))

const chartCanvas = ref(null)
let chartInstance = null
let worksheet = null
let eventHandler = null

async function renderChart() {
    await nextTick()

    if (chartInstance) {
        chartInstance.destroy()
        chartInstance = null
    }

    if (!chartCanvas.value) return

    chartInstance = new Chart(chartCanvas.value, {
        type: 'bar',
        data: {
            labels: chartDataValues.value.labels,
            datasets: chartDataValues.value.datasets
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                legend: {
                    display: true,
                    position: 'top',
                    labels: { font: { size: 9 }, boxWidth: 10 }
                },
                tooltip: {
                    callbacks: {
                        label: (context) => {
                            const val = context.raw
                            return `${context.dataset.label}: ${val !== null && val !== undefined ? val.toFixed(2) : '-'}`
                        }
                    }
                }
            },
            scales: {
                y: {
                    beginAtZero: hasChartData.value,
                    // Empty state: fixed 50%–100% axis (values are fractions)
                    ...(hasChartData.value ? {} : { min: 0.5, max: 1 }),
                    ticks: {
                        font: { size: 8 },
                        ...(hasChartData.value ? {} : { stepSize: 0.25, callback: (value) => (value * 100).toFixed(0) + '%' })
                    },
                    grid: { color: '#F1F5F9' }
                },
                x: {
                    ticks: { font: { size: 8 }, maxRotation: 45, minRotation: 0 },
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

    const findColIdx = name => columns.findIndex(c => (c.fieldName ?? c.caption) === name)

    const areaColIdx = findColIdx(columnNames.area)
    const monthColIdx = findColIdx(columnNames.month)
    const scoreColIdx = findColIdx(columnNames.score)

    const areasSet = new Set()
    const monthsSet = new Set()
    const scoreMap = new Map()

    data.forEach(row => {
        const areaVal = areaColIdx >= 0 && row[areaColIdx] ? (row[areaColIdx].formattedValue ?? row[areaColIdx].value) : null
        const monthVal = monthColIdx >= 0 && row[monthColIdx] ? (row[monthColIdx].value ?? row[monthColIdx].formattedValue) : null
        const scoreVal = scoreColIdx >= 0 && row[scoreColIdx] ? (row[scoreColIdx].value ?? row[scoreColIdx].formattedValue) : null

        if (areaVal) {
            const areaName = String(areaVal).trim()
            areasSet.add(areaName)

            let monthKey = 'Unknown'
            if (monthVal) {
                const dateObj = new Date(monthVal)
                if (!isNaN(dateObj.getTime())) {
                    monthKey = dateObj.toLocaleString('en-US', { month: 'short', year: 'numeric' })
                } else {
                    monthKey = String(monthVal).trim()
                }
            }
            monthsSet.add(monthKey)

            const numScore = Number(scoreVal)
            scoreMap.set(`${areaName}_${monthKey}`, !isNaN(numScore) ? numScore : null)
        }
    })

    const labels = Array.from(areasSet).sort()
    const months = Array.from(monthsSet).sort((a, b) => new Date(a) - new Date(b))

    const palette = ['#D1FAE5', '#00D0BC', '#006D65', '#10B981', '#F59E0B', '#EF4444']

    const datasets = months.map((month, idx) => {
        const dataVals = labels.map(area => {
            const val = scoreMap.get(`${area}_${month}`)
            return val !== undefined ? val : null
        })

        return {
            label: month,
            data: dataVals,
            backgroundColor: palette[idx % palette.length],
            barPercentage: 0.7,
            categoryPercentage: 0.7
        }
    })

    chartDataValues.value = { labels, datasets }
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
    <PluginCardLayout :loading="loading" :error="error" title="BMP Score TM per Region–Area" bgClass="bg-white">
        <!-- Reusable Required Marks Component for Fallback/Standalone Mode -->
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-vii" />

        <!-- Active Tableau Mode View -->
        <div v-else class="flex flex-col justify-between h-full w-full p-4 box-border overflow-hidden">
            <div class="flex items-center justify-between mb-2 min-w-0">
                <h3 class="text-[11px] font-bold text-[#00463E] uppercase">
                    BMP Score TBM per Region–Area
                </h3>
            </div>

            <div class="flex-1 relative min-h-0 w-full h-full">
                <canvas ref="chartCanvas"></canvas>
            </div>
        </div>
    </PluginCardLayout>
</template>