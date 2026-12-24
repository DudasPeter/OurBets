<script setup>
import { X } from 'lucide-vue-next';
import { ref } from 'vue';

const selected = ref(null);

const photos = [
    {
        src: '/images/christmas/zubok_elf_claude.jpg',
        title: 'Oficiálna fotografia',
        description: 'Personálny preukaz zamestnankyne.',
    },
    {
        src: '/images/christmas/zubok_cake.jpg',
        title: 'Miesto činu',
        description: 'Podozrivá aktivita v sklade koláčikov.',
    },
    {
        src: '/images/christmas/damaged_gifts.jpg',
        title: 'Poškodené darčeky',
        description: 'Dôkaz predčasného otvárania.',
    },
    {
        src: '/images/christmas/zubok_workshop.jpg',
        title: 'Santova dielňa',
        description: 'Zamestnankyňa počas pracovnej doby.',
    },
];
</script>

<template>
    <section>
        <div class="mb-8">
            <div class="text-xs font-bold tracking-widest text-[#e5c27b]">FOTOGRAFICKÁ EVIDENCIA</div>
            <h2 class="mt-2 font-serif text-3xl font-bold">Dôkazový materiál</h2>
            <p class="mt-2 text-sm text-white/50">Všetky fotografie boli zaistené personálnym oddelením.</p>
        </div>

        <div class="grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-4">
            <button
                v-for="(photo, index) in photos"
                :key="photo.src"
                @click="selected = photo"
                class="group overflow-hidden rounded-xl border border-white/10 bg-[#183a2a] text-left transition hover:-translate-y-1 hover:border-[#d6b66f]/50"
            >
                <div class="relative aspect-[4/5] overflow-hidden">
                    <img :src="photo.src" :alt="photo.title" class="h-full w-full object-cover transition duration-500 group-hover:scale-110" />
                    <div class="absolute top-3 left-3 rounded-md bg-[#a3332d] px-3 py-1 text-[10px] font-black">DÔKAZ #{{ index + 1 }}</div>
                </div>
                <div class="p-4">
                    <h3 class="font-bold">{{ photo.title }}</h3>
                    <p class="mt-2 text-xs leading-5 text-white/50">{{ photo.description }}</p>
                </div>
            </button>
        </div>

        <div
            v-if="selected"
            class="fixed inset-0 z-[90] flex items-center justify-center bg-black/90 p-5 backdrop-blur-md"
            @click.self="selected = null"
            @keydown.esc="selected = null"
        >
            <button @click="selected = null" class="absolute top-6 right-6 rounded-lg bg-white/10 p-3">
                <X />
            </button>
            <div class="max-h-[90vh] max-w-3xl">
                <img :src="selected.src" :alt="selected.title" class="max-h-[75vh] rounded-xl object-contain" />
                <h3 class="mt-4 text-center font-serif text-2xl">{{ selected.title }}</h3>
                <p class="mt-2 text-center text-sm text-white/50">{{ selected.description }}</p>
            </div>
        </div>
    </section>
</template>
