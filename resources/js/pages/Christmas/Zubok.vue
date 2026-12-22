<script setup>
import { ref, computed } from 'vue';
import { Head } from '@inertiajs/vue3';

const activeTab = ref('profile');
const dossierUnlocked = ref(false);
const voted = ref(false);
const santaDecision = ref(null);

const elf = {
    name: 'Zúbok',
    nickname: 'Vianočný chaos',
    position: 'Hlavná pomocníčka Santu',
    experience: '100+ sezón',
    photo: '/images/zubok_elf_claude.jpg',
};

const navigation = [
    { id: 'profile', label: 'Osobný spis', icon: '👤' },
    { id: 'skills', label: 'Schopnosti', icon: '⭐' },
    { id: 'incidents', label: 'Priestupky', icon: '🚨' },
    { id: 'decision', label: 'Verdikt Santu', icon: '🎅' },
];

const incidents = [
    {
        icon: '🍪',
        title: 'Krádež koláčikov',
        description: 'Zo skladu zmizlo 27 kusov. Zúbok bola videná v okolí.',
        severity: 'critical',
        severityLabel: 'Kritické',
    },
    {
        icon: '🎁',
        title: 'Predčasné otváranie darčekov',
        description: 'Štyri darčeky boli otvorené ešte pred Vianocami.',
        severity: 'high',
        severityLabel: 'Vážne',
    },
    {
        icon: '🏃',
        title: 'Pokus o útek z dielne',
        description: 'Tvrdila, že ide iba na krátku prestávku.',
        severity: 'medium',
        severityLabel: 'Podozrivé',
    },
    {
        icon: '🎅',
        title: 'Odvrávanie nadriadenému',
        description: 'Santa dostal odpoveď, ktorú radšej nechceme citovať.',
        severity: 'high',
        severityLabel: 'Opakované',
    },
];

const skills = [
    { name: 'Balenie darčekov', level: 95, icon: '🎁' },
    { name: 'Šírenie vianočnej nálady', level: 110, icon: '🎄' },
    { name: 'Konzumácia koláčikov', level: 100, icon: '🍪' },
    { name: 'Dodržiavanie disciplíny', level: 30, icon: '📋' },
    { name: 'Vymýšľanie výhovoriek', level: 99, icon: '🤫' },
    { name: 'Útek pred povinnosťami', level: 87, icon: '🏃' },
];

const decisionText = computed(() => {
    if (!santaDecision.value) return null;

    return santaDecision.value === 'approve'
        ? 'Zúbok zostáva v Santovej dielni! Vianoce sú zachránené.'
        : 'Zúbok musí absolvovať mimoriadne školenie poslušnosti!';
});

function castVote(decision) {
    if (voted.value) return;

    santaDecision.value = decision;
    voted.value = true;
}

function unlockDossier() {
    dossierUnlocked.value = true;
}
</script>

