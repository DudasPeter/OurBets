<script setup>
import { Award, Gift } from 'lucide-vue-next';
import { computed } from 'vue';

const props = defineProps({
    verdict: {
        type: String,
        default: null,
    },
});

const emit = defineEmits(['open-gift', 'go-to-interrogation']);

const approved = computed(() => props.verdict === 'approve');
</script>

<template>
    <section class="mx-auto max-w-3xl overflow-hidden rounded-2xl border border-[#d6b66f]/30 bg-[#183a2a] text-center shadow-2xl">
        <div class="bg-[#122d21] p-8">
            <div class="mx-auto flex h-20 w-20 items-center justify-center rounded-full border border-[#d6b66f]/30 bg-[#d6b66f]/10">
                <Award :size="40" class="text-[#e5c27b]" />
            </div>

            <div class="mt-6 text-xs font-bold tracking-[.2em] text-[#e5c27b]">SANTOVO NAJVYŠŠIE ROZHODNUTIE</div>

            <h2 class="mt-4 font-serif text-3xl font-bold sm:text-4xl">
                {{ verdict ? 'Verdikt bol vydaný!' : 'Zúbok čaká na rozsudok' }}
            </h2>
        </div>

        <div class="p-8 sm:p-12">
            <template v-if="verdict">
                <div class="text-7xl">
                    {{ approved ? '🎄' : '📋' }}
                </div>

                <h3 class="mt-6 font-serif text-3xl font-bold" :class="approved ? 'text-emerald-300' : 'text-rose-300'">
                    {{ approved ? 'PREPUSTENÁ NA SLOBODU!' : 'POVINNÉ ŠKOLENIE!' }}
                </h3>

                <p class="mx-auto mt-5 max-w-lg text-sm leading-7 text-white/65">
                    {{
                        approved
                            ? 'Zúbok dostáva oficiálne povolenie pokračovať vo vianočných prípravách. Santa jej odpúšťa všetky priestupky. Aspoň do ďalších Vianoc.'
                            : 'Zúbok musí absolvovať špeciálne školenie poslušnosti. Santa však verí, že sa ešte môže polepšiť.'
                    }}
                </p>

                <div class="my-8 rounded-xl border border-[#d6b66f]/20 bg-black/20 p-6">
                    <div class="text-xs font-bold tracking-widest text-[#e5c27b]">PODPÍSANÉ A SCHVÁLENÉ</div>
                    <div class="mt-3 font-serif text-3xl text-[#e5c27b] italic">Santa Claus</div>
                    <div class="mt-1 text-xs text-white/40">Najvyšší veliteľ Severného pólu</div>
                </div>

                <button
                    @click="emit('open-gift')"
                    class="inline-flex items-center justify-center gap-3 rounded-xl bg-[#b83d35] px-8 py-4 font-bold text-white shadow-lg transition hover:-translate-y-1 hover:bg-[#cf4a40]"
                >
                    <Gift :size="20" />
                    OTVORIŤ VIANOČNÉ PREKVAPENIE
                </button>
            </template>

            <template v-else>
                <p class="text-sm leading-7 text-white/60">Pred vydaním rozsudku musí byť ukončený výsluch a preskúmané všetky dôkazy.</p>
                <div class="mt-6 text-5xl">🔒</div>
                <button
                    @click="emit('go-to-interrogation')"
                    class="mt-8 inline-flex items-center gap-3 rounded-xl bg-[#b83d35] px-7 py-3.5 font-bold text-white shadow-lg transition duration-300 hover:scale-105 hover:bg-[#cc4940]"
                >
                    <span>🔍</span>
                    PREJSŤ NA VÝSLUCH
                </button>
            </template>
        </div>
    </section>
</template>
