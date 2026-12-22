<script setup>
import { Head, Link } from '@inertiajs/vue3';
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { Gift, Snowflake, ArrowLeft, Sparkles } from 'lucide-vue-next';

const now = ref(new Date());

let timer = null;

const christmasTarget = computed(() => {
    return new Date(now.value.getFullYear(), 11, 24, 0, 0, 0);
});

const nextChristmas = computed(() => {
    const current = now.value;
    let target = christmasTarget.value;

    if (current >= target) {
        target = new Date(current.getFullYear() + 1, 11, 24, 0, 0, 0);
    }

    return target;
});

const christmasCountdown = computed(() => {
    const diff = Math.max(0, nextChristmas.value - now.value);

    return {
        days: Math.floor(diff / 86400000),
        hours: Math.floor((diff % 86400000) / 3600000),
        minutes: Math.floor((diff % 3600000) / 60000),
        seconds: Math.floor((diff % 60000) / 1000),
    };
});

const fastingStart = computed(() => {
    const current = now.value;
    let target = new Date(current.getFullYear(), 11, 23, 17, 0, 0);

    if (current >= new Date(current.getFullYear(), 11, 24, 17, 0, 0)) {
        target = new Date(current.getFullYear() + 1, 11, 23, 17, 0, 0);
    }

    return target;
});

const dinnerTarget = computed(() => {
    return new Date(fastingStart.value.getFullYear(), 11, 24, 17, 0, 0);
});
const fastingActive = computed(() => {
    return now.value >= fastingStart.value && now.value < dinnerTarget.value;
});

const fastingFinished = computed(() => {
    return now.value >= dinnerTarget.value;
});

const timeUntilFasting = computed(() => {
    const diff = Math.max(0, fastingStart.value - now.value);

    return {
        days: Math.floor(diff / 86400000),
        hours: Math.floor((diff % 86400000) / 3600000),
        minutes: Math.floor((diff % 3600000) / 60000),
        seconds: Math.floor((diff % 60000) / 1000),
    };
});

const fastingCountdown = computed(() => {
    const diff = Math.max(0, dinnerTarget.value - now.value);

    return {
        hours: Math.floor(diff / 3600000),
        minutes: Math.floor((diff % 3600000) / 60000),
        seconds: Math.floor((diff % 60000) / 1000),
    };
});

const dinnerCountdown = computed(() => {
    const diff = Math.max(0, dinnerTarget.value - now.value);

    return {
        hours: Math.floor(diff / 3600000),
        minutes: Math.floor((diff % 3600000) / 60000),
        seconds: Math.floor((diff % 60000) / 1000),
    };
});

const pad = (value) => String(value).padStart(2, '0');

const snowflakes = Array.from({ length: 35 }, (_, i) => ({
    id: i,
    left: Math.random() * 100,
    delay: Math.random() * 10,
    duration: 5 + Math.random() * 10,
}));

onMounted(() => {
    timer = setInterval(() => {
        now.value = new Date();
    }, 1000);
});

