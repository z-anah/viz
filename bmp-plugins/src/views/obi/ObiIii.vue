<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'
import RequiredMarks from '@/components/RequiredMarks.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)

const distribution = ref({
    high: null,
    mid: null,
    low: null,
    total: null,
    prevLabel: null,
    momHigh: null,
    momMid: null,
    momLow: null
})

const columnNames = {
    region: 'Cf Region Standardized',
    month: 'MONTH(Bulan)',
    estate: 'Nama Estate',
    score: 'AGG(Cf I1 Bmp Score)',
    status: 'AGG(Cf I3 Bmp Score Status)',
    prevScore: 'AGG(Cf I3 Bmp Score Prev)',
    prevStatus: 'AGG(Cf I3 Bmp Score Status Prev)',
    paramMonth: 'Prm Bulan'
}

const requiredMarks = [
    { fieldName: columnNames.region, target: 'Dimension', description: 'Standardized region' },
    { fieldName: columnNames.estate, target: 'Dimension', description: 'Estate name' },
    { fieldName: columnNames.score, target: 'Measure', description: 'Current month BMP score' },
    { fieldName: columnNames.status, target: 'Dimension', description: 'Current month BMP status' },
    { fieldName: columnNames.prevScore, target: 'Measure', description: 'Previous month BMP score (optional)' },
    { fieldName: columnNames.prevStatus, target: 'Dimension', description: 'Previous month BMP status (optional)' },
    { fieldName: columnNames.paramMonth, target: 'Parameter', description: 'Selected reporting month' }
]

const SHORT_MONTHS = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']
const STORAGE_KEY = 'obm_iii_month_snapshots_v1'

let worksheet = null
let eventHandler = null
const parameterListeners = []

function loadStoredSnapshots() {
    try {
        const raw = sessionStorage.getItem(STORAGE_KEY)
        return raw ? JSON.parse(raw) : {}
    } catch {
        return {}
    }
}

function saveStoredSnapshot(key, snapshot) {
    try {
        const all = loadStoredSnapshots()
        all[key] = snapshot
        sessionStorage.setItem(STORAGE_KEY, JSON.stringify(all))
    } catch {
        // Ignore storage quota/restriction errors
    }
}

function resetDistribution(prevLabel = null) {
    distribution.value = {
        high: null,
        mid: null,
        low: null,
        total: null,
        prevLabel,
        momHigh: null,
        momMid: null,
        momLow: null
    }
}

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
    const val = cell.value !== undefined ? cell.value : cell.formattedValue
    if (val === null || val === undefined) return true
    const str = String(val).trim().toLowerCase()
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

function parseYearMonth(rawVal) {
    if (rawVal === null || rawVal === undefined) return null
    const str = String(rawVal).trim()
    const isoMatch = str.match(/^(\d{4})-(\d{2})/)
    if (isoMatch) {
        const year = Number(isoMatch[1])
        const monthIndex = Number(isoMatch[2]) - 1
        if (monthIndex >= 0 && monthIndex < 12) {
            return { year, monthIndex, key: `${year}-${String(monthIndex + 1).padStart(2, '0')}` }
        }
    }
    const parsed = new Date(str)
    if (!Number.isNaN(parsed.getTime())) {
        const year = parsed.getUTCFullYear()
        const monthIndex = parsed.getUTCMonth()
        return { year, monthIndex, key: `${year}-${String(monthIndex + 1).padStart(2, '0')}` }
    }
    return null
}

function getPreviousMonthInfo(ym) {
    if (!ym) return null
    const prevDate = new Date(Date.UTC(ym.year, ym.monthIndex - 1, 1))
    const year = prevDate.getUTCFullYear()
    const monthIndex = prevDate.getUTCMonth()
    return {
        year,
        monthIndex,
        key: `${year}-${String(monthIndex + 1).padStart(2, '0')}`,
        shortLabel: SHORT_MONTHS[monthIndex]
    }
}

