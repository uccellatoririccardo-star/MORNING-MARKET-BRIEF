# MORNING-MARKET-BRIEF
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Market Brief – 9 Nov 2025</title>
    <!-- Chosen Palette: Warm Neutral & Emerald (BG: stone-50, Cards: white, Text: stone-800, Accent: emerald-700) -->
    <!-- Application Structure Plan: Ho progettato un'architettura a schede (Sintesi, Focus, Outlook) invece di una semplice trasposizione lineare del report. Questo permette all'utente di scegliere il livello di profondità desiderato (panoramica, analisi settoriale, o prospettive). La navigazione è gestita via JS per mostrare/nascondere sezioni (SPA), rendendo l'esplorazione fluida. Le interazioni (grafici, sotto-schede settoriali, liste a comparsa) sono progettate per chiarire i concetti chiave (es. vulnerabilità, forze opposte, rischi) e rendere i dati qualitativi più digeribili. Questa struttura non lineare e orientata ai compiti migliora l'usabilità rispetto alla lettura di un documento statico. -->
    <!-- Visualization & Content Choices:
        - Info: Vulnerabilità asset (Growth, Tech, etc.). Goal: Informare. Viz: Grafico a Barre (Chart.js). Interaction: Tooltip. Justification: Visualizza rapidamente il testo qualitativo sulla vulnerabilità. Library: Chart.js (Canvas).
        - Info: Trend Rendimenti vs Petrolio. Goal: Confrontare. Viz: Grafico a Barre Raggruppato (Chart.js) con dati rappresentativi. Interaction: Tooltip. Justification: Fornisce un'ancora visiva alla sintesi testuale. Library: Chart.js (Canvas).
        - Info: Forze opposte (Banche) e Contraddizione (Energia). Goal: Organizzare. Viz: Diagrammi HTML/Tailwind (Flexbox). Interaction: Statica. Justification: Rappresenta visivamente i conflitti centrali descritti, meglio di un elenco puntato. Library: HTML/Tailwind.
        - Info: Rischi trimestrali (4 fattori). Goal: Organizzare. Viz: Lista Interattiva (Accordion). Interaction: Click per espandere/comprimere dettagli. Justification: Evita un "muro di testo", permette all'utente di focalizzarsi su un rischio alla volta. Library: Vanilla JS (DOM).
        - Info: Posizionamento (Banche, Utility). Goal: Informare. Viz: Semplici Schede (Tabs). Interaction: Click per mostrare contenuto. Justification: Organizza le due raccomandazioni in modo pulito. Library: Vanilla JS (DOM).
    -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@3.7.1/dist/chart.min.js"></script>
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
        }

        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 350px;
        }

        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
            }
        }

        [data-page] {
            display: none;
        }

        [data-page].active {
            display: block;
        }

        .nav-button {
            transition: all 0.2s ease-in-out;
        }

        .nav-button.active {
            background-color: #059669; 
            color: white;
            box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
        }
        
        .nav-button:not(.active):hover {
            background-color: #f3f4f6;
        }

        .sub-nav-button {
            transition: all 0.2s ease-in-out;
            border-bottom: 2px solid transparent;
        }
        
        .sub-nav-button.active {
            border-bottom-color: #059669;
            color: #059669;
            font-weight: 600;
        }

        .sub-nav-button:not(.active):hover {
            color: #374151;
            border-bottom-color: #d1d5db;
        }
        
        .risk-item-title {
            cursor: pointer;
            transition: background-color 0.2s;
        }
        
        .risk-item-title:hover {
            background-color: #fafafa;
        }
        
        .risk-item-detail {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s ease-out;
        }
        
        .risk-item.open .risk-item-detail {
            max-height: 500px;
            transition: max-height 0.4s ease-in;
        }
        
        .risk-item.open .risk-arrow {
            transform: rotate(90deg);
        }
        
        .risk-arrow {
            transition: transform 0.3s ease-in-out;
        }
    </style>
