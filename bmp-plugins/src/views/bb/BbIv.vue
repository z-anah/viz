<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const activities = ref([])

const requiredMarks = [
    { fieldName: 'Nama Aktivitas', target: 'Dimension', description: 'Activity name' },
    { fieldName: 'Cf Activity Weight', target: 'Measure', description: 'Weight proportion (W %)' },
    { fieldName: 'Cf Plan Value', target: 'Measure', description: 'Planned target value' },
    { fieldName: 'Cf Real Value', target: 'Measure', description: 'Realized output value' }
]

let worksheet = null
let eventHandler = null

function formatNumber(val) {
    const num = Number(val)
    if (isNaN(num)) return '0.00'
    return num.toFixed(2)
}

function getStatusColor(status) {
    const s = String(status || '').toLowerCase()
    if (s.includes('no realization')) return 'text-[#EF4444]'
    if (s.includes('on')) return 'text-[#10B981]'
    return 'text-[#F59E0B]'
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    activities.value = []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const actIdx = colNames.findIndex(c => /aktivitas|activity|name/i.test(c))
    const weightIdx = colNames.findIndex(c => /weight|activity weight|w\b/i.test(c))
    const planIdx = colNames.findIndex(c => /plan value|plan|target/i.test(c))
    const realIdx = colNames.findIndex(c => /real value|real|actual/i.test(c))
    const mtdIdx = colNames.findIndex(c => /mtd/i.test(c))
    const ytdIdx = colNames.findIndex(c => /ytd/i.test(c))
    const scoreIdx = colNames.findIndex(c => /score/i.test(c))
    const statusIdx = colNames.findIndex(c => /status/i.test(c))

    data.forEach(row => {
        const activity = actIdx >= 0 && row[actIdx] ? (row[actIdx].formattedValue ?? row[actIdx].value) : 'Unnamed Activity'
        const w = formatNumber(weightIdx >= 0 && row[weightIdx] ? row[weightIdx].value ?? row[weightIdx].formattedValue : 0)
        const plan = formatNumber(planIdx >= 0 && row[planIdx] ? row[planIdx].value ?? row[planIdx].formattedValue : 0)
        const real = formatNumber(realIdx >= 0 && row[realIdx] ? row[realIdx].value ?? row[realIdx].formattedValue : 0)
        const mtd = mtdIdx >= 0 && row[mtdIdx] ? (row[mtdIdx].formattedValue ?? row[mtdIdx].value) : '—'
        const ytd = ytdIdx >= 0 && row[ytdIdx] ? (row[ytdIdx].formattedValue ?? row[ytdIdx].value) : '0.00%'
        const score = formatNumber(scoreIdx >= 0 && row[scoreIdx] ? row[scoreIdx].value ?? row[scoreIdx].formattedValue : 0)
        const status = statusIdx >= 0 && row[statusIdx] ? (row[statusIdx].formattedValue ?? row[statusIdx].value) : 'On plan'

        activities.value.push({
            activity,
            w,
            plan,
            real,
            mtd,
            ytd,
            ytdColor: String(ytd).includes('100') || String(ytd).includes('108') ? 'text-[#10B981]' : 'text-[#F59E0B]',
            score,
            status,
            statusColor: getStatusColor(status)
        })
    })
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
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/bb-iv" />

        <div v-else class="bg-white shadow-2xs flex flex-col w-full h-full">
            <div class="border border-[#E2E8F0] rounded-md overflow-hidden flex-1 overflow-y-auto">
                <table class="w-full text-left border-collapse text-[8px]">
                    <thead class="bg-[#00463E] text-white sticky top-0">
                        <tr>
                            <th class="p-2 font-bold w-[35%]">Activity</th>
                            <th class="p-2 font-bold text-center">W %</th>
                            <th class="p-2 font-bold text-center">Plan</th>
                            <th class="p-2 font-bold text-center">Real</th>
                            <th class="p-2 font-bold text-center">Ach. MTD</th>
                            <th class="p-2 font-bold text-center">Ach. YTD</th>
                            <th class="p-2 font-bold text-center">Score</th>
                            <th class="p-2 font-bold text-center">Status</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-[#E2E8F0]">
                        <tr class="bg-[#F8FAFC] font-bold text-[#00463E]">
                            <td colspan="7" class="p-2">Nutrient &amp; Crop Management &middot; 30.00%</td>
                            <td class="p-2 text-right text-[#006D65]">51.90%</td>
                        </tr>
                        <tr v-if="activities.length === 0">
                            <td colspan="8" class="p-4 text-center text-slate-400">No data received from Tableau
                                worksheet.</td>
                        </tr>
                        <tr v-for="row in activities" :key="row.activity" class="hover:bg-[#F8FAFC]">
                            <td class="p-2 text-slate-800 font-medium">{{ row.activity }}</td>
                            <td class="p-2 text-center text-slate-600">{{ row.w }}</td>
                            <td class="p-2 text-center text-slate-600">{{ row.plan }}</td>
                            <td class="p-2 text-center text-slate-600">{{ row.real }}</td>
                            <td class="p-2 text-center text-slate-600">{{ row.mtd }}</td>
                            <td class="p-2 text-center font-bold" :class="row.ytdColor">{{ row.ytd }}</td>
                            <td class="p-2 text-center text-slate-700">{{ row.score }}</td>
                            <td class="p-2 text-center font-bold" :class="row.statusColor">{{ row.status }}</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </PluginLayout>
</template>