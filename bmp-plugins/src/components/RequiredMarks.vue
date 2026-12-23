<script setup>
import { computed } from 'vue'
import { useRouter } from 'vue-router'

const props = defineProps({
    title: {
        type: String,
        default: 'Plugin Marks Detail Required'
    },
    requiredMarks: {
        type: Array,
        required: true,
        // Format expected: Array of objects [{ fieldName: String }]
    },
    manifestUrl: {
        type: String,
        default: ''
    }
})

const router = useRouter()

const sortedMarks = computed(() =>
    [...props.requiredMarks].sort((a, b) => a.fieldName.localeCompare(b.fieldName))
)
</script>

<template>
    <div class="w-full h-full p-6 text-sm text-slate-800 box-border overflow-y-auto">
        <button class="mb-4 text-xs text-[#006D65] underline" @click="router.back()">Back</button>
        <p class="font-bold mb-2">{{ title }}</p>
        <ul class="list-disc pl-5 mb-4">
            <li v-for="(mark, idx) in sortedMarks" :key="idx" class="text-xs">{{ mark.fieldName }}</li>
        </ul>
        <p v-if="manifestUrl">Manifest URL: {{ manifestUrl }}</p>
    </div>
</template>