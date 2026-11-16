<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const requiredMarks = [
    { fieldName: 'Nama Estate', target: 'Dimension', description: 'Estate identification' },
    { fieldName: 'Cf Month', target: 'Dimension', description: 'Monthly timeline' },
    { fieldName: 'Cf Bmp Score', target: 'Measure', description: 'BMP evaluation score' }
]

let worksheet = null
let eventHandler = null
const chartInstance = ref(null)

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const estateIdx = colNames.findIndex(c => /nama estate|estate/i.test(c))
    const monthIdx = colNames.findIndex(c => /month|date/i.test(c))
    const scoreIdx = colNames.findIndex(c => /score|bmp score/i.test(c))

    const estateSet = new Set()
    const rawDataMap = {}

    data.forEach(row => {
        const estate = estateIdx >= 0 && row[estateIdx] ? String(row[estateIdx].formattedValue ?? row[estateIdx].value) : 'Estate'
        const month = monthIdx >= 0 && row[monthIdx] ? String(row[monthIdx].formattedValue ?? row[monthIdx].value) : 'Jun'
        const score = scoreIdx >= 0 && row[scoreIdx] ? Number(row[scoreIdx].value ?? row[scoreIdx].formattedValue) * 100 : 0

        estateSet.add(estate)
        if (!rawDataMap[estate]) rawDataMap[estate] = {}
        rawDataMap[estate][month] = score
    })

    const labels = Array.from(estateSet)
    if (labels.length === 0) return

    const junData = labels.map(e => rawDataMap[e]['Jun'] ?? 55)
    const julData = labels.map(e => rawDataMap[e]['Jul'] ?? 80)
    const augData = labels.map(e => rawDataMap[e]['Aug'] ?? 85)

    if (chartInstance.value) {
        chartInstance.value.data.labels = labels
        chartInstance.value.data.datasets[0].data = junData
        chartInstance.value.data.datasets[1].data = julData
        chartInstance.value.data.datasets[2].data = augData
        chartInstance.value.update()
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

    const ctx = document.getElementById('immatureScoreChart')
    if (ctx && typeof Chart !== 'undefined') {
        chartInstance.value = new Chart(ctx, {
            type: 'bar',
            data: {
                labels: ['Gading Jaya', 'Hikmah Satu', 'Hikmah Dua', 'Sumber Sawit', 'IPBS', 'Sungai Sagu', 'Belida', 'Waringin'],
                datasets: [
                    { label: 'Jun', data: [55, 55, 48, 52, 50, 52, 45, 45], backgroundColor: '#D1FAE5', barPercentage: 0.6, categoryPercentage: 0.6 },
                    { label: 'Jul', data: [87.4, 96.7, 77.2, 80.1, 81.0, 78.7, 87.5, 76.4], backgroundColor: '#00D0BC', barPercentage: 0.6, categoryPercentage: 0.6 },
                    { label: 'Aug', data: [99.3, 95.2, 86.0, 84.6, 81.8, 80.2, 78.8, 75.6], backgroundColor: '#006D65', barPercentage: 0.6, categoryPercentage: 0.6 }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: { legend: { display: false } },
                scales: {
                    y: { min: 40, max: 100, ticks: { font: { size: 8 } }, grid: { color: '#F1F5F9' } },
                    x: { ticks: { font: { size: 8 }, maxRotation: 45, minRotation: 45 }, grid: { display: false } }
                }
            }
        })
    }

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
    if (chartInstance.value) {
        chartInstance.value.destroy()
    }
})
</script>

<template>
    <PluginCardLayout :loading="loading" :error="error" title="BMP Score TM" bgClass="bg-white">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obi-v" />

        <div v-else class="bg-white p-4 shadow-2xs grid grid-rows-[auto_1fr] w-full h-full">
            <h3 class="text-[11px] font-bold text-[#00463E] uppercase mb-1">BMP Score TBM per estate &middot;
                Jun&ndash;Aug</h3>
            <div class="grid grid-rows-[1fr] relative min-h-0">
                <canvas id="immatureScoreChart"></canvas>
            </div>
        </div>
    </PluginCardLayout>
</template>