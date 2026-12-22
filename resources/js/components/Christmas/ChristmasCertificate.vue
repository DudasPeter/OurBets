<script setup>
import { Award, Printer, ShieldCheck, Star } from 'lucide-vue-next';
import { ref } from 'vue';

const revealed = ref(false);

const issueDate = new Date().toLocaleDateString('sk-SK', {
    day: 'numeric',
    month: 'long',
    year: 'numeric',
});

function revealCertificate() {
    revealed.value = true;
}

function printCertificate() {
    const certificate = document.querySelector('#print-certificate');

    if (!certificate) {
        console.error('Certifikát sa nenašiel.');
        return;
    }

    // Otvoríme samostatné tlačové okno.
    const printWindow = window.open('', '_blank', 'width=1200,height=850');

    if (!printWindow) {
        alert('Povoľ vyskakovacie okná pre tlač certifikátu.');
        return;
    }

    // Skopírujeme CSS aplikácie vrátane scoped štýlov komponentu.
    const styles = [...document.head.querySelectorAll('style, link[rel="stylesheet"]')].map((element) => element.outerHTML).join('\n');

    printWindow.document.open();

    printWindow.document.write(`
        <!DOCTYPE html>
        <html lang="sk">
        <head>
            <meta charset="UTF-8">
            <title>Certifikát - Zúbok</title>
            ${styles}

            <style>
                @page {
                    size: A4 landscape;
                    margin: 5mm;
                }

                html, body {
                    margin: 0 !important;
                    padding: 0 !important;
                    width: 100% !important;
                    background: white !important;
                }

                body {
                    display: block !important;
                }

                #print-certificate {
    display: block !important;
    width: 281mm !important;
    height: 194mm !important;
    margin: 0 !important;
    padding: 0 !important;
    overflow: hidden !important;
}

#print-certificate .certificate-paper {
    width: 281mm !important;
    height: 194mm !important;
    box-sizing: border-box !important;
    margin: 0 !important;
    padding: 3mm !important;
    transform: none !important;
    box-shadow: none !important;
    break-inside: avoid !important;
    print-color-adjust: exact !important;
    -webkit-print-color-adjust: exact !important;
}

#print-certificate .certificate-inner {
    width: 100% !important;
    height: 100% !important;
    min-height: 0 !important;
    box-sizing: border-box !important;
    overflow: hidden !important;
    padding: 5mm 10mm !important;
}

#print-certificate .certificate-body {
    padding: 5mm 0 !important;
}

#print-certificate .certificate-name {
    margin-top: 12px !important;
    font-size: 52px !important;
}

#print-certificate .certificate-description {
    margin-top: 10px !important;
    font-size: 13px !important;
    line-height: 1.5 !important;
}

#print-certificate .certificate-award {
    margin-top: 14px !important;
}

#print-certificate .certificate-validity {
    margin-top: 8px !important;
}

#print-certificate .certificate-footer {
    margin-top: 5px !important;
}

#print-certificate .certificate-bottom {
    margin-top: 12px !important;
    padding-top: 7px !important;
}

                @media print {
                    html, body {
                        width: 281mm !important;
                        height: 194mm !important;
                        overflow: hidden !important;
                    }
                }
            </style>
        </head>
        <body>
            ${certificate.outerHTML}
        </body>
        </html>
    `);

    printWindow.document.close();

    // Počkáme na načítanie štýlov a následne otvoríme tlač.
    printWindow.onload = async () => {
        if (printWindow.document.fonts?.ready) {
            await printWindow.document.fonts.ready;
        }

        setTimeout(() => {
            printWindow.focus();
            printWindow.print();
        }, 500);
    };
}
</script>

