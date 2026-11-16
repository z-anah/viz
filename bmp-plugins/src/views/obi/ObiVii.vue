<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const requiredMarks = [
    { fieldName: 'Cf Month', target: 'Dimension', description: 'Monthly timeline' },
    { fieldName: 'Cf Distribution Category', target: 'Dimension', description: 'Performance tier (High / Mid / Low)' },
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
    const monthIdx = colNames.findIndex(c => /month|date/i.test(c))
    const catIdx = colNames.findIndex(c => /category|tier|distribution/i.test(c))
    const countIdx = colNames.findIndex(c => /count|value/i.test(c))

    const monthMap = {
        'Jun': { high: 0, mid: 0, low: 0 },
        'Jul': { high: 0, mid: 0, low: 0 },
        'Aug': { high: 0, mid: 0, low: 0 }
    }

    data.forEach(row => {
        const month = monthIdx >= 0 && row[monthIdx] ? String(row[monthIdx].formattedValue ?? row[monthIdx].value) : 'Aug'
        const cat = catIdx >= 0 && row[catIdx] ? String(row[catIdx].formattedValue ?? row[catIdx].value) : 'High'
        const val = countIdx >= 0 && row[countIdx] ? Number(row[countIdx].value ?? row[countIdx].formattedValue) : 1

        const key = Object.keys(monthMap).find(k => month.includes(k)) || 'Aug'
        if (/high/i.test(cat)) monthMap[key].high += val
        else if (/mid/i.test(cat)) monthMap[key].mid += val
        else if (/low/i.test(cat)) monthMap[key].low += val
    })

    const highData = [monthMap['Jun'].high, monthMap['Jul'].high, monthMap['Aug'].high]
    const midData = [monthMap['Jun'].mid, monthMap['Jul'].mid, monthMap['Aug'].mid]
    const lowData = [monthMap['Jun'].low, monthMap['Jul'].low, monthMap['Aug'].low]

    if (chartInstance.value) {
        chartInstance.value.data.datasets[0].data = highData
        chartInstance.value.data.datasets[1].data = midData
        chartInstance.value.data.datasets[2].data = lowData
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

    const ctx = document.getElementById('immatureDistributionChart')
    if (ctx && typeof Chart !== 'undefined') {
        chartInstance.value = new Chart(ctx, {
            type: 'bar',
            data: {
                labels: ['Jun', 'Jul', 'Aug'],
                datasets: [
                    { label: 'High', data: [2, 5, 6], backgroundColor: '#006D65', barPercentage: 0.6, categoryPercentage: 0.6 },
                    { label: 'Mid', data: [2, 3, 2], backgroundColor: '#F59E0B', barPercentage: 0.6, categoryPercentage: 0.6 },
                    { label: 'Low', data: [4, 0, 0], backgroundColor: '#EF4444', barPercentage: 0.6, categoryPercentage: 0.6 }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: { legend: { display: false } },
                scales: {
                    y: { stacked: true, min: 0, max: 9, ticks: { stepSize: 1, font: { size: 8 } }, grid: { color: '#F1F5F9' } },
                    x: { stacked: true, ticks: { font: { size: 8 } }, grid: { display: false } }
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
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obi-vii" />

        <div v-else class="bg-white p-4 shadow-2xs flex flex-col justify-between w-full h-full">
            <div class="text-[11px] font-bold text-[#00463E] uppercase tracking-tight mb-1">Distribution Trend &middot;
                TBM estates</div>
            <div class="flex items-center justify-between mb-1">
                <div class="flex items-center space-x-2 text-[9px] text-[#00463E]/80 font-medium">
                    <span class="flex items-center"><span
                            class="w-2 h-2 bg-[#006D65] mr-1 inline-block rounded-xs"></span>High</span>
                    <span class="flex items-center"><span
                            class="w-2 h-2 bg-[#F59E0B] mr-1 inline-block rounded-xs"></span>Mid</span>
                    <span class="flex items-center"><span
                            class="w-2 h-2 bg-[#EF4444] mr-1 inline-block rounded-xs"></span>Low</span>
                </div>
            </div>
            <div class="flex-1 relative min-h-[120px]">
                <canvas id="immatureDistributionChart"></canvas>
            </div>
        </div>
    </PluginCardLayout>
</template>