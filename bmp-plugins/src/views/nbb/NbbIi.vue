<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const upkeep = ref({ planned: '0 act.', realized: '0 act.', ach: '0.0%' })
const soilWater = ref({ planned: '0 act.', realized: '0 act.', ach: '0.0%' })
const nutrient = ref({ planned: '0 act.', realized: '0 act.', ach: '0.0%' })
const crop = ref({ planned: '0 act.', realized: '0 act.', ach: '0.0%' })
const pest = ref({ planned: '0 act.', realized: '0 act.', ach: '0.0%' })
const yieldData = ref({ budget: '0.00', bbc: '0.00', actual: '0.00', ach: '0.0%', bmpBlockAch: '0.0%' })

const requiredMarks = [
    { fieldName: 'Cf Bmp Activity Category', target: 'Dimension', description: 'Activity category classification' },
    { fieldName: 'Cf Real Vs Budget', target: 'Measure', description: 'Achievement vs budget performance' }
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
    const catIdx = colNames.findIndex(c => /category|activity category/i.test(c))
    const planIdx = colNames.findIndex(c => /planned|plan/i.test(c))
    const realIdx = colNames.findIndex(c => /realized|real/i.test(c))
    const achIdx = colNames.findIndex(c => /ach|achievement/i.test(c))

    data.forEach(row => {
        const cat = catIdx >= 0 && row[catIdx] ? String(row[catIdx].formattedValue ?? row[catIdx].value) : ''
        const pVal = planIdx >= 0 && row[planIdx] ? row[planIdx].formattedValue ?? row[planIdx].value : '0'
        const rVal = realIdx >= 0 && row[realIdx] ? row[realIdx].formattedValue ?? row[realIdx].value : '0'
        const aVal = achIdx >= 0 && row[achIdx] ? Number(row[achIdx].value ?? row[achIdx].formattedValue) : 0

        const item = {
            planned: `${pVal} act.`,
            realized: `${rVal} act.`,
            ach: `${formatNumber(aVal * 100, 1)}%`
        }

        if (/upkeep/i.test(cat)) upkeep.value = item
        else if (/soil/i.test(cat)) soilWater.value = item
        else if (/nutrient/i.test(cat)) nutrient.value = item
        else if (/crop/i.test(cat)) crop.value = item
        else if (/pest/i.test(cat)) pest.value = item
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
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/nbb-ii" />

        <div v-else class="bg-white shadow-2xs flex flex-col w-full h-full min-h-0 min-w-0 overflow-hidden">
            <div class="flex flex-row gap-2 mb-2 shrink-0 min-w-0">
                <div class="w-[calc(84%_-_0.8rem)] shrink-0 min-w-0 bg-[#F1F5F9] px-3 py-1.5 rounded border border-[#E2E8F0] flex items-center">
                    <span class="text-[10px] font-black text-[#00463E] uppercase tracking-wider">INPUT &middot; 70%
                        <span class="font-normal text-[9px] text-slate-500">BMP ACTIVITIES (5 CATEGORIES)</span></span>
                </div>
                <div class="w-[calc(17%_-_0.8rem)] shrink-0 min-w-0 bg-[#F1F5F9] px-3 py-1.5 rounded border border-[#E2E8F0] flex items-center">
                    <span class="text-[10px] font-black text-[#00463E] uppercase tracking-wider">OUTPUT &middot;
                        30%</span>
                </div>
            </div>

            <div class="flex flex-row gap-2 flex-1 min-h-0 min-w-0 items-stretch [&>div]:min-w-0 [&>div]:min-h-0">
                <div
                    class="bg-white p-3 rounded-lg border border-[#E2E8F0] flex flex-col justify-between shadow-2xs flex-1 min-w-0 min-h-0">
                    <div>
                        <h4 class="text-[11px] font-bold text-slate-900 leading-tight">Upkeep Management</h4>
                        <span class="text-[9px] text-slate-400">weight 20%</span>
                    </div>
                    <div class="grid grid-cols-3 text-center">
                        <div>
                            <span class="text-[8px] text-slate-400 block">Planned</span>
                            <strong class="text-[11px] font-black text-slate-800">{{ upkeep.planned }}</strong>
                        </div>
                        <div>
                            <span class="text-[8px] text-slate-400 block">Realized</span>
                            <strong class="text-[11px] font-black text-slate-800">{{ upkeep.realized }}</strong>
                        </div>
                        <div>
                            <span class="text-[8px] text-slate-400 block">Ach.</span>
                            <strong class="text-[11px] font-black text-[#EF4444]">{{ upkeep.ach }}</strong>
                        </div>
                    </div>
                    <div class="text-[8px] text-slate-400">activities &middot; weighted ach.</div>
                </div>

                <div
                    class="bg-white p-3 rounded-lg border border-[#E2E8F0] flex flex-col justify-between shadow-2xs flex-1">
                    <div>
                        <h4 class="text-[11px] font-bold text-slate-900 leading-tight">Soil & Water Conservation</h4>
                        <span class="text-[9px] text-slate-400">weight 10%</span>
                    </div>
                    <div class="grid grid-cols-3 text-center">
                        <div>
                            <span class="text-[8px] text-slate-400 block">Planned</span>
                            <strong class="text-[11px] font-black text-slate-800">{{ soilWater.planned }}</strong>
                        </div>
                        <div>
                            <span class="text-[8px] text-slate-400 block">Realized</span>
                            <strong class="text-[11px] font-black text-slate-800">{{ soilWater.realized }}</strong>
                        </div>
                        <div>
                            <span class="text-[8px] text-slate-400 block">Ach.</span>
                            <strong class="text-[11px] font-black text-[#EF4444]">{{ soilWater.ach }}</strong>
                        </div>
                    </div>
                    <div class="text-[8px] text-slate-400">activities &middot; weighted ach.</div>
                </div>

                <div
                    class="bg-white p-3 rounded-lg border border-[#E2E8F0] flex flex-col justify-between shadow-2xs flex-1">
                    <div>
                        <h4 class="text-[11px] font-bold text-slate-900 leading-tight">Nutrient Management</h4>
                        <span class="text-[9px] text-slate-400">weight 30%</span>
                    </div>
                    <div class="grid grid-cols-3 text-center">
                        <div>
                            <span class="text-[8px] text-slate-400 block">Planned</span>
                            <strong class="text-[11px] font-black text-slate-800">{{ nutrient.planned }}</strong>
                        </div>
                        <div>
                            <span class="text-[8px] text-slate-400 block">Realized</span>
                            <strong class="text-[11px] font-black text-slate-800">{{ nutrient.realized }}</strong>
                        </div>
                        <div>
                            <span class="text-[8px] text-slate-400 block">Ach.</span>
                            <strong class="text-[11px] font-black text-[#EF4444]">{{ nutrient.ach }}</strong>
                        </div>
                    </div>
                    <div class="text-[8px] text-slate-400">activities &middot; weighted ach.</div>
                </div>

                <div
                    class="bg-white p-3 rounded-lg border border-[#E2E8F0] flex flex-col justify-between shadow-2xs flex-1">
                    <div>
                        <h4 class="text-[11px] font-bold text-slate-900 leading-tight">Crop Management</h4>
                        <span class="text-[9px] text-slate-400">weight 30%</span>
                    </div>
                    <div class="grid grid-cols-3 text-center">
                        <div>
                            <span class="text-[8px] text-slate-400 block">Planned</span>
                            <strong class="text-[11px] font-black text-slate-800">{{ crop.planned }}</strong>
                        </div>
                        <div>
                            <span class="text-[8px] text-slate-400 block">Realized</span>
                            <strong class="text-[11px] font-black text-slate-800">{{ crop.realized }}</strong>
                        </div>
                        <div>
                            <span class="text-[8px] text-slate-400 block">Ach.</span>
                            <strong class="text-[11px] font-black text-[#10B981]">{{ crop.ach }}</strong>
                        </div>
                    </div>
                    <div class="text-[8px] text-slate-400">activities &middot; weighted ach. (excl. A&amp;CI)</div>
                </div>

                <div
                    class="bg-white p-3 rounded-lg border border-[#E2E8F0] flex flex-col justify-between shadow-2xs flex-1">
                    <div>
                        <h4 class="text-[11px] font-bold text-slate-900 leading-tight">Integrated Pest &amp; Disease
                        </h4>
                        <span class="text-[9px] text-slate-400">weight 10%</span>
                    </div>
                    <div class="grid grid-cols-3 text-center">
                        <div>
                            <span class="text-[8px] text-slate-400 block">Planned</span>
                            <strong class="text-[11px] font-black text-slate-800">{{ pest.planned }}</strong>
                        </div>
                        <div>
                            <span class="text-[8px] text-slate-400 block">Realized</span>
                            <strong class="text-[11px] font-black text-slate-800">{{ pest.realized }}</strong>
                        </div>
                        <div>
                            <span class="text-[8px] text-slate-400 block">Ach.</span>
                            <strong class="text-[11px] font-black text-[#EF4444]">{{ pest.ach }}</strong>
                        </div>
                    </div>
                    <div class="text-[8px] text-slate-400">activities &middot; weighted ach.</div>
                </div>

                <div
                    class="bg-white p-3 rounded-lg border border-[#E2E8F0] flex flex-col justify-between shadow-2xs flex-1">
                    <div>
                        <h4 class="text-[11px] font-bold text-slate-900 leading-tight">Yield Gap Production</h4>
                        <span class="text-[9px] text-slate-400">weight 100% (Output)</span>
                    </div>
                    <div class="flex flex-row gap-0.5 text-center min-w-0 [&>div]:min-w-0">
                        <div class="flex-1">
                            <span class="text-[8px] text-slate-400 block">Budget</span>
                            <strong class="text-[10px] font-black text-slate-800">{{ yieldData.budget }}</strong>
                        </div>
                        <div class="flex-1">
                            <span class="text-[8px] text-slate-400 block">BBC</span>
                            <strong class="text-[10px] font-black text-slate-800">{{ yieldData.bbc }}</strong>
                        </div>
                        <div class="flex-1">
                            <span class="text-[8px] text-slate-400 block">Actual</span>
                            <strong class="text-[10px] font-black text-slate-800">{{ yieldData.actual }}</strong>
                        </div>
                        <div class="flex-1">
                            <span class="text-[8px] text-slate-400 block">Ach.</span>
                            <strong class="text-[10px] font-black text-[#F59E0B]">{{ yieldData.ach }}</strong>
                        </div>
                    </div>
                    <div class="text-[8px] text-slate-400">t/ha YTD &middot; BMP block ach.: {{ yieldData.bmpBlockAch }}
                    </div>
                </div>
            </div>
        </div>
    </PluginLayout>
</template>