<script setup>
const skills = [
    { name: 'Balenie darčekov', value: 95, icon: '🎁' },
    { name: 'Vianočná nálada', value: 110, icon: '🎄' },
    { name: 'Konzumácia koláčikov', value: 100, icon: '🍪' },
    { name: 'Pracovná disciplína', value: 30, icon: '📋' },
    { name: 'Výhovorky', value: 99, icon: '🤫' },
    { name: 'Útek pred povinnosťami', value: 87, icon: '🏃' },
];
</script>

<template>
    <section class="mx-auto max-w-4xl rounded-sm bg-[#ead9b7] p-6 text-[#38291d] shadow-2xl sm:p-10">
        <div class="mb-8 border-b border-[#bca47d] pb-5">
            <div class="text-xs font-bold tracking-widest text-[#92754d]">PERSONÁLNE HODNOTENIE</div>
            <h2 class="mt-2 font-serif text-3xl font-bold text-[#8e2928]">Špeciálne schopnosti</h2>
        </div>

        <div class="space-y-8">
            <div v-for="skill in skills" :key="skill.name">
                <div class="mb-3 flex justify-between text-sm font-bold">
                    <span>{{ skill.icon }} {{ skill.name }}</span>
                    <span class="text-[#8e2928]">{{ skill.value }}/100</span>
                </div>
                <div class="h-3 overflow-hidden rounded-full bg-[#d3c09d]">
                    <div
                        class="h-full rounded-full bg-gradient-to-r from-[#9d332e] to-[#d1a64e]"
                        :style="{ width: `${Math.min(skill.value, 100)}%` }"
                    />
                </div>
            </div>
        </div>

        <div class="mt-10 border-l-4 border-[#a3332d] bg-[#dfcba7] p-5">
            <div class="font-bold text-[#8e2928]">Poznámka nadriadeného</div>
            <p class="mt-2 text-sm leading-7">Kandidátka má mimoriadny talent nájsť koláčiky aj v miestach, kde žiadne nie sú.</p>
        </div>
    </section>
</template>
