<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const yieldRotation = ref({
    blockName: 'Block TT 2007',
    yield2025: '12.90',
    yield2026: '13.84',
    vsBudget2025: '78.7%',
    vsBudget2026: '84.4%',
    planRounds: 24,
    rounds2025: 22,
    rounds2026: 26
})

const requiredMarks = [
    { fieldName: 'Cf Yield Ytd', target: 'Measure', description: 'Yield productivity (t/ha)' },
    { fieldName: 'Cf Real Vs Budget', target: 'Measure', description: 'Achievement vs budget percentage' }
]

let worksheet = null
let eventHandler = null

function formatNumber(val, decimals = 2) {
    const num = Number(val)
    if (isNaN(num)) return '0.00'
    return num.toFixed(decimals)
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const blockIdx = colNames.findIndex(c => /block|name/i.test(c))
    const yield26Idx = colNames.findIndex(c => /yield.*2026|yield ytd/i.test(c))
    const yield25Idx = colNames.findIndex(c => /yield.*2025/i.test(c))
    const budget26Idx = colNames.findIndex(c => /budget.*2026|real vs budget/i.test(c))
    const budget25Idx = colNames.findIndex(c => /budget.*2025/i.test(c))
    const rounds26Idx = colNames.findIndex(c => /rounds.*2026|harvest/i.test(c))

    const row = data[0] || []
    const blockVal = blockIdx >= 0 && row[blockIdx] ? (row[blockIdx].formattedValue ?? row[blockIdx].value) : 'Block TT 2007'
    const y26 = yield26Idx >= 0 && row[yield26Idx] ? Number(row[yield26Idx].value ?? row[yield26Idx].formattedValue) : 13.84
    const y25 = yield25Idx >= 0 && row[yield25Idx] ? Number(row[yield25Idx].value ?? row[yield25Idx].formattedValue) : 12.90
    const b26 = budget26Idx >= 0 && row[budget26Idx] ? Number(row[budget26Idx].value ?? row[budget26Idx].formattedValue) : 0.844
    const b25 = budget25Idx >= 0 && row[budget25Idx] ? Number(row[budget25Idx].value ?? row[budget25Idx].formattedValue) : 0.787
    const r26 = rounds26Idx >= 0 && row[rounds26Idx] ? Number(row[rounds26Idx].value ?? row[rounds26Idx].formattedValue) : 26

    yieldRotation.value = {
        blockName: blockVal,
        yield2025: formatNumber(y25, 2),
        yield2026: formatNumber(y26, 2),
        vsBudget2025: `${formatNumber(b25 * 100, 1)}%`,
        vsBudget2026: `${formatNumber(b26 * 100, 1)}%`,
        planRounds: 24,
        rounds2025: 22,
        rounds2026: r26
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
    <PluginLayout :loading="loading" :error="error" title="BMP Score TM">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/bb-vi" />

        <div v-else
            class="bg-white p-3 shadow-2xs grid grid-rows-[auto_1fr] w-full h-full bg-white border border-[#006D65] rounded-md">
            <div class="flex items-center space-x-2 mb-2">
                <span class="bg-[#00463E] text-white text-[9px] font-black px-2 py-0.5 rounded-full">Yield</span>
                <h4 class="text-xs font-black text-[#00463E]">Yield &amp; Rotation (t/ha)</h4>
            </div>
            <div class="border border-[#E2E8F0] rounded overflow-hidden">
                <table class="w-full text-left border-collapse text-[10px]">
                    <thead class="bg-[#00463E] text-white">
                        <tr>
                            <th class="p-1.5 font-bold w-[40%]">{{ yieldRotation.blockName }}</th>
                            <th class="p-1.5 font-bold text-center">2025</th>
                            <th class="p-1.5 font-bold text-center">2026 YTD</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-[#E2E8F0]">
                        <tr>
                            <td class="p-1.5 text-slate-800 font-medium">Yield (t/ha)</td>
                            <td class="p-1.5 text-center text-slate-600">{{ yieldRotation.yield2025 }}</td>
                            <td class="p-1.5 text-center font-black text-[#006D65]">{{ yieldRotation.yield2026 }}</td>
                        </tr>
                        <tr>
                            <td class="p-1.5 text-slate-800 font-medium">Yield vs budget</td>
                            <td class="p-1.5 text-center text-slate-600">{{ yieldRotation.vsBudget2025 }}</td>
                            <td class="p-1.5 text-center font-black text-[#006D65]">{{ yieldRotation.vsBudget2026 }}
                            </td>
                        </tr>
                        <tr>
                            <td class="p-1.5 text-slate-800 font-medium">Harvest rounds (plan {{
                                yieldRotation.planRounds }})</td>
                            <td class="p-1.5 text-center text-slate-600">{{ yieldRotation.rounds2025 }}</td>
                            <td class="p-1.5 text-center font-black text-[#006D65]">{{ yieldRotation.rounds2026 }}</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </PluginLayout>
</template>