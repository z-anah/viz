<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const majorImprovements = ref([])
const excludedRowCount = ref(0)

const requiredMarks = [
    { fieldName: 'Kategori', target: 'Dimension / Rows', description: 'Category granularity from DM_BMP_Aktivitas_Bulanan' },
    { fieldName: 'AGG(Cf V3 Gap Bgt Vs Act)', target: 'Measure / Detail', description: 'Gap vs budget percentage (negative = shortfall)' },
    { fieldName: 'AGG(Cf V3 Achievement Pct)', target: 'Measure / Detail', description: 'Optional achievement percentage for tooltip/fallback' },
    { fieldName: 'Status Data', target: 'Dimension / Tooltip', description: 'Optional audit status from DM_BMP_Gap_Bulanan' }
]

let worksheet = null
let eventHandler = null

function parseNumber(val) {
    if (val === null || val === undefined || val === '') return null
    const num = Number(val)
    return Number.isFinite(num) ? num : null
}

function formatCategoryLabel(raw) {
    const cleaned = String(raw || '').trim()
    if (!cleaned) return 'Uncategorized'
    return cleaned
        .toLowerCase()
        .replace(/[_-]+/g, ' ')
        .replace(/\b\w/g, (ch) => ch.toUpperCase())
}

function isAuditStatus(status) {
    const s = String(status || '').trim().toUpperCase()
    return s.startsWith('MISSING_') || s.includes('UNREAD') || s.includes('MISMATCH')
}

function normalizeGapPercent(rawGap, fallbackAchievement) {
    let gap = parseNumber(rawGap)
    if (gap === null) {
        const ach = parseNumber(fallbackAchievement)
        if (ach === null) return null
        gap = Math.abs(ach) <= 1 && ach !== 0 ? (ach - 1) * 100 : ach - 100
    } else if (Math.abs(gap) <= 1 && gap !== 0) {
        gap = (gap - 1) * 100
    }
    return Number(gap.toFixed(1))
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) {
        majorImprovements.value = []
        excludedRowCount.value = 0
        return
    }

    const colNames = columns.map((c) => String(c.fieldName || c.caption || '').toLowerCase().trim())

    const catIdx = colNames.findIndex((c) => /kategori|category/i.test(c))
    const gapIdx = colNames.findIndex((c) => /gap bgt vs act|gap/i.test(c))
    const achIdx = colNames.findIndex((c) => /achievement/i.test(c))
    const statusIdx = colNames.findIndex((c) => /status data|status/i.test(c))

    const getRaw = (row, idx) => (idx >= 0 && row[idx] ? (row[idx].value ?? row[idx].formattedValue ?? null) : null)
    const getStr = (row, idx) => (idx >= 0 && row[idx] ? String(row[idx].formattedValue ?? row[idx].value ?? '').trim() : '')

    // Group by Kategori so multi-status rows from DM_BMP_Gap_Bulanan collapse into one category
    const categoryBuckets = new Map()
    let excluded = 0

    data.forEach((row) => {
        const rawCat = catIdx >= 0 ? getStr(row, catIdx) : ''
        if (!rawCat) {
            excluded += 1
            return
        }

        const status = statusIdx >= 0 ? getStr(row, statusIdx) : ''
        const gapVal = normalizeGapPercent(getRaw(row, gapIdx), getRaw(row, achIdx))

        if (gapVal === null) {
            excluded += 1
            return
        }

        const key = rawCat.toUpperCase()
        if (!categoryBuckets.has(key)) {
            categoryBuckets.set(key, {
                category: formatCategoryLabel(rawCat),
                values: [],
                validValues: [],
                statuses: new Set()
            })
        }

        const bucket = categoryBuckets.get(key)
        bucket.values.push(gapVal)
        if (!isAuditStatus(status)) {
            bucket.validValues.push(gapVal)
        }
        if (status) {
            bucket.statuses.add(status)
        }
    })

    const rows = Array.from(categoryBuckets.values())
        .map((bucket) => {
            const pool = bucket.validValues.length > 0 ? bucket.validValues : bucket.values
            const avgGap = pool.reduce((sum, v) => sum + v, 0) / pool.length
            const rounded = Number(avgGap.toFixed(1))

            return {
                category: bucket.category,
                gapValue: rounded,
                gap: `${rounded > 0 ? '+' : ''}${rounded}%`,
                statusSummary: Array.from(bucket.statuses).join(', ')
            }
        })
        .sort((a, b) => a.gapValue - b.gapValue)
        .slice(0, 10)

    majorImprovements.value = rows
    excludedRowCount.value = excluded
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
        await new Promise((resolve) => setTimeout(resolve, 500))

        const dashboard = window.tableau.extensions.dashboardContent?.dashboard
        if (dashboard) {
            const worksheets = dashboard.worksheets
            worksheet = worksheets.find((w) => w.name === 'V3') ||
                worksheets.find((w) => w.name === window.tableau.extensions.settings.get('worksheet')) ||
                worksheets[0]
        }
        if (!worksheet && window.tableau.extensions.worksheetContent) {
            worksheet = window.tableau.extensions.worksheetContent.worksheet
        }

        if (worksheet) {
            eventHandler = () => refreshTableauData()
            worksheet.addEventListener(window.tableau.TableauEventType.SummaryDataChanged, eventHandler)
            await refreshTableauData()
        } else {
            throw new Error("No Tableau worksheet connected (looking for 'V3').")
        }
    } catch (err) {
        const errMsg = err?.message || err?.toString() || 'Unknown error'
        error.value = `Error initializing Tableau extension: ${errMsg}`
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
    <PluginCardLayout :loading="loading" :error="error" title="Major Improvement Opportunity"
        bgClass="bg-white text-slate-800">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/ga-iii" />

        <div v-else class="bg-white p-4 shadow-2xs flex flex-col justify-between w-full h-full overflow-hidden">
            <div>
                <div class="flex items-center justify-between mb-3">
                    <h3 class="text-xs font-black text-slate-800 uppercase tracking-wide">Major Improvement Opportunity
                    </h3>
                </div>
                <div class="border border-[#E2E8F0] rounded overflow-hidden">
                    <table class="w-full text-left border-collapse text-[10px]">
                        <thead class="bg-[#F8FAFC] text-slate-600 border-b border-[#E2E8F0]">
                            <tr>
                                <th class="p-2 font-bold w-[60%]">Category</th>
                                <th class="p-2 font-bold text-center">Gap (BGT vs. ACT)</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-[#E2E8F0]">
                            <tr v-if="majorImprovements.length === 0">
                                <td colspan="2" class="p-4 text-center text-slate-400">
                                    No scored category gap data received from worksheet 'V3'.
                                </td>
                            </tr>
                            <tr v-for="item in majorImprovements" :key="item.category"
                                :title="item.statusSummary || item.category" class="hover:bg-[#F8FAFC]">
                                <td class="p-2 font-bold text-slate-800">{{ item.category }}</td>
                                <td class="p-2 text-center font-bold"
                                    :class="item.gapValue <= 0 ? 'text-[#C85A32]' : 'text-[#006D65]'">
                                    {{ item.gap }}
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <div class="text-[8px] text-slate-400 italic mt-2 flex items-center justify-between">
                <span>Gap = actual vs budget per category (DM_BMP_Aktivitas_Bulanan + DM_BMP_Gap_Bulanan).</span>
                <span v-if="excludedRowCount > 0">{{ excludedRowCount }} null/audit rows skipped</span>
            </div>
        </div>
    </PluginCardLayout>
</template>