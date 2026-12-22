<script setup>
import { ref } from 'vue';

const snowflakes = Array.from({ length: 65 }, (_, i) => ({
    id: i,
    left: Math.random() * 100,
    size: Math.random() * 5 + 2,
    duration: Math.random() * 12 + 9,
    delay: Math.random() * -20,
    drift: Math.random() * 100 - 50,
    opacity: Math.random() * 0.6 + 0.2,
}));

const lights = ref(
    Array.from({ length: 24 }, (_, i) => ({
        id: i,
        color: ['red', 'green', 'gold', 'blue'][i % 4],
        delay: Math.random() * 2,
    })),
);
</script>

<template>
    <div class="christmas-atmosphere" aria-hidden="true">
        <!-- Jemné svetelné odlesky -->
        <div class="ambient-glow glow-left"></div>
        <div class="ambient-glow glow-right"></div>

        <!-- Svetelná reťaz -->
        <div class="light-string">
            <div class="wire"></div>

            <div v-for="light in lights" :key="light.id" class="light" :class="`light-${light.color}`" :style="{ animationDelay: `${light.delay}s` }">
                <span></span>
            </div>
        </div>

        <!-- Padajúci sneh -->
        <div class="snow-container">
            <span
                v-for="flake in snowflakes"
                :key="flake.id"
                class="snowflake"
                :style="{
                    left: `${flake.left}%`,
                    width: `${flake.size}px`,
                    height: `${flake.size}px`,
                    opacity: flake.opacity,
                    animationDuration: `${flake.duration}s`,
                    animationDelay: `${flake.delay}s`,
                    '--drift': `${flake.drift}px`,
                }"
            ></span>
        </div>
    </div>
</template>

<style scoped>
.christmas-atmosphere {
    position: fixed;
    inset: 0;
    z-index: 40;
    pointer-events: none;
    overflow: hidden;
}

/* Ambientné svetlo */
.ambient-glow {
    position: absolute;
    width: 420px;
    height: 420px;
    border-radius: 50%;
    filter: blur(110px);
    opacity: 0.12;
    animation: glow-pulse 8s ease-in-out infinite alternate;
}

.glow-left {
    top: 10%;
    left: -220px;
    background: #dc2626;
}

.glow-right {
    right: -220px;
    bottom: 5%;
    background: #d6a84b;
    animation-delay: 2s;
}

@keyframes glow-pulse {
    from {
        transform: scale(0.9);
        opacity: 0.08;
    }
    to {
        transform: scale(1.2);
        opacity: 0.18;
    }
}

/* Svetelná reťaz */
.light-string {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 42px;
    display: flex;
    justify-content: space-around;
    align-items: flex-start;
}

.wire {
    position: absolute;
    top: 5px;
    left: -2%;
    width: 104%;
    height: 30px;
    border-top: 2px solid rgba(40, 35, 25, 0.45);
    border-radius: 50%;
}

.light {
    position: relative;
    z-index: 1;
    width: 11px;
    height: 17px;
    margin-top: 5px;
    border-radius: 50% 50% 45% 45%;
    animation: twinkle 2s ease-in-out infinite alternate;
}

.light span {
    position: absolute;
    top: -4px;
    left: 3px;
    width: 5px;
    height: 5px;
    background: #555;
    border-radius: 2px;
}

.light-red {
    background: #ef4444;
    box-shadow:
        0 0 12px #ef4444,
        0 0 24px #ef4444;
}

.light-green {
    background: #22c55e;
    box-shadow:
        0 0 12px #22c55e,
        0 0 24px #22c55e;
}

.light-gold {
    background: #facc15;
    box-shadow:
        0 0 12px #facc15,
        0 0 24px #facc15;
}

.light-blue {
    background: #60a5fa;
    box-shadow:
        0 0 12px #60a5fa,
        0 0 24px #60a5fa;
}

@keyframes twinkle {
    from {
        opacity: 0.55;
        filter: brightness(0.8);
    }
    to {
        opacity: 1;
        filter: brightness(1.5);
    }
}

/* Sneh */
.snow-container {
    position: absolute;
    inset: 0;
}

.snowflake {
    position: absolute;
    top: -15px;
    display: block;
    background: white;
    border-radius: 50%;
    box-shadow: 0 0 6px rgba(255, 255, 255, 0.8);
    animation: snowfall linear infinite;
}

@keyframes snowfall {
    0% {
        transform: translate3d(0, -15px, 0);
    }
    50% {
        transform: translate3d(var(--drift), 50vh, 0);
    }
    100% {
        transform: translate3d(0, 105vh, 0);
    }
}

@media (max-width: 640px) {
    .ambient-glow {
        width: 260px;
        height: 260px;
        filter: blur(80px);
    }

    .light-string {
        height: 32px;
    }

    .light {
        width: 8px;
        height: 12px;
    }
}

@media (prefers-reduced-motion: reduce) {
    .snowflake,
    .light,
    .ambient-glow {
        animation: none;
    }

    .snowflake {
        display: none;
    }
}
</style>
