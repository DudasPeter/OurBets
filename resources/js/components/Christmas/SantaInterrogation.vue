
<script setup>
import { Send } from 'lucide-vue-next';
import { computed, ref } from 'vue';

const emit = defineEmits(['verdict']);

const questions = [
    {
        question: 'Zúbok, v Santovej kuchyni zmizlo 27 koláčikov. Máš k tomu čo povedať?',
        answers: [
            {
                text: 'Určite ich ukradli myši! 🐭',
                score: 1,
                reaction: 'Myši? Zaujímavé. Máme však kamerový záznam, na ktorom vidno podozrivo podobnú osobu...',
            },
            {
                text: 'Boli výborné, neľutujem! 🍪',
                score: 3,
                reaction: 'Takže sa priznávaš! Musím uznať, že aspoň nestrácaš čas zbytočnými výhovorkami.',
            },
            {
                text: 'Bez právnika sa odmietam vyjadriť.',
                score: 0,
                reaction: 'Santa si zapíše: podozrivá odmieta spolupracovať. A právnika na Severnom póle nemáme.',
            },
            {
                text: 'Aké koláčiky? Ja som tu nič nevidela.',
                score: 0,
                reaction: 'Zúbok, na stole je 27 prázdnych tanierikov. Toto bude ešte dlhé vyšetrovanie.',
            },
        ],
    },
    {
        question: 'Prečo odmietaš podeliť sa o posledný kúsok koláča?',
        answers: [
            {
                text: 'Pretože posledný kúsok patrí mne! 😤',
                score: 3,
                reaction: 'Aspoň vieme, na čom sme. Santova komisia oceňuje tvoju nekompromisnú úprimnosť.',
            },
            {
                text: 'Kto prv príde, ten prv melie.',
                score: 2,
                reaction: 'Pravidlá sú pravidlá. Santa si však všimol, že ich vždy nastavuješ ty.',
            },
            {
                text: 'Ja sa rada podelím, samozrejme...',
                score: 1,
                reaction: 'Záznamy hovoria niečo iné. Máme podozrenie, že táto odpoveď nie je pravdivá.',
            },
            {
                text: 'Santa, toto vyšetrovanie sa mi prestáva páčiť.',
                score: 0,
                reaction: 'Rozumiem. Mám teda zavolať aj toho, kto si chcel zobrať tvoj koláčik?',
            },
        ],
    },
    {
        question: 'Čo urobíš, keď ti niekto začne vysvetľovať, že nemáš pravdu?',
        answers: [
            {
                text: 'Vypočujem si jeho názor a zvážim argumenty.',
                score: 1,
                reaction: 'Veľmi diplomatické. Na túto odpoveď si budeme musieť dať vypracovať znalecký posudok.',
            },
            {
                text: 'Vysvetlím mu, prečo nemá pravdu on.',
                score: 3,
                reaction: 'Presne tak, ako sme očakávali. Tvrdohlavosť potvrdená na 100 %.',
            },
            {
                text: 'Budem si stáť za svojím. Koniec diskusie!',
                score: 3,
                reaction: 'Santa práve pochopil, prečo sa s tebou nikto nechce hádať.',
            },
            {
                text: 'Radšej odídem a najem sa.',
                score: 2,
                reaction: 'Rozumné rozhodnutie. Jedlo je zjavne dôležitejšie než zbytočné diskusie.',
            },
        ],
    },
    {
        question: 'Prečo sa v Santovej dielni vyhýbaš neznámym škriatkom?',
        answers: [
            {
                text: 'Nemám rada nových ľudí. 🤨',
                score: 3,
                reaction: 'Záznam potvrdený. Noví zamestnanci musia najskôr absolvovať dôkladnú previerku.',
            },
            {
                text: 'Neznámi ľudia sú podozriví.',
                score: 3,
                reaction: 'Santa súhlasí, ale pripomína, že nie každý nový škriatok je zlodej koláčikov.',
            },
            {
                text: 'Nemám čas na zbytočné rozhovory.',
                score: 2,
                reaction: 'Rozumieme. Pracovný čas je vzácny, najmä keď treba strážiť kuchyňu.',
            },
            {
                text: 'Všetkých nových škriatkov vítam s otvorenou náručou.',
                score: 0,
                reaction: 'Santa sa pozrel do záznamov a neverí ani jednému slovu.',
            },
        ],
    },
    {
        question: 'Čo je pre teba dôležitejšie – pokoj vo vianočnej dielni alebo plný tanier jedla?',
        answers: [
            {
                text: 'Pokoj a harmónia. ❤️',
                score: 1,
                reaction: 'Krásna odpoveď. Ale prečo si pri nej tak nenápadne zakryla tanier?',
            },
            {
                text: 'Plný tanier. Bez diskusie! 🍽️',
                score: 3,
                reaction: 'Santa to tušil. Vianočná pohoda sa podľa všetkého začína pri plnom stole.',
            },
            {
                text: 'Oboje, ale jedlo musí byť moje.',
                score: 3,
                reaction: 'Prípad uzavretý. Santa nariaďuje, aby sa na Štedrý deň pripravila extra porcia pre Zúbka.',
            },
            {
                text: 'Záleží, kto sedí pri stole.',
                score: 2,
                reaction: 'Zaujímavé. Santa zaznamenáva selektívnu pohostinnosť.',
            },
        ],
    },
];

