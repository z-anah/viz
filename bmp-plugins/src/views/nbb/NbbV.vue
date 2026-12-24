<script setup>
import { ref, computed, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginLayout from '@/components/PluginLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const rawRows = ref([])

const requiredMarks = [
    { fieldName: 'Jenis Blok', target: 'Dimension', description: 'Block type (BMP / Non-BMP)' },
    { fieldName: 'Kode Metrik', target: 'Dimension', description: 'Metric code from summary data' },
    { fieldName: 'AGG(Cf IV5 Bmp Input Ach)', target: 'Measure', description: 'BMP input achievement' },
    { fieldName: 'AGG(Cf IV5 Non Bmp Input Ach)', target: 'Measure', description: 'Non-BMP input achievement' },
    { fieldName: 'AGG(Cf IV5 Input Gap Pp)', target: 'Measure', description: 'Input gap (pp)' },
    { fieldName: 'AGG(Cf IV5 Bmp Output Score)', target: 'Measure', description: 'BMP output score' },
    { fieldName: 'AGG(Cf IV5 Non Bmp Output Score)', target: 'Measure', description: 'Non-BMP output score' },
    { fieldName: 'AGG(Cf IV5 Output Gap Pp)', target: 'Measure', description: 'Output gap (pp)' },
    { fieldName: 'AGG(Cf IV5 Bmp Comparison Score)', target: 'Measure', description: 'BMP comparison score (70:30)' },
    { fieldName: 'AGG(Cf IV5 Non Bmp Comparison Score)', target: 'Measure', description: 'Non-BMP comparison score (70:30)' },
    { fieldName: 'AGG(Cf IV5 Comparison Gap Pp)', target: 'Measure', description: 'Comparison gap (pp)' }
]

let worksheet = null
let eventHandler = null

function toNumber(val) {
    if (val === null || val === undefined || val === '') return null
    const num = Number(val)
    return Number.isFinite(num) ? num : null
}

function firstNonNull(values) {
    for (const v of values) {
        if (v !== null && v !== undefined) return v
    }
    return null
}

function formatPct(val, decimals = 1) {
    const num = toNumber(val)
    if (num === null) return '—'
    const pct = Math.abs(num) <= 1 && num !== 0 ? num * 100 : num
    return `${pct.toFixed(decimals)}%`
}

function formatPp(val, decimals = 1) {
    const num = toNumber(val)
    if (num === null) return '—'
    const sign = num > 0 ? '+' : ''
    return `${sign}${num.toFixed(decimals)} pp`
}

function getDiffColor(val) {
    const num = toNumber(val)
    if (num === null || num === 0) return 'text-slate-500'
    return num > 0 ? 'text-[#10B981]' : 'text-[#EF4444]'
}

const comparisonData = computed(() => {
    const rows = rawRows.value

    const bmpInput = firstNonNull(rows.map(r => r.bmpInput))
    const nonBmpInput = firstNonNull(rows.map(r => r.nonBmpInput))
    const inputGap = firstNonNull([
        ...rows.map(r => r.inputGap),
        bmpInput !== null && nonBmpInput !== null ? (bmpInput - nonBmpInput) * 100 : null
    ])

    const bmpOutput = firstNonNull(rows.map(r => r.bmpOutput))
    const nonBmpOutput = firstNonNull(rows.map(r => r.nonBmpOutput))
    const outputGap = firstNonNull([
        ...rows.map(r => r.outputGap),
        bmpOutput !== null && nonBmpOutput !== null ? (bmpOutput - nonBmpOutput) * 100 : null
    ])

    const bmpComp = firstNonNull([
        ...rows.map(r => r.bmpComp),
        bmpInput !== null && bmpOutput !== null ? 0.7 * bmpInput + 0.3 * bmpOutput : null
    ])
    const nonBmpComp = firstNonNull([
        ...rows.map(r => r.nonBmpComp),
        nonBmpInput !== null && nonBmpOutput !== null ? 0.7 * nonBmpInput + 0.3 * nonBmpOutput : null
    ])
    const compGap = firstNonNull([
        ...rows.map(r => r.compGap),
        bmpComp !== null && nonBmpComp !== null ? (bmpComp - nonBmpComp) * 100 : null
    ])

    const nutrientRow = rows.find(r => /nutrient_score_pct/i.test(r.kodeMetrik))
    const coverageRow = rows.find(r => /input_coverage_pct/i.test(r.kodeMetrik))

    const bmpNutrient = nutrientRow?.bmpOutput ?? null
    const nonBmpNutrient = nutrientRow?.nonBmpOutput ?? null
    const nutrientGap = bmpNutrient !== null && nonBmpNutrient !== null
        ? (bmpNutrient - nonBmpNutrient) * 100
        : null

    const bmpCoverage = coverageRow?.bmpInput ?? null
    const nonBmpCoverage = coverageRow?.nonBmpInput ?? null
    const coverageGap = bmpCoverage !== null && nonBmpCoverage !== null
        ? (bmpCoverage - nonBmpCoverage) * 100
        : null

    return [
        {
            kpi: 'Comparison score (70:30)',
            bmp: formatPct(bmpComp),
            nonBmp: formatPct(nonBmpComp),
            diff: formatPp(compGap),
            diffColor: getDiffColor(compGap)
        },
        {
            kpi: 'Input score (activities)',
            bmp: formatPct(bmpInput),
            nonBmp: formatPct(nonBmpInput),
            diff: formatPp(inputGap),
            diffColor: getDiffColor(inputGap)
        },
        {
            kpi: 'Output score',
            bmp: formatPct(bmpOutput),
            nonBmp: formatPct(nonBmpOutput),
            diff: formatPp(outputGap),
            diffColor: getDiffColor(outputGap)
        },
        {
            kpi: 'Nutrient score',
            bmp: formatPct(bmpNutrient),
            nonBmp: formatPct(nonBmpNutrient),
            diff: formatPp(nutrientGap),
            diffColor: getDiffColor(nutrientGap)
        },
        {
            kpi: 'Input coverage',
            bmp: formatPct(bmpCoverage),
            nonBmp: formatPct(nonBmpCoverage),
            diff: formatPp(coverageGap),
            diffColor: getDiffColor(coverageGap)
        }
    ]
})

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    rawRows.value = []
    if (data.length === 0) return

    const colNames = columns.map(c => String(c.fieldName || c.caption || '').toLowerCase().trim())
    const findCol = (pattern) => colNames.findIndex(c => pattern.test(c))

    const jenisIdx = findCol(/jenis.?blok/i)
    const kodeIdx = findCol(/kode.?metrik/i)
    const bmpInputIdx = findCol(/bmp input ach/i)
    const nonBmpInputIdx = findCol(/non.?bmp input ach/i)
    const inputGapIdx = findCol(/input gap pp/i)
    const bmpOutputIdx = findCol(/bmp output score/i)
    const nonBmpOutputIdx = findCol(/non.?bmp output score/i)
    const outputGapIdx = findCol(/output gap pp/i)
    const bmpCompIdx = findCol(/bmp comparison score/i)
    const nonBmpCompIdx = findCol(/non.?bmp comparison score/i)
    const compGapIdx = findCol(/comparison gap pp/i)

    const getNum = (row, idx) => {
        if (idx < 0 || !row[idx]) return null
        return toNumber(row[idx].value ?? row[idx].formattedValue ?? null)
    }
    const getStr = (row, idx) => {
        if (idx < 0 || !row[idx]) return ''
        return String(row[idx].formattedValue ?? row[idx].value ?? '').trim()
    }

    rawRows.value = data.map(row => ({
        jenisBlok: getStr(row, jenisIdx),
        kodeMetrik: getStr(row, kodeIdx),
        bmpInput: getNum(row, bmpInputIdx),
        nonBmpInput: getNum(row, nonBmpInputIdx),
        inputGap: getNum(row, inputGapIdx),
        bmpOutput: getNum(row, bmpOutputIdx),
        nonBmpOutput: getNum(row, nonBmpOutputIdx),
        outputGap: getNum(row, outputGapIdx),
        bmpComp: getNum(row, bmpCompIdx),
        nonBmpComp: getNum(row, nonBmpCompIdx),
        compGap: getNum(row, compGapIdx)
    }))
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
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/nbb-v" />

        <div v-else
            class="bg-white border border-[#9CC39A] rounded-xl px-3 py-2 shadow-2xs grid grid-rows-[auto_1fr] w-full h-full">
            <div class="flex items-baseline justify-between gap-2 mb-2">
                <h4 class="text-[13px] font-extrabold text-slate-900 tracking-tight">
                    BMP vs Non-BMP &middot; KPIs &amp; Score 70:30
                </h4>
                <span class="text-[9px] text-slate-500 italic whitespace-nowrap">
                    match: TT 2007 &middot; Sandy &middot; same topography &middot; both Mature
                </span>
            </div>
            <div class="overflow-hidden overflow-y-auto">
                <table class="w-full border-collapse text-[10px]">
                    <thead class="bg-[#1B5E52] text-white sticky top-0">
                        <tr>
                            <th class="py-1.5 px-2.5 font-bold text-left w-[43%]">KPI</th>
                            <th class="py-1.5 px-2 font-bold text-center border-l border-white/25">BMP Block</th>
                            <th class="py-1.5 px-2 font-bold text-center border-l border-white/25">Non-BMP Block</th>
                            <th class="py-1.5 px-2 font-bold text-center border-l border-white/25">Gap</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-white">
                        <tr v-for="(row, idx) in comparisonData" :key="row.kpi"
                            :class="idx % 2 === 0 ? 'bg-[#ECF4F1]' : 'bg-white'" class="hover:bg-[#E2EFEA]">
                            <td class="py-1.5 px-2.5 text-slate-900 text-left"
                                :class="row.kpi.includes('70:30') ? 'font-extrabold' : 'font-medium'">
                                {{ row.kpi }}
                            </td>
                            <td class="py-1.5 px-2 text-center border-l border-white text-slate-900"
                                :class="row.kpi.includes('70:30') ? 'font-extrabold' : 'font-normal'">
                                {{ row.bmp }}
                            </td>
                            <td class="py-1.5 px-2 text-center border-l border-white text-slate-900"
                                :class="row.kpi.includes('70:30') ? 'font-extrabold' : 'font-normal'">
                                {{ row.nonBmp }}
                            </td>
                            <td class="py-1.5 px-2 text-center border-l border-white font-bold" :class="row.diffColor">
                                {{ row.diff }}
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </PluginLayout>
</template>