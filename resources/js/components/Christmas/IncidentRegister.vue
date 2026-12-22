<script setup>
import { AlertTriangle } from 'lucide-vue-next';

const incidents = [
    {
        icon: '🍪',
        title: 'Krádež koláčikov',
        description: 'Zo skladu zmizlo 27 kusov. Zúbok bola videná v okolí.',
        level: 'Kritické',
        color: 'bg-red-200 text-red-800',
    },
    {
        icon: '🎁',
        title: 'Predčasné otváranie darčekov',
        description: 'Štyri darčeky boli otvorené pred Vianocami.',
        level: 'Vážne',
        color: 'bg-orange-200 text-orange-800',
    },
    {
        icon: '🏃',
        title: 'Pokus o útek z dielne',
        description: 'Tvrdila, že ide iba na krátku prestávku.',
        level: 'Podozrivé',
        color: 'bg-yellow-200 text-yellow-800',
    },
    {
        icon: '🎅',
        title: 'Odvrávanie Santovi',
        description: 'Nadriadený dostal odpoveď, ktorú radšej nechceme citovať.',
        level: 'Opakované',
        color: 'bg-red-200 text-red-800',
    },
];
</script>

<template>
    <section class="mx-auto max-w-4xl rounded-sm bg-[#ead9b7] p-6 text-[#38291d] shadow-2xl sm:p-10">
        <h2 class="mb-8 border-b border-[#bca47d] pb-5 font-serif text-3xl font-bold text-[#8e2928]">🚨 Register priestupkov</h2>

        <div class="space-y-6">
            <article v-for="(item, index) in incidents" :key="item.title" class="flex gap-4 border-b border-dashed border-[#c9b58e] pb-6">
                <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-[#dfcba7] text-2xl">
                    {{ item.icon }}
                </div>

                <div class="min-w-0 flex-1">
                    <div class="flex flex-wrap items-center gap-2">
                        <h3 class="font-bold text-[#8e2928]">{{ item.title }}</h3>
                        <span class="rounded-full px-2 py-1 text-[9px] font-black" :class="item.color">
                            {{ item.level }}
                        </span>
                    </div>
                    <p class="mt-2 text-xs leading-6 text-[#725d43]">{{ item.description }}</p>
                    <div class="mt-2 text-[10px] font-bold text-[#a38a65]">DÔKAZ č. {{ index + 1 }}</div>
                </div>
            </article>
        </div>

        <div class="mt-8 rounded-lg bg-[#a3332d] p-5 text-sm font-bold text-white">
            <AlertTriangle class="mr-2 inline" :size="18" />
            Zamestnankyňa je naďalej pod dohľadom Santu.
        </div>
    </section>
</template>
