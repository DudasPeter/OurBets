<script setup>
import { computed, ref } from 'vue';

const activeTab = ref('profile');

const elf = {
    name: 'Zúbok',
    nickname: 'Vianočný chaos',
    position: 'Hlavná pomocníčka Santu',
    experience: '100+ vianočných sezón',
    motto: 'Trochu chaosu, veľa Vianoc!',
    rating: 5,
    portrait: '/images/zubok_elf_claude.jpg',
};

const stats = [
    { label: 'Disciplína', value: '3/10', percentage: 30, icon: '📋' },
    { label: 'Vianočná nálada', value: '11/10', percentage: 100, icon: '🎄' },
    { label: 'Pracovné nasadenie', value: '8/10', percentage: 80, icon: '🎁' },
    { label: 'Odolnosť voči koláčikom', value: '0/10', percentage: 0, icon: '🍪' },
];

const incidents = [
    {
        icon: '🍪',
        title: 'Krádež vianočných koláčikov',
        description: 'Zo skladu zmizlo 27 kusov. Podozrivá sa nachádzala v blízkosti.',
        severity: 'Vážne',
        date: '23. december',
    },
    {
        icon: '🎁',
        title: 'Predčasné otváranie darčekov',
        description: 'Štyri darčeky boli otvorené ešte pred Vianocami.',
        severity: 'Kritické',
        date: '21. december',
    },
    {
        icon: '🏃',
        title: 'Pokus o útek z dielne',
        description: 'Tvrdila, že ide iba na prestávku.',
        severity: 'Podozrivé',
        date: '19. december',
    },
    {
        icon: '🎅',
        title: 'Odvrávanie nadriadenému',
        description: 'Santa dostal odpoveď, ktorú radšej nechceme citovať.',
        severity: 'Opakované',
        date: '18. december',
    },
];

const skills = [
    'Balenie darčekov',
    'Šírenie vianočnej nálady',
    'Konzumácia koláčikov',
    'Vymýšľanie výhovoriek',
    'Organizovanie chaosu',
    'Útek pred pracovnými povinnosťami',
];

const selectedSection = computed(() => {
    return activeTab.value;
});
</script>