const current = ref(0);
const answers = ref([]);
const finished = ref(false);

const totalScore = computed(() =>
    answers.value.reduce((sum, item) => sum + item.score, 0)
);

const maxScore = computed(() =>
    questions.reduce((sum, item) =>
        sum + Math.max(...item.answers.map(answer => answer.score)), 0
    )
);

const currentReaction = computed(() =>
    answers.value[current.value]?.reaction ?? ''
);

function answerQuestion(option) {
    if (finished.value || answers.value[current.value]) return;

    answers.value.push(option);

    if (current.value < questions.length - 1) {
        current.value++;
    } else {
        finished.value = true;
    }
}

function finishInterview() {
    emit('verdict', totalScore.value >= 10 ? 'approve' : 'reject');
}
</script>

<template>
    <section class="mx-auto max-w-3xl overflow-hidden rounded-2xl border border-[#d6b66f]/20 bg-[#183a2a] text-white shadow-2xl">
        <!-- HLAVIČKA -->
        <div class="border-b border-white/10 bg-[#122d21] p-6 text-center">
            <div class="text-5xl">🎅</div>
            <h2 class="mt-4 font-serif text-3xl font-bold text-[#e5c27b]">
                Výsluch u Santu
            </h2>
            <p class="mt-2 text-xs text-white/50">
                Oficiálny záznam personálneho oddelenia
            </p>
        </div>

        <div class="p-6 sm:p-10">
            <!-- OTÁZKY -->
            <div v-if="!finished">
                <div class="mb-8 flex items-center justify-between">
                    <span class="text-xs font-bold text-[#e5c27b]">
                        OTÁZKA {{ current + 1 }} / {{ questions.length }}
                    </span>
                    <span class="text-xs text-white/40">
                        {{ Math.round((current / questions.length) * 100) }}% dokončené
                    </span>
                </div>

                <div class="mb-8 h-1.5 overflow-hidden rounded-full bg-black/30">
                    <div
                        class="h-full bg-[#d6b66f] transition-all duration-500"
                        :style="{ width: `${((current + 1) / questions.length) * 100}%` }"
                    />
                </div>

                <!-- SANTOVA OTÁZKA -->
                <div class="flex gap-4">
                    <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-[#b83d35] text-2xl">
                        🎅
                    </div>

                    <div class="rounded-2xl rounded-tl-none bg-white/10 p-5">
                        <p class="text-sm leading-7">
                            {{ questions[current].question }}
                        </p>
                    </div>
                </div>

                <!-- ODPOVEDE -->
                <div class="mt-8 ml-auto max-w-lg space-y-3">
                    <button
                        v-for="(option, index) in questions[current].answers"
                        :key="index"
                        @click="answerQuestion(option)"
                        class="flex w-full items-center justify-between gap-3 rounded-xl border border-white/10 bg-white/5 p-4 text-left text-sm transition hover:border-[#d6b66f]/50 hover:bg-[#d6b66f]/10"
                    >
                        <span>{{ option.text }}</span>
                        <Send :size="15" class="shrink-0 text-[#e5c27b]" />
                    </button>
                </div>
            </div>

            <!-- ZÁVER VÝSLUCHU -->
            <div v-else class="py-8 text-center">
                <div class="text-6xl">📋</div>

                <h3 class="mt-5 font-serif text-3xl font-bold text-[#e5c27b]">
                    Výsluch ukončený!
                </h3>

                <p class="mt-4 text-sm text-white/60">
                    Santova komisia zaznamenala všetky odpovede.
                </p>

                <!-- SANTOV ZÁVEREČNÝ KOMENTÁR -->
                <div class="mt-6 flex items-start gap-3 rounded-xl bg-white/10 p-5 text-left">
                    <div class="text-3xl">🎅</div>
                    <p class="text-sm leading-7 text-white/80">
                        „Musím uznať, Zúbok, že si veľmi svojská osoba.
                        Tvoje odpovede len potvrdili naše doterajšie podozrenia.
                        Najmä tie týkajúce sa koláčikov.“
                    </p>
                </div>

                <div class="mt-8 rounded-xl bg-black/20 p-5">
                    <div class="text-xs text-white/40">ZÍSKANÉ BODY</div>
                    <div class="mt-2 text-4xl font-black text-[#e5c27b]">
                        {{ totalScore }} / {{ maxScore }}
                    </div>
                    <p class="mt-2 text-xs text-white/50">
                        Výsledok výsluchu bol zaznamenaný do Santovho systému.
                    </p>
                </div>

                <button
                    @click="finishInterview"
                    class="mt-8 w-full rounded-xl bg-[#b83d35] p-4 font-bold text-white transition hover:bg-[#cf4a40]"
                >
                    🎅 VYDAŤ ROZSUDOK
                </button>
            </div>
        </div>
    </section>
</template>