</head>
<body class="bg-stone-50 text-stone-800 antialiased">

    <div class="container mx-auto p-4 md:p-8 max-w-7xl">
        
        <header class="mb-8">
            <h1 class="text-3xl md:text-4xl font-bold text-emerald-800 mb-2">Market Brief Interattivo</h1>
            <p class="text-lg text-stone-600">📅 Domenica 9 novembre 2025</p>
        </header>

        <nav class="flex flex-wrap gap-2 mb-8">
            <button class="nav-button active py-2 px-4 rounded-lg font-semibold bg-white text-stone-700 shadow-sm border border-stone-200" data-tab-target="sintesi">
                Sintesi Globale
            </button>
            <button class="nav-button py-2 px-4 rounded-lg font-semibold bg-white text-stone-700 shadow-sm border border-stone-200" data-tab-target="focus">
                Focus Italia/Europa
            </button>
            <button class="nav-button py-2 px-4 rounded-lg font-semibold bg-white text-stone-700 shadow-sm border border-stone-200" data-tab-target="outlook">
                Outlook & Rischi
            </button>
        </nav>

        <main>
            <section id="page-sintesi" data-page="sintesi" class="active">
                <p class="text-lg text-stone-700 mb-6">
                    Una panoramica dei principali movimenti di mercato globali, del sentiment degli investitori e delle dinamiche di valutazione. Questa sezione riassume i punti chiave del "Morning Brief" per una visione d'insieme.
                </p>
                
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    
                    <div class="bg-white p-6 rounded-lg shadow-md border border-stone-100">
                        <h2 class="text-xl font-bold text-emerald-700 mb-3">Flussi & Mercati</h2>
                        <ul class="list-disc list-outside pl-5 space-y-2 text-stone-700">
                            <li>Flussi azionari globali deboli ma non assenti; si nota un <span class="font-semibold">riassetto</span> più che un abbandono.</li>
                            <li>Interesse in aumento per <span class="font-semibold">obbligazioni a breve termine</span> e strumenti a minor rischio.</li>
                            <li>Mercati obbligazionari mostrano <span class="font-semibold">crescente oscillazione</span> nei rendimenti.</li>
                            <li>Petrolio segnala <span class="font-semibold">offerta in eccesso</span> e domanda piatta.</li>
                        </ul>
                    </div>

                    <div class="bg-white p-6 rounded-lg shadow-md border border-stone-100">
                        <h2 class="text-xl font-bold text-emerald-700 mb-3">Politica Monetaria & Valutazioni</h2>
                        <ul class="list-disc list-outside pl-5 space-y-2 text-stone-700">
                            <li>Consensus: il ciclo di <span class="font-semibold">allentamento globale</span> potrebbe essere <span class="font-semibold">prossimo al termine</span>.</li>
                            <li>Implicazione: i tassi non scenderanno ulteriormente come sperato, cambiando la dinamica del rischio.</li>
                            <li>Valutazioni elevate nel <span class="font-semibold">settore tech</span> sotto esame; richiesta maggiore evidenza di guadagni sostenibili.</li>
                        </ul>
                    </div>
                    
                    <div class="bg-white p-6 rounded-lg shadow-md border border-stone-100 md:col-span-1">
                        <h2 class="text-xl font-bold text-emerald-700 mb-3">Grafico Vulnerabilità Asset</h2>
                        <p class="text-sm text-stone-600 mb-4">Visualizzazione qualitativa degli asset considerati più vulnerabili in uno scenario di tassi che non scendono.</p>
                        <div class="chart-container" style="max-width: 500px;">
                            <canvas id="vulnerabilityChart"></canvas>
                        </div>
                    </div>

                    <div class="bg-white p-6 rounded-lg shadow-md border border-stone-100 md:col-span-1">
                        <h2 class="text-xl font-bold text-emerald-700 mb-3">Trend di Mercato Rappresentativi</h2>
                        <p class="text-sm text-stone-600 mb-4">Dati illustrativi per i trend descritti (Rendimenti Obbligazionari in rialzo vs. Prezzi Petrolio in calo).</p>
                        <div class="chart-container" style="max-width: 500px;">
                            <canvas id="trendsChart"></canvas>
                        </div>
                    </div>

                    <div class="bg-white p-6 rounded-lg shadow-md border border-stone-100 md:col-span-2">
                        <h2 class="text-xl font-bold text-emerald-700 mb-3">📌 Briefing Italia / Europa</h2>
                        <ul class="grid grid-cols-1 sm:grid-cols-2 gap-4 text-stone-700">
                            <li><strong class="text-emerald-800">Banche:</strong> Supportano il digital euro, ma segnalano necessità di diluire i costi di implementazione.</li>
                            <li><strong class="text-emerald-800">Obbligazioni:</strong> Rendimenti sovrani europei in salita. Spread periferici sotto osservazione.</li>
                            <li><strong class="text-emerald-800">Energia:</strong> Debolezza petrolio pesa sul settore. Utility "green" emergono come resilienti.</li>
                            <li><strong class="text-emerald-800">BCE:</strong> Approccio "data-dependent" attendista. Comunicazioni future chiave per le aspettative sui tassi.</li>
                        </ul>
                    </div>

                </div>
            </section>

            <section id="page-focus" data-page="focus" class="hidden">
                <p class="text-lg text-stone-700 mb-6">
                    Analisi dettagliata dei settori chiave in Italia e in Europa, esaminando le sfide strutturali, i contesti di rischio e le dinamiche specifiche. Seleziona un settore per approfondire.
                </p>

                <nav class="flex flex-wrap gap-x-6 gap-y-2 mb-6 border-b border-stone-300">
                    <button class="sub-nav-button active py-3 px-1 text-stone-600" data-sector-target="globale">Contesto Globale</button>
                    <button class="sub-nav-button py-3 px-1 text-stone-600" data-sector-target="bancario">Bancario</button>
                    <button class="sub-nav-button py-3 px-1 text-stone-600" data-sector-target="obbligazionario">Obbligazionario</button>
                    <button class="sub-nav-button py-3 px-1 text-stone-600" data-sector-target="energia">Energia</button>
                    <button class="sub-nav-button py-3 px-1 text-stone-600" data-sector-target="bce">Politica BCE</button>
                </nav>
                
                <div id="sector-content" class="bg-white p-6 rounded-lg shadow-md border border-stone-100 min-h-[300px]">
                </div>
            </section>

            <section id="page-outlook" data-page="outlook" class="hidden">
                <p class="text-lg text-stone-700 mb-6">
                    Prospettive trimestrali per l'Europa, scenario di base, posizionamento consigliato e un'analisi interattiva dei principali fattori di rischio da monitorare.
                </p>
                
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    
                    <div class="lg:col-span-2 space-y-6">
                        <div class="bg-white p-6 rounded-lg shadow-md border border-stone-100">
                            <h2 class="text-xl font-bold text-emerald-700 mb-3">Scenario Base Trimestrale</h2>
                            <p class="text-stone-700">Lo scenario più probabile rimane quello di <span class="font-semibold text-emerald-800">tassi in Europa stabili o in lieve aumento</span>, in presenza di inflazione che si rifiuta di scendere rapidamente e di una crescita economica che resta modesta.</p>
                        </div>
                        
                        <div class="bg-white p-6 rounded-lg shadow-md border border-stone-100">
                            <h2 class="text-xl font-bold text-emerald-700 mb-4">Posizionamento Consigliato</h2>
                            
                            <nav class="flex gap-2 mb-4">
                                <button class="outlook-tab-button active sub-nav-button py-2 px-3" data-outlook-target="pos-banche">Banche</button>
                                <button class="outlook-tab-button sub-nav-button py-2 px-3" data-outlook-target="pos-utility">Utility</button>
                            </nav>
                            
                            <div id="pos-banche" class="outlook-tab-content">
                                <p class="text-stone-700">Per le banche italiane, chi ha <span class="font-semibold">bilanci solidi</span>, <span class="font-semibold">trasformazione digitale</span> in corso e <span class="font-semibold">diversificazione</span> dei ricavi sarà meglio posizionata.</p>
                            </div>
                            
                            <div id="pos-utility" class="outlook-tab-content hidden">
                                <p class="text-stone-700">Per le utility, il profilo rischio/rendimento è <span class="font-semibold">più favorevole per quelle orientate alla transizione energetica</span> rispetto alle società integrate petrolifere.</p>
                            </div>
                        </div>
                        
                        <div class="bg-white p-6 rounded-lg shadow-md border border-stone-100">
                            <h2 class="text-xl font-bold text-emerald-700 mb-3">Conclusione Strategica</h2>
                            <p class="text-stone-700">In tale contesto, la <span class="font-semibold">selezione</span> degli investimenti, la conservazione di una parte di <span class="font-semibold">liquidità</span> e un’attenta <span class="font-semibold">gestione della duration</span> restano elementi essenziali per affrontare il prossimo periodo con maggiore tranquillità e preparazione.</p>
                        </div>
                    </div>
                    
                    <div class="lg:col-span-1 bg-white p-6 rounded-lg shadow-md border border-stone-100">
                        <h2 class="text-xl font-bold text-emerald-700 mb-4">Fattori di Rischio da Monitorare</h2>
                        <p class="text-sm text-stone-600 mb-4">Clicca su ciascun rischio per espandere e leggere i dettagli.</p>
                        <div id="risk-list" class="space-y-2">
                        </div>
                    </div>
                </div>
            </section>
        </main>

    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {

            const sectorData = {
                globale: `
                    <h3 class="text-lg font-semibold text-emerald-800 mb-3">Contesto Globale e Impatto sul Tech</h3>
                    <p class="text-stone-700 space-y-3">
                        <p>In un momento in cui i mercati globali mostrano segni di affaticamento, l'Italia e l'Europa affrontano una trama di sfide e opportunità. Negli Stati Uniti, l'impasse politica e la carenza di dati economici ufficiali stanno facendo aumentare la prudenza.</p>
                        <p>La corsa delle azioni tecnologiche, alimentata dalle aspettative sull'IA, viene ora interrogata sul piano della sostenibilità. A fronte di valutazioni elevate, anche asset tradizionalmente sicuri stanno richiedendo una maggiore verifica.</p>
                    </p>
                `,
                bancario: `
                    <h3 class="text-lg font-semibold text-emerald-800 mb-4">Settore Bancario Italiano: Forze Contrapposte</h3>
                    <p class="text-stone-700 mb-4">Il settore è esposto a due forze: margini da interesse più favorevoli e, al contempo, incertezza sui costi di raccolta e sulla qualità del credito in un'economia che rallenta.</p>
                    
                    <div class="flex flex-col md:flex-row gap-4 justify-center text-center">
                        <div class="flex-1 p-4 border border-green-300 bg-green-50 rounded-lg">
                            <h4 class="font-semibold text-green-800">Forza Positiva</h4>
                            <p class="text-sm text-green-700">Margini da interesse più favorevoli rispetto all'era dei tassi bassissimi.</p>
                        </div>
                        <div class="flex items-center justify-center text-2xl font-bold text-stone-500 md:rotate-0 rotate-90">&leftrightarrow;</div>
                        <div class="flex-1 p-4 border border-red-300 bg-red-50 rounded-lg">
                            <h4 class="font-semibold text-red-800">Forza Negativa</h4>
                            <p class="text-sm text-red-700">Incertezza su costi di raccolta e qualità del credito (economia in rallentamento).</p>
                        </div>
                    </div>
                    
                    <div class="mt-4 text-stone-700 space-y-2">
                        <p><strong class="text-emerald-800">Meglio Posizionate:</strong> Banche con trasformazione digitale avviata e ricavi diversificati (commissioni, servizi).</p>
                        <p><strong class="text-red-800">Vulnerabili:</strong> Banche dipendenti dalla struttura tradizionale, specialmente in caso di shock esterni.</p>
                    </div>
                `,
                obbligazionario: `
                    <h3 class="text-lg font-semibold text-emerald-800 mb-3">Mercato Obbligazionario Periferico</h3>
                    <p class="text-stone-700 space-y-3">
                        <p>L'Europa periferica, Italia inclusa, gestisce un contesto in cui i rendimenti sono saliti e la <span class="font-semibold">duration è diventata un fattore di rischio</span>.</p>
                        <p>I titoli di Stato italiani, pur con spread contenuti, richiedono monitoraggio attento. Un <span class="font-semibold">repentino rialzo globale dei tassi</span> può provocare una compressione del valore dei portafogli e un aumento dei costi di finanziamento domestici.</p>
                    </p>
                `,
                energia: `
                    <h3 class="text-lg font-semibold text-emerald-800 mb-4">Settore Energia: La Doppia Contraddizione</h3>
                    <p class="text-stone-700 mb-4">Il settore vive una contraddizione evidente tra le società tradizionali e quelle orientate alla decarbonizzazione.</p>
                    
                    <div class="flex flex-col md:flex-row gap-4 justify-center text-left">
                        <div class="flex-1 p-4 border border-red-300 bg-red-50 rounded-lg">
                            <h4 class="font-semibold text-red-800">Integrate Tradizionali</h4>
                            <p class="text-sm text-red-700">Penalizzate dal calo dei prezzi delle materie prime.</p>
                        </div>
                        <div class="flex items-center justify-center text-2xl font-bold text-stone-500">&vltri;</div>
                        <div class="flex-1 p-4 border border-green-300 bg-green-50 rounded-lg">
                            <h4 class="font-semibold text-green-800">Utility "Green"</h4>
                            <p class="text-sm text-green-700">Favorite dalla spinta regolatoria verso la decarbonizzazione.</p>
                        </div>
                    </div>
                    
                    <div class="mt-4 text-stone-700 space-y-2">
                        <p>In Italia, aziende come Enel ed Edison stanno rimodellando i piani industriali verso <span class="font-semibold">efficienza, riduzione del debito e rinnovabili</span>.</p>
                        <p><strong class="text-red-800">Rischio:</strong> Politiche energetiche domestiche che potrebbero comprimere i margini.</p>
                    </div>
                `,
                bce: `
                    <h3 class="text-lg font-semibold text-emerald-800 mb-3">Politica Monetaria BCE</h3>
                    <p class="text-stone-700 space-y-3">
                        <p>La politica BCE resta condizionata dalla <span class="font-semibold">traiettoria dell'inflazione</span> e dalla <span class="font-semibold">stabilità del sistema finanziario</span>.</p>
                        <p>La BCE ha indicato che la normalizzazione del bilancio e del credito sarà <span class="font-semibold">graduale</span>. Questo è un segnale che <span class="font-semibold">non è in vista un ribasso dei tassi a breve</span>, ma la vigilanza resta alta.</p>
                        <p><strong class="text-emerald-800">Scenario Base:</strong> Tassi stabili o moderatamente più alti, aumentando la vulnerabilità di asset a lungo termine o fortemente levereggiati.</p>
                    </p>
                `
            };
            
            const riskData = [
                {
                    id: 'risk1',
                    title: 'Rialzo Rendimenti Globali',
                    detail: 'Un rialzo imprevisto dei rendimenti globali potrebbe comprimere il valore di asset finanziari e obbligazioni.'
                },
                {
                    id: 'risk2',
                    title: 'Peggioramento Macro Globale',
                    detail: 'Un peggioramento macroeconomico globale più rapido di quello atteso impatterebbe la crescita e gli utili aziendali.'
                },
                {
                    id: 'risk3',
                    title: 'Interventi Regolatori (Energia)',
                    detail: 'Interventi regolatori in Europa/Italia che comprimono gli utili nel settore energia, alterando il profilo di rischio delle utility.'
                },
                {
                    id: 'risk4',
                    title: 'Correzione Tech/IA',
                    detail: 'Una correzione estesa nel settore tech/IA potrebbe trascinare i mercati globali verso una fase più volatile.'
                }
            ];

            const chartColors = ['#059669', '#ef4444', '#f59e0b', '#3b82f6'];

            function initVulnerabilityChart() {
                const ctx = document.getElementById('vulnerabilityChart');
                if (!ctx) return;
                
                new Chart(ctx.getContext('2d'), {
                    type: 'bar',
                    data: {
                        labels: ['Asset Growth', 'Tech', 'Duration Lunga'],
                        datasets: [{
                            label: 'Vulnerabilità Percepita',
                            data: [10, 9, 8],
                            backgroundColor: [chartColors[0], chartColors[2], chartColors[3]],
                            borderRadius: 4,
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        indexAxis: 'y',
                        plugins: {
                            legend: { display: false },
                            tooltip: {
                                callbacks: {
                                    label: (context) => ` Livello di Vulnerabilità: ${context.formattedValue}`
                                }
                            }
                        },
                        scales: {
                            x: {
                                title: { display: true, text: 'Livello Vulnerabilità (Qualitativo)' },
                                beginAtZero: true
                            },
                            y: {
                                grid: { display: false }
                            }
                        }
                    }
                });
            }

            function initTrendsChart() {
                const ctx = document.getElementById('trendsChart');
                if (!ctx) return;
                
                new Chart(ctx.getContext('2d'), {
                    type: 'bar',
                    data: {
                        labels: ['Periodo Precedente', 'Periodo Attuale'],
                        datasets: [
                            {
                                label: 'Rendimenti Obbligazionari',
                                data: [2.5, 3.5],
                                backgroundColor: chartColors[1], 
                                borderRadius: 4
                            },
                            {
                                label: 'Prezzo Petrolio',
                                data: [85, 75],
                                backgroundColor: chartColors[0], 
                                borderRadius: 4
                            }
                        ]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: { position: 'bottom' },
                            tooltip: {
                                mode: 'index',
                                intersect: false
                            }
                        },
                        scales: {
                            x: { grid: { display: false } },
                            y: {
                                title: { display: true, text: 'Valore / Punti %' },
                                beginAtZero: true
                            }
                        }
                    }
                });
            }

            function initPageNavigation() {
                const navButtons = document.querySelectorAll('.nav-button');
                const pages = document.querySelectorAll('[data-page]');
                
                navButtons.forEach(button => {
                    button.addEventListener('click', () => {
                        const targetPageId = button.dataset.tabTarget;
                        
                        pages.forEach(page => {
                            page.classList.toggle('active', page.dataset.page === targetPageId);
                        });
                        
                        navButtons.forEach(btn => {
                            btn.classList.toggle('active', btn.dataset.tabTarget === targetPageId);
                        });
                    });
                });
            }

            function initSectorNavigation() {
                const sectorButtons = document.querySelectorAll('.sub-nav-button[data-sector-target]');
                const sectorContentEl = document.getElementById('sector-content');
                
                function updateSectorContent(sectorId) {
                    if (sectorData[sectorId]) {
                        sectorContentEl.innerHTML = sectorData[sectorId];
                    }
                    
                    sectorButtons.forEach(btn => {
                        btn.classList.toggle('active', btn.dataset.sectorTarget === sectorId);
                    });
                }
                
                sectorButtons.forEach(button => {
                    button.addEventListener('click', () => {
                        updateSectorContent(button.dataset.sectorTarget);
                    });
                });

                updateSectorContent('globale');
            }
            
            function initOutlookTabs() {
                const tabButtons = document.querySelectorAll('.outlook-tab-button');
                const tabContents = document.querySelectorAll('.outlook-tab-content');
                
                tabButtons.forEach(button => {
                    button.addEventListener('click', () => {
                        const targetId = button.dataset.outlookTarget;
                        
                        tabContents.forEach(content => {
                            content.classList.toggle('hidden', content.id !== targetId);
                        });
                        
                        tabButtons.forEach(btn => {
                            btn.classList.toggle('active', btn.dataset.outlookTarget === targetId);
                        });
                    });
                });
            }
            
            function initRiskList() {
                const riskListEl = document.getElementById('risk-list');
                if (!riskListEl) return;
                
                riskListEl.innerHTML = riskData.map(risk => `
                    <div class="risk-item border border-stone-200 rounded-lg bg-white" id="${risk.id}">
                        <div class="risk-item-title p-4 flex justify-between items-center">
                            <span class="font-semibold text-stone-700">${risk.title}</span>
                            <span class="risk-arrow text-emerald-700 text-xl font-bold transition-transform duration-300">&rsaquo;</span>
                        </div>
                        <div class="risk-item-detail px-4 pb-4">
                            <p class="text-stone-600">${risk.detail}</p>
                        </div>
                    </div>
                `).join('');
                
                riskListEl.addEventListener('click', (e) => {
                    const titleEl = e.target.closest('.risk-item-title');
                    if (titleEl) {
                        const itemEl = titleEl.closest('.risk-item');
                        itemEl.classList.toggle('open');
                    }
                });
            }

            initPageNavigation();
            initSectorNavigation();
            initOutlookTabs();
            initRiskList();
            initVulnerabilityChart();
            initTrendsChart();
        });
    </script>

</body>
</html>
