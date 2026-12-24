<script setup>
import { Head } from '@inertiajs/vue3';
import { ref, computed } from 'vue';

import ChristmasCertificate from '@/components/Christmas/ChristmasCertificate.vue';
import ChristmasEffects from '@/components/Christmas/ChristmasEffects.vue';
import ChristmasGift from '@/components/Christmas/ChristmasGift.vue';
import ChristmasNavigation from '@/components/Christmas/ChristmasNavigation.vue';
import SantaTerminal from '@/components/Christmas/SantaTerminal.vue';
import ElfProfile from '@/components/Christmas/ElfProfile.vue';
import ElfSkills from '@/components/Christmas/ElfSkills.vue';
import EvidenceGallery from '@/components/Christmas/EvidenceGallery.vue';
import IncidentRegister from '@/components/Christmas/IncidentRegister.vue';
import SantaInterrogation from '@/components/Christmas/SantaInterrogation.vue';
import SantaVerdict from '@/components/Christmas/SantaVerdict.vue';
import SecretDossier from '@/components/Christmas/SecretDossier.vue';
import WorkshopHero from '@/components/Christmas/WorkshopHero.vue';
import ChristmasIntro from '@/components/Christmas/ChristmasIntro.vue';

const activeTab = ref('profile');
const verdict = ref(null);
const giftOpened = ref(false);
// const introComplete = ref(false);

const dossierUnlocked = ref(false);

const missionComplete = computed(() => {
    return Boolean(verdict.value) && dossierUnlocked.value;
});

const tabs = [
    { id: 'profile', label: 'Personálny spis', icon: 'user' },
    { id: 'skills', label: 'Schopnosti', icon: 'star' },
    { id: 'incidents', label: 'Priestupky', icon: 'alert-triangle' },
    { id: 'gallery', label: 'Dôkazy', icon: 'images' },
    { id: 'interrogation', label: 'Výsluch', icon: 'messages-square' },
    { id: 'verdict', label: 'Rozsudok', icon: 'gavel' },
];

const setVerdict = (value) => {
    verdict.value = value;
    activeTab.value = 'verdict';
};
</script>

<template>
    <Head title="Operation ZÚBOK | Santova dielňa" />

    <div class="min-h-screen overflow-hidden bg-[#10251c] text-[#f5edda]">
<!--        <ChristmasIntro v-if="!introComplete" @complete="introComplete = true" />-->

<!--        <template v-else>-->
            <ChristmasEffects />
            <WorkshopHero />

            <main class="relative z-10 mx-auto max-w-7xl px-4 pb-20 sm:px-6 lg:px-8">
                <ChristmasNavigation :tabs="tabs" :active-tab="activeTab" @change="activeTab = $event" />
                <div class="mx-auto mt-5 w-full max-w-6xl px-4">
                    <SantaTerminal :active-tab="activeTab" />
                </div>

                <Transition name="page" mode="out-in">
                    <div :key="activeTab" class="mt-8">
                        <ElfProfile v-if="activeTab === 'profile'" />

                        <ElfSkills v-else-if="activeTab === 'skills'" />

                        <IncidentRegister v-else-if="activeTab === 'incidents'" />

                        <EvidenceGallery v-else-if="activeTab === 'gallery'" />

                        <SantaInterrogation v-else-if="activeTab === 'interrogation'" @verdict="setVerdict" />

                        <SantaVerdict
                            v-else-if="activeTab === 'verdict'"
                            :verdict="verdict"
                            @open-gift="giftOpened = true"
                            @go-to-interrogation="activeTab = 'interrogation'"
                        />
                    </div>
                </Transition>

                <SecretDossier class="mt-10" @unlocked="dossierUnlocked = true" />

                <Transition name="page">
                    <ChristmasCertificate v-if="missionComplete" />
                </Transition>

                <ChristmasGift v-if="giftOpened" @close="giftOpened = false" />

                <footer class="mt-20 border-t border-white/10 pt-8 text-center">
                    <div class="font-serif text-xl text-[#e5c27b]">Santa's Workshop</div>
                    <p class="mt-2 text-xs text-white/40">Severný pól · Personálne oddelenie · 2026</p>
                    <p class="mt-1 text-[10px] text-white/25">Operation ZÚBOK · Prísne dôverné</p>
                </footer>
            </main>
<!--        </template>-->
    </div>
</template>

<style>
.page-enter-active,
.page-leave-active {
    transition:
        opacity 0.2s ease,
        transform 0.2s ease;
}

.page-enter-from {
    opacity: 0;
    transform: translateY(12px);
}

.page-leave-to {
    opacity: 0;
    transform: translateY(-8px);
}
</style>