<template>
    <main class="christmas-page">
        <div class="snow-decoration">❄ ✦ ❄ ✧ ❄ ✦ ❄</div>

        <header class="topbar">
            <a href="#" class="brand">
                <span class="brand-icon">🎅</span>
                <span>SANTOVA DATABÁZA</span>
            </a>

            <div class="topbar-status">
                <span class="status-dot"></span>
                Severný pól · Online
            </div>
        </header>

        <section class="hero">
            <div class="hero-label">✦ DÔVERNÉ · PERSONÁLNE ODDIELENIE ✦</div>

            <h1>Vianočná <span>personálna karta</span></h1>

            <p>Oficiálna evidencia zamestnancov Santovej dielne. Niektoré záznamy mali zostať utajené...</p>

            <div class="hero-stamp">🎄 SANTA APPROVED</div>
        </section>

        <nav class="tabs">
            <button
                v-for="tab in [
                    { id: 'profile', label: '👤 Profil' },
                    { id: 'skills', label: '⭐ Schopnosti' },
                    { id: 'incidents', label: '🚨 Priestupky' },
                ]"
                :key="tab.id"
                @click="activeTab = tab.id"
                :class="{ active: selectedSection === tab.id }"
            >
                {{ tab.label }}
            </button>
        </nav>

        <div class="content">
            <template v-if="activeTab === 'profile'">
                <section class="profile-grid">
                    <article class="portrait-card">
                        <div class="portrait-frame">
                            <img :src="elf.portrait" :alt="elf.name" />

                            <div class="portrait-badge">ELFKA ROKA</div>
                        </div>

                        <div class="portrait-caption">
                            <h2>{{ elf.name }} ♡</h2>
                            <p>{{ elf.motto }}</p>
                        </div>

                        <div class="portrait-footer">
                            <span>📍 Santova dielňa</span>
                            <span>🎄 Zamestnaná</span>
                        </div>
                    </article>

                    <article class="paper-card">
                        <div class="paper-top">
                            <span>PERSONÁLNY SPIS</span>
                            <span>№ 1225-Z</span>
                        </div>

                        <h2>Pracovný profil</h2>
                        <div class="red-line"></div>

                        <dl class="details">
                            <div>
                                <dt>Meno</dt>
                                <dd>{{ elf.name }} ♡</dd>
                            </div>
                            <div>
                                <dt>Prezývka</dt>
                                <dd>{{ elf.nickname }}</dd>
                            </div>
                            <div>
                                <dt>Pozícia</dt>
                                <dd>{{ elf.position }}</dd>
                            </div>
                            <div>
                                <dt>Prax</dt>
                                <dd>{{ elf.experience }}</dd>
                            </div>
                            <div>
                                <dt>Dochádzka</dt>
                                <dd>Podľa nálady ☺</dd>
                            </div>
                            <div>
                                <dt>Vzťah ku koláčikom</dt>
                                <dd>Kritický problém 🍪</dd>
                            </div>
                        </dl>

                        <div class="approval">
                            <div class="approval-stamp">SCHVÁLENÉ<br />SANTOM ✓</div>
                            <div>
                                <small>Celkové hodnotenie</small>
                                <div class="stars">★★★★★</div>
                            </div>
                        </div>

                        <div class="paper-signature">
                            <span>S pozdravom,</span>
                            <strong>Santa Claus ✍</strong>
                        </div>
                    </article>
                </section>

                <section class="stats-section">
                    <div class="section-heading">
                        <span>📊</span>
                        <h2>Pracovné hodnotenie</h2>
                    </div>

                    <div class="stats-grid">
                        <article v-for="stat in stats" :key="stat.label" class="stat-card">
                            <div class="stat-heading">
                                <span>{{ stat.icon }} {{ stat.label }}</span>
                                <strong>{{ stat.value }}</strong>
                            </div>

                            <div class="progress-track">
                                <div class="progress-fill" :style="{ width: stat.percentage + '%' }"></div>
                            </div>
                        </article>
                    </div>
                </section>

                <section class="quote-card">
                    <span class="quote-icon">❝</span>
                    <h2>Hodnotenie od Santu</h2>
                    <p>
                        „Je síce trochu neposlušná, občas zje zásoby koláčikov a nie vždy dodržiava pracovný postup. Ale bez nej by Vianoce jednoducho
                        neboli ono.“
                    </p>
                    <span class="quote-author">— Santa Claus 🎅</span>
                </section>
            </template>

            <template v-if="activeTab === 'skills'">
                <section class="paper-card full-card">
                    <div class="section-heading">
                        <span>⭐</span>
                        <h2>Špeciálne schopnosti</h2>
                    </div>

                    <div class="skills-list">
                        <div v-for="(skill, index) in skills" :key="skill" class="skill-item">
                            <span>🎄</span>
                            <strong>{{ skill }}</strong>
                            <span class="skill-level">
                                {{ index === 2 ? 'Expert' : 'Pokročilá' }}
                            </span>
                        </div>
                    </div>

                    <div class="quote-card">
                        <h3>Osobitná poznámka</h3>
                        <p>Kandidátka má mimoriadny talent nájsť koláčiky aj v miestach, kde žiadne nie sú.</p>
                    </div>
                </section>
            </template>

            <template v-if="activeTab === 'incidents'">
                <section class="paper-card full-card">
                    <div class="section-heading">
                        <span>🚨</span>
                        <h2>Register vianočných priestupkov</h2>
                    </div>

                    <div class="incident-list">
                        <article v-for="incident in incidents" :key="incident.title" class="incident-item">
                            <div class="incident-icon">
                                {{ incident.icon }}
                            </div>

                            <div class="incident-info">
                                <h3>{{ incident.title }}</h3>
                                <p>{{ incident.description }}</p>
                                <small>{{ incident.date }}</small>
                            </div>

                            <span class="severity">
                                {{ incident.severity }}
                            </span>
                        </article>
                    </div>

                    <div class="final-warning">⚠️ UPOZORNENIE: Zamestnankyňa je naďalej pod dohľadom Santu.</div>
                </section>
            </template>

            <footer class="footer">
                <div>🎅 SANTOVA DIELŇA · SEVERNÝ PÓL</div>
                <p>Vianočné oddelenie ľudských zdrojov © 2026</p>
                <small> Tento dokument je prísne tajný. Zúbok ho nesmie vidieť. </small>
            </footer>
        </div>
    </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Playfair+Display:wght@500;600;700;800&display=swap');

:global(*) {
    box-sizing: border-box;
}

