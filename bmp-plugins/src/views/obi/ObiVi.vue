<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const immatureEstatesTable = ref([
    { name: 'Gading Jaya', area: 'SUM-2', ha: 543, jul: 87.4, aug: 99.3, mom: '+11.9', class: 'High' },
    { name: 'Hikmah Satu', area: 'SUM-2', ha: 1029, jul: 96.7, aug: 95.2, mom: '-1.5', class: 'High' },
    { name: 'Hikmah Dua', area: 'SUM-2', ha: 199, jul: 77.2, aug: 86.0, mom: '+8.8', class: 'High' },
    { name: 'Sumber Sawit', area: 'SUM-1', ha: 383, jul: 80.1, aug: 84.6, mom: '+4.5', class: 'High' },
    { name: 'IPBS', area: 'SUM-1', ha: 189, jul: 81.0, aug: 81.8, mom: '+0.8', class: 'High' },
    { name: 'Sungai Sagu', area: 'KAL-1', ha: 850, jul: 78.7, aug: 80.2, mom: '+1.5', class: 'High' },
    { name: 'Belida', area: 'SUM-1', ha: 347, jul: 87.5, aug: 78.8, mom: '-8.7', class: 'Mid' },
    { name: 'Waringin', area: 'KAL-1', ha: 109, jul: 76.4, aug: 75.6, mom: '-0.8', class: 'Mid' }
])

const requiredMarks = [
    { fieldName: 'Nama Estate', target: 'Dimension', description: 'Estate name' },
    { fieldName: 'Cf Area', target: 'Dimension', description: 'Area code' },
    { fieldName: 'Cf Estate Ha', target: 'Measure', description: 'Hectarage' },
    { fieldName: 'Cf Bmp Score', target: 'Measure', description: 'BMP evaluation score' }
]

let worksheet = null
let eventHandler = null

function formatNumber(val, decimals = 1) {
    const num = Number(val)
    if (isNaN(num)) return '0.0'
    return num.toFixed(decimals)
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const estateIdx = colNames.findIndex(c => /nama estate|estate|name/i.test(c))
    const areaIdx = colNames.findIndex(c => /area/i.test(c))
    const haIdx = colNames.findIndex(c => /\bha\b|hectare|luas/i.test(c))
    const monthIdx = colNames.findIndex(c => /month|date/i.test(c))
    const scoreIdx = colNames.findIndex(c => /score|bmp score/i.test(c))

    const estateMap = {}

    data.forEach(row => {
        const name = estateIdx >= 0 && row[estateIdx] ? String(row[estateIdx].formattedValue ?? row[estateIdx].value) : 'Estate'
        const area = areaIdx >= 0 && row[areaIdx] ? String(row[areaIdx].formattedValue ?? row[areaIdx].value) : 'SUM'
        const ha = haIdx >= 0 && row[haIdx] ? Number(row[haIdx].value ?? row[haIdx].formattedValue) : 100
        const month = monthIdx >= 0 && row[monthIdx] ? String(row[monthIdx].formattedValue ?? row[monthIdx].value) : 'Aug'
        const score = scoreIdx >= 0 && row[scoreIdx] ? Number(row[scoreIdx].value ?? row[scoreIdx].formattedValue) * 100 : 0

        if (!estateMap[name]) {
            estateMap[name] = { name, area, ha, jul: 80.0, aug: 80.0 }
        }

        estateMap[name].ha = ha
        if (/jul/i.test(month)) {
            estateMap[name].jul = score
        } else if (/aug/i.test(month)) {
            estateMap[name].aug = score
        }
    })

    const result = Object.values(estateMap).map(est => {
        const diff = est.aug - est.jul
        const mom = (diff >= 0 ? '+' : '') + formatNumber(diff, 1)
        return {
            ...est,
            jul: Number(formatNumber(est.jul, 1)),
            aug: Number(formatNumber(est.aug, 1)),
            mom,
            class: est.aug >= 80 ? 'High' : 'Mid'
        }
    })

    if (result.length > 0) {
        immatureEstatesTable.value = result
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
    <PluginCardLayout :loading="loading" :error="error" title="BMP Score TM" bgClass="bg-white">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obi-vi" />

        <div v-else class="bg-white p-4 shadow-2xs flex flex-col w-full h-full">
            <h3 class="text-[11px] font-bold text-[#00463E] uppercase mb-1.5">TBM estates &middot; Aug vs Jul</h3>
            <div class="border border-[#E2E8F0] rounded overflow-hidden overflow-y-auto flex-1">
                <table class="w-full text-left border-collapse text-[10px]">
                    <thead class="bg-[#00463E] text-white sticky top-0">
                        <tr>
                            <th class="p-1.5 font-bold">Estate</th>
                            <th class="p-1.5 font-bold">Area</th>
                            <th class="p-1.5 font-bold">ha</th>
                            <th class="p-1.5 font-bold">Jul</th>
                            <th class="p-1.5 font-bold">Aug</th>
                            <th class="p-1.5 font-bold">MoM</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-[#E2E8F0]">
                        <tr v-if="immatureEstatesTable.length === 0">
                            <td colspan="6" class="p-3 text-center text-slate-400">No data received from Tableau
                                worksheet.</td>
                        </tr>
                        <tr v-for="est in immatureEstatesTable" :key="est.name" class="hover:bg-[#F8FAFC]">
                            <td class="p-1.5 font-bold text-slate-800">{{ est.name }}</td>
                            <td class="p-1.5 text-slate-600">{{ est.area }}</td>
                            <td class="p-1.5 text-slate-600">{{ est.ha }}</td>
                            <td class="p-1.5 text-slate-600">{{ est.jul }}%</td>
                            <td class="p-1.5 font-black text-slate-900">{{ est.aug }}%</td>
                            <td class="p-1.5 font-bold"
                                :class="est.mom.includes('+') ? 'text-[#10B981]' : 'text-[#EF4444]'">{{ est.mom }}</td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <div
                class="mt-2 p-2 bg-[#FEF3C7] border border-[#F59E0B]/30 rounded text-[9px] text-slate-700 leading-tight">
                <strong class="text-[#F59E0B] font-bold">Watch list (TBM remarks Aug):</strong><br>
                Belida &mdash; manual inter-row &amp; selective chemical weeding not done yet.<br>
                Waringin &mdash; Kal Area 1 fertilizer application 58% (dry season), no fertilizing in August.
            </div>
        </div>
    </PluginCardLayout>
</template>