<template>
    <Head title="Santova databáza | Zúbok" />

    <div class="min-h-screen bg-[#10291e] text-[#f5eddb] selection:bg-rose-500 selection:text-white">
        <!-- BACKGROUND DECORATION -->
        <div class="pointer-events-none fixed inset-0 overflow-hidden">
            <div class="absolute -top-40 -left-40 h-96 w-96 rounded-full bg-emerald-500/10 blur-[120px]"></div>
            <div class="absolute top-1/3 -right-40 h-96 w-96 rounded-full bg-red-500/10 blur-[120px]"></div>
        </div>

        <!-- HEADER -->
        <header class="relative border-b border-white/10 bg-[#10291e]/90 backdrop-blur-xl">
            <div class="mx-auto flex max-w-7xl items-center justify-between px-5 py-5">
                <a href="#" class="flex items-center gap-3">
                    <div class="flex h-11 w-11 items-center justify-center rounded-xl bg-[#b83d35] text-2xl shadow-lg shadow-red-950/30">🎅</div>

                    <div>
                        <div class="text-sm font-black tracking-[0.18em] text-[#e7c77f]">SANTOVA DATABÁZA</div>
                        <div class="text-[10px] tracking-wider text-emerald-100/50">PERSONÁLNE ODDELENIE</div>
                    </div>
                </a>

                <div
                    class="hidden items-center gap-2 rounded-full border border-emerald-400/20 bg-emerald-400/10 px-4 py-2 text-xs font-medium text-emerald-300 sm:flex"
                >
                    <span class="h-2 w-2 animate-pulse rounded-full bg-emerald-400"></span>
                    Severný pól · Online
                </div>

                <div class="text-right">
                    <div class="text-xs font-bold text-[#e7c77f]">SPIS № 1225-Z</div>
                    <div class="text-[10px] text-white/40">DÔVERNÉ</div>
                </div>
            </div>
        </header>

        <!-- HERO -->
        <section class="relative mx-auto max-w-7xl px-5 pt-16 pb-12 text-center sm:pt-24">
            <div
                class="mb-6 inline-flex items-center gap-2 rounded-full border border-[#d6b66f]/30 bg-[#d6b66f]/10 px-4 py-2 text-[10px] font-bold tracking-[0.2em] text-[#e7c77f]"
            >
                ✦ PRÍSNE TAJNÉ · LEN PRE SANTU ✦
            </div>

            <h1 class="font-serif text-4xl leading-tight font-bold sm:text-6xl lg:text-7xl">
                Vianočná
                <span class="block text-[#e7c77f]">personálna karta</span>
            </h1>

            <p class="mx-auto mt-6 max-w-xl text-sm leading-7 text-emerald-100/60 sm:text-base">
                Oficiálna evidencia zamestnancov Santovej dielne. Niektoré záznamy mali zostať navždy utajené...
            </p>

            <div class="mt-8 flex justify-center">
                <div class="-rotate-3 border-2 border-[#c79d55] px-5 py-2 text-xs font-black tracking-[0.2em] text-[#e7c77f]">🎄 SANTA APPROVED</div>
            </div>
        </section>

        <!-- MAIN CONTENT -->
        <main class="relative mx-auto max-w-7xl px-5 pb-24">
            <!-- NAVIGATION -->
            <nav class="mb-10 flex flex-wrap justify-center gap-2">
                <button
                    v-for="item in navigation"
                    :key="item.id"
                    @click="activeTab = item.id"
                    class="rounded-xl border px-4 py-3 text-xs font-bold transition-all duration-200 sm:px-6 sm:text-sm"
                    :class="
                        activeTab === item.id
                            ? 'border-[#d6b66f] bg-[#b83d35] text-white shadow-lg shadow-red-950/30'
                            : 'border-white/10 bg-white/5 text-white/60 hover:border-white/30 hover:bg-white/10'
                    "
                >
                    <span class="mr-2">{{ item.icon }}</span>
                    {{ item.label }}
                </button>
            </nav>

            <!-- PROFILE -->
            <section v-if="activeTab === 'profile'" class="grid items-start gap-8 lg:grid-cols-[0.85fr_1.15fr]">
                <!-- PORTRAIT -->
                <div class="rotate-[-1deg] rounded-sm bg-[#eddfc2] p-3 text-[#38291d] shadow-2xl">
                    <div class="relative aspect-[4/5] overflow-hidden bg-[#294632]">
                        <img :src="elf.photo" :alt="elf.name" class="h-full w-full object-cover" />

                        <div class="absolute top-6 right-[-28px] rotate-12 bg-[#b83d35] px-10 py-2 text-xs font-black text-white shadow-xl">
                            ELFKA ROKA
                        </div>
                    </div>

                    <div class="px-4 py-6 text-center">
                        <h2 class="font-serif text-4xl font-bold">{{ elf.name }} ♡</h2>
                        <p class="mt-2 text-sm text-[#80664a] italic">„{{ 'Trochu chaosu, veľa Vianoc!' }}“</p>
                    </div>

                    <div class="flex justify-between border-t border-[#cdbd9f] px-2 py-3 text-[10px] font-bold text-[#80664a]">
                        <span>📍 Santova dielňa</span>
                        <span>🎄 Zamestnaná</span>
                    </div>
                </div>

                <!-- PERSONNEL DOSSIER -->
                <div class="relative overflow-hidden rounded-sm bg-[#ead9b7] p-6 text-[#38291d] shadow-2xl sm:p-9">
                    <div class="absolute top-0 right-0 h-20 w-20 bg-[#d4c09a]/50" style="clip-path: polygon(0 0, 100% 100%, 100% 0)"></div>

                    <div class="flex items-center justify-between border-b border-[#bca47d] pb-4">
                        <span class="text-[10px] font-black tracking-[0.2em] text-[#92754d]"> PERSONÁLNY SPIS </span>
                        <span class="text-xs font-bold text-[#92754d]">№ 1225-Z</span>
                    </div>

                    <h2 class="mt-7 font-serif text-3xl font-bold text-[#8e2928] sm:text-4xl">Pracovný profil</h2>

                    <div class="mt-3 h-0.5 w-20 bg-[#a43c35]"></div>

                    <div class="mt-6 space-y-0">
                        <div
                            v-for="(value, label) in {
                                Meno: elf.name,
                                Prezývka: elf.nickname,
                                Pozícia: elf.position,
                                Prax: elf.experience,
                                Dochádzka: 'Podľa nálady ☺',
                                Disciplína: '3/10',
                                'Vzťah ku koláčikom': 'Kritický problém 🍪',
                            }"
                            :key="label"
                            class="grid grid-cols-[125px_1fr] gap-3 border-b border-dashed border-[#c9b58e] py-4 text-sm sm:grid-cols-[170px_1fr]"
                        >
                            <span class="font-bold text-[#8e2928]">{{ label }}</span>
                            <span class="font-semibold">{{ value }}</span>
                        </div>
                    </div>

                    <div class="mt-8 flex items-center justify-between gap-4">
                        <div>
                            <div class="text-[10px] font-bold tracking-wider text-[#92754d] uppercase">Celkové hodnotenie</div>
                            <div class="mt-1 text-3xl tracking-widest text-[#bc8b35]">★★★★★</div>
                        </div>

                        <div
                            class="flex h-24 w-24 rotate-[-12deg] items-center justify-center rounded-full border-[4px] border-double border-[#a3332d] text-center text-[10px] leading-4 font-black text-[#a3332d]"
                        >
                            SCHVÁLENÉ<br />SANTOM ✓
                        </div>
                    </div>

                    <div class="mt-7 border-t border-[#bca47d] pt-5 text-right">
                        <div class="text-xs text-[#92754d]">S pozdravom,</div>
                        <div class="font-serif text-3xl text-[#8e2928] italic">Santa Claus ♡</div>
                    </div>
                </div>
            </section>

            <!-- SKILLS -->
            <section v-if="activeTab === 'skills'" class="mx-auto max-w-4xl rounded-sm bg-[#ead9b7] p-6 text-[#38291d] shadow-2xl sm:p-10">
                <div class="mb-8 border-b border-[#bca47d] pb-5">
                    <div class="text-xs font-bold tracking-widest text-[#92754d]">PERSONÁLNE HODNOTENIE</div>
                    <h2 class="mt-2 font-serif text-3xl font-bold text-[#8e2928]">Špeciálne schopnosti</h2>
                </div>

                <div class="space-y-7">
                    <div v-for="skill in skills" :key="skill.name">
                        <div class="mb-2 flex items-center justify-between gap-3">
                            <span class="text-sm font-bold"> {{ skill.icon }} {{ skill.name }} </span>
                            <span class="font-black text-[#8e2928]"> {{ skill.level }}/100 </span>
                        </div>

                        <div class="h-3 overflow-hidden rounded-full bg-[#d3c09d]">
                            <div
                                class="h-full rounded-full bg-gradient-to-r from-[#9d332e] to-[#d1a64e] transition-all duration-1000"
                                :style="{ width: Math.min(skill.level, 100) + '%' }"
                            ></div>
                        </div>
                    </div>
                </div>

                <div class="mt-10 border-l-4 border-[#a3332d] bg-[#dfcba7] p-5">
                    <div class="font-bold text-[#8e2928]">Poznámka nadriadeného:</div>
                    <p class="mt-2 text-sm leading-7 italic">Kandidátka má mimoriadny talent nájsť koláčiky aj v miestach, kde žiadne nie sú.</p>
                </div>
            </section>

            <!-- INCIDENTS -->
            <section v-if="activeTab === 'incidents'" class="mx-auto max-w-4xl rounded-sm bg-[#ead9b7] p-6 text-[#38291d] shadow-2xl sm:p-10">
                <div class="mb-8 border-b border-[#bca47d] pb-5">
                    <div class="text-xs font-bold tracking-widest text-[#92754d]">DÔVERNÝ REGISTER</div>
                    <h2 class="mt-2 font-serif text-3xl font-bold text-[#8e2928]">Vianočné priestupky</h2>
                </div>

                <div class="space-y-4">
                    <article
                        v-for="(incident, index) in incidents"
                        :key="incident.title"
                        class="flex gap-4 border-b border-dashed border-[#c9b58e] pb-5"
                    >
                        <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-[#dfcba7] text-2xl">
                            {{ incident.icon }}
                        </div>

                        <div class="min-w-0 flex-1">
                            <div class="flex flex-wrap items-center gap-2">
                                <h3 class="font-bold text-[#8e2928]">
                                    {{ incident.title }}
                                </h3>
                                <span
                                    class="rounded-full px-2 py-1 text-[9px] font-black uppercase"
                                    :class="{
                                        'bg-red-200 text-red-800': incident.severity === 'critical',
                                        'bg-orange-200 text-orange-800': incident.severity === 'high',
                                        'bg-yellow-200 text-yellow-800': incident.severity === 'medium',
                                    }"
                                >
                                    {{ incident.severityLabel }}
                                </span>
                            </div>

                            <p class="mt-2 text-xs leading-6 text-[#725d43]">
                                {{ incident.description }}
                            </p>

                            <div class="mt-2 text-[10px] font-bold text-[#a38a65]">DÔKAZ č. {{ index + 1 }}</div>
                        </div>
                    </article>
                </div>

                <div class="mt-8 rounded-lg bg-[#a3332d] p-5 text-sm font-bold text-white">
                    ⚠️ UPOZORNENIE: Zamestnankyňa je naďalej pod dohľadom Santu.
                </div>
            </section>

            <!-- SANTA DECISION -->
            <section v-if="activeTab === 'decision'" class="mx-auto max-w-3xl">
                <div class="rounded-sm bg-[#ead9b7] p-8 text-center text-[#38291d] shadow-2xl sm:p-12">
                    <div class="text-6xl">🎅</div>

                    <div class="mt-5 text-xs font-black tracking-[0.2em] text-[#92754d]">SANTOVO NAJVYŠŠIE ROZHODNUTIE</div>

                    <h2 class="mt-4 font-serif text-3xl font-bold text-[#8e2928] sm:text-4xl">Zaslúži si Zúbok darčeky?</h2>

                    <p class="mx-auto mt-5 max-w-lg text-sm leading-7 text-[#725d43]">
                        Po dôkladnom preskúmaní všetkých priestupkov a pracovných výsledkov musí byť prijaté konečné rozhodnutie.
                    </p>

                    <div class="my-8 rounded-xl border border-[#c9b58e] bg-[#dfcba7] p-5">
                        <div class="text-xs font-bold text-[#92754d]">ODPORÚČANIE PERSONÁLNEHO ODDELENIA</div>
                        <div class="mt-2 text-xl font-black text-[#8e2928]">DOSTALA DRUHÚ ŠANCU ❤️</div>
                    </div>

                    <div v-if="!voted" class="space-y-4">
                        <button
                            @click="castVote('approve')"
                            class="w-full rounded-xl bg-[#23613d] px-6 py-5 font-bold text-white shadow-lg transition hover:-translate-y-1 hover:bg-[#2b7549]"
                        >
                            🎁 ÁNO! Zúbok si zaslúži darčeky!
                        </button>

                        <button
                            @click="castVote('reject')"
                            class="w-full rounded-xl bg-[#a3332d] px-6 py-5 font-bold text-white shadow-lg transition hover:-translate-y-1 hover:bg-[#bd4037]"
                        >
                            📋 NIE! Najskôr musí poslúchať!
                        </button>
                    </div>

                    <div v-else class="rounded-xl border-2 border-[#a3332d] bg-[#f1e3c8] p-6">
                        <div class="text-4xl">🎄</div>
                        <h3 class="mt-3 font-serif text-2xl font-bold text-[#8e2928]">Rozhodnutie bolo prijaté!</h3>
                        <p class="mt-3 text-sm leading-7">
                            {{ decisionText }}
                        </p>
                        <div class="mt-5 font-serif text-xl text-[#8e2928] italic">— Santa Claus</div>
                    </div>
                </div>
            </section>

            <!-- SECRET SECTION -->
            <section class="mt-12">
                <div class="overflow-hidden rounded-xl border border-red-400/20 bg-[#762d2d]">
                    <div class="flex items-center justify-between gap-3 border-b border-white/10 p-5">
                        <div>
                            <div class="text-[10px] font-black tracking-[0.2em] text-red-200">TOP SECRET</div>
                            <h3 class="mt-1 font-serif text-xl font-bold">Tajné personálne záznamy</h3>
                        </div>
                        <div class="text-3xl">🔒</div>
                    </div>

                    <div class="p-6 text-center sm:p-8">
                        <template v-if="!dossierUnlocked">
                            <div class="mb-4 text-4xl">🕵️</div>
                            <p class="mx-auto max-w-md text-sm leading-6 text-red-100/70">
                                Tento dokument obsahuje kompromitujúce informácie o zamestnankyni Zúbok. Prístup má iba oprávnený personál.
                            </p>

                            <button
                                @click="unlockDossier"
                                class="mt-6 rounded-lg border border-red-200/30 bg-red-950/40 px-6 py-3 text-xs font-black tracking-wider transition hover:bg-red-950"
                            >
                                🔓 ODOMKNÚŤ TAJNÝ SPIS
                            </button>
                        </template>

                        <div v-else class="space-y-4 text-left">
                            <div class="text-center text-xs font-black tracking-widest text-red-200">DÔKAZY PROTI ZÚBOKU</div>

                            <div
                                v-for="record in [
                                    'Ukradnuté koláčiky: 27 ks',
                                    'Predčasne otvorené darčeky: 4 ks',
                                    'Počet neposlušností: 999+',
                                    'Pokusy o útek: 3',
                                    'Dôvera Santu: prekvapivo vysoká',
                                ]"
                                :key="record"
                                class="flex items-center gap-3 border-b border-white/10 pb-3 text-sm"
                            >
                                <span class="text-red-300">✓</span>
                                {{ record }}
                            </div>

                            <p class="pt-3 text-center text-xs text-red-200 italic">„Toto sa ku Zúbok nesmie dostať!“ — Santa</p>
                        </div>
                    </div>
                </div>
            </section>

            <!-- FOOTER -->
            <footer class="mt-16 border-t border-white/10 pt-8 text-center">
                <div class="font-bold tracking-[0.2em] text-[#e7c77f]">🎅 SANTOVA DIELŇA</div>
                <p class="mt-3 text-xs text-white/40">Severný pól · Oddelenie ľudských zdrojov</p>
                <p class="mt-2 text-[10px] text-white/25">Tento dokument je prísne tajný. Zúbok ho nesmie vidieť. © 2026</p>
            </footer>
        </main>
    </div>
</template>
