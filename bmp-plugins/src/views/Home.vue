<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()
const routes = router.getRoutes().filter(route => route.path !== '/')
</script>

<template>
    <div class="w-full h-full p-6 text-sm text-slate-800 box-border overflow-y-auto">
        <p class="font-bold mb-2">Available Plugins</p>
        <ul class="list-disc pl-5 mb-4">
            <li v-for="route in routes" :key="route.path">
                <router-link :to="route.path" class="underline text-[#006D65] text-xs">
                    {{ route.name }}
                </router-link>
            </li>
        </ul>
    </div>
</template>