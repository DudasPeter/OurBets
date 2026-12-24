<script setup>
import { FileWarning, LockKeyhole, Unlock, ShieldCheck, CheckCircle2, XCircle, RotateCcw, ArrowRight } from 'lucide-vue-next';
import { ref, computed } from 'vue';

const unlocked = ref(false);
const accessGranted = ref(false);

const currentQuestion = ref(0);
const selectedAnswer = ref(null);
const answerChecked = ref(false);
const score = ref(0);
const finished = ref(false);

const emit = defineEmits(['unlocked']);

const questions = [
    {
        question: 'Čo sa stane, keď niekto požiada Zúbok, aby sa podelila o svoje jedlo?',
        answers: [
            'Bez váhania sa rozdelí.',
            'Ponúkne mu posledný kúsok.',
            'Začne sa tváriť, že nepočula.',
            'Považuje to za osobný útok na svoje zásoby.',
        ],
        correct: 3,
    },
    {
        question: 'Aký je najlepší spôsob, ako presvedčiť Zúbok, že nemá pravdu?',
        answers: [
            'Pokojne jej vysvetliť argumenty.',
            'Ukázať jej dôkazy.',
            'Počkať, kým sama zmení názor.',
            'Pripraviť sa na dlhé vyšetrovanie, pretože Zúbok sa nevzdáva.',
        ],
        correct: 3,
    },
    {
        question: 'Čo robí Zúbok, keď dostane dôležitú úlohu?',
        answers: [
            'Urobí ju, keď bude čas.',
            'Zabudne na ňu.',
            'Splní ju dôsledne a podľa vlastných pravidiel.',
            'Deleguje ju na prvého okoloidúceho.',
        ],
        correct: 2,
    },
    {
        question: 'Čo je najväčšou hrozbou pre cudzieho človeka, ktorý sa pokúsi nadviazať kontakt so Zúbkom?',
        answers: [
            'Dostane vrúcne objatie.',
            'Bude pozvaný na večeru.',
            'Zúbok ho podrobí dôkladnej bezpečnostnej kontrole.(Pravdepodobne neprejde)',
            'Okamžite mu zverí všetky svoje tajomstvá.',
        ],
        correct: 2,
    },
    {
        question: 'Ktorá situácia predstavuje najvyšší stupeň ohrozenia v Santovej dielni?',
        answers: [
            'Zmizne jeden darček.',
            'Soby sa zatúlajú.',
            'Niekto sa pokúsi zjesť Zúbkove koláčiky.',
            'Cudzí škriatok zje Zúbkove koláčiky a ešte jej povie, že má pravdu.',
        ],
        correct: 3,
    },
];
const records = [
    'Ochrana potravinových zásob: MAXIMÁLNA',
    'Ochota deliť sa o jedlo: KRITICKY NÍZKA',
    'Miera tvrdohlavosti: 999+',
    'Dôslednosť pri plnení vlastných pravidiel: 100 %',
    'Dôvera voči cudzím osobám: PRÍSNE OBMEDZENÁ',
    'Odporúčanie Santu: NIKDY NEBRAŤ JEJ JEDLO',
];
const question = computed(() => questions[currentQuestion.value]);
const passed = computed(() => score.value >= 4);

function selectAnswer(index) {
    if (answerChecked.value) return;
    selectedAnswer.value = index;
}

function confirmAnswer() {
    if (selectedAnswer.value === null || answerChecked.value) return;

    answerChecked.value = true;

    if (selectedAnswer.value === question.value.correct) {
        score.value++;
    }
}

function nextQuestion() {
    if (currentQuestion.value < questions.length - 1) {
        currentQuestion.value++;
        selectedAnswer.value = null;
        answerChecked.value = false;
        return;
    }

    finished.value = true;
}

function grantAccess() {
    accessGranted.value = true;
}

function revealDossier() {
    unlocked.value = true;
    emit('unlocked');
}

function restartQuiz() {
    currentQuestion.value = 0;
    selectedAnswer.value = null;
    answerChecked.value = false;
    score.value = 0;
    finished.value = false;
    accessGranted.value = false;
}
</script>

