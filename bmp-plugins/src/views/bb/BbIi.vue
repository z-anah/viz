<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'

const isTableauMode = ref(true)
const loading = ref(true)
const error = ref('')

// Reactive data objects for each card
const upkeep = ref({ planned: '0 act.', realized: '0 act.', ach: '0.0%' })
const soilWater = ref({ planned: '0 act.', realized: '0 act.', ach: '0.0%' })
const nutrient = ref({ planned: '0 act.', realized: '0 act.', ach: '0.0%' })
const crop = ref({ planned: '0 act.', realized: '0 act.', ach: '0.0%' })
const pest = ref({ planned: '0 act.', realized: '0 act.', ach: '0.0%' })
const yieldData = ref({ budget: '0', bbc: '0', actual: '0', ach: '0.0%', bmpBlockAch: '0%' })

const requiredMarks = [
    { fieldName: 'Cf Bmp Activity Category', target: 'Dimension', description: 'BMP Category name' },
    { fieldName: 'Cf Planned Activity Count', target: 'Measure', description: 'Planned activities count' },
    { fieldName: 'Cf Realized Activity Count', target: 'Measure', description: 'Realized activities count' },
    { fieldName: 'Cf Category Achievement', target: 'Measure', description: 'Category achievement percentage' }
]

let worksheet = null
let eventHandler = null

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const catIdx = colNames.findIndex(c => /category|kategori|activity|nama/i.test(c))
    const planIdx = colNames.findIndex(c => /planned|plan|target/i.test(c))
    const realIdx = colNames.findIndex(c => /realized|real|aktual/i.test(c))
    const achIdx = colNames.findIndex(c => /ach|achievement|score/i.test(c))

    data.forEach(row => {
        const cat = catIdx >= 0 && row[catIdx] ? String(row[catIdx].formattedValue ?? row[catIdx].value).toLowerCase() : ''

        const rawPlan = planIdx >= 0 && row[planIdx] ? (row[planIdx].value ?? row[planIdx].formattedValue) : null
        const rawReal = realIdx >= 0 && row[realIdx] ? (row[realIdx].value ?? row[realIdx].formattedValue) : null

        const planNum = Number(rawPlan)
        const realNum = Number(rawReal)

        // Clean formatting: handle tiny/fractional decimals vs whole numbers cleanly (max 2 decimals if needed, or whole integers)
        const plan = !isNaN(planNum) ? (planNum > 0 && planNum < 1 ? planNum.toFixed(2) : Math.round(planNum)) : rawPlan
        const real = !isNaN(realNum) ? (realNum > 0 && realNum < 1 ? realNum.toFixed(2) : Math.round(realNum)) : rawReal

        const achVal = achIdx >= 0 && row[achIdx] ? Number(row[achIdx].value ?? row[achIdx].formattedValue) : null
        const achStr = achVal !== null ? (!isNaN(achVal) ? (achVal > 1 ? `${achVal.toFixed(1)}%` : `${(achVal * 100).toFixed(1)}%`) : null) : null

        if (/upkeep/i.test(cat)) {
            if (plan !== null) upkeep.value.planned = `${plan} act.`
            if (real !== null) upkeep.value.realized = `${real} act.`
            if (achStr) upkeep.value.ach = achStr
        } else if (/soil|water|conservation/i.test(cat)) {
            if (plan !== null) soilWater.value.planned = `${plan} act.`
            if (real !== null) soilWater.value.realized = `${real} act.`
            if (achStr) soilWater.value.ach = achStr
        } else if (/nutrient/i.test(cat)) {
            if (plan !== null) nutrient.value.planned = `${plan} act.`
            if (real !== null) nutrient.value.realized = `${real} act.`
            if (achStr) nutrient.value.ach = achStr
        } else if (/crop/i.test(cat)) {
            if (plan !== null) crop.value.planned = `${plan} act.`
            if (real !== null) crop.value.realized = `${real} act.`
            if (achStr) crop.value.ach = achStr
        } else if (/pest|disease/i.test(cat)) {
            if (plan !== null) pest.value.planned = `${plan} act.`
            if (real !== null) pest.value.realized = `${real} act.`
            if (achStr) pest.value.ach = achStr
        } else if (/yield|gap|production/i.test(cat)) {
            if (plan !== null) yieldData.value.budget = String(plan)
            if (real !== null) yieldData.value.actual = String(real)
            if (achStr) yieldData.value.ach = achStr
        }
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
        loading.value = false
        error.value = ''
    }
})

onBeforeUnmount(() => {
    if (worksheet && eventHandler && window.tableau?.TableauEventType) {
        worksheet.removeEventListener(window.tableau.TableauEventType.SummaryDataChanged, eventHandler)
    }
})
</script>

