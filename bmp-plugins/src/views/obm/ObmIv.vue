<script setup>
import { ref, computed, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const statusCounts = ref({
    onTrack: 0,
    atRisk: 0,
    below: 0,
    total: 0
})

const requiredMarks = [
    { fieldName: 'Cf I4 Yield Status', target: 'Dimension / Detail', description: 'On Track | At Risk | Below' },
    { fieldName: 'Cf I4 Estate Count', target: 'Measure', description: 'Distinct estate count per status' },
    { fieldName: 'Cf I4 Yield Actual YTD', target: 'Measure', description: 'Yield YTD actual (t/ha)' },
    { fieldName: 'Cf I4 Yield Budget YTD', target: 'Measure', description: 'Budget YTD (t/ha)' },
    { fieldName: 'Cf I4 Yield Achievement vs Budget (%)', target: 'Measure', description: 'Realization vs Budget ratio (%)' }
]

const totalEstates = computed(() => {
    const sum = statusCounts.value.onTrack + statusCounts.value.atRisk + statusCounts.value.below
    return sum > 0 ? sum : statusCounts.value.total
})

let worksheet = null
let eventHandler = null

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    const counts = { onTrack: 0, atRisk: 0, below: 0, total: 0 }
    if (data.length === 0) {
        statusCounts.value = counts
        return
    }

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const statusIdx = colNames.findIndex(c => /yield status/i.test(c))
    const countIdx = colNames.findIndex(c => /estate count/i.test(c))

    for (const row of data) {
        const rawStatus = statusIdx >= 0 && row[statusIdx]
            ? String(row[statusIdx].formattedValue ?? row[statusIdx].value ?? '').trim().toLowerCase()
            : ''
        const rawCount = countIdx >= 0 && row[countIdx]
            ? Number(row[countIdx].value ?? row[countIdx].formattedValue)
            : 0
        const count = Number.isFinite(rawCount) ? rawCount : 0

        if (rawStatus === 'on track') counts.onTrack += count
        else if (rawStatus === 'at risk') counts.atRisk += count
        else if (rawStatus === 'below') counts.below += count
        else counts.total += count
    }

    statusCounts.value = counts
}

async function refreshTableauData() {
    if (!worksheet) return
    try {
        const table = await worksheet.getSummaryDataAsync()
        processTableauData(table)
        loading.value = false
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
})
</script>

<template>
    <PluginCardLayout :loading="loading" :error="error" title="Yield Status (estates)"
        bgClass="bg-white text-slate-800">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-iv" />

        <div v-else class="p-3 shadow-2xs flex flex-col justify-between w-full h-full">
            <div class="text-[11px] font-bold text-[#00463E] uppercase tracking-tight">Yield Status (estates)</div>
            <div class="grid grid-cols-3 gap-2 my-2 text-center">
                <div class="bg-[#D1FAE5] p-1.5 rounded border border-[#10B981]">
                    <div class="text-[10px] font-bold text-[#00463E]">On Track</div>
                    <div class="text-xl font-black text-[#006D65] leading-none mt-1">
                        {{ statusCounts.onTrack !== null ? statusCounts.onTrack : '-' }}
                    </div>
                </div>
                <div class="bg-[#FEF3C7] p-1.5 rounded border border-[#F59E0B]">
                    <div class="text-[10px] font-bold text-[#F59E0B]">At Risk</div>
                    <div class="text-xl font-black text-[#F59E0B] leading-none mt-1">
                        {{ statusCounts.atRisk !== null ? statusCounts.atRisk : '-' }}
                    </div>
                </div>
                <div class="bg-[#FEE2E2] p-1.5 rounded border border-[#EF4444]">
                    <div class="text-[10px] font-bold text-[#EF4444]">Below</div>
                    <div class="text-xl font-black text-[#EF4444] leading-none mt-1">
                        {{ statusCounts.below !== null ? statusCounts.below : '-' }}
                    </div>
                </div>
            </div>
            <div class="text-[8px] text-[#00463E]/60">≥100% · 85–99% · &lt; 85% of budget YTD · ton: DIR</div>
        </div>
    </PluginCardLayout>
</template>