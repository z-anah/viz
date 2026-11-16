<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const nutrientActivities = ref([])
const cropActivities = ref([])
const pestActivities = ref([])

const requiredMarks = [
    { fieldName: 'Nama Aktivitas', target: 'Dimension', description: 'Activity name' },
    { fieldName: 'Cf Bmp Activity Category', target: 'Dimension', description: 'Category grouping' },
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

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    nutrientActivities.value = []
    cropActivities.value = []
    pestActivities.value = []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const actIdx = colNames.findIndex(c => /aktivitas|activity|name/i.test(c))
    const catIdx = colNames.findIndex(c => /category|activity category/i.test(c))
    const weightIdx = colNames.findIndex(c => /weight|activity weight|w\b/i.test(c))
    const planIdx = colNames.findIndex(c => /plan value|plan|target/i.test(c))
    const realIdx = colNames.findIndex(c => /real value|real|actual/i.test(c))
    const mtdIdx = colNames.findIndex(c => /mtd/i.test(c))
    const ytdIdx = colNames.findIndex(c => /ytd/i.test(c))
    const scoreIdx = colNames.findIndex(c => /score/i.test(c))
    const bmpIdx = colNames.findIndex(c => /bmp|ach bmp/i.test(c))

    data.forEach(row => {
        const activity = actIdx >= 0 && row[actIdx] ? (row[actIdx].formattedValue ?? row[actIdx].value) : 'Unnamed Activity'
        const category = catIdx >= 0 && row[catIdx] ? String(row[catIdx].formattedValue ?? row[catIdx].value) : ''
        const w = formatNumber(weightIdx >= 0 && row[weightIdx] ? row[weightIdx].value ?? row[weightIdx].formattedValue : 0)
        const plan = formatNumber(planIdx >= 0 && row[planIdx] ? row[planIdx].value ?? row[planIdx].formattedValue : 0)
        const real = formatNumber(realIdx >= 0 && row[realIdx] ? row[realIdx].value ?? row[realIdx].formattedValue : 0)
        const mtd = mtdIdx >= 0 && row[mtdIdx] ? (row[mtdIdx].formattedValue ?? row[mtdIdx].value) : '—'
        const ytd = ytdIdx >= 0 && row[ytdIdx] ? (row[ytdIdx].formattedValue ?? row[ytdIdx].value) : '0.00%'
        const score = formatNumber(scoreIdx >= 0 && row[scoreIdx] ? row[scoreIdx].value ?? row[scoreIdx].formattedValue : 0)
        const bmp = bmpIdx >= 0 && row[bmpIdx] ? (row[bmpIdx].formattedValue ?? row[bmpIdx].value) : '0%'

        const isAci = /a&ci/i.test(activity)
        const item = {
            activity,
            w: isAci ? 'n/a' : w,
            plan: isAci ? 'n/a' : plan,
            real: isAci ? 'n/a' : real,
            mtd: isAci ? 'n/a' : mtd,
            ytd: isAci ? 'n/a' : ytd,
            ytdColor: String(ytd).includes('100') ? 'text-[#10B981]' : 'text-[#F59E0B]',
            score: isAci ? 'n/a' : score,
            bmp: isAci ? 'not applicable' : bmp,
            bmpColor: isAci ? 'text-slate-400' : (String(bmp).includes('100') || String(bmp).includes('108') ? 'text-[#10B981]' : 'text-[#F59E0B]'),
            italic: isAci
        }

        if (/nutrient/i.test(category)) nutrientActivities.value.push(item)
        else if (/crop/i.test(category)) cropActivities.value.push(item)
        else if (/pest|disease/i.test(category)) pestActivities.value.push(item)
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
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/nbb-iv" />

        <div v-else class="bg-white shadow-2xs grid grid-rows-[1fr] w-full h-full">
            <div class="border border-[#E2E8F0] rounded overflow-hidden overflow-y-auto">
                <table class="w-full text-left border-collapse text-[10px]">
                    <thead class="bg-[#00463E] text-white sticky top-0">
                        <tr>
                            <th class="p-2 font-bold w-[35%]">Activity</th>
                            <th class="p-2 font-bold text-center">W %</th>
                            <th class="p-2 font-bold text-center">Plan</th>
                            <th class="p-2 font-bold text-center">Real</th>
                            <th class="p-2 font-bold text-center">Ach. MTD</th>
                            <th class="p-2 font-bold text-center">Ach. YTD</th>
                            <th class="p-2 font-bold text-center">Score</th>
                            <th class="p-2 font-bold text-center">Ach. BMP block</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-[#E2E8F0]">
                        <!-- Nutrient Management Section Header -->
                        <tr class="bg-[#F8FAFC] font-bold text-[#00463E]">
                            <td colspan="7" class="p-2">Nutrient Management &middot; 30.00%</td>
                            <td class="p-2 text-right text-[#006D65]">31.50%</td>
                        </tr>
                        <tr v-if="nutrientActivities.length === 0">
                            <td colspan="8" class="p-3 text-center text-slate-400">No Nutrient data received from
                                Tableau.</td>
                        </tr>
                        <tr v-for="row in nutrientActivities" :key="row.activity" class="hover:bg-[#F8FAFC]">
                            <td class="p-2 text-slate-800 font-medium">{{ row.activity }}</td>
                            <td class="p-2 text-center text-slate-600">{{ row.w }}</td>
                            <td class="p-2 text-center text-slate-600">{{ row.plan }}</td>
                            <td class="p-2 text-center text-slate-600">{{ row.real }}</td>
                            <td class="p-2 text-center text-slate-600">{{ row.mtd }}</td>
                            <td class="p-2 text-center font-bold" :class="row.ytdColor">{{ row.ytd }}</td>
                            <td class="p-2 text-center text-slate-700">{{ row.score }}</td>
                            <td class="p-2 text-center font-bold" :class="row.bmpColor">{{ row.bmp }}</td>
                        </tr>

                        <!-- Crop Management Section Header -->
                        <tr class="bg-[#F8FAFC] font-bold text-[#00463E]">
                            <td colspan="7" class="p-2">Crop Management &middot; 30.00%</td>
                            <td class="p-2 text-right text-[#006D65]">92.80%</td>
                        </tr>
                        <tr v-if="cropActivities.length === 0">
                            <td colspan="8" class="p-3 text-center text-slate-400">No Crop data received from Tableau.
                            </td>
                        </tr>
                        <tr v-for="row in cropActivities" :key="row.activity" class="hover:bg-[#F8FAFC]"
                            :class="row.italic ? 'italic text-slate-400' : ''">
                            <td class="p-2 font-medium" :class="row.italic ? 'text-slate-400' : 'text-slate-800'">{{
                                row.activity }}</td>
                            <td class="p-2 text-center">{{ row.w }}</td>
                            <td class="p-2 text-center">{{ row.plan }}</td>
                            <td class="p-2 text-center">{{ row.real }}</td>
                            <td class="p-2 text-center">{{ row.mtd }}</td>
                            <td class="p-2 text-center font-bold" :class="row.ytdColor">{{ row.ytd }}</td>
                            <td class="p-2 text-center">{{ row.score }}</td>
                            <td class="p-2 text-center font-bold" :class="row.bmpColor">{{ row.bmp }}</td>
                        </tr>

                        <!-- Integrated Pest & Disease Section Header -->
                        <tr class="bg-[#F8FAFC] font-bold text-[#00463E]">
                            <td colspan="7" class="p-2">Integrated Pest &amp; Disease &middot; 10.00%</td>
                            <td class="p-2 text-right text-[#006D65]">37.10%</td>
                        </tr>
                        <tr v-if="pestActivities.length === 0">
                            <td colspan="8" class="p-3 text-center text-slate-400">No Pest &amp; Disease data received
                                from Tableau.</td>
                        </tr>
                        <tr v-for="row in pestActivities" :key="row.activity" class="hover:bg-[#F8FAFC]">
                            <td class="p-2 text-slate-800 font-medium">{{ row.activity }}</td>
                            <td class="p-2 text-center text-slate-600">{{ row.w }}</td>
                            <td class="p-2 text-center text-slate-600">{{ row.plan }}</td>
                            <td class="p-2 text-center text-slate-600">{{ row.real }}</td>
                            <td class="p-2 text-center text-slate-600">{{ row.mtd }}</td>
                            <td class="p-2 text-center font-bold" :class="row.ytdColor">{{ row.ytd }}</td>
                            <td class="p-2 text-center text-slate-700">{{ row.score }}</td>
                            <td class="p-2 text-center font-bold" :class="row.bmpColor">{{ row.bmp }}</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </PluginLayout>
</template>