onUnmounted(() => {
    clearInterval(timer);
});
</script>
<template>
    <Head title="Odpočet do Vianoc | Operation ZÚBOK" />

    <main class="countdown-page relative flex min-h-screen items-center justify-center overflow-hidden px-4 py-16 text-white">
        <!-- Atmosférické svetlá -->
        <div class="ambient ambient-one"></div>
        <div class="ambient ambient-two"></div>

        <!-- Padajúci sneh -->
        <div class="pointer-events-none absolute inset-0 overflow-hidden">
            <span
                v-for="flake in snowflakes"
                :key="flake.id"
                class="snowflake"
                :style="{
                    left: `${flake.left}%`,
                    animationDelay: `${flake.delay}s`,
                    animationDuration: `${flake.duration}s`,
                    width: `${flake.size}px`,
                    height: `${flake.size}px`,
                    opacity: flake.opacity,
                }"
            ></span>
        </div>

        <div class="relative z-10 mx-auto w-full max-w-5xl text-center">
            <h1 class="mt-5 font-serif text-4xl leading-tight font-bold text-[#f5dfaa] sm:text-6xl lg:text-7xl">Vianoce sa blížia</h1>

            <p class="mx-auto mt-5 max-w-xl text-sm leading-7 text-white/50 sm:text-base">
                Santa už pripravuje darčeky a my odpočítavame dni do najkrajšieho obdobia roka.
            </p>

            <!-- PRVÝ ODPOČET -->
            <div class="mx-auto w-full max-w-2xl rounded-2xl border border-amber-400/20 bg-[#10251f]/90 p-5 shadow-xl sm:p-6">
                <div class="mb-4 text-center">
                    <p class="text-xs font-bold tracking-[0.25em] text-amber-400 uppercase">Odpočet číslo 01</p>

                    <h2 class="mt-2 text-xl font-bold text-white sm:text-2xl">Kedy už budú Vianoce?</h2>

                    <p class="mt-1 text-sm text-emerald-100/60">Do Štedrého dňa zostáva</p>
                </div>

                <div class="grid grid-cols-4 gap-2 sm:gap-3">
                    <div
                        v-for="item in [
                            { label: 'Dní', value: christmasCountdown.days },
                            { label: 'Hodín', value: christmasCountdown.hours },
                            { label: 'Minút', value: christmasCountdown.minutes },
                            { label: 'Sekúnd', value: christmasCountdown.seconds },
                        ]"
                        :key="item.label"
                        class="rounded-xl border border-amber-400/15 bg-black/20 px-2 py-3 text-center"
                    >
                        <div class="text-2xl font-black text-amber-300 tabular-nums sm:text-3xl">
                            {{ pad(item.value) }}
                        </div>

                        <div class="mt-1 text-[10px] tracking-wider text-emerald-100/60 uppercase sm:text-xs">
                            {{ item.label }}
                        </div>
                    </div>
                </div>
            </div>

            <!-- DRUHÝ ODPOČET -->
            <div class="mx-auto mt-5 w-full max-w-2xl rounded-2xl border border-amber-400/25 bg-gradient-to-br from-[#25351e] to-[#10251f] p-5 shadow-xl sm:p-6">
                <div class="text-center">
                    <p class="text-xs font-bold uppercase tracking-[0.25em] text-amber-400">
                        Odpočet číslo 02 • Rodinná tradícia
                    </p>

                    <div class="my-3 text-5xl">🐷</div>

                    <h2 class="text-xl font-bold text-white sm:text-2xl">
                        Operácia Zlaté prasiatko
                    </h2>

                    <p class="mx-auto mt-2 max-w-md text-sm leading-relaxed text-emerald-100/70">
                        {{ fastingActive
                        ? 'Pôst prebieha! Odolávaj pokušeniu, zlaté prasiatko je na dosah!'
                        : fastingFinished
                            ? 'Misia splnená! Pôst je za nami. Teraz už zostáva len jediná úloha – zaútočiť na štedrú večeru!'
                            : 'Legenda hovorí, že kto vydrží 24 hodín bez jedla, uvidí zlaté prasiatko. Si pripravená na výzvu?'
                        }}
                    </p>
                </div>

                <!-- COUNTDOWN 1: ZAČIATOK PÔSTU -->
                <div class="mt-6 rounded-xl border border-amber-300/20 bg-black/20 p-4">
                    <div class="mb-3 text-center">
                        <p class="text-xs font-bold uppercase tracking-wider text-amber-300">
                            🕔 Fáza 1
                        </p>

                        <h3 class="mt-1 font-bold text-white">
                            Čakanie na začiatok pôstu
                        </h3>

                        <p class="mt-1 text-xs text-emerald-100/50">
                            23. december • 17:00
                        </p>
                    </div>

                    <div v-if="!fastingActive && !fastingFinished" class="grid grid-cols-4 gap-2">
                        <div
                            v-for="item in [
                    { label: 'Dní', value: timeUntilFasting.days },
                    { label: 'Hodín', value: timeUntilFasting.hours },
                    { label: 'Minút', value: timeUntilFasting.minutes },
                    { label: 'Sekúnd', value: timeUntilFasting.seconds },
                ]"
                            :key="item.label"
                            class="rounded-lg bg-emerald-950/70 px-1 py-3 text-center"
                        >
                            <div class="text-xl font-black tabular-nums text-amber-300 sm:text-2xl">
                                {{ pad(item.value) }}
                            </div>
                            <div class="mt-1 text-[9px] uppercase text-emerald-100/60 sm:text-xs">
                                {{ item.label }}
                            </div>
                        </div>
                    </div>

                    <div v-else class="py-3 text-center">
                        <p class="text-lg font-black text-emerald-300">
                            <template v-if="fastingActive">PÔST ZAČAL! 🥦</template>
                            <template v-else>ZAČIATOK PÔSTU SPLNENÝ ✓</template>
                        </p>
                    </div>
                </div>

                <!-- COUNTDOWN 2: 24 HODÍN PÔSTU -->
                <div class="mt-3 rounded-xl border border-amber-300/20 bg-black/20 p-4">
                    <div class="mb-3 text-center">
                        <p class="text-xs font-bold uppercase tracking-wider text-amber-300">
                            🐷 Fáza 2
                        </p>

                        <h3 class="mt-1 font-bold text-white">
                            24 hodín do zlatého prasiatka
                        </h3>

                        <p class="mt-1 text-xs text-emerald-100/50">
                            Štedrá večera • 24. december • 17:00
                        </p>
                    </div>

                    <div v-if="fastingActive" class="grid grid-cols-3 gap-2">
                        <div
                            v-for="item in [
                    { label: 'Hodín', value: fastingCountdown.hours },
                    { label: 'Minút', value: fastingCountdown.minutes },
                    { label: 'Sekúnd', value: fastingCountdown.seconds },
                ]"
                            :key="item.label"
                            class="rounded-lg bg-emerald-950/70 px-1 py-3 text-center"
                        >
                            <div class="text-2xl font-black tabular-nums text-amber-300 sm:text-3xl">
                                {{ pad(item.value) }}
                            </div>
                            <div class="mt-1 text-[10px] uppercase text-emerald-100/60 sm:text-xs">
                                {{ item.label }}
                            </div>
                        </div>
                    </div>

                    <div v-else-if="fastingFinished" class="py-3 text-center">
                        <div class="text-4xl">🐷✨</div>
                        <p class="mt-2 text-lg font-black text-amber-300">
                            ZLATÉ PRASIATKO UVIDENÉ!
                        </p>
                        <p class="mt-1 text-xs text-emerald-100/60">
                            24 hodín disciplíny. Teraz si zaslúžiš štedrú večeru!
                        </p>
                    </div>

                    <div v-else class="py-3 text-center">
                        <p class="text-sm font-bold text-emerald-200">
                            Časovač čaká na začiatok pôstu...
                        </p>
                        <p class="mt-1 text-xs text-emerald-100/50">
                            Najskôr musí odbiť 23. december, 17:00.
                        </p>
                    </div>
                </div>

                <div class="mt-4 text-center text-xs text-emerald-100/50">
                    🍽️ Cieľ misie: Štedrá večera o 17:00
                </div>
            </div>            <div class="mt-12 flex items-center justify-center gap-3 text-sm text-[#e5c27b]/70">
                <Snowflake :size="17" />
                SANTOV SYSTÉM JE ONLINE
                <span class="h-2 w-2 animate-pulse rounded-full bg-emerald-400"></span>
            </div>

            <p class="mt-5 font-serif text-lg text-white/40 italic">„Najkrajšie darčeky sú chvíle strávené spolu.“</p>

            <footer class="mt-20 border-t border-white/10 pt-7 text-[10px] tracking-[0.3em] text-white/25">
                OPERATION ZÚBOK • NORTH POLE DIVISION • © SANTA CLAUS
            </footer>
        </div>
    </main>