<template>
    <section class="certificate-section mx-auto w-full max-w-5xl px-4 py-16">
        <!-- Úvodné odhalenie -->
        <div v-if="!revealed" class="text-center">
            <div class="mx-auto mb-6 flex h-20 w-20 items-center justify-center rounded-full border border-amber-400/40 bg-amber-500/10">
                <Award :size="42" class="text-amber-300" />
            </div>

            <div class="text-xs font-black tracking-[.3em] text-amber-300">OPERATION ZÚBOK</div>

            <h2 class="mt-3 font-serif text-3xl font-bold text-white sm:text-4xl">MISIA DOKONČENÁ</h2>

            <p class="mx-auto mt-4 max-w-lg text-sm leading-7 text-red-100/70">
                Všetky bezpečnostné protokoly boli splnené. Santa Claus vydal oficiálne rozhodnutie. Pre agentku Zúbok čaká posledné prekvapenie.
            </p>

            <button
                @click="revealCertificate"
                class="mt-8 inline-flex items-center gap-3 rounded-xl border border-amber-300/50 bg-amber-500 px-7 py-4 text-xs font-black tracking-widest text-red-950 shadow-lg shadow-amber-950/20 transition hover:-translate-y-1 hover:bg-amber-300"
            >
                <Award :size="19" />
                ZÍSKAŤ SANTOV CERTIFIKÁT
            </button>
        </div>

        <!-- Samotný certifikát -->
        <div v-else class="certificate-reveal">
            <div class="mb-8 text-center">
                <div class="text-xs font-black tracking-[.3em] text-amber-300">SEVERNÝ PÓL • CENTRÁLA</div>
                <h2 class="mt-2 font-serif text-3xl font-bold text-white">Oficiálne vyznamenanie</h2>
            </div>

            <div id="print-certificate" class="certificate-print-area">
                <div class="certificate-paper">
                    <div class="certificate-inner">
                        <div class="certificate-top">
                            <div class="certificate-emblem">
                                <Star :size="24" />
                            </div>

                            <div class="certificate-office">
                                SEVERNÝ PÓL
                                <span>ÚRAD SANTOVÝCH ZÁLEŽITOSTÍ</span>
                            </div>

                            <div class="certificate-line"></div>
                        </div>

                        <div class="certificate-body">
                            <div class="certificate-small">TÝMTO SA SLÁVNOSTNE UDEĽUJE</div>

                            <h1 class="certificate-title">ČESTNÝ TITUL</h1>

                            <div class="certificate-rank">AGENTKY SEVERNÉHO PÓLU</div>

                            <div class="certificate-name">Zúbok</div>

                            <p class="certificate-description">
                                Za mimoriadne zásluhy v oblasti vianočnej neposlušnosti, nadmernej konzumácie koláčikov a opakovaného ohrozovania
                                Santovho nervového systému.
                            </p>

                            <div class="certificate-award">
                                <ShieldCheck :size="20" />
                                <span> OFICIÁLNE SCHVÁLENÉ SANTOM CLAUSOM </span>
                            </div>

                            <p class="certificate-validity">Udelené s platnosťou na večnosť.</p>
                        </div>

                        <div class="certificate-footer">
                            <div class="certificate-signature">
                                <div class="signature-name">Santa Claus</div>
                                <div class="signature-line"></div>
                                <span>VRCHNÝ KOMISÁR SEVERNÉHO PÓLU</span>
                            </div>

                            <div class="certificate-seal">
                                <div class="seal-inner">
                                    <Star :size="23" />
                                    <span>SANTA</span>
                                    <small>APPROVED</small>
                                </div>
                            </div>

                            <div class="certificate-date">
                                <div>{{ issueDate }}</div>
                                <span>DÁTUM VYDANIA</span>
                            </div>
                        </div>

                        <div class="certificate-bottom">OPERATION ZÚBOK • CLASSIFIED CHRISTMAS DOCUMENT</div>
                    </div>
                </div>
            </div>

            <div class="mt-8 flex flex-wrap justify-center gap-3 print:hidden">
                <button
                    @click="printCertificate"
                    class="inline-flex items-center gap-2 rounded-xl bg-amber-500 px-6 py-3 text-xs font-black tracking-wider text-red-950 transition hover:bg-amber-300"
                >
                    <Printer :size="18" />
                    VYTLAČIŤ / ULOŽIŤ PDF
                </button>

                <button
                    @click="revealed = false"
                    class="rounded-xl border border-white/15 px-6 py-3 text-xs font-bold tracking-wider text-white/70 transition hover:bg-white/10"
                >
                    ZAVRIEŤ CERTIFIKÁT
                </button>
            </div>
        </div>
    </section>
</template>

<style scoped>
.certificate-reveal {
    animation: certificate-enter 1s ease both;
}

@keyframes certificate-enter {
    from {
        opacity: 0;
        transform: translateY(25px) scale(0.97);
    }
    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}

.certificate-paper {
    position: relative;
    padding: 14px;
    background: #d7b979;
    box-shadow: 0 25px 70px rgba(0, 0, 0, 0.35);
    transform: rotate(-0.3deg);
}