function normalizeStatus(statusCell, scoreNum) {
    let statusStr = !isNullCell(statusCell)
        ? String(statusCell.formattedValue ?? statusCell.value).trim().toLowerCase()
        : ''

    if (!statusStr && scoreNum !== null) {
        if (scoreNum >= 80) statusStr = 'high'
        else if (scoreNum >= 75) statusStr = 'mid'
        else statusStr = 'low'
    }

    if (statusStr === 'high') return 'high'
    if (statusStr === 'mid' || statusStr === 'medium') return 'mid'
    if (statusStr === 'low') return 'low'
    return null
}

function formatMomText(delta, prevLabel) {
    if (!prevLabel) return '- vs —'
    if (delta === null || delta === undefined || !Number.isFinite(delta)) {
        return `- vs ${prevLabel}`
    }
    const sign = delta > 0 ? '+' : ''
    return `${sign}${delta} vs ${prevLabel}`
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    if (data.length === 0) {
        resetDistribution(null)
        return
    }

    const statusColIdx = findColumnIndex(columns, columnNames.status)
    const estateColIdx = findColumnIndex(columns, columnNames.estate)
    const scoreColIdx = findColumnIndex(columns, columnNames.score)
    const prevStatusColIdx = findColumnIndex(columns, columnNames.prevStatus)
    const prevScoreColIdx = findColumnIndex(columns, columnNames.prevScore)
    const paramMonthColIdx = findColumnIndex(columns, columnNames.paramMonth)
    const monthColIdx = findColumnIndex(columns, columnNames.month)

    let activeYm = null
    for (const row of data) {
        const pCell = paramMonthColIdx >= 0 ? row[paramMonthColIdx] : null
        const mCell = monthColIdx >= 0 ? row[monthColIdx] : null
        const rawDate = !isNullCell(pCell)
            ? (pCell.value ?? pCell.formattedValue)
            : (!isNullCell(mCell) ? (mCell.value ?? mCell.formattedValue) : null)
        const parsedYm = parseYearMonth(rawDate)
        if (parsedYm) {
            activeYm = parsedYm
            break
        }
    }

    const prevInfo = getPreviousMonthInfo(activeYm)
    const prevLabel = prevInfo ? prevInfo.shortLabel : null

    let highCount = 0
    let midCount = 0
    let lowCount = 0
    let prevHighCount = 0
    let prevMidCount = 0
    let prevLowCount = 0
    let hasPrevColumnData = false

    const uniqueEstates = new Set()
    let validRowsCount = 0

    data.forEach(row => {
        const statusCell = statusColIdx >= 0 ? row[statusColIdx] : null
        const estateCell = estateColIdx >= 0 ? row[estateColIdx] : null
        const scoreCell = scoreColIdx >= 0 ? row[scoreColIdx] : null

        const scoreNum = scoreColIdx >= 0 ? parseNumericCell(scoreCell) : 0
        if (scoreColIdx >= 0 && scoreNum === null) {
            return
        }

        const estateRaw = !isNullCell(estateCell)
            ? (estateCell.formattedValue ?? estateCell.value)
            : null

        if (estateRaw !== null && estateRaw !== undefined && String(estateRaw).trim() !== '') {
            uniqueEstates.add(String(estateRaw).trim())
        }

        validRowsCount += 1

        const statusBucket = normalizeStatus(statusCell, scoreNum)
        if (statusBucket === 'high') highCount += 1
        else if (statusBucket === 'mid') midCount += 1
        else if (statusBucket === 'low') lowCount += 1

        if (prevStatusColIdx >= 0 || prevScoreColIdx >= 0) {
            const pStatusCell = prevStatusColIdx >= 0 ? row[prevStatusColIdx] : null
            const pScoreCell = prevScoreColIdx >= 0 ? row[prevScoreColIdx] : null
            const pScoreNum = prevScoreColIdx >= 0 ? parseNumericCell(pScoreCell) : 0
            if (prevScoreColIdx < 0 || pScoreNum !== null) {
                const pBucket = normalizeStatus(pStatusCell, pScoreNum)
                if (pBucket) {
                    hasPrevColumnData = true
                    if (pBucket === 'high') prevHighCount += 1
                    else if (pBucket === 'mid') prevMidCount += 1
                    else if (pBucket === 'low') prevLowCount += 1
                }
            }
        }
    })

    if (validRowsCount === 0) {
        resetDistribution(prevLabel)
        return
    }

    const totalCount = uniqueEstates.size > 0 ? uniqueEstates.size : validRowsCount
    const currentSnapshot = { high: highCount, mid: midCount, low: lowCount, total: totalCount }

    if (activeYm) {
        saveStoredSnapshot(activeYm.key, currentSnapshot)
    }

    const snapshots = loadStoredSnapshots()
    const cachedPrev = prevInfo ? snapshots[prevInfo.key] : null

    const prevCounts = hasPrevColumnData
        ? { high: prevHighCount, mid: prevMidCount, low: prevLowCount }
        : cachedPrev

    distribution.value = {
        high: highCount,
        mid: midCount,
        low: lowCount,
        total: totalCount,
        prevLabel,
        momHigh: prevCounts ? highCount - prevCounts.high : null,
        momMid: prevCounts ? midCount - prevCounts.mid : null,
        momLow: prevCounts ? lowCount - prevCounts.low : null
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
        resetDistribution(null)
        const errMsg = err?.message || err?.toString() || 'Unknown error'
        error.value = `Error loading Tableau data: ${errMsg}`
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
        // Ignore if parameter access is not needed or restricted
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
        resetDistribution(null)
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
    <PluginCardLayout :loading="loading" :error="error" title="Distribution TM (estates)"
        bgClass="bg-white text-slate-800">
        <RequiredMarks v-if="!isTableauMode" :requiredMarks="requiredMarks" manifestUrl="/obm-iii" />

        <div v-else class="bg-white p-4 shadow-2xs flex flex-col justify-between w-full h-full overflow-hidden">
            <div class="text-[11px] font-bold text-[#00463E] uppercase tracking-tight">Distribution TM (estates)</div>
            <div class="grid grid-cols-3 gap-2 my-1 text-center">
                <div class="bg-[#D1FAE5] p-1 rounded border border-[#10B981]">
                    <div class="text-[10px] font-bold text-[#00463E]">High</div>
                    <div class="text-lg font-black text-[#006D65] leading-none">
                        {{ distribution.high !== null ? distribution.high : '-' }}<span
                            class="text-[10px] text-[#00463E]/70 font-normal">/{{ distribution.total !== null ?
                                distribution.total : '-' }}</span>
                    </div>
                    <div class="text-[8px] text-[#00463E]/70 mt-0.5">
                        {{ formatMomText(distribution.momHigh, distribution.prevLabel) }}
                    </div>
                </div>
                <div class="bg-[#FEF3C7] p-1 rounded border border-[#F59E0B]">
                    <div class="text-[10px] font-bold text-[#F59E0B]">Mid</div>
                    <div class="text-lg font-black text-[#F59E0B] leading-none">
                        {{ distribution.mid !== null ? distribution.mid : '-' }}<span
                            class="text-[10px] text-[#00463E]/70 font-normal">/{{ distribution.total !== null ?
                                distribution.total : '-' }}</span>
                    </div>
                    <div class="text-[8px] text-[#00463E]/70 mt-0.5">
                        {{ formatMomText(distribution.momMid, distribution.prevLabel) }}
                    </div>
                </div>
                <div class="bg-[#FEE2E2] p-1 rounded border border-[#EF4444]">
                    <div class="text-[10px] font-bold text-[#EF4444]">Low</div>
                    <div class="text-lg font-black text-[#EF4444] leading-none">
                        {{ distribution.low !== null ? distribution.low : '-' }}<span
                            class="text-[10px] text-[#00463E]/70 font-normal">/{{ distribution.total !== null ?
                                distribution.total : '-' }}</span>
                    </div>
                    <div class="text-[8px] text-[#00463E]/70 mt-0.5">
                        {{ formatMomText(distribution.momLow, distribution.prevLabel) }}
                    </div>
                </div>
            </div>
            <div class="text-[8px] text-[#00463E]/60">High ≥ 80% · Mid 75–80% · Low &lt; 75% (usulan)</div>
        </div>
    </PluginCardLayout>
</template>