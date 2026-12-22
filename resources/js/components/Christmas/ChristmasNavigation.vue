<script setup>
import { AlertTriangle, Gavel, Images, MessagesSquare, Star, UserRound } from 'lucide-vue-next';

defineProps({
    tabs: { type: Array, required: true },
    activeTab: { type: String, required: true },
});

defineEmits(['change']);

const icons = {
    user: UserRound,
    star: Star,
    'alert-triangle': AlertTriangle,
    images: Images,
    'messages-square': MessagesSquare,
    gavel: Gavel,
};
</script>

<template>
    <nav
        class="relative -mt-7 flex flex-wrap justify-center gap-2 rounded-2xl border border-white/10 bg-[#183a2a]/95 p-3 shadow-2xl backdrop-blur-xl"
    >
        <button
            v-for="tab in tabs"
            :key="tab.id"
            @click="$emit('change', tab.id)"
            class="flex items-center gap-2 rounded-xl px-4 py-3 text-xs font-bold transition-all sm:px-5 sm:text-sm"
            :class="activeTab === tab.id ? 'bg-[#b83d35] text-white shadow-lg shadow-red-950/30' : 'text-white/60 hover:bg-white/10 hover:text-white'"
        >
            <component :is="icons[tab.icon]" :size="16" />
            <span>{{ tab.label }}</span>
        </button>
    </nav>
</template>