<template>


    <div class="flex flex-row gap-2 ">
        <div style="width: calc(84% - 0.8rem);"
            class="bg-[#F1F5F9] px-3 py-1.5 rounded border border-[#E2E8F0] flex items-center">
            <span class="text-[10px] font-black text-[#00463E] uppercase tracking-wider">INPUT &middot; 70%
                <span class="font-normal text-[9px] text-slate-500">BMP ACTIVITIES (5 CATEGORIES)</span></span>
        </div>
        <div style="width: calc(17% - 0.8rem);" class=" bg-[#F1F5F9] px-3 py-1.5 rounded border
                    border-[#E2E8F0] flex items-center">
            <span class="text-[10px] font-black text-[#00463E] uppercase tracking-wider">OUTPUT &middot;
                30%</span>
        </div>
    </div>
    <div class="flex flex-row gap-3 my-2 overflow-x-auto pb-2">

        <!-- Card 1: Upkeep Management -->
        <div class="bg-white p-3 rounded-lg border border-[#E2E8F0] flex flex-col justify-between shadow-2xs flex-1">
            <div>
                <h4 class="text-[11px] font-bold text-slate-900 leading-tight">Upkeep Management</h4>
                <span class="text-[9px] text-slate-400">weight 20%</span>
            </div>
            <div class="grid grid-cols-3 gap-1 my-2 text-center">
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

        <!-- Card 2: Soil & Water Conservation -->
        <div class="bg-white p-3 rounded-lg border border-[#E2E8F0] flex flex-col justify-between shadow-2xs flex-1">
            <div>
                <h4 class="text-[11px] font-bold text-slate-900 leading-tight">Soil &amp; Water Conservation</h4>
                <span class="text-[9px] text-slate-400">weight 10%</span>
            </div>
            <div class="grid grid-cols-3 gap-1 my-2 text-center">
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

        <!-- Card 3: Nutrient Management -->
        <div class="bg-white p-3 rounded-lg border border-[#E2E8F0] flex flex-col justify-between shadow-2xs flex-1">
            <div>
                <h4 class="text-[11px] font-bold text-slate-900 leading-tight">Nutrient Management</h4>
                <span class="text-[9px] text-slate-400">weight 30%</span>
            </div>
            <div class="grid grid-cols-3 gap-1 my-2 text-center">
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

        <!-- Card 4: Crop Management -->
        <div class="bg-white p-3 rounded-lg border border-[#E2E8F0] flex flex-col justify-between shadow-2xs flex-1">
            <div>
                <h4 class="text-[11px] font-bold text-slate-900 leading-tight">Crop Management</h4>
                <span class="text-[9px] text-slate-400">weight 30%</span>
            </div>
            <div class="grid grid-cols-3 gap-1 my-2 text-center">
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

        <!-- Card 5: Integrated Pest & Disease -->
        <div class="bg-white p-3 rounded-lg border border-[#E2E8F0] flex flex-col justify-between shadow-2xs flex-1">
            <div>
                <h4 class="text-[11px] font-bold text-slate-900 leading-tight">Integrated Pest &amp; Disease</h4>
                <span class="text-[9px] text-slate-400">weight 10%</span>
            </div>
            <div class="grid grid-cols-3 gap-1 my-2 text-center">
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

        <!-- Card 6: Yield Gap Production -->
        <div class="bg-white p-3 rounded-lg border border-[#E2E8F0] flex flex-col justify-between shadow-2xs flex-1">
            <div>
                <h4 class="text-[11px] font-bold text-slate-900 leading-tight">Yield Gap Production</h4>
                <span class="text-[9px] text-slate-400">weight 100% (Output)</span>
            </div>
            <div class="grid grid-cols-4 gap-0.5 my-2 text-center">
                <div>
                    <span class="text-[8px] text-slate-400 block">Budget</span>
                    <strong class="text-[10px] font-black text-slate-800">{{ yieldData.budget }}</strong>
                </div>
                <div>
                    <span class="text-[8px] text-slate-400 block">BBC</span>
                    <strong class="text-[10px] font-black text-slate-800">{{ yieldData.bbc }}</strong>
                </div>
                <div>
                    <span class="text-[8px] text-slate-400 block">Actual</span>
                    <strong class="text-[10px] font-black text-slate-800">{{ yieldData.actual }}</strong>
                </div>
                <div>
                    <span class="text-[8px] text-slate-400 block">Ach.</span>
                    <strong class="text-[10px] font-black text-[#F59E0B]">{{ yieldData.ach }}</strong>
                </div>
            </div>
            <div class="text-[8px] text-slate-400">t/ha YTD &middot; BMP block ach.: {{ yieldData.bmpBlockAch }}</div>
        </div>

    </div>
</template>