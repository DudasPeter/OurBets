<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import { Snowflake, LockKeyhole, RadioTower, ShieldCheck } from 'lucide-vue-next';

const emit = defineEmits(['complete']);

const phase = ref('approval');
const progress = ref(0);
const currentMessage = ref('Čaká sa na rozhodnutie Santa Clausa...');
const showStamp = ref(false);

const bootTasks = ref([
    {
        name: 'Inicializácia Santovho systému',
        detail: 'Spúšťam hlavné bezpečnostné protokoly.',
        status: 'pending',
    },
    {
        name: 'Pripojenie k severnému pólu',
        detail: 'Nadväzujem spojenie so Santovou dielňou.',
        status: 'pending',
    },
    {
        name: 'Overenie identity subjektu',
        detail: 'Kontrolujem identitu škriatka Zúbok.',
        status: 'pending',
    },
    {
        name: 'Načítanie personálnej databázy',
        detail: 'Vyhľadávam záznamy v Santovom registri.',
        status: 'pending',
    },
    {
        name: 'Analýza zoznamu priestupkov',
        detail: 'Kontrolujem evidované vianočné incidenty.',
        status: 'pending',
    },
    {
        name: 'Odomknutie tajného spisu',
        detail: 'Pripravujem dôverné dokumenty subjektu.',
        status: 'pending',
    },
    {
        name: 'Príprava vianočnej dielne',
        detail: 'Aktivujem svetielka a vianočnú atmosféru.',
        status: 'pending',
    },
]);

let timers = [];
let bootInterval = null;

onMounted(() => {
    // FÁZA 1: Santa schvaľuje prístup
    timers.push(
        setTimeout(() => {
            showStamp.value = true;
        }, 500),
    );

    // FÁZA 2: Schválenie a spustenie systému
    timers.push(
        setTimeout(() => {
            phase.value = 'loading';
            showStamp.value = false;
            currentMessage.value = 'Prístup schválený. Spúšťam systém...';
        }, 3000),
    );

    // FÁZA 3: Postupné načítavanie úloh
    timers.push(
        setTimeout(() => {
            let index = -1;

            bootInterval = setInterval(() => {
                index++;

                if (index >= bootTasks.value.length) {
                    clearInterval(bootInterval);
                    bootInterval = null;

                    bootTasks.value.forEach((task) => {
                        task.status = 'done';
                    });

                    progress.value = 100;
                    currentMessage.value = 'Všetky systémy sú pripravené!';
                    phase.value = 'complete';

                    timers.push(
                        setTimeout(() => {
                            emit('complete');
                        }, 1300),
                    );

                    return;
                }

                bootTasks.value.forEach((task, i) => {
                    task.status = i < index ? 'done' : i === index ? 'running' : 'pending';
                });

                progress.value = Math.round(((index + 1) / bootTasks.value.length) * 100);

                currentMessage.value = bootTasks.value[index].name;
            }, 1450);
        }, 3500),
    );
});

onUnmounted(() => {
    timers.forEach((timer) => clearTimeout(timer));

    if (bootInterval) {
        clearInterval(bootInterval);
    }
});
</script>