.certificate-inner {
    position: relative;
    overflow: hidden;
    border: 2px solid #98743c;
    outline: 1px solid #98743c;
    outline-offset: -8px;
    padding: 42px 32px 28px;
    background:
        radial-gradient(ellipse at 50% 40%, rgba(255, 255, 255, 0.55), transparent 70%), linear-gradient(135deg, #f8edcf, #ead7a8 50%, #f8edcf);
    color: #543c23;
    text-align: center;
}

.certificate-top {
    display: flex;
    flex-direction: column;
    align-items: center;
}

.certificate-emblem {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 52px;
    height: 52px;
    border: 2px solid #a77c35;
    border-radius: 50%;
    color: #9c702e;
}

.certificate-office {
    margin-top: 12px;
    font-family: Georgia, serif;
    font-size: 19px;
    font-weight: 900;
    letter-spacing: 0.16em;
}

.certificate-office span {
    display: block;
    margin-top: 5px;
    font-family: sans-serif;
    font-size: 9px;
    letter-spacing: 0.2em;
}

.certificate-line {
    width: 65%;
    height: 1px;
    margin-top: 22px;
    background: #a77c35;
}

.certificate-body {
    padding: 30px 0;
}

.certificate-small {
    font-size: 10px;
    font-weight: 900;
    letter-spacing: 0.2em;
}

.certificate-title {
    margin-top: 17px;
    font-family: Georgia, serif;
    font-size: clamp(29px, 5vw, 48px);
    font-weight: 900;
    letter-spacing: 0.06em;
}

.certificate-rank {
    margin-top: 7px;
    font-size: 12px;
    font-weight: 900;
    letter-spacing: 0.18em;
}

.certificate-name {
    margin-top: 25px;
    font-family: Georgia, serif;
    font-size: clamp(40px, 8vw, 66px);
    font-style: italic;
    font-weight: 700;
    color: #8d2926;
}

.certificate-description {
    max-width: 580px;
    margin: 20px auto 0;
    font-family: Georgia, serif;
    font-size: 15px;
    line-height: 1.9;
}

.certificate-award {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 9px;
    margin-top: 28px;
    color: #8a682e;
    font-size: 10px;
    font-weight: 900;
    letter-spacing: 0.1em;
}

.certificate-validity {
    margin-top: 18px;
    font-family: Georgia, serif;
    font-size: 13px;
    font-style: italic;
}

.certificate-footer {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    align-items: end;
    gap: 12px;
    margin-top: 15px;
}

.certificate-signature,
.certificate-date {
    font-size: 9px;
    font-weight: 800;
    letter-spacing: 0.08em;
}

.signature-name {
    margin-bottom: 4px;
    font-family: cursive;
    font-size: 26px;
    font-weight: 700;
    font-style: italic;
    color: #8d2926;
}

.signature-line {
    height: 1px;
    margin-bottom: 7px;
    background: #98743c;
}

.certificate-date {
    padding-bottom: 5px;
}

.certificate-date div {
    margin-bottom: 8px;
    font-family: Georgia, serif;
    font-size: 13px;
    font-weight: 700;
}

.certificate-seal {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 86px;
    height: 86px;
    border-radius: 50%;
    background: radial-gradient(circle at 35% 30%, #c94b40, #851b20 65%, #581319);
    color: #f3d48d;
    box-shadow: 0 5px 12px rgba(74, 20, 15, 0.35);
    transform: rotate(-10deg);
}

.seal-inner {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    width: 72px;
    height: 72px;
    border: 1px dashed #e7c77f;
    border-radius: 50%;
}

.seal-inner span {
    margin-top: 2px;
    font-size: 11px;
    font-weight: 900;
    letter-spacing: 0.12em;
}

.seal-inner small {
    font-size: 7px;
    letter-spacing: 0.1em;
}

.certificate-bottom {
    margin-top: 28px;
    padding-top: 12px;
    border-top: 1px solid rgba(152, 116, 60, 0.6);
    font-size: 8px;
    font-weight: 900;
    letter-spacing: 0.18em;
}

@media (max-width: 520px) {
    .certificate-paper {
        padding: 8px;
    }

    .certificate-inner {
        padding: 30px 18px 22px;
    }

    .certificate-description {
        font-size: 13px;
    }

    .certificate-footer {
        grid-template-columns: 1fr auto;
    }

    .certificate-date {
        grid-column: 1 / -1;
        grid-row: 2;
    }

    .certificate-seal {
        grid-column: 2;
        grid-row: 1;
    }
}
</style>
