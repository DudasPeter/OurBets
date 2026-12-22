<script setup>
import { ShieldCheck, Star } from 'lucide-vue-next';

const details = [
    ['Meno', 'Zúbok'],
    ['Pracovná pozícia', 'Hlavná pomocníčka Santu'],
    ['Pracovné skúsenosti', '100+ vianočných sezón'],
    ['Dochádzka', 'Podľa nálady'],
    ['Disciplína', '3/10'],
    ['Vzťah ku koláčikom', 'Kritický problém 🍪'],
];
</script>

<template>
    <div class="grid items-start gap-8 lg:grid-cols-[.8fr_1.2fr]">
        <div class="rotate-[-1deg] rounded-sm bg-[#eddfc2] p-3 text-[#38291d] shadow-2xl">
            <div class="relative aspect-[4/5] overflow-hidden bg-[#294632]">
                <img src="/images/christmas/zubok_elf_claude.jpg" alt="Zúbok ako vianočný škriatok" class="h-full w-full object-cover" />
                <div class="absolute top-7 right-[-25px] rotate-12 bg-[#b83d35] px-10 py-2 text-xs font-black text-white">ELFKA ROKA</div>
            </div>

            <div class="py-6 text-center">
                <h2 class="font-serif text-4xl font-bold">Zúbok ♡</h2>
                <p class="mt-2 text-sm text-[#80664a] italic">„Trochu chaosu, veľa Vianoc!“</p>
            </div>

            <div class="border-t border-[#cdbd9f] py-3 text-center text-xs">📍 Santova dielňa · Severný pól</div>
        </div>

        <div class="rounded-sm bg-[#ead9b7] p-6 text-[#38291d] shadow-2xl sm:p-9">
            <div class="flex items-center justify-between border-b border-[#bca47d] pb-4">
                <span class="text-[10px] font-black tracking-[.2em] text-[#92754d]"> PERSONÁLNY SPIS </span>
                <span class="text-xs font-bold text-[#92754d]">№ 1225-Z</span>
            </div>

            <h2 class="mt-7 font-serif text-3xl font-bold text-[#8e2928]">Pracovný profil</h2>

            <div class="my-4 h-0.5 w-20 bg-[#a43c35]" />

            <div class="divide-y divide-dashed divide-[#c9b58e]">
                <div v-for="[label, value] in details" :key="label" class="grid grid-cols-[125px_1fr] gap-3 py-4 text-sm sm:grid-cols-[170px_1fr]">
                    <span class="font-bold text-[#8e2928]">{{ label }}</span>
                    <span class="font-semibold">{{ value }}</span>
                </div>
            </div>

            <div class="mt-8 flex items-center justify-between">
                <div>
                    <div class="text-[10px] font-bold text-[#92754d]">HODNOTENIE SANTU</div>
                    <div class="mt-2 flex gap-1 text-2xl text-[#bc8b35]">
                        <Star v-for="i in 5" :key="i" :size="22" fill="currentColor" />
                    </div>
                </div>

                <div
                    class="flex h-20 w-20 rotate-[-12deg] items-center justify-center rounded-full border-4 border-double border-[#a3332d] text-center text-[9px] font-black text-[#a3332d]"
                >
                    <ShieldCheck :size="20" />
                    SCHVÁLENÉ
                </div>
            </div>

            <div class="mt-8 border-t border-[#bca47d] pt-5 text-right">
                <div class="text-xs text-[#92754d]">S pozdravom,</div>
                <div class="font-serif text-3xl text-[#8e2928] italic">Santa Claus ♡</div>
            </div>
        </div>
    </div>
</template>
