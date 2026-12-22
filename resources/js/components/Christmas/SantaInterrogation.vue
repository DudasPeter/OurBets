<script setup>
import { Send } from 'lucide-vue-next';
import { computed, ref } from 'vue';

const emit = defineEmits(['verdict']);

const questions = [
    {
        question: 'Zúbok, kto zjedol 27 koláčikov zo skladu?',
        answers: [
            { text: 'Určite myši! 🐭', score: 1 },
            { text: 'Nemám právnika, nebudem odpovedať.', score: 0 },
            { text: 'Boli výborné, neľutujem! 🍪', score: 3 },
        ],
    },
    {
        question: 'Prečo boli darčeky otvorené pred Vianocami?',
        answers: [
            { text: 'Kontrola kvality! 🎁', score: 3 },
            { text: 'Chcela som len skontrolovať obsah.', score: 2 },
            { text: 'Neviem, kto ich otvoril.', score: 0 },
        ],
    },
    {
        question: 'Sľubuješ, že budeš poslúchať Santu?',
        answers: [
            { text: 'Áno, sľubujem! ❤️', score: 3 },
            { text: 'Budem sa snažiť...', score: 2 },
            { text: 'To záleží od odmeny. 😎', score: 1 },
        ],
    },
];

const current = ref(0);
const answers = ref([]);
const finished = ref(false);

const totalScore = computed(() => answers.value.reduce((sum, item) => sum + item.score, 0));

function answerQuestion(option) {
    answers.value.push(option);
    if (current.value < questions.length - 1) {
        current.value++;
    } else {
        finished.value = true;
    }
}

function finishInterview() {
    emit('verdict', totalScore.value >= 6 ? 'approve' : 'reject');
}
</script>

<template>
    <section class="mx-auto max-w-3xl overflow-hidden rounded-2xl border border-[#d6b66f]/20 bg-[#183a2a] shadow-2xl">
        <div class="border-b border-white/10 bg-[#122d21] p-6 text-center">
            <div class="text-5xl">🎅</div>
            <h2 class="mt-4 font-serif text-3xl font-bold text-[#e5c27b]">Výsluch u Santu</h2>
            <p class="mt-2 text-xs text-white/50">Oficiálny záznam personálneho oddelenia</p>
        </div>

        <div class="p-6 sm:p-10">
            <div v-if="!finished">
                <div class="mb-8 flex items-center justify-between">
                    <span class="text-xs font-bold text-[#e5c27b]"> OTÁZKA {{ current + 1 }} / {{ questions.length }} </span>
                    <span class="text-xs text-white/40"> {{ Math.round((current / questions.length) * 100) }}% dokončené </span>
                </div>

                <div class="mb-8 h-1.5 overflow-hidden rounded-full bg-black/30">
                    <div class="h-full bg-[#d6b66f] transition-all duration-500" :style="{ width: `${((current + 1) / questions.length) * 100}%` }" />
                </div>

                <div class="flex gap-4">
                    <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-[#b83d35] text-2xl">🎅</div>
                    <div class="rounded-2xl rounded-tl-none bg-white/10 p-5">
                        <p class="text-sm leading-7">
                            {{ questions[current].question }}
                        </p>
                    </div>
                </div>

                <div class="mt-8 ml-auto max-w-lg space-y-3">
                    <button
                        v-for="(option, index) in questions[current].answers"
                        :key="index"
                        @click="answerQuestion(option)"
                        class="flex w-full items-center justify-between rounded-xl border border-white/10 bg-white/5 p-4 text-left text-sm transition hover:border-[#d6b66f]/50 hover:bg-[#d6b66f]/10"
                    >
                        {{ option.text }}
                        <Send :size="15" class="text-[#e5c27b]" />
                    </button>
                </div>
            </div>

            <div v-else class="py-8 text-center">
                <div class="text-6xl">📋</div>
                <h3 class="mt-5 font-serif text-3xl font-bold text-[#e5c27b]">Výsluch ukončený!</h3>
                <p class="mt-4 text-sm text-white/60">Santova komisia zaznamenala všetky odpovede.</p>

                <div class="mt-8 rounded-xl bg-black/20 p-5">
                    <div class="text-xs text-white/40">ZÍSKANÉ BODY</div>
                    <div class="mt-2 text-4xl font-black text-[#e5c27b]">{{ totalScore }} / 9</div>
                </div>

                <button @click="finishInterview" class="mt-8 w-full rounded-xl bg-[#b83d35] p-4 font-bold text-white transition hover:bg-[#cf4a40]">
                    🎅 VYDAŤ ROZSUDOK
                </button>
            </div>
        </div>
    </section>
</template>
