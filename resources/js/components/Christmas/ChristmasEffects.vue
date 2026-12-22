
<script setup>
const snowflakes = Array.from({ length: 45 }, (_, i) => ({
    id: i,
    left: (i * 37) % 100,
    delay: -((i * 7) % 20),
    duration: 12 + ((i * 13) % 18),
    size: 5 + ((i * 11) % 10),
    opacity: 0.3 + ((i * 17) % 60) / 100,
}));

const lights = Array.from({ length: 24 }, (_, i) => ({
    id: i,
    delay: `${(i % 6) * 0.25}s`,
}));
</script>

<template>
    <div class="christmas-effects" aria-hidden="true">
        <!-- Jemná svetelná atmosféra -->
        <div class="ambient-glow"></div>

        <!-- Svetelná reťaz -->
        <div class="christmas-lights">
            <span
                v-for="light in lights"
                :key="light.id"
                class="light-bulb"
                :style="{
                    left: `${(light.id / (lights.length - 1)) * 100}%`,
                    animationDelay: light.delay,
                }"
            ></span>
        </div>

        <!-- Padajúci sneh -->
        <div class="snow-layer">
            <span
                v-for="flake in snowflakes"
                :key="flake.id"
                class="snowflake"
                :style="{
                    left: `${flake.left}%`,
                    animationDelay: `${flake.delay}s`,
                    animationDuration: `${flake.duration}s`,
                    fontSize: `${flake.size}px`,
                    opacity: flake.opacity,
                }"
            >❄</span>
        </div>
    </div>
</template>

<style scoped>
.christmas-effects {
    position: fixed;
    inset: 0;
    z-index: 40;
    pointer-events: none;
    overflow: hidden;
}

.ambient-glow {
    position: absolute;
    inset: 0;
    background:
        radial-gradient(ellipse at 10% 10%, rgba(255, 190, 90, .10), transparent 35%),
        radial-gradient(ellipse at 90% 80%, rgba(30, 150, 100, .08), transparent 40%);
}

.snow-layer {
    position: absolute;
    inset: 0;
    overflow: hidden;
}

.snowflake {
    position: absolute;
    top: -30px;
    color: #fff;
    text-shadow: 0 0 8px rgba(255,255,255,.8);
    animation: snowfall linear infinite;
    user-select: none;
}

@keyframes snowfall {
    0% {
        transform: translate3d(0, -30px, 0) rotate(0deg);
    }
    50% {
        transform: translate3d(35px, 50vh, 0) rotate(180deg);
    }
    100% {
        transform: translate3d(-20px, 105vh, 0) rotate(360deg);
    }
}

/* Svetelná reťaz */
.christmas-lights {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 38px;
    border-top: 2px solid rgba(255,255,255,.25);
    filter: drop-shadow(0 2px 5px rgba(0,0,0,.2));
}

.christmas-lights::before {
    content: "";
    position: absolute;
    top: -2px;
    left: 0;
    width: 100%;
    height: 28px;
    border-bottom: 2px solid rgba(255,255,255,.25);
    border-radius: 0 0 50% 50%;
}

.light-bulb {
    position: absolute;
    top: 5px;
    width: 10px;
    height: 15px;
    border-radius: 50% 50% 45% 45%;
    background: #ff4545;
    box-shadow: 0 0 10px currentColor, 0 0 20px currentColor;
    animation: twinkle 1.8s ease-in-out infinite alternate;
}

.light-bulb:nth-child(4n + 1) {
    background: #ff5252;
    color: #ff5252;
}

.light-bulb:nth-child(4n + 2) {
    background: #4ade80;
    color: #4ade80;
}

.light-bulb:nth-child(4n + 3) {
    background: #facc15;
    color: #facc15;
}

.light-bulb:nth-child(4n) {
    background: #60a5fa;
    color: #60a5fa;
}

@keyframes twinkle {
    from {
        opacity: .55;
        transform: scale(.85);
    }
    to {
        opacity: 1;
        transform: scale(1.15);
    }
}

@media (prefers-reduced-motion: reduce) {
    .snowflake,
    .light-bulb {
        animation: none;
    }
}
</style>