.christmas-page {
    min-height: 100vh;
    color: #f7edda;
    background: radial-gradient(ellipse at 50% 0%, #23513a 0%, transparent 55%), #10291e;
    font-family: 'DM Sans', sans-serif;
    padding-bottom: 60px;
}

.snow-decoration {
    text-align: center;
    color: #e6c77e;
    letter-spacing: 18px;
    padding: 18px;
    opacity: 0.7;
}

.topbar {
    max-width: 1150px;
    margin: auto;
    padding: 16px 24px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid #ffffff20;
}

.brand {
    color: #f5d89b;
    text-decoration: none;
    font-weight: 800;
    letter-spacing: 2px;
    font-size: 13px;
}

.brand-icon {
    margin-right: 8px;
    font-size: 22px;
}

.topbar-status {
    color: #c4d7c7;
    font-size: 12px;
}

.status-dot {
    display: inline-block;
    height: 8px;
    width: 8px;
    border-radius: 50%;
    background: #75d99b;
    margin-right: 7px;
}

.hero {
    max-width: 800px;
    margin: 65px auto 45px;
    text-align: center;
    padding: 0 20px;
    position: relative;
}

.hero-label {
    color: #e4c47f;
    font-size: 11px;
    font-weight: 800;
    letter-spacing: 3px;
}

.hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(36px, 6vw, 65px);
    line-height: 1.15;
    margin: 20px 0;
}

.hero h1 span {
    display: block;
    color: #e5c27b;
}

.hero p {
    color: #b6c8b9;
    line-height: 1.7;
}

.hero-stamp {
    display: inline-block;
    color: #eacb8a;
    border: 2px solid #c99c4e;
    padding: 9px 18px;
    margin-top: 20px;
    transform: rotate(-4deg);
    font-size: 12px;
    font-weight: 800;
    letter-spacing: 2px;
}

.tabs {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 10px;
    padding: 0 20px 30px;
}

.tabs button {
    background: #1c3c2b;
    border: 1px solid #54725a;
    color: #d7e4d7;
    padding: 13px 22px;
    border-radius: 8px;
    cursor: pointer;
    font: inherit;
    font-size: 13px;
    transition: 0.2s;
}

.tabs button:hover,
.tabs button.active {
    background: #b83e35;
    border-color: #e7a18b;
    color: white;
}

.content {
    max-width: 1100px;
    margin: auto;
    padding: 0 20px;
}

.profile-grid {
    display: grid;
    grid-template-columns: 0.85fr 1.15fr;
    gap: 25px;
    align-items: stretch;
}

.portrait-card {
    background: #f1e4c9;
    color: #39291d;
    padding: 15px;
    border-radius: 5px;
    transform: rotate(-1deg);
    box-shadow: 0 15px 40px #0005;
}

.portrait-frame {
    height: 420px;
    position: relative;
    overflow: hidden;
    background: #294632;
}

.portrait-frame img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.portrait-badge {
    position: absolute;
    top: 15px;
    right: -25px;
    transform: rotate(12deg);
    background: #b83e35;
    color: white;
    padding: 9px 30px;
    font-size: 11px;
    font-weight: 800;
}

.portrait-caption {
    text-align: center;
    padding: 15px;
}

.portrait-caption h2 {
    font-family: 'Playfair Display', serif;
    font-size: 30px;
    margin: 0 0 5px;
}

.portrait-caption p {
    font-style: italic;
    color: #755d45;
    margin: 0;
}

.portrait-footer {
    display: flex;
    justify-content: space-between;
    border-top: 1px solid #d3c4a6;
    padding-top: 12px;
    font-size: 10px;
}