<template>
    <Transition name="intro">
        <div v-if="!finished || progress >= 100" class="intro-screen">
            <div class="intro-snow">
                <Snowflake
                    v-for="i in 12"
                    :key="i"
                    :style="{
                        left: `${(i * 17) % 100}%`,
                        animationDelay: `${i * -0.8}s`,
                    }"
                />
            </div>

            <div class="intro-card">
                <!-- FÁZA 1: SANTA SCHVAĽUJE -->
                <template v-if="phase === 'approval'">
                    <div class="stamp-scene">
                        <div class="stamp-top">
                            <ShieldCheck :size="35" />
                            <span>OFFICIAL NORTH POLE SECURITY</span>
                        </div>

                        <div v-if="showStamp" class="classified-stamp">
                            <span>SANTA CLAUS AUTHORITY</span>
                            <strong>APPROVED</strong>
                            <span>SUBJECT: ZÚBOK</span>
                        </div>

                        <div class="access-granted">
                            <ShieldCheck :size="25" />
                            <div>
                                <strong>ACCESS GRANTED</strong>
                                <span>SANTA HAS APPROVED YOUR ACCESS</span>
                            </div>
                        </div>

                        <p class="stamp-footer">AUTHORIZED BY SANTA CLAUS · NORTH POLE</p>
                    </div>
                </template>

                <!-- FÁZA 2: SANTOV SYSTÉM -->

                <!-- FÁZA 2: SANTOV SYSTÉM -->
                <template v-else>
                    <div class="boot-header">
                        <div class="logo-icon small-logo">
                            <Snowflake :size="30" />
                        </div>

                        <div class="status">
                            <span class="status-dot"></span>
                            SANTA CLAUS NETWORK · SECURE CONNECTION
                        </div>

                        <h1>
                            SANTOVA
                            <span>DIELŇA</span>
                        </h1>

                        <p class="subtitle">
                            {{ phase === 'complete' ? 'Všetky systémy sú pripravené' : 'Inicializácia tajného systému' }}
                        </p>
                    </div>

                    <div class="boot-status">
                        <div class="connection-icon">
                            <ShieldCheck v-if="phase === 'complete'" :size="21" />
                            <RadioTower v-else :size="21" />
                        </div>

                        <span>{{ currentMessage }}</span>
                    </div>

                    <div class="progress-info">
                        <span>SYSTEM BOOT SEQUENCE</span>
                        <span>{{ progress }}%</span>
                    </div>

                    <div class="progress-track">
                        <div class="progress-fill" :style="{ width: `${progress}%` }"></div>
                    </div>

                    <!-- SYSTEM LOG -->
                    <div class="boot-log">
                        <div class="boot-log-header">
                            <span>TERMINAL OUTPUT</span>
                            <span class="terminal-live">
                                {{ phase === 'complete' ? 'COMPLETE' : 'RUNNING' }}
                            </span>
                        </div>

                        <div v-for="(task, index) in bootTasks" :key="index" class="boot-task" :class="`task-${task.status}`">
                            <div class="task-indicator">
                                <span v-if="task.status === 'done'">✓</span>
                                <span v-else-if="task.status === 'running'" class="task-spinner">◌</span>
                                <span v-else>○</span>
                            </div>

                            <div class="task-content">
                                <div class="task-name">
                                    {{ task.name }}
                                </div>

                                <div class="task-detail">
                                    {{ task.detail }}
                                </div>
                            </div>

                            <div class="task-status">
                                {{ task.status === 'done' ? 'DONE' : task.status === 'running' ? 'RUNNING' : 'WAITING' }}
                            </div>
                        </div>

                        <div v-if="phase === 'complete'" class="boot-success">
                            <ShieldCheck :size="17" />
                            ALL SYSTEMS OPERATIONAL
                        </div>
                    </div>

                    <div class="classified">
                        <span>CLASSIFIED</span>
                        <span>OPERATION ZÚBOK</span>
                        <span>2026</span>
                    </div>
                </template>
            </div>

            <p class="bottom-text">NORTH POLE · SANTA'S HEADQUARTERS</p>
        </div>
    </Transition>
</template>

<style scoped>
.intro-screen {
    position: fixed;
    inset: 0;
    z-index: 1000;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 24px;
    overflow: hidden;
    background: radial-gradient(ellipse at 50% 40%, #254638 0%, #142d24 48%, #091a15 100%);
    color: #fff8e8;
}

.intro-card {
    position: relative;
    z-index: 2;
    width: 100%;
    max-width: 470px;
    padding: 42px 34px;
    text-align: center;
    border: 1px solid rgba(226, 190, 110, 0.35);
    border-radius: 22px;
    background: rgba(8, 24, 18, 0.55);
    box-shadow: 0 25px 100px rgba(0, 0, 0, 0.4);
    backdrop-filter: blur(14px);
    animation: card-enter 1s ease both;
}

.logo-glow {
    display: inline-flex;
    padding: 12px;
    margin-bottom: 24px;
    border-radius: 50%;
    background: rgba(218, 180, 95, 0.1);
    box-shadow: 0 0 45px rgba(218, 180, 95, 0.2);
}

.logo-icon {
    display: grid;
    place-items: center;
    width: 75px;
    height: 75px;
    color: #e7c77f;
    border: 1px solid rgba(231, 199, 127, 0.5);
    border-radius: 50%;
    animation: rotate-slow 12s linear infinite;
}

.status {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 8px;
    color: #a7c7ae;
    font-size: 9px;
    letter-spacing: 2px;
}

.status-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #64d88a;
    box-shadow: 0 0 10px #64d88a;
    animation: blink 1.2s infinite;
}