<template>
    <section class="overflow-hidden rounded-2xl border border-red-400/20 bg-[#762d2d] text-white shadow-2xl">
        <!-- HLAVIČKA -->
        <div class="flex items-center justify-between border-b border-white/10 p-5">
            <div>
                <div class="text-[10px] font-black tracking-[.2em] text-red-200">TOP SECRET</div>
                <h3 class="mt-1 font-serif text-xl font-bold">Tajné personálne záznamy</h3>
            </div>

            <LockKeyhole v-if="!unlocked" :size="28" />
            <Unlock v-else :size="28" />
        </div>

        <div class="p-6 text-center sm:p-8">
            <!-- ZAMKNUTÝ SPIS -->
            <template v-if="!unlocked">
                <!-- ÚVOD -->
                <template v-if="!finished && !accessGranted && currentQuestion === 0 && selectedAnswer === null && !answerChecked">
                    <FileWarning class="mx-auto text-red-200" :size="42" />

                    <p class="mx-auto mt-4 max-w-md text-sm leading-6 text-red-100/70">
                        Tento dokument obsahuje prísne tajné informácie o zamestnankyni Zúbok. Evidované sú opakované incidenty s potravinovými
                        zásobami, nekompromisný prístup k vlastným rozhodnutiam a podozrivo nízka dôvera voči cudzím osobám. Prístup je povolený iba
                        po úspešnej bezpečnostnej previerke.
                    </p>

                    <div class="mx-auto mt-6 max-w-sm rounded-xl border border-red-200/20 bg-red-950/30 p-4">
                        <div class="text-xs font-black tracking-widest text-red-200">BEZPEČNOSTNÁ PREVIERKA</div>
                        <div class="mt-3 text-3xl">🔐</div>
                        <p class="mt-2 text-xs text-red-100/60">5 otázok · Potrebné 4 správne odpovede</p>
                    </div>

                    <button
                        @click="selectedAnswer = -1"
                        class="mt-6 rounded-lg border border-red-200/30 bg-red-950/40 px-6 py-3 text-xs font-black tracking-wider transition hover:bg-red-950"
                    >
                        🔓 SPUSTIŤ BEZPEČNOSTNÝ KVÍZ
                    </button>
                </template>

                <!-- KVÍZ -->
                <template v-else-if="!finished && !accessGranted">
                    <div class="flex items-center justify-between text-xs font-black tracking-widest text-red-200">
                        <span>BEZPEČNOSTNÝ KVÍZ</span>
                        <span>{{ currentQuestion + 1 }} / {{ questions.length }}</span>
                    </div>

                    <div class="mt-3 flex gap-1.5">
                        <div
                            v-for="(_, index) in questions"
                            :key="index"
                            class="h-1.5 flex-1 rounded-full transition"
                            :class="index <= currentQuestion ? 'bg-[#e5c27b]' : 'bg-red-950/50'"
                        />
                    </div>

                    <h4 class="mt-8 font-serif text-xl leading-relaxed font-bold">
                        {{ question.question }}
                    </h4>

                    <div class="mt-6 space-y-3 text-left">
                        <button
                            v-for="(answer, index) in question.answers"
                            :key="index"
                            @click="selectAnswer(index)"
                            :disabled="answerChecked"
                            class="flex w-full items-center gap-3 rounded-xl border p-4 text-sm transition"
                            :class="[
                                answerChecked && index === selectedAnswer
                                    ? selectedAnswer === question.correct
                                        ? 'border-emerald-400 bg-emerald-950/40 text-emerald-200'
                                        : 'border-amber-400 bg-amber-500/20 text-amber-100 shadow-[0_0_15px_rgba(245,158,11,0.15)]'
                                    : selectedAnswer === index
                                      ? 'border-[#e5c27b] bg-[#e5c27b]/10 text-white'
                                      : 'border-white/10 bg-red-950/20 text-red-100/80 hover:border-red-200/40 hover:bg-red-950/40',
                            ]"
                        >
                            <span class="flex h-7 w-7 shrink-0 items-center justify-center rounded-full border border-current text-xs font-bold">
                                {{ String.fromCharCode(65 + index) }}
                            </span>

                            <span class="flex-1">{{ answer }}</span>

                            <CheckCircle2
                                v-if="answerChecked && index === selectedAnswer && selectedAnswer === question.correct"
                                :size="19"
                                class="text-emerald-300"
                            />
                            <XCircle v-else-if="answerChecked && index === selectedAnswer" :size="19" class="text-amber-300" />
                        </button>
                    </div>

                    <div v-if="answerChecked" class="mt-5 text-sm font-bold">
                        <span v-if="selectedAnswer === question.correct" class="text-emerald-300"> ✓ Správna odpoveď! Santa je spokojný. </span>
                        <span v-else class="text-amber-300"> ✕ Nesprávna odpoveď! Skús sa viac sústrediť, Zúbok... </span>
                    </div>

                    <button
                        v-if="!answerChecked"
                        @click="confirmAnswer"
                        :disabled="selectedAnswer === null || selectedAnswer === -1"
                        class="mt-7 inline-flex items-center gap-2 rounded-xl bg-[#e5c27b] px-7 py-3.5 text-xs font-black tracking-wider text-[#3d241d] transition hover:scale-105 disabled:cursor-not-allowed disabled:opacity-40"
                    >
                        POTVRDIŤ ODPOVEĎ
                        <ArrowRight :size="16" />
                    </button>

                    <button
                        v-else
                        @click="nextQuestion"
                        class="mt-7 inline-flex items-center gap-2 rounded-xl bg-[#e5c27b] px-7 py-3.5 text-xs font-black tracking-wider text-[#3d241d] transition hover:scale-105"
                    >
                        {{ currentQuestion === questions.length - 1 ? 'VYHODNOTIŤ KVÍZ' : 'ĎALŠIA OTÁZKA' }}
                        <ArrowRight :size="16" />
                    </button>
                </template>

                <!-- NEÚSPEŠNÝ KVÍZ -->
                <template v-else-if="finished && !passed">
                    <div class="text-6xl">🚨</div>

                    <h4 class="mt-5 font-serif text-2xl font-bold text-red-100">PRÍSTUP ZAMIETNUTÝ!</h4>

                    <p class="mt-4 text-sm leading-7 text-red-100/70">
                        Bezpečnostná previerka nebola úspešná. Santa zatiaľ odmieta sprístupniť tajné záznamy.
                    </p>

                    <div class="mt-6 rounded-xl border border-red-200/20 bg-red-950/30 p-5">
                        <div class="text-xs tracking-widest text-red-200">TVOJE SKÓRE</div>
                        <div class="mt-2 font-serif text-4xl font-bold">{{ score }} / 5</div>
                        <p class="mt-2 text-xs text-red-100/60">Potrebné minimálne 4 správne odpovede.</p>
                    </div>

                    <button
                        @click="restartQuiz"
                        class="mt-6 inline-flex items-center gap-2 rounded-xl bg-[#e5c27b] px-7 py-3.5 text-xs font-black tracking-wider text-[#3d241d] transition hover:scale-105"
                    >
                        <RotateCcw :size="16" />
                        SKÚSIŤ ZNOVA
                    </button>
                </template>

                <!-- ÚSPEŠNÝ KVÍZ -->
                <template v-else-if="finished && passed && !accessGranted">
                    <ShieldCheck class="mx-auto text-emerald-300" :size="54" />

                    <div class="mt-5 text-xs font-black tracking-[.2em] text-emerald-300">BEZPEČNOSTNÁ PREVIERKA ÚSPEŠNÁ</div>

                    <h4 class="mt-4 font-serif text-3xl font-bold text-[#e5c27b]">ACCESS GRANTED</h4>

                    <p class="mt-4 text-sm leading-7 text-red-100/70">Santa uznáva tvoje schopnosti. Prístup k tajnému spisu bol schválený!</p>

                    <div
                        class="mx-auto mt-6 inline-block rotate-[-6deg] rounded-lg border-4 border-emerald-400 px-5 py-3 text-xl font-black tracking-widest text-emerald-300"
                    >
                        APPROVED
                    </div>

                    <div class="mt-5 text-xs text-red-100/60">DOSIAHNUTÉ SKÓRE: {{ score }} / 5</div>

                    <button
                        @click="grantAccess"
                        class="mt-7 inline-flex items-center gap-2 rounded-xl bg-[#e5c27b] px-7 py-4 text-xs font-black tracking-wider text-[#3d241d] shadow-lg transition hover:scale-105"
                    >
                        <Unlock :size="17" />
                        OTVORIŤ TAJNÝ SPIS
                    </button>
                </template>

                <!-- FINÁLNE ODOMKNUTIE -->
                <template v-else-if="accessGranted">
                    <ShieldCheck class="mx-auto text-emerald-300" :size="54" />
                    <h4 class="mt-5 font-serif text-2xl font-bold text-[#e5c27b]">IDENTITA OVERENÁ</h4>
                    <p class="mt-3 text-sm text-red-100/70">Pripravujem tajné záznamy...</p>
                    <button
                        @click="revealDossier"
                        class="mt-6 rounded-xl bg-[#e5c27b] px-7 py-3.5 text-xs font-black tracking-wider text-[#3d241d] transition hover:scale-105"
                    >
                        ZOBRAZIŤ ZÁZNAMY
                    </button>
                </template>
            </template>

            <!-- ODOMKNUTÝ SPIS -->
            <div v-else class="space-y-4 text-left">
                <div class="mb-6 text-center">
                    <div
                        class="inline-flex items-center gap-2 rounded-full border border-emerald-300/30 bg-emerald-950/30 px-4 py-2 text-xs font-black tracking-widest text-emerald-300"
                    >
                        <Unlock :size="14" />
                        ACCESS GRANTED
                    </div>

                    <div class="mt-5 text-xs font-black tracking-widest text-red-200">DÔKAZY PROTI ZÚBKU</div>
                </div>

                <div v-for="record in records" :key="record" class="border-b border-white/10 pb-3 text-sm">
                    <span class="mr-3 text-red-300">✓</span>{{ record }}
                </div>

                <p class="pt-4 text-center text-xs text-red-200 italic">„Toto sa ku Zúbku nesmie dostať!“ — Santa</p>
            </div>
        </div>
    </section>
</template>
