
<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue'
import { Terminal, Radio, Signal } from 'lucide-vue-next'

const props = defineProps({
    activeTab: {
        type: String,
        default: 'profile',
    },
})

const messages = {
    general: [
        'Santov systém je online. Káva je pripravená. ☕',
        'Severný pól hlási pokoj... zatiaľ.',
        'Kontrolujem zásoby koláčikov. Stav: kritický.',
        'Elfovia dnes pracujú nadčasy. Zase.',
        'Santa sleduje všetko. Aj keď sa tvári, že spí.',
    ],
    profile: [
        'Načítavam profil podozrivej osoby...',
        'Zúbok bola lokalizovaná. Opakujem: Zúbok bola lokalizovaná.',
        'Identita potvrdená. Miera roztomilosti: podozrivo vysoká.',
        'Santa si práve nasadil okuliare. Toto bude zaujímavé.',
    ],
    skills: [
        'Analyzujem schopnosti škriatka...',
        'Pozor! Detegovaná nadpriemerná schopnosť robiť neplechu.',
        'Tieto schopnosti by sa zišli aj v Santovej dielni.',
        'Výsledky testov: Santa neverí vlastným očiam.',
    ],
    incidents: [
        'Bezpečnostný systém zaznamenal podozrivý pohyb!',
        'Koláčiky boli opäť napadnuté. Vyšetrovanie pokračuje.',
        'Elfovia odmietajú vypovedať bez horúcej čokolády.',
        'Santa práve otvoril ďalší spis. Ach, Zúbok...',
    ],
    gallery: [
        'Načítavam dôkazový materiál...',
        'Upozornenie: Niektoré fotografie môžu byť kompromitujúce.',
        'Archivujem spomienky. Toto si Santa nenechá ujsť.',
        'Elfovia žiadajú, aby sa tieto zábery nezverejňovali.',
    ],
    interrogation: [
        'Výsluch sa začína. Santa je pripravený.',
        'Analyzujem odpovede. Úprimnosť je voliteľná?',
        'Santa si zapisuje každé jedno slovo...',
        'Právnik škriatkov bol informovaný.',
    ],
    verdict: [
        'Rozhodnutie sa blíži. Santa si dáva dramatickú pauzu.',
        'Komisia Severného pólu zasadá...',
        'Pečiatka je pripravená. Napätie stúpa.',
        'Santa už vie. Ale necháva si to pre seba.',
    ],
}

const currentMessage = ref('Inicializujem spojenie so Severným pólom...')
const messageKey = ref(0)

let messageInterval
let firstMessageTimeout

function getRandomMessage(tab) {
    const pool = messages[tab] || messages.general
    return pool[Math.floor(Math.random() * pool.length)]
}

function updateMessage(tab = props.activeTab) {
    currentMessage.value = getRandomMessage(tab)
    messageKey.value++
}

watch(
    () => props.activeTab,
    (newTab) => {
        updateMessage(newTab)
    }
)

onMounted(() => {
    firstMessageTimeout = setTimeout(() => {
        updateMessage()
    }, 900)

    messageInterval = setInterval(() => {
        updateMessage()
    }, 8500)
})

onUnmounted(() => {
    clearTimeout(firstMessageTimeout)
    clearInterval(messageInterval)
})
</script>

<template>
    <div class="santa-terminal">
        <div class="terminal-header">
            <div class="flex items-center gap-2">
                <Terminal :size="15" />
                <span class="terminal-title">SANTA // LIVE TERMINAL</span>
            </div>

            <div class="flex items-center gap-2">
                <span class="online-dot"></span>
                <span class="online-label">ONLINE</span>
            </div>
        </div>

        <div class="terminal-body">
            <div class="terminal-prompt">
                <Radio :size="15" />
                <span>SEVERNÝ PÓL</span>
                <span class="terminal-divider">/</span>
                <Signal :size="13" />
                <span>LIVE CONNECTION</span>
            </div>

            <Transition name="terminal-message" mode="out-in">
                <p :key="messageKey" class="terminal-message">
                    <span class="terminal-cursor">›</span>
                    {{ currentMessage }}
                </p>
            </Transition>
        </div>

        <div class="terminal-footer">
            <span>SECURE SANTA NETWORK</span>
            <span>ENCRYPTED ❄</span>
        </div>
    </div>
</template>

<style scoped>
.santa-terminal {
    width: 100%;
    overflow: hidden;
    border: 1px solid rgba(214, 182, 111, 0.3);
    border-radius: 12px;
    background: #101b17;
    color: #b7d8b7;
    box-shadow: 0 8px 30px rgba(0, 0, 0, 0.2);
    font-family: 'Courier New', monospace;
}

.terminal-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 10px 15px;
    background: rgba(214, 182, 111, 0.08);
    border-bottom: 1px solid rgba(214, 182, 111, 0.15);
    color: #d6b66f;
}

.terminal-title {
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1.5px;
}

.online-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #4ade80;
    box-shadow: 0 0 8px #4ade80;
    animation: pulse 2s infinite;
}

.online-label {
    color: #4ade80;
    font-size: 9px;
    letter-spacing: 1px;
}

.terminal-body {
    min-height: 76px;
    padding: 13px 16px;
}

.terminal-prompt {
    display: flex;
    align-items: center;
    gap: 7px;
    color: #8b9b8e;
    font-size: 9px;
    letter-spacing: 1px;
}

.terminal-divider {
    color: #d6b66f;
}

.terminal-message {
    margin-top: 11px;
    color: #c5e8c5;
    font-size: 12px;
    line-height: 1.6;
}

.terminal-cursor {
    color: #e5c27b;
    font-weight: bold;
    margin-right: 5px;
}

.terminal-footer {
    display: flex;
    justify-content: space-between;
    padding: 7px 15px;
    border-top: 1px solid rgba(214, 182, 111, 0.12);
    color: #647568;
    font-size: 8px;
    letter-spacing: 1px;
}

.terminal-message-enter-active,
.terminal-message-leave-active {
    transition: opacity 0.25s ease, transform 0.25s ease;
}

.terminal-message-enter-from {
    opacity: 0;
    transform: translateY(5px);
}

.terminal-message-leave-to {
    opacity: 0;
    transform: translateY(-5px);
}

@keyframes pulse {
    50% {
        opacity: 0.4;
        box-shadow: 0 0 3px #4ade80;
    }
}

@media (prefers-reduced-motion: reduce) {
    .online-dot {
        animation: none;
    }

    .terminal-message-enter-active,
    .terminal-message-leave-active {
        transition: none;
    }
}
</style>