h1 {
    margin-top: 22px;
    font-family: Georgia, serif;
    font-size: clamp(35px, 8vw, 48px);
    line-height: 1;
    letter-spacing: 5px;
}

h1 span {
    display: block;
    margin-top: 8px;
    color: #e7c77f;
}

.subtitle {
    margin-top: 14px;
    color: #b7c8bb;
    font-family: Georgia, serif;
    font-style: italic;
}

.divider {
    width: 65px;
    height: 1px;
    margin: 28px auto;
    background: #c9a75f;
}

.connection-icon {
    color: #e7c77f;
    animation: pulse 1.5s infinite;
}

.message {
    min-height: 25px;
    margin-top: 14px;
    color: #e8dfcb;
    font-size: 13px;
}

.progress-info {
    display: flex;
    justify-content: space-between;
    margin-top: 30px;
    color: #c6b990;
    font-size: 10px;
    letter-spacing: 2px;
}

.progress-track {
    height: 4px;
    margin-top: 10px;
    overflow: hidden;
    border-radius: 20px;
    background: rgba(255, 255, 255, 0.12);
}

.progress-fill {
    height: 100%;
    border-radius: 20px;
    background: linear-gradient(90deg, #a77b32, #f3d994);
    box-shadow: 0 0 15px #e7c77f;
    transition: width 0.15s ease;
}

.classified {
    display: flex;
    justify-content: space-between;
    margin-top: 35px;
    color: #718779;
    font-size: 8px;
    letter-spacing: 1.5px;
}

.bottom-text {
    position: absolute;
    bottom: 25px;
    color: rgba(230, 215, 180, 0.45);
    font-size: 9px;
    letter-spacing: 3px;
}

.intro-snow {
    position: absolute;
    inset: 0;
    pointer-events: none;
}

.intro-snow svg {
    position: absolute;
    top: -30px;
    width: 18px;
    color: rgba(255, 255, 255, 0.3);
    animation: snow-fall 10s linear infinite;
}

@keyframes snow-fall {
    to {
        transform: translateY(110vh) rotate(360deg);
    }
}

@keyframes rotate-slow {
    to {
        transform: rotate(360deg);
    }
}

@keyframes blink {
    50% {
        opacity: 0.3;
    }
}

@keyframes pulse {
    50% {
        transform: scale(1.12);
        opacity: 0.6;
    }
}

@keyframes card-enter {
    from {
        opacity: 0;
        transform: translateY(20px) scale(0.97);
    }
    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}

.intro-leave-active {
    transition:
        opacity 0.9s ease,
        transform 0.9s ease;
}

.intro-leave-to {
    opacity: 0;
    transform: scale(1.04);
}

@media (max-width: 480px) {
    .intro-card {
        padding: 35px 22px;
    }

    .status {
        font-size: 7px;
        letter-spacing: 1px;
    }
}

@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
    }
}

/* Finálna tajná pečiatka */

.stamp-scene {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 340px;
    animation: stamp-scene-enter 0.6s ease both;
}

.stamp-top {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
    color: #d7bd80;
    font-size: 9px;
    letter-spacing: 2px;
}

.classified-stamp {
    display: flex;
    flex-direction: column;
    align-items: center;
    margin: 35px 0 25px;
    padding: 18px 22px;
    color: #ff6666;
    border: 5px double #dc4545;
    outline: 1px solid rgba(220, 69, 69, 0.5);
    outline-offset: 6px;
    transform: rotate(-7deg) scale(2.5);
    opacity: 0;
    animation: stamp-hit 0.55s cubic-bezier(0.2, 1.8, 0.4, 1) forwards;
}

.classified-stamp strong {
    font-family: Georgia, serif;
    font-size: clamp(29px, 7vw, 43px);
    font-weight: 900;
    letter-spacing: 4px;
}

