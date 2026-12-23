<script setup>
import { computed, ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import PluginCardLayout from '@/components/PluginCardLayout.vue'

const loading = ref(true)
const error = ref('')
const isTableauMode = ref(false)
const showAllRows = ref(false)
const sampleLimit = 5
const copied = ref(false)

const inspectedData = ref({
    rowCount: 0,
    uniqueRowCount: 0,
    columns: [],
    rows: []
})

const displayedPayload = computed(() => {
    const allRows = inspectedData.value.rows
    const slicedRows = showAllRows.value ? allRows : allRows.slice(0, sampleLimit)
    return {
        rowCount: inspectedData.value.rowCount,
        uniqueRowCount: inspectedData.value.uniqueRowCount,
        showingRows: slicedRows.length,
        columns: inspectedData.value.columns,
        rows: slicedRows
    }
})

const jsonOutputRef = ref(null)

let worksheet = null
let eventHandler = null

function normalizeCellValue(cell) {
    if (!cell) return null
    const raw = cell.value !== undefined ? cell.value : cell.formattedValue
    if (raw === null || raw === undefined) return null
    if (typeof raw === 'string') {
        const trimmed = raw.trim()
        if (trimmed === '' || trimmed.toLowerCase() === '%null%' || trimmed.toLowerCase() === 'null') {
            return null
        }
        return trimmed
    }
    return raw
}

function processTableauData(table) {
    const columns = table.columns || []
    const data = table.data || []

    const colMeta = columns.map((c, index) => ({
        index,
        field: c.fieldName || c.caption || `Col_${index}`,
        type: c.dataType || 'unknown'
    }))

    const seenSignatures = new Set()
    const compactRows = []

    data.forEach(row => {
        const obj = {}
        colMeta.forEach((col, idx) => {
            obj[col.field] = normalizeCellValue(row[idx])
        })
        seenSignatures.add(JSON.stringify(obj))
        compactRows.push(obj)
    })

    inspectedData.value = {
        rowCount: data.length,
        uniqueRowCount: seenSignatures.size,
        columns: colMeta.map(c => `${c.field} (${c.type})`),
        rows: compactRows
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
        const errMsg = err?.message || err?.toString() || 'Unknown error'
        error.value = `Error loading Tableau data: ${errMsg}`
        loading.value = false
    }
}

async function handleCopy() {
    const text = JSON.stringify(displayedPayload.value, null, 2)
    try {
        await navigator.clipboard.writeText(text)
        copied.value = true
        setTimeout(() => { copied.value = false }, 1200)
    } catch {
        if (!jsonOutputRef.value) return
        const range = document.createRange()
        range.selectNodeContents(jsonOutputRef.value)
        const selection = window.getSelection()
        selection.removeAllRanges()
        selection.addRange(range)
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
        processTableauData({
            columns: [
                { fieldName: 'Area', dataType: 'string' },
                { fieldName: 'Nama Estate', dataType: 'string' },
                { fieldName: 'AGG(Cf II6 Curr Month Pct)', dataType: 'float' }
            ],
            data: [
                [
                    { value: 'AREA 2 - KAL' },
                    { value: 'ULIN AGRO' },
                    { value: '%null%' }
                ]
            ]
        })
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
    <PluginCardLayout :loading="loading" :error="error" title="Tableau Payload Inspector"
        bgClass="bg-slate-900 text-slate-100 h-full flex flex-col">
        <div class="flex flex-col h-full w-full p-2.5 font-mono text-[10px] box-border overflow-hidden">
            <div
                class="flex flex-wrap justify-between items-center gap-2 mb-1.5 pb-1 border-b border-slate-700 shrink-0">
                <span class="font-bold text-emerald-400">COMPACT PAYLOAD</span>
                <div class="flex items-center gap-2 text-[9px]">
                    <span class="text-slate-400 tabular-nums">
                        Rows: {{ inspectedData.rowCount }} (Unique: {{ inspectedData.uniqueRowCount }})
                    </span>
                    <button v-if="inspectedData.rowCount > sampleLimit" @click="showAllRows = !showAllRows"
                        class="px-1.5 py-0.5 bg-slate-800 hover:bg-slate-700 text-slate-200 rounded border border-slate-600 cursor-pointer">
                        {{ showAllRows ? `First ${sampleLimit}` : `All (${inspectedData.rowCount})` }}
                    </button>
                    <button @click="handleCopy"
                        class="px-2 py-0.5 bg-emerald-600 hover:bg-emerald-500 text-white rounded font-sans font-semibold transition-colors cursor-pointer">
                        {{ copied ? 'Copied!' : 'Copy JSON' }}
                    </button>
                </div>
            </div>

            <div class="flex-1 min-h-0 overflow-y-auto bg-slate-950 p-2 rounded border border-slate-800">
                <pre ref="jsonOutputRef"
                    class="text-emerald-300 whitespace-pre-wrap break-words select-all m-0">{{ JSON.stringify(displayedPayload, null, 2) }}</pre>
            </div>
        </div>
    </PluginCardLayout>
</template>