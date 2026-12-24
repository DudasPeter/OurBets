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
    {
        icon: '🍽️',
        title: 'Neoprávnená indukcia hladu',
        description: 'Obeť tvrdí, že vôbec nebola hladná. Podozrivá tvrdila opak.',
        level: 'Psychologická anomália',
        color: 'bg-purple-200 text-purple-800',
        code: 'INC-005',
        details: true,
    },
];
</script>

<template>
    <section class="mx-auto max-w-4xl rounded-sm bg-[#ead9b7] p-6 text-[#38291d] shadow-2xl sm:p-10">
        <div class="mb-8 border-b border-[#bca47d] pb-5">
            <div class="text-xs font-bold tracking-widest text-[#92754d]">SANTA SECURITY DEPARTMENT</div>
            <h2 class="mt-2 font-serif text-3xl font-bold text-[#8e2928]">🚨 Register priestupkov</h2>
            <p class="mt-2 text-xs text-[#806b4e]">Evidencia zaznamenaných incidentov zamestnankyne Zúbok.</p>
        </div>

        <div class="space-y-6">
            <article v-for="(item, index) in incidents" :key="item.title" class="border-b border-dashed border-[#c9b58e] pb-6 last:border-0">
                <div class="flex gap-4">
                    <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-[#dfcba7] text-2xl">
                        {{ item.icon }}
                    </div>

                    <div class="min-w-0 flex-1">
                        <div class="flex flex-wrap items-center gap-2">
                            <h3 class="font-bold text-[#8e2928]">
                                {{ item.title }}
                            </h3>

                            <span class="rounded-full px-2 py-1 text-[9px] font-black" :class="item.color">
                                {{ item.level }}
                            </span>
                        </div>

                        <p class="mt-2 text-xs leading-6 text-[#725d43]">
                            {{ item.description }}
                        </p>

                        <div class="mt-2 text-[10px] font-bold text-[#a38a65]">
                            {{ item.code || `DÔKAZ č. ${index + 1}` }}
                        </div>
                    </div>
                </div>

                <!-- Detail piateho incidentu -->
                <div v-if="item.details" class="mt-5 ml-0 border border-[#bca47d] bg-[#dfcba7] p-5 sm:ml-16">
                    <div class="mb-4 flex items-center justify-between gap-2">
                        <div class="text-[10px] font-black tracking-widest text-[#8e2928]">PREPIS VÝPOVEDE</div>
                        <div class="text-[9px] font-bold text-[#92754d]">DÔVERNÉ</div>
                    </div>

                    <div class="space-y-4">
                        <div class="flex gap-3 text-sm">
                            <span class="shrink-0 font-black text-[#8e2928]"> ZÚBOK: </span>
                            <span class="italic"> „Poď sa najesť.“ </span>
                        </div>

                        <div class="flex gap-3 text-sm">
                            <span class="shrink-0 font-black text-[#92754d]"> OBEŤ: </span>
                            <span class="italic"> „Ale ja nie som hladný.“ </span>
                        </div>

                        <div class="flex gap-3 text-sm">
                            <span class="shrink-0 font-black text-[#8e2928]"> ZÚBOK: </span>
                            <span class="font-bold italic"> „Ale si.“ </span>
                        </div>

                        <div class="mt-5 border-t border-[#bca47d] pt-4">
                            <div class="text-[10px] font-black tracking-widest text-[#8e2928]">ZÁZNAM VYŠETROVATEĽA SANTU</div>
                            <p class="mt-2 text-xs leading-6 text-[#725d43]">
                                Obeť bola presvedčená, že je hladná. Podozrivá dosiahla svoj cieľ. V čase uzavretia prípadu sa obeť nachádzala v
                                blízkosti jedálenského stola.
                            </p>
                        </div>

                        <div class="border-l-4 border-[#a3332d] bg-[#ead9b7] p-3">
                            <p class="text-xs leading-6 font-bold text-[#8e2928]">
                                ZÁVER: Schopnosť „Aura hladu“ potvrdená. Odpor voči subjektu sa neodporúča.
                            </p>
                        </div>
                    </div>
                </div>
            </article>
        </div>

        <div class="mt-8 rounded-lg bg-[#a3332d] p-5 text-sm font-bold text-white">
            <AlertTriangle class="mr-2 inline" :size="18" />
            Zamestnankyňa je naďalej pod dohľadom Santu.
        </div>
    </section>
</template>