.classified-stamp span {
    font-size: 9px;
    font-weight: bold;
    letter-spacing: 3px;
}

.access-granted {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 12px;
    width: 100%;
    margin-top: 20px;
    padding: 14px;
    color: #8df0a9;
    border: 1px solid rgba(100, 220, 130, 0.45);
    border-radius: 10px;
    background: rgba(30, 120, 65, 0.15);
    box-shadow: 0 0 25px rgba(80, 220, 120, 0.12);
}

.access-granted div {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
}

.access-granted strong {
    font-size: 13px;
    letter-spacing: 2px;
}

.access-granted span {
    margin-top: 3px;
    font-size: 9px;
    letter-spacing: 1px;
    opacity: 0.7;
}

.stamp-footer {
    margin-top: 25px;
    color: #a7b6a9;
    font-size: 8px;
    letter-spacing: 1.5px;
}

@keyframes stamp-hit {
    0% {
        opacity: 0;
        transform: rotate(-7deg) scale(2.5);
    }
    65% {
        opacity: 1;
        transform: rotate(-7deg) scale(0.9);
    }
    100% {
        opacity: 1;
        transform: rotate(-7deg) scale(1);
    }
}

@keyframes stamp-scene-enter {
    from {
        opacity: 0;
        transform: translateY(15px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.access-enter-active {
    transition: all 0.5s ease;
}

.access-enter-from {
    opacity: 0;
    transform: translateY(15px);
}

/* SYSTEM BOOT LOG */

.boot-header {
    display: flex;
    flex-direction: column;
    align-items: center;
}

.small-logo {
    width: 58px;
    height: 58px;
    margin-bottom: 15px;
}

.boot-status {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    min-height: 42px;
    margin-top: 20px;
    color: #e7c77f;
    font-size: 12px;
}

.boot-log {
    margin-top: 22px;
    padding: 14px;
    text-align: left;
    border: 1px solid rgba(180, 195, 175, 0.18);
    border-radius: 12px;
    background: rgba(0, 0, 0, 0.23);
}

.boot-log-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding-bottom: 12px;
    margin-bottom: 5px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    color: #a7bba9;
    font-size: 9px;
    letter-spacing: 2px;
}

.terminal-live {
    color: #e7c77f;
}

.boot-task {
    display: flex;
    align-items: flex-start;
    gap: 9px;
    padding: 9px 0;
    border-bottom: 1px solid rgba(255, 255, 255, 0.045);
    transition: opacity 0.3s ease;
}

.task-indicator {
    width: 17px;
    flex-shrink: 0;
    color: #6b8372;
    font-size: 13px;
    text-align: center;
}

.task-content {
    flex: 1;
    min-width: 0;
}

.task-name {
    color: #b7c5b9;
    font-size: 11px;
    line-height: 1.4;
}

.task-detail {
    margin-top: 3px;
    color: #718779;
    font-size: 9px;
    line-height: 1.4;
}

.task-status {
    flex-shrink: 0;
    padding-top: 2px;
    color: #65796b;
    font-size: 8px;
    letter-spacing: 0.5px;
}

.task-done .task-indicator,
.task-done .task-status {
    color: #69d58a;
}

.task-done .task-name {
    color: #a3c6aa;
}

.task-running .task-indicator,
.task-running .task-name,
.task-running .task-status {
    color: #e7c77f;
}

.task-running .task-name {
    font-weight: 700;
}

.task-running .task-spinner {
    display: inline-block;
    animation: task-rotate 1s linear infinite;
}

.boot-success {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    padding-top: 15px;
    margin-top: 10px;
    border-top: 1px solid rgba(105, 213, 138, 0.2);
    color: #69d58a;
    font-size: 10px;
    letter-spacing: 1px;
    animation: success-appear 0.5s ease both;
}

@keyframes task-rotate {
    to {
        transform: rotate(360deg);
    }
}

@keyframes success-appear {
    from {
        opacity: 0;
        transform: translateY(8px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@media (max-width: 480px) {
    .boot-log {
        padding: 11px;
    }

    .task-name {
        font-size: 10px;
    }

    .task-detail {
        font-size: 8px;
    }

    .task-status {
        font-size: 7px;
    }
}
</style>
