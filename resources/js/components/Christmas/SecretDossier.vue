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
        question: 'Kto podľa Santových záznamov najčastejšie kontroluje darčeky pred Vianocami?',
        answers: ['Santa Claus', 'Zvedavý škriatok', 'Poštový sob', 'Zúbok'],
        correct: 3,
    },
    {
        question: 'Čo sa stane, keď škriatok zje všetky pripravené koláčiky?',
        answers: ['Dostane odmenu', 'Musí napiecť nové', 'Nikto si to nevšimne', 'Santa zruší Vianoce'],
        correct: 1,
    },
    {
        question: 'Ktorý dopravný prostriedok používa Santa na rozvoz darčekov?',
        answers: ['Vianočný autobus', 'Sánky so sobmi', 'Snežný skúter', 'Vlak Severného pólu'],
        correct: 1,
    },
    {
        question: 'Čo je najdôležitejšou výbavou každého vianočného škriatka?',
        answers: ['Kladivo a skrutkovač', 'Mapa sveta', 'Vianočná nálada a zásoba koláčikov', 'Budík na skoré vstávanie'],
        correct: 2,
    },
    {
        question: 'Čo urobí Santa, keď zistí, že darček bol otvorený predčasne?',
        answers: ['Začne vyšetrovanie', 'Otvorí všetky ostatné', 'Zavolá policajného soba', 'Tvári sa, že nič nevidel'],
        correct: 0,
    },
];

const records = [
    'Ukradnuté koláčiky: 27 ks',
    'Predčasne otvorené darčeky: 4 ks',
    'Počet neposlušností: 999+',
    'Pokusy o útek: 3',
    'Dôvera Santu: prekvapivo vysoká',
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
                        Tento dokument obsahuje kompromitujúce informácie o zamestnankyni Zúbok. Prístup je povolený iba osobám s bezpečnostnou
                        previerkou.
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

                    <div class="mt-5 text-xs font-black tracking-widest text-red-200">DÔKAZY PROTI ZÚBOKU</div>
                </div>

                <div v-for="record in records" :key="record" class="border-b border-white/10 pb-3 text-sm">
                    <span class="mr-3 text-red-300">✓</span>{{ record }}
                </div>

                <p class="pt-4 text-center text-xs text-red-200 italic">„Toto sa ku Zúbok nesmie dostať!“ — Santa</p>
            </div>
        </div>
    </section>
</template>
