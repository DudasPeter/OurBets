<script setup>
const skills = [
    { name: 'Ochrana potravinových zásob', value: 120, icon: '🍪' },
    { name: 'Dôslednosť pri plnení úloh', value: 100, icon: '📋' },
    { name: 'Tvrdohlavosť', value: 999, icon: '🧱' },
    { name: 'Konzumácia koláčikov', value: 110, icon: '🍰' },
    { name: 'Vianočná nálada', value: 110, icon: '🎄' },
    { name: 'Ochota deliť sa o jedlo', value: 2, icon: '🤲' },
    { name: 'Spolupráca s cudzími škriatkami', value: 8, icon: '🕵️' },
    { name: 'Pracovná disciplína', value: 65, icon: '🛠️' },
    { name: 'Prenos hladu na okolité osoby', value: '999+', icon: '🍽️' },
];
</script>

<template>
    <section class="mx-auto max-w-4xl rounded-sm bg-[#ead9b7] p-6 text-[#38291d] shadow-2xl sm:p-10">
        <div class="mb-8 border-b border-[#bca47d] pb-5">
            <div class="text-xs font-bold tracking-widest text-[#92754d]">PERSONÁLNE HODNOTENIE</div>
            <h2 class="mt-2 font-serif text-3xl font-bold text-[#8e2928]">Špeciálne schopnosti</h2>
            <p class="mt-2 text-sm text-[#806b4e] italic">Výsledky psychologického a pracovného posúdenia zamestnankyne.</p>
        </div>

        <div class="space-y-7">
            <div v-for="skill in skills" :key="skill.name">
                <div class="mb-3 flex justify-between gap-3 text-sm font-bold">
                    <span>{{ skill.icon }} {{ skill.name }}</span>
                    <span class="shrink-0 text-[#8e2928]"> {{ skill.value }}/100 </span>
                </div>

                <div class="h-3 overflow-hidden rounded-full bg-[#d3c09d]">
                    <div
                        class="h-full rounded-full bg-gradient-to-r from-[#9d332e] to-[#d1a64e] transition-all duration-1000"
                        :style="{ width: `${Math.min(skill.value, 100)}%` }"
                    />
                </div>
            </div>
        </div>

        <div class="mt-10 border-l-4 border-[#a3332d] bg-[#dfcba7] p-5">
            <div class="font-bold text-[#8e2928]">Poznámka nadriadeného</div>
            <p class="mt-2 text-sm leading-7">
                Zamestnankyňa vykazuje mimoriadnu schopnosť lokalizovať potravinové zásoby, brániť ich pred neoprávneným odberom a neochvejne
                presadzovať vlastné rozhodnutia. Pri tímovej spolupráci odporúčame zabezpečiť vlastné občerstvenie.
            </p>
        </div>

        <!-- Certifikované špecializácie -->
        <div class="mt-10 border-t border-[#bca47d] pt-8">
            <div class="mb-2 text-xs font-bold tracking-widest text-[#92754d]">ÚRADNÁ EVIDENCIA KVALIFIKÁCIÍ</div>

            <h3 class="mb-6 font-serif text-2xl font-bold text-[#8e2928]">Certifikované špecializácie</h3>

            <div class="grid gap-4 sm:grid-cols-2">
                <div
                    v-for="(certificate, index) in [
                        {
                            icon: '🍪',
                            title: 'Majsterka tajného ochutnávania',
                            code: 'CERT-001',
                            level: 'EXPERT',
                        },
                        {
                            icon: '🛡️',
                            title: 'Ochranca posledného koláčika',
                            code: 'CERT-002',
                            level: 'ELITE',
                        },
                        {
                            icon: '🧠',
                            title: 'Expertka na neústupnosť',
                            code: 'CERT-003',
                            level: 'MAXIMUM',
                        },
                        {
                            icon: '🕵️',
                            title: 'Detektor cudzích škriatkov',
                            code: 'CERT-004',
                            level: 'ADVANCED',
                        },
                        {
                            icon: '🧲',
                            title: 'Majsterka indukcie hladu',
                            code: 'CERT-005',
                            level: 'PSYCHIC',
                        },
                    ]"
                    :key="certificate.code"
                    class="relative border border-[#bca47d] bg-[#e2d0ad] p-5"
                >
                    <div
                        class="absolute top-3 right-3 rotate-12 rounded-full border-2 border-[#a3332d] px-2 py-1 text-[9px] font-black tracking-widest text-[#a3332d]"
                    >
                        OVERENÉ
                    </div>

                    <div class="mb-3 text-3xl">
                        {{ certificate.icon }}
                    </div>

                    <div class="pr-10 font-serif text-lg font-bold text-[#38291d]">
                        {{ certificate.title }}
                    </div>

                    <div class="mt-4 flex items-center justify-between border-t border-[#bca47d] pt-3">
                        <span class="text-[10px] font-bold tracking-wider text-[#92754d]">
                            {{ certificate.code }}
                        </span>
                        <span class="text-[10px] font-black tracking-widest text-[#8e2928]">
                            {{ certificate.level }}
                        </span>
                    </div>
                </div>
            </div>

            <p class="mt-5 text-center text-xs text-[#92754d] italic">Všetky certifikáty sú platné do odvolania. Odvolanie sa neodporúča.</p>
        </div>

        <!-- Dôverná schopnosť -->
        <div class="relative mt-10 overflow-hidden border-2 border-[#a3332d] bg-[#dfcba7] p-6 sm:p-8">
            <!-- Dekoratívna pečiatka -->
            <div
                class="absolute top-5 -right-3 rotate-12 border-4 border-[#a3332d] px-4 py-2 text-sm font-black tracking-widest text-[#a3332d] opacity-70"
            >
                DÔVERNÉ
            </div>

            <div class="mb-5">
                <div class="text-[10px] font-black tracking-[0.25em] text-[#8e2928]">PSYCHOLOGICKÉ PÔSOBENIE NA OKOLIE</div>

                <h3 class="mt-2 font-serif text-2xl font-bold text-[#8e2928] sm:text-3xl">🍽️ Aura hladu</h3>

                <div
                    class="mt-2 inline-flex items-center gap-2 border border-[#a3332d] px-3 py-1 text-[10px] font-black tracking-widest text-[#a3332d]"
                >
                    <span class="h-2 w-2 animate-pulse rounded-full bg-[#a3332d]" />
                    NEBEZPEČNÁ SCHOPNOSŤ
                </div>
            </div>

            <div class="mb-6 border-y border-[#bca47d] py-4">
                <div class="text-xs font-bold tracking-wider text-[#92754d]">KÓD ANOMÁLIE: ZUBOK-005</div>

                <p class="mt-3 text-sm leading-7">
                    Subjekt disponuje mimoriadnou schopnosťou vyvolať pocit hladu u osôb vo svojom okolí. Efekt sa prejavuje aj u jedincov, ktorí pred
                    kontaktom so subjektom nevykazovali žiadne známky hladu.
                </p>
            </div>

            <div>
                <div class="mb-3 text-xs font-black tracking-widest text-[#8e2928]">DOKUMENTOVANÝ SPÔSOB AKTIVÁCIE</div>

                <div class="space-y-3">
                    <div class="flex gap-3">
                        <span class="shrink-0 font-bold text-[#8e2928]">ZÚBOK:</span>
                        <span class="text-sm italic">„Poď sa najesť.“</span>
                    </div>

                    <div class="flex gap-3">
                        <span class="shrink-0 font-bold text-[#92754d]">OSOBA:</span>
                        <span class="text-sm italic">„Ale ja nie som hladný.“</span>
                    </div>

                    <div class="flex gap-3">
                        <span class="shrink-0 font-bold text-[#8e2928]">ZÚBOK:</span>
                        <span class="text-sm font-bold italic">„Ale si.“</span>
                    </div>
                </div>
            </div>

            <div class="mt-6 border-l-4 border-[#a3332d] bg-[#ead9b7] p-4">
                <div class="text-xs font-black tracking-widest text-[#8e2928]">ZÁVER VYŠETROVANIA</div>

                <p class="mt-2 text-sm leading-7">
                    Odpor voči tejto schopnosti je prakticky neúčinný. Odporúča sa neargumentovať a mať vždy pripravenú vlastnú porciu.
                </p>
            </div>

            <div class="mt-5 text-right text-[10px] font-bold tracking-widest text-[#92754d]">SANTA SECURITY DEPARTMENT · CLASSIFIED FILE</div>
        </div>
    </section>
</template>
