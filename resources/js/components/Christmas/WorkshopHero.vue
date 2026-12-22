<script setup>
import { LockKeyhole, Radio, Snowflake } from 'lucide-vue-next';
</script>

<template>
    <header class="relative min-h-[480px] overflow-hidden border-b border-[#d6b66f]/20">
        <!-- Background -->
        <div
            class="absolute inset-0 bg-cover bg-center"
            style="background-image: linear-gradient(180deg, rgba(10, 30, 21, 0.45), #10251c 100%), url('/images/christmas/workshop.jpg')"
        />

        <div class="absolute inset-0 bg-gradient-to-r from-[#10251c]/80 via-transparent to-[#10251c]/50" />

        <!-- Header navigation -->
        <div class="relative z-10 mx-auto flex max-w-7xl items-center justify-between px-5 py-6">
            <div class="flex items-center gap-3">
                <div class="flex h-11 w-11 items-center justify-center rounded-xl border border-[#d6b66f]/30 bg-[#d6b66f]/10 text-2xl">🎅</div>
                <div>
                    <div class="text-xs font-black tracking-[.2em] text-[#e5c27b]">SANTOVA DIELŇA</div>
                    <div class="text-[10px] text-white/50">North Pole Headquarters</div>
                </div>
            </div>

            <div
                class="hidden items-center gap-2 rounded-full border border-emerald-400/20 bg-emerald-400/10 px-4 py-2 text-xs text-emerald-300 sm:flex"
            >
                <Radio :size="14" class="animate-pulse" />
                SYSTEM ONLINE
            </div>
        </div>

        <!-- Hero content -->
        <div class="relative z-10 mx-auto max-w-7xl px-5 pt-16 pb-20 sm:pt-20">
            <div class="max-w-2xl">
                <div
                    class="mb-6 inline-flex items-center gap-2 rounded-full border border-[#e5c27b]/30 bg-black/20 px-4 py-2 text-[10px] font-bold tracking-[.2em] text-[#e5c27b] backdrop-blur-md"
                >
                    <LockKeyhole :size="13" />
                    INTERNÝ PERSONÁLNY SYSTÉM
                </div>

                <h1 class="font-serif text-5xl leading-tight font-bold sm:text-7xl">
                    Vitaj v
                    <span class="block text-[#e5c27b]"> Santovej dielni. </span>
                </h1>

                <p class="mt-6 max-w-lg text-sm leading-7 text-white/70 sm:text-base">
                    Miesto, kde vznikajú vianočné zázraky, darčeky a občas aj poriadny chaos. Práve otvárame personálny spis jednej veľmi špeciálnej
                    zamestnankyne.
                </p>

                <div class="mt-9 flex flex-wrap items-center gap-3">
                    <div class="rounded-xl border border-white/10 bg-white/10 px-5 py-3 backdrop-blur-md">
                        <div class="text-[9px] font-bold tracking-widest text-white/40">AKTUÁLNA ZAMESTNANKYŇA</div>
                        <div class="mt-1 text-lg font-bold text-[#e5c27b]">ZÚBOK 🎄</div>
                    </div>

                    <div class="rounded-xl border border-white/10 bg-white/10 px-5 py-3 backdrop-blur-md">
                        <div class="text-[9px] font-bold tracking-widest text-white/40">STATUS</div>
                        <div class="mt-1 flex items-center gap-2 text-sm font-bold text-emerald-300">
                            <span class="h-2 w-2 rounded-full bg-emerald-400" />
                            Pod dohľadom
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <Snowflake class="absolute top-1/4 right-[12%] text-white/20" :size="28" />
        <Snowflake class="absolute top-1/2 right-[35%] text-white/10" :size="18" />

        <div class="absolute right-0 bottom-0 left-0 h-20 bg-gradient-to-t from-[#10251c] to-transparent" />
    </header>
</template>