</template>

<style scoped>
.countdown-page {
    background: radial-gradient(ellipse at 50% 30%, #24553b 0%, transparent 55%), linear-gradient(145deg, #071b13, #102c20 55%, #071810);
}

.ambient {
    position: absolute;
    width: 350px;
    height: 350px;
    border-radius: 50%;
    filter: blur(100px);
    pointer-events: none;
    opacity: 0.15;
}

.ambient-one {
    top: 5%;
    left: -150px;
    background: #d6b66f;
}

.ambient-two {
    right: -150px;
    bottom: 5%;
    background: #a3332d;
}

.snowflake {
    position: absolute;
    top: -15px;
    border-radius: 50%;
    background: white;
    animation: snow-fall linear infinite;
}

@keyframes snow-fall {
    from {
        transform: translateY(-20px) translateX(0);
    }
    to {
        transform: translateY(110vh) translateX(40px);
    }
}

.countdown-card {
    box-shadow: 0 15px 40px rgba(0, 0, 0, 0.2);
    transition:
        transform 0.3s,
        border-color 0.3s;
}

.countdown-card:hover {
    transform: translateY(-5px);
    border-color: rgba(229, 194, 123, 0.6);
}

@media (prefers-reduced-motion: reduce) {
    .snowflake {
        animation: none;
        display: none;
    }

    .countdown-card {
        transition: none;
    }
}

.dinner-card {
    box-shadow: 0 15px 50px rgba(0, 0, 0, 0.2);
}
</style>
