```vue
<script setup>
import { Gift, Heart, X } from 'lucide-vue-next';
import { ref } from 'vue';

defineEmits(['close']);

const giftOpened = ref(false);
const showConfetti = ref(false);

const confettiPieces = Array.from({ length: 200 }, (_, i) => ({
    id: i,
    left: Math.random() * 100,
    delay: Math.random() * 0.8,
    duration: 2.5 + Math.random() * 2,
    rotation: Math.random() * 720 - 360,
    drift: Math.random() * 300 - 150,
    color: ['#dc2626', '#fbbf24', '#16a34a', '#f9a8d4', '#60a5fa', '#fef3c7'][i % 6],
    size: 5 + Math.random() * 7,
}));

const soundEnabled = ref(true);

let confettiTimeout;

function openGift() {
    giftOpened.value = true;
    showConfetti.value = true;

    playWhistle();

    clearTimeout(confettiTimeout);

    confettiTimeout = setTimeout(() => {
        showConfetti.value = false;
    }, 5000);
}

function playWhistle() {
    if (!soundEnabled.value) return;

    const AudioContext = window.AudioContext || window.webkitAudioContext;
    if (!AudioContext) return;

    const audio = new AudioContext();
    const now = audio.currentTime;

    audio.resume();

    const notes = {
        C4: 261.63,
        D4: 293.66,
        E4: 329.63,
        F4: 349.23,
        G4: 392.0,
        A4: 440.0,
    };

    // Melódia Jingle Bells
    const melody = [
        ['E4', 1],
        ['E4', 1],
        ['E4', 2],
        ['E4', 1],
        ['E4', 1],
        ['E4', 2],
        ['E4', 1],
        ['G4', 1],
        ['C4', 1.5],
        ['D4', 0.5],
        ['E4', 3],

        ['F4', 1],
        ['F4', 1],
        ['F4', 1.5],
        ['F4', 0.5],
        ['F4', 1],
        ['E4', 1],
        ['E4', 1],
        ['E4', 0.5],
        ['E4', 0.5],
        ['E4', 1],
        ['D4', 1],
        ['D4', 1],
        ['E4', 1],
        ['D4', 2],
        ['G4', 2],
    ];

    const beat = 0.22;
    let position = 0;

    melody.forEach(([note, length]) => {
        const start = now + position;
        const duration = length * beat;

        // Hlavná melódia
        const oscillator = audio.createOscillator();
        const gain = audio.createGain();

        oscillator.type = 'triangle';
        oscillator.frequency.value = notes[note];

        gain.gain.setValueAtTime(0.001, start);
        gain.gain.linearRampToValueAtTime(0.13, start + 0.025);
        gain.gain.exponentialRampToValueAtTime(0.001, start + duration * 0.9);

        oscillator.connect(gain);
        gain.connect(audio.destination);

        oscillator.start(start);
        oscillator.stop(start + duration);

        // Jemná rolnička nad každým tónom
        const bell = audio.createOscillator();
        const bellGain = audio.createGain();

        bell.type = 'sine';
        bell.frequency.value = notes[note] * 2.5;

        bellGain.gain.setValueAtTime(0.001, start);
        bellGain.gain.linearRampToValueAtTime(0.045, start + 0.02);
        bellGain.gain.exponentialRampToValueAtTime(0.001, start + 0.35);

        bell.connect(bellGain);
        bellGain.connect(audio.destination);

        bell.start(start);
        bell.stop(start + 0.4);

        position += duration;
    });

    setTimeout(
        () => {
            audio.close();
        },
        (position + 1) * 1000,
    );
}
</script>

<template>
    <TransitionGroup v-if="showConfetti" name="confetti" tag="div" class="confetti-container">
        <span
            v-for="piece in confettiPieces"
            :key="piece.id"
            class="confetti-piece"
            :style="{
                left: `${piece.left}%`,
                backgroundColor: piece.color,
                width: `${piece.size}px`,
                height: `${piece.size * 1.5}px`,
                '--delay': `${piece.delay}s`,
                '--duration': `${piece.duration}s`,
                '--rotation': `${piece.rotation}deg`,
                '--drift': `${piece.drift}px`,
            }"
        />
    </TransitionGroup>

    <div class="fixed inset-0 z-[100] flex items-center justify-center overflow-y-auto bg-black/80 p-4 backdrop-blur-md">
        <div
            class="relative my-auto max-h-[90vh] w-full max-w-lg overflow-y-auto rounded-2xl border border-[#d6b66f]/30 bg-[#183a2a] p-8 text-center shadow-2xl"
        >
            <button
                @click="$emit('close')"
                class="fixed top-5 right-5 z-[110] rounded-lg border border-white/10 bg-[#183a2a] p-3 text-white/70 shadow-xl transition hover:bg-[#b83d35] hover:text-white"
                aria-label="Zavrieť"
            >
                <X :size="22" />
            </button>

            <div v-if="!giftOpened">
                <div class="animate-bounce py-8 text-8xl">🎁</div>

                <h2 class="font-serif text-3xl font-bold text-[#e5c27b]">Špeciálny darček pre Zúbok</h2>

                <p class="mt-5 text-sm leading-7 text-white/60">Santa pripravil ešte jednu poslednú vec. Ale táto je iba pre teba.</p>

                <button
                    @click="openGift"
                    class="mt-8 inline-flex items-center gap-3 rounded-xl bg-[#b83d35] px-8 py-4 font-bold text-white transition hover:scale-105"
                >
                    <Gift :size="20" />
                    ROZBALIŤ DARČEK
                </button>
            </div>

            <div v-else class="w-full py-8">
                <div class="text-7xl">❤️</div>

                <h2 class="mt-6 font-serif text-3xl font-bold text-[#e5c27b]">Veselé Vianoce, Zúbok!</h2>

                <p class="mt-6 text-sm leading-8 text-white/75">
                    Aj keď niekedy narobíš viac chaosu než všetci škriatkovia dohromady, Vianoce by bez teba neboli také krásne.
                </p>

                <div class="mx-auto mt-6 w-full max-w-[260px] overflow-hidden rounded-xl border border-[#d6b66f]/30 bg-black/20 p-2">
                    <img
                        src="/images/christmas/zubok_love.jpg"
                        alt="Vianočná fotografia našej rodiny"
                        class="max-h-36 w-full rounded-lg object-cover sm:max-h-44"
                    />
                </div>

                <div class="mt-8 rounded-xl border border-[#d6b66f]/20 bg-black/20 p-6">
                    <Heart class="mx-auto text-rose-400" :size="30" fill="currentColor" />
                    <p class="mt-4 font-serif text-xl text-[#e5c27b] italic">Máme ťa radi!</p>
                </div>

                <p class="mt-6 text-xs text-white/40">S láskou, tvoja rodina 🎄</p>
            </div>
        </div>
    </div>
</template>

<style scoped>
.confetti-container {
    position: fixed;
    inset: 0;
    z-index: 9999;
    pointer-events: none;
    overflow: hidden;
}

.confetti-piece {
    position: absolute;
    top: -20px;
    opacity: 0;
    border-radius: 2px;
    animation: confetti-fall var(--duration) ease-in var(--delay) forwards;
}

@keyframes confetti-fall {
    0% {
        transform: translate3d(0, -20px, 0) rotate(0deg);
        opacity: 1;
    }

    25% {
        opacity: 1;
    }

    100% {
        transform: translate3d(var(--drift), 105vh, 0) rotate(var(--rotation));
        opacity: 0;
    }
}

@media (prefers-reduced-motion: reduce) {
    .confetti-piece {
        animation: none;
        display: none;
    }
}
</style>
```
