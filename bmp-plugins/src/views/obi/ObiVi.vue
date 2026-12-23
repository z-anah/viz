<script setup>
import { computed, ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const SHORT_MONTHS = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']

const periodInfo = ref({
    currLabel: null,
    prevLabel: null
})

const estatesRows = ref([])
const watchlistItems = ref([])

const columnNames = {
    area: 'Area',
    estate: 'Nama Estate',
    currPct: 'AGG(Cf II6 Curr Month Pct)',
    momDiff: 'AGG(Cf II6 Mom Diff)',
    prevPct: 'AGG(Cf II6 Prev Month Pct)',
    statusColor: 'AGG(Cf II6 Status Color)',
    ha: 'AGG(Cf II6 Tbm Area Ha)',
    paramMonth: 'Prm Bulan'
}

const requiredMarks = [
    { fieldName: columnNames.area, target: 'Dimension', description: 'Area code / name' },
    { fieldName: columnNames.estate, target: 'Dimension', description: 'Estate name' },
    { fieldName: columnNames.currPct, target: 'Measure', description: 'Current month percentage' },
    { fieldName: columnNames.prevPct, target: 'Measure', description: 'Previous month percentage' },
    { fieldName: columnNames.momDiff, target: 'Measure', description: 'Month-over-month difference' },
    { fieldName: columnNames.statusColor, target: 'Dimension', description: 'Status highlight color (Green/Amber/None)' },
    { fieldName: columnNames.ha, target: 'Measure', description: 'TBM area in hectares' },
    { fieldName: columnNames.paramMonth, target: 'Parameter', description: 'Selected reporting month' }
]

const headerTitle = computed(() => {
    if (periodInfo.value.currLabel && periodInfo.value.prevLabel) {
        return `TBM estates · ${periodInfo.value.currLabel} vs ${periodInfo.value.prevLabel}`
    }
    if (periodInfo.value.currLabel) {
        return `TBM estates · ${periodInfo.value.currLabel}`
    }
    return 'TBM estates'
})

const prevColumnHeader = computed(() => periodInfo.value.prevLabel || 'Prev')
const currColumnHeader = computed(() => periodInfo.value.currLabel || 'Curr')
const watchlistTitle = computed(() => {
    return periodInfo.value.currLabel
        ? `Watch list (TBM remarks ${periodInfo.value.currLabel})`
        : 'Watch list (TBM remarks)'
})

let worksheet = null
let eventHandler = null
const parameterListeners = []

function findColumnIndex(columns, targetName) {
    const exactIdx = columns.findIndex(c => (c.fieldName ?? c.caption) === targetName)
    if (exactIdx >= 0) return exactIdx

    const normalizedTarget = targetName.toLowerCase().replace(/_/g, ' ').trim()
    return columns.findIndex(c => {
        const name = String(c.fieldName ?? c.caption ?? '').toLowerCase().replace(/_/g, ' ').trim()
        return name === normalizedTarget || name.includes(normalizedTarget)
    })
}

function isNullCell(cell) {
    if (!cell) return true
    const raw = cell.value !== undefined ? cell.value : cell.formattedValue
    if (raw === null || raw === undefined) return true
    const str = String(raw).trim().toLowerCase()
    return str === '' || str === '%null%' || str === 'null'
}

function parseNumericCell(cell) {
    if (isNullCell(cell)) return null
    const raw = cell.value !== undefined ? cell.value : cell.formattedValue
    if (typeof raw === 'number') return Number.isFinite(raw) ? raw : null
    const normalized = String(raw).trim().replace(/\s+/g, '')
    const num = Number(normalized)
    if (Number.isFinite(num)) return num
    const commaAsDecimal = Number(normalized.replace(/\./g, '').replace(',', '.'))
    return Number.isFinite(commaAsDecimal) ? commaAsDecimal : null
}

function parseMonthLabels(rawDate) {
    if (!rawDate) return { currLabel: null, prevLabel: null }
    const str = String(rawDate).trim()
    let year = null
    let monthIdx = null

    const isoMatch = str.match(/^(\d{4})-(\d{2})/)
    if (isoMatch) {
        year = Number(isoMatch[1])
        monthIdx = Number(isoMatch[2]) - 1
    } else {
        const parsed = new Date(str)
        if (!Number.isNaN(parsed.getTime())) {
            year = parsed.getUTCFullYear()
            monthIdx = parsed.getUTCMonth()
        }
    }

    if (year === null || monthIdx === null || monthIdx < 0 || monthIdx > 11) {
        return { currLabel: null, prevLabel: null }
    }

    const prevDate = new Date(Date.UTC(year, monthIdx - 1, 1))
    return {
        currLabel: SHORT_MONTHS[monthIdx],
        prevLabel: SHORT_MONTHS[prevDate.getUTCMonth()]
    }
}

function normalizePctValue(rawNum) {
    if (rawNum === null || rawNum === undefined || !Number.isFinite(rawNum)) return null
    if (Math.abs(rawNum) <= 1 && rawNum !== 0) {
        return Number((rawNum * 100).toFixed(1))
    }
    return Number(rawNum.toFixed(1))
}

function normalizeDiffValue(rawDiff, currNorm, prevNorm) {
    if (rawDiff !== null && rawDiff !== undefined && Number.isFinite(rawDiff)) {
        if (Math.abs(rawDiff) <= 1 && rawDiff !== 0 && (currNorm === null || prevNorm === null)) {
            return Number((rawDiff * 100).toFixed(1))
        }
        return Number(rawDiff.toFixed(1))
    }
    if (currNorm !== null && prevNorm !== null) {
        return Number((currNorm - prevNorm).toFixed(1))
    }
    return null
}

function formatPct(val) {
    if (val === null || val === undefined || !Number.isFinite(val)) return '—'
    return `${val.toFixed(1)}%`
}

function truncateChars(text, max = 5) {
    const str = String(text ?? '')
    return str.length > max ? str.slice(0, max) : str
}

function formatHa(val) {
    if (val === null || val === undefined || !Number.isFinite(val)) return '—'
    return val.toLocaleString(undefined, { maximumFractionDigits: 0 })
}

function formatMom(val) {
    if (val === null || val === undefined || !Number.isFinite(val)) return '—'
    if (val > 0) return `▲ ${val.toFixed(1)}`
    if (val < 0) return `▼ ${Math.abs(val).toFixed(1)}`
    return '0.0'
}

function getMomCellClass(val) {
    if (val === null || val === undefined || !Number.isFinite(val)) return 'text-slate-400'
    if (val > 0) return 'text-[#059669] font-semibold'
    if (val < 0) return 'text-[#DC2626] font-semibold'
    return 'text-slate-500 font-medium'
}

function buildWatchlist(rows) {
    return rows
        .filter(r => {
            const color = String(r.statusColor || '').trim().toLowerCase()
            const isAmber = color === 'amber' || color === 'mid' || color === 'low'
            const isDrop = r.momDiff !== null && r.momDiff < 0
            const isBelowThreshold = r.currPct !== null && r.currPct < 80
            return isAmber || isDrop || isBelowThreshold
        })
        .map(r => {
            const reasons = []
            if (r.currPct !== null && r.currPct < 80) {
                reasons.push(`below 80% (${r.currPct.toFixed(1)}%)`)
            }
            if (r.momDiff !== null && r.momDiff < 0) {
                reasons.push(`down ${Math.abs(r.momDiff).toFixed(1)} pts MoM`)
            }
            return {
                key: r.key,
                name: r.name,
                area: r.area,
                remark: reasons.length > 0 ? reasons.join(' · ') : 'under review'
            }
        })
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    estatesRows.value = []
    watchlistItems.value = []
    periodInfo.value = { currLabel: null, prevLabel: null }

    if (data.length === 0) return

    const areaColIdx = findColumnIndex(columns, columnNames.area)
    const estateColIdx = findColumnIndex(columns, columnNames.estate)
    const currPctColIdx = findColumnIndex(columns, columnNames.currPct)
    const momDiffColIdx = findColumnIndex(columns, columnNames.momDiff)
    const prevPctColIdx = findColumnIndex(columns, columnNames.prevPct)
    const statusColorColIdx = findColumnIndex(columns, columnNames.statusColor)
    const haColIdx = findColumnIndex(columns, columnNames.ha)
    const paramMonthColIdx = findColumnIndex(columns, columnNames.paramMonth)

    const groupedByEstate = new Map()

    data.forEach(row => {
        if (!periodInfo.value.currLabel && paramMonthColIdx >= 0 && !isNullCell(row[paramMonthColIdx])) {
            const rawDate = row[paramMonthColIdx].value ?? row[paramMonthColIdx].formattedValue
            periodInfo.value = parseMonthLabels(rawDate)
        }

        const estateRaw = estateColIdx >= 0 && !isNullCell(row[estateColIdx])
            ? String(row[estateColIdx].formattedValue ?? row[estateColIdx].value).trim()
            : null
        if (!estateRaw) return

        const areaRaw = areaColIdx >= 0 && !isNullCell(row[areaColIdx])
            ? String(row[areaColIdx].formattedValue ?? row[areaColIdx].value).trim()
            : '—'

        const statusRaw = statusColorColIdx >= 0 && !isNullCell(row[statusColorColIdx])
            ? String(row[statusColorColIdx].formattedValue ?? row[statusColorColIdx].value).trim()
            : 'None'

        const currNum = currPctColIdx >= 0 ? parseNumericCell(row[currPctColIdx]) : null
        const prevNum = prevPctColIdx >= 0 ? parseNumericCell(row[prevPctColIdx]) : null
        const diffNum = momDiffColIdx >= 0 ? parseNumericCell(row[momDiffColIdx]) : null
        const haNum = haColIdx >= 0 ? parseNumericCell(row[haColIdx]) : null

        const key = `${estateRaw}__${areaRaw}`
        const existing = groupedByEstate.get(key)

        const bestCurr = currNum !== null ? currNum : (existing?.rawCurr ?? null)
        const bestPrev = prevNum !== null ? prevNum : (existing?.rawPrev ?? null)
        const bestDiff = diffNum !== null ? diffNum : (existing?.rawDiff ?? null)
        const bestHa = haNum !== null ? haNum : (existing?.ha ?? null)
        const bestStatus = statusRaw && statusRaw.toLowerCase() !== 'none'
            ? statusRaw
            : (existing?.statusColor || statusRaw)

        groupedByEstate.set(key, {
            key,
            name: estateRaw,
            area: areaRaw,
            ha: bestHa,
            rawCurr: bestCurr,
            rawPrev: bestPrev,
            rawDiff: bestDiff,
            statusColor: bestStatus
        })
    })

    const rows = Array.from(groupedByEstate.values()).map(item => {
        const currPct = normalizePctValue(item.rawCurr)
        const prevPct = normalizePctValue(item.rawPrev)
        const momDiff = normalizeDiffValue(item.rawDiff, currPct, prevPct)

        let resolvedStatus = item.statusColor
        if ((!resolvedStatus || resolvedStatus.toLowerCase() === 'none') && currPct !== null) {
            resolvedStatus = currPct >= 80 ? 'Green' : 'Amber'
        }

        return {
            key: item.key,
            name: item.name,
            area: item.area,
            ha: item.ha,
            prevPct,
            currPct,
            momDiff,
            statusColor: resolvedStatus
        }
    })

    rows.sort((a, b) => {
        const aVal = a.currPct ?? -1
        const bVal = b.currPct ?? -1
        if (bVal !== aVal) return bVal - aVal
        return a.name.localeCompare(b.name)
    })

    estatesRows.value = rows
    watchlistItems.value = buildWatchlist(rows)
}

async function refreshTableauData() {
    if (!worksheet) return
    try {
        const table = await worksheet.getSummaryDataAsync()
        processTableauData(table)
        loading.value = false
        error.value = ''
    } catch (err) {
        estatesRows.value = []
        watchlistItems.value = []
        error.value = `Error loading Tableau data: ${err?.message || String(err)}`
        loading.value = false
    }
}

async function attachParameterListeners(dashboard) {
    if (!dashboard || typeof dashboard.getParametersAsync !== 'function' || !window.tableau?.TableauEventType) {
        return
    }
    try {
        const parameters = await dashboard.getParametersAsync()
        for (const param of parameters) {
            const listener = () => refreshTableauData()
            param.addEventListener(window.tableau.TableauEventType.ParameterValueChanged, listener)
            parameterListeners.push({ param, listener })
        }
    } catch {
        // Ignore if parameter access is restricted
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
        await new Promise(resolve => setTimeout(resolve, 400))

        const dashboard = window.tableau.extensions.dashboardContent?.dashboard
        if (dashboard) {
            const worksheets = dashboard.worksheets
            worksheet = worksheets.find(w => w.name === window.tableau.extensions.settings.get('worksheet')) || worksheets[0]
            await attachParameterListeners(dashboard)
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
        estatesRows.value = []
        watchlistItems.value = []
        error.value = ''
        loading.value = false
    }
})

onBeforeUnmount(() => {
    if (worksheet && eventHandler && window.tableau?.TableauEventType) {
        worksheet.removeEventListener(window.tableau.TableauEventType.SummaryDataChanged, eventHandler)
    }
    for (const { param, listener } of parameterListeners) {
        if (param && listener && window.tableau?.TableauEventType) {
            param.removeEventListener(window.tableau.TableauEventType.ParameterValueChanged, listener)
        }
    }
    parameterListeners.length = 0
})
</script>

<template>
    <PluginCardLayout :loading="loading" :error="error" :title="headerTitle" bgClass="bg-white text-slate-800">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-ii-vi" />

        <div v-else class="bg-white p-1 shadow-2xs flex flex-col w-full h-full box-border overflow-hidden">
            <h3 class="text-[11px] font-bold text-[#00463E] uppercase mb-1.5">
                {{ headerTitle }}
            </h3>

            <div class="border border-[#E2E8F0] rounded overflow-hidden flex-1 min-h-0 overflow-y-auto">
                <table class="w-full text-left border-collapse text-[10px]">
                    <thead class="bg-[#00463E] text-white sticky top-0 z-10">
                        <tr>
                            <th class="p-1.5 font-bold">Estate</th>
                            <th class="p-1.5 font-bold">Area</th>
                            <th class="p-1.5 font-bold">ha</th>
                            <th class="p-1.5 font-bold">{{ prevColumnHeader }}</th>
                            <th class="p-1.5 font-bold">{{ currColumnHeader }}</th>
                            <th class="p-1.5 font-bold">MoM</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-[#E2E8F0]">
                        <tr v-if="estatesRows.length === 0">
                            <td colspan="6" class="p-1.5 text-center text-slate-400">—</td>
                        </tr>
                        <tr v-for="est in estatesRows" :key="est.key" class="hover:bg-[#F8FAFC]">
                            <td class="p-1.5 font-bold text-slate-800 whitespace-nowrap" :title="est.name">{{
                                truncateChars(est.name) }}</td>
                            <td class="p-1.5 text-slate-600 whitespace-nowrap" :title="est.area">{{
                                truncateChars(est.area) }}</td>
                            <td class="p-1.5 text-slate-600 whitespace-nowrap">{{ formatHa(est.ha) }}</td>
                            <td class="p-1.5 text-slate-600 whitespace-nowrap">{{ formatPct(est.prevPct) }}</td>
                            <td class="p-1.5 font-black text-slate-900 whitespace-nowrap">{{ formatPct(est.currPct) }}
                            </td>
                            <td class="p-1.5 font-bold whitespace-nowrap" :class="getMomCellClass(est.momDiff)">{{
                                formatMom(est.momDiff) }}</td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <div
                class="mt-2 p-2 bg-[#FEF3C7] border border-[#F59E0B]/30 rounded text-[9px] text-slate-700 leading-tight flex-shrink-0 max-h-20 overflow-y-auto">
                <strong class="text-[#F59E0B] font-bold">{{ watchlistTitle }}:</strong>
                <template v-if="watchlistItems.length > 0">
                    <div v-for="item in watchlistItems" :key="item.key">
                        {{ item.name }} ({{ item.area }}) — {{ item.remark }}
                    </div>
                </template>
                <div v-else>—</div>
            </div>
        </div>
    </PluginCardLayout>
</template>