.paper-card {
    background: radial-gradient(ellipse at 20% 30%, #fff8e4 0%, transparent 60%), #ead8b5;
    color: #392c21;
    padding: 30px;
    border-radius: 4px;
    box-shadow: 0 15px 40px #0004;
}

.paper-top {
    display: flex;
    justify-content: space-between;
    color: #987c54;
    font-size: 10px;
    letter-spacing: 1px;
    font-weight: 800;
}

.paper-card > h2 {
    font-family: 'Playfair Display', serif;
    color: #8e2928;
    font-size: 32px;
    margin: 25px 0 10px;
}

.red-line {
    height: 2px;
    background: #a63b34;
    margin-bottom: 20px;
}

.details > div {
    display: grid;
    grid-template-columns: 135px 1fr;
    gap: 10px;
    padding: 13px 0;
    border-bottom: 1px dashed #cbb895;
}

.details dt {
    color: #8e2928;
    font-weight: 800;
    font-size: 12px;
}

.details dd {
    margin: 0;
    font-weight: 600;
    font-size: 13px;
}

.approval {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 0;
}

.approval small {
    color: #7d6549;
    font-size: 11px;
}

.approval-stamp {
    border: 3px solid #a7332c;
    color: #a7332c;
    font-size: 11px;
    font-weight: 900;
    text-align: center;
    border-radius: 50%;
    padding: 17px 12px;
    transform: rotate(-10deg);
}

.stars {
    color: #bd8a2c;
    font-size: 27px;
    letter-spacing: 2px;
}

.paper-signature {
    border-top: 1px dashed #bda782;
    padding-top: 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 12px;
}

.paper-signature strong {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: 22px;
    color: #8e2928;
}

.stats-section {
    margin-top: 55px;
}

.section-heading {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 20px;
}

.section-heading h2 {
    font-family: 'Playfair Display', serif;
    font-size: 26px;
    margin: 0;
}

.stats-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
}

.stat-card {
    background: #1b3929;
    border: 1px solid #48664e;
    padding: 20px;
    border-radius: 8px;
}

.stat-heading {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    font-size: 12px;
    margin-bottom: 15px;
}

.stat-heading strong {
    color: #e8ca85;
}

.progress-track {
    background: #0e2018;
    height: 7px;
    border-radius: 20px;
    overflow: hidden;
}

.progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #a83331, #e2bc6e);
    border-radius: 20px;
}

.quote-card {
    margin-top: 30px;
    padding: 35px;
    text-align: center;
    background: #792d2c;
    border: 1px solid #c67c5b;
    border-radius: 8px;
}

.quote-icon {
    font-family: serif;
    font-size: 45px;
    color: #e8c77e;
}

.quote-card h2 {
    font-family: 'Playfair Display', serif;
    color: #f0d69e;
}

.quote-card p {
    max-width: 650px;
    margin: 20px auto;
    font-family: 'Playfair Display', serif;
    font-size: 19px;
    line-height: 1.7;
    font-style: italic;
}

.quote-author {
    color: #f0d69e;
    font-weight: 700;
}

.full-card {
    min-height: 400px;
}

.skills-list {
    display: grid;
    gap: 12px;
}

.skill-item {
    display: flex;
    align-items: center;
    gap: 15px;
    padding: 15px;
    border-bottom: 1px dashed #cbb895;
}

.skill-level {
    margin-left: auto;
    color: #8e2928;
    font-size: 11px;
    font-weight: 800;
}

.incident-list {
    display: grid;
    gap: 15px;
}

.incident-item {
    display: flex;
    gap: 15px;
    align-items: center;
    padding: 15px;
    border-bottom: 1px dashed #cbb895;
}

.incident-icon {
    font-size: 30px;
}

.incident-info {
    flex: 1;
}

.incident-info h3 {
    font-size: 15px;
    margin: 0 0 5px;
    color: #8e2928;
}

.incident-info p {
    font-size: 12px;
    margin: 0 0 5px;
    line-height: 1.5;
}

.incident-info small {
    color: #8a7559;
}

.severity {
    color: #a3332d;
    font-size: 10px;
    font-weight: 800;
    text-transform: uppercase;
}

.final-warning {
    margin-top: 30px;
    background: #a7332c;
    color: white;
    padding: 18px;
    border-radius: 5px;
    font-weight: 700;
    font-size: 12px;
}

.footer {
    text-align: center;
    margin-top: 60px;
    padding: 25px;
    border-top: 1px solid #ffffff20;
    color: #e6c77e;
    font-size: 11px;
    letter-spacing: 1px;
}

.footer p {
    color: #a9bcae;
}

.footer small {
    color: #819887;
    letter-spacing: 0;
}

@media (max-width: 760px) {
    .profile-grid {
        grid-template-columns: 1fr;
    }

    .portrait-card {
        max-width: 480px;
        margin: auto;
        width: 100%;
    }

    .portrait-frame {
        height: 400px;
    }

    .stats-grid {
        grid-template-columns: 1fr;
    }

    .paper-card {
        padding: 20px;
    }

    .details > div {
        grid-template-columns: 110px 1fr;
    }

    .incident-item {
        flex-wrap: wrap;
    }

    .severity {
        margin-left: 45px;
    }

    .hero {
        margin-top: 40px;
    }

    .topbar {
        padding: 15px;
    }
}
</style>
