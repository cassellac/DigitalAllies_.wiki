<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Digital Allies: Real World Engineering</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <!-- Fonts: Montserrat, Inter, JetBrains Mono -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&family=JetBrains+Mono:wght@400;700&family=Montserrat:wght@500;700;800&display=swap" rel="stylesheet">

    <!-- Design Configuration -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primaryNavy: '#0F172A',
                        royalBlue: '#206CD6',
                        deepLavender: '#715CAB',
                        cloudBlue: '#E0F2FE',
                        glassWhite: 'rgba(255, 255, 255, 0.1)',
                        glassBorder: 'rgba(255, 255, 255, 0.2)'
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        header: ['Montserrat', 'sans-serif'],
                        code: ['JetBrains Mono', 'monospace'],
                    }
                }
            }
        }
    </script>

    <!-- Custom CSS for Chart Containers & Glassmorphism -->
    <style>
        body {
            background-color: #0F172A; /* Primary Navy */
            color: #ffffff;
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
        }

        /* Chart Container Strategy: Responsive & Constrained */
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            height: 350px; /* Mobile height */
            margin-left: auto;
            margin-right: auto;
        }
        
        @media (min-width: 768px) {
            .chart-container {
                height: 400px; /* Tablet/Desktop height */
            }
        }

        /* Glassmorphism Classes */
        .glass-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.15);
            border-radius: 1rem;
            box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
        }

        .vision-gradient-text {
            background: linear-gradient(135deg, #206CD6 0%, #715CAB 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .vision-gradient-bg {
            background: linear-gradient(135deg, #206CD6 0%, #715CAB 100%);
        }

        .glow-divider {
            height: 1px;
            background: linear-gradient(90deg, transparent, #206CD6, transparent);
            margin: 2rem 0;
        }

        /* Scrollbar Styling */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0F172A;
        }
        ::-webkit-scrollbar-thumb {
            background: #206CD6;
            border-radius: 4px;
        }
    </style>
    <!-- 
        Palette Used: "Vision Gradient" (High Contrast/Vibrant)
        Primary: #0F172A (Navy)
        Accent 1: #206CD6 (Royal Blue)
        Accent 2: #715CAB (Deep Lavender)
    -->
</head>
<body class="antialiased selection:bg-royalBlue selection:text-white">

    <!-- Navigation -->
    <nav class="sticky top-0 z-50 glass-card m-4 px-6 py-4 flex justify-between items-center max-w-7xl mx-auto">
        <div class="font-header font-bold text-xl tracking-tight">
            <span class="text-royalBlue">Digital</span>Allies
        </div>
        <div class="hidden md:flex space-x-6 text-sm font-semibold text-gray-300">
            <a href="#context" class="hover:text-royalBlue transition">Context</a>
            <a href="#bridge" class="hover:text-royalBlue transition">The Bridge</a>
            <a href="#casestudy" class="hover:text-royalBlue transition">Case Study</a>
            <a href="#accessibility" class="hover:text-royalBlue transition">Inclusion</a>
        </div>
        <button class="vision-gradient-bg px-4 py-2 rounded-lg font-bold text-sm hover:opacity-90 transition shadow-lg shadow-royalBlue/20">
            Get Audit
        </button>
    </nav>

    <!-- Main Content Wrapper -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-24">

        <!-- Header / Hook Section -->
        <header class="text-center space-y-6 pt-10">
            <div class="inline-block px-3 py-1 rounded-full border border-royalBlue/30 bg-royalBlue/10 text-royalBlue text-xs font-code mb-4">
                // ENGINEERING FOR THE REAL WORLD
            </div>
            <h1 class="font-header text-4xl md:text-6xl font-extrabold tracking-tight">
                Digital Solutions for the <br>
                <span class="vision-gradient-text">Kingman Context</span>
            </h1>
            <p class="max-w-2xl mx-auto text-lg text-gray-300 leading-relaxed">
                We don't build for abstract users. We build for neighbors, retirees, and local entrepreneurs. 
                In a region defined by <span class="text-white font-bold">114°F heat</span> and specific demographic needs, 
                generic software isn't enough. We engineer accessible, bilingual bridges.
            </p>
        </header>

        <div class="glow-divider"></div>

        <!-- Section 1: The Kingman Context -->
        <section id="context" class="scroll-mt-24">
            <div class="text-left mb-10">
                <h2 class="font-header text-3xl font-bold mb-4">Defining Our Reality</h2>
                <p class="text-gray-400 max-w-3xl">
                    Kingman's demographics define our technical requirements. With a significant senior population and a growing Hispanic community, 
                    <span class="text-royalBlue font-bold">accessibility</span> and <span class="text-deepLavender font-bold">bilingual support</span> 
                    are not optional features—they are structural necessities.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <!-- Chart: Age Demographics -->
                <div class="glass-card p-6 flex flex-col">
                    <h3 class="font-header text-xl font-bold mb-2">The Accessibility Imperative</h3>
                    <p class="text-sm text-gray-400 mb-6">24.1% of residents are over 65. WCAG compliance connects this demographic to essential services.</p>
                    <div class="chart-container">
                        <canvas id="ageChart"></canvas>
                    </div>
                    <div class="mt-4 p-4 bg-royalBlue/10 rounded-lg border-l-4 border-royalBlue">
                        <p class="text-xs text-gray-300 font-code">
                            <span class="font-bold">IMPACT:</span> High contrast modes and screen-reader compatibility are required for ~1/4 of the local market.
                        </p>
                    </div>
                </div>

                <!-- Chart: Language/Culture -->
                <div class="glass-card p-6 flex flex-col">
                    <h3 class="font-header text-xl font-bold mb-2">The Bilingual Opportunity</h3>
                    <p class="text-sm text-gray-400 mb-6">16.6% Hispanic/Latino population represents a $1.7T purchasing power nationally. Local businesses must bridge the language gap.</p>
                    <div class="chart-container">
                        <canvas id="languageChart"></canvas>
                    </div>
                    <div class="mt-4 p-4 bg-deepLavender/10 rounded-lg border-l-4 border-deepLavender">
                        <p class="text-xs text-gray-300 font-code">
                            <span class="font-bold">STRATEGY:</span> True bilingual toggling (data-en/data-es), not just Google Translate overlays.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 2: The Digital Bridge (Process Flow) -->
        <section id="bridge" class="scroll-mt-24">
            <div class="text-center mb-12">
                <h2 class="font-header text-3xl font-bold mb-4">The Digital Bridge Architecture</h2>
                <p class="text-gray-400">How we connect physical storefronts to the virtual economy using the "Neighborly Tech" stack.</p>
            </div>

            <!-- CSS Grid Diagram (No SVG/Mermaid) -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4 relative">
                <!-- Connecting Line (Desktop Only) -->
                <div class="hidden md:block absolute top-1/2 left-0 w-full h-1 bg-gradient-to-r from-royalBlue to-deepLavender -z-10 transform -translate-y-1/2 opacity-50"></div>

                <!-- Step 1: The Physical -->
                <div class="glass-card p-8 text-center relative hover:-translate-y-2 transition duration-300">
                    <div class="w-16 h-16 mx-auto bg-gray-700 rounded-full flex items-center justify-center text-3xl mb-4 shadow-lg shadow-gray-900/50">
                        🏠
                    </div>
                    <h3 class="font-header font-bold text-lg text-white">The Physical</h3>
                    <p class="text-sm text-gray-400 mt-2">Local Storefronts & History</p>
                    <ul class="text-left text-xs text-gray-300 mt-4 space-y-2 font-code">
                        <li>> Hualapai Mountains</li>
                        <li>> Route 66 Icons</li>
                        <li>> Local Expertise</li>
                    </ul>
                </div>

                <!-- Step 2: The Bridge (Core) -->
                <div class="glass-card p-8 text-center border-royalBlue border-2 relative z-10 bg-primaryNavy scale-105 shadow-xl shadow-royalBlue/20">
                    <div class="w-16 h-16 mx-auto vision-gradient-bg rounded-full flex items-center justify-center text-3xl mb-4 text-white">
                        ⚡
                    </div>
                    <h3 class="font-header font-bold text-lg text-white">Strategic Code</h3>
                    <p class="text-sm text-gray-400 mt-2">The Digital Allies Stack</p>
                    <ul class="text-left text-xs text-gray-300 mt-4 space-y-2 font-code">
                        <li>> WCAG 2.1 Standard</li>
                        <li>> Local SEO / AEO</li>
                        <li>> Automation Logic</li>
                    </ul>
                </div>

                <!-- Step 3: The Virtual -->
                <div class="glass-card p-8 text-center relative hover:-translate-y-2 transition duration-300">
                    <div class="w-16 h-16 mx-auto bg-deepLavender rounded-full flex items-center justify-center text-3xl mb-4 shadow-lg shadow-deepLavender/30">
                        🌐
                    </div>
                    <h3 class="font-header font-bold text-lg text-white">The Virtual</h3>
                    <p class="text-sm text-gray-400 mt-2">Future Growth & Scale</p>
                    <ul class="text-left text-xs text-gray-300 mt-4 space-y-2 font-code">
                        <li>> Mobile-First Access</li>
                        <li>> 24/7 Sales Presence</li>
                        <li>> Inclusive Reach</li>
                    </ul>
                </div>
            </div>
        </section>

        <!-- Section 3: E17 Case Study (Data Visualization) -->
        <section id="casestudy" class="scroll-mt-24">
            <div class="glass-card p-8 md:p-12 border-t-4 border-t-deepLavender">
                <div class="mb-10">
                    <div class="flex items-center space-x-2 mb-2">
                        <span class="text-2xl">📊</span>
                        <h2 class="font-header text-3xl font-bold">Case Study: E17 Cooperative</h2>
                    </div>
                    <p class="text-gray-300">
                        The "Growing Pains" of scaling a community were solved not by more meetings, but by custom engineering.
                        We built a member intranet to handle logistics, liberating humans to focus on connection.
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
                    
                    <!-- Visualization 1: Admin Time Reduction -->
                    <div>
                        <h3 class="font-header text-xl font-bold mb-2 flex items-center">
                            <span class="w-2 h-8 bg-royalBlue mr-3 rounded-full"></span>
                            Operational Efficiency
                        </h3>
                        <p class="text-sm text-gray-400 mb-6">
                            By automating task rotations and expense tracking, we drastically reduced the "Admin Tax" on members.
                        </p>
                        <div class="chart-container">
                            <canvas id="efficiencyChart"></canvas>
                        </div>
                        <div class="mt-4 grid grid-cols-3 gap-2 text-center">
                            <div class="bg-white/5 p-2 rounded">
                                <span class="block text-2xl font-bold text-royalBlue">75%</span>
                                <span class="text-xs text-gray-400">Time Saved</span>
                            </div>
                            <div class="bg-white/5 p-2 rounded">
                                <span class="block text-2xl font-bold text-green-400">99%</span>
                                <span class="text-xs text-gray-400">Expense Accuracy</span>
                            </div>
                            <div class="bg-white/5 p-2 rounded">
                                <span class="block text-2xl font-bold text-deepLavender">0</span>
                                <span class="text-xs text-gray-400">Conflicts</span>
                            </div>
                        </div>
                    </div>

                    <!-- Visualization 2: Engagement Trends -->
                    <div>
                        <h3 class="font-header text-xl font-bold mb-2 flex items-center">
                            <span class="w-2 h-8 bg-deepLavender mr-3 rounded-full"></span>
                            Community Engagement
                        </h3>
                        <p class="text-sm text-gray-400 mb-6">
                            Contrary to fears that tech isolates, the intranet increased face-to-face event hosting by 3x.
                        </p>
                        <div class="chart-container">
                            <canvas id="engagementChart"></canvas>
                        </div>
                        <div class="mt-4 bg-gray-800/50 p-4 rounded-lg">
                            <p class="text-sm italic text-gray-300">"Members reported feeling 'more organized' and 'less worried about logistics', leading to higher participation."</p>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- Section 4: Accessibility & Tech Specs -->
        <section id="accessibility" class="scroll-mt-24">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
                <div class="space-y-6">
                    <h2 class="font-header text-3xl font-bold">The Accessibility Standard</h2>
                    <p class="text-gray-300">
                        In Kingman, accessibility isn't a "nice to have." It's how we serve the 24.1%. 
                        Our code adheres to <span class="text-royalBlue font-bold font-code">WCAG 2.1 AA</span> standards.
                    </p>
                    
                    <!-- Feature List (Styled HTML) -->
                    <div class="space-y-4">
                        <div class="flex items-start">
                            <div class="flex-shrink-0 w-8 h-8 rounded-full bg-royalBlue/20 flex items-center justify-center text-royalBlue font-bold">1</div>
                            <div class="ml-4">
                                <h4 class="font-bold text-white">Screen Reader Optimization</h4>
                                <p class="text-sm text-gray-400">Alt-text (max 125 chars) and ARIA labels ensure visibility for the visually impaired.</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="flex-shrink-0 w-8 h-8 rounded-full bg-deepLavender/20 flex items-center justify-center text-deepLavender font-bold">2</div>
                            <div class="ml-4">
                                <h4 class="font-bold text-white">Local AI Privacy</h4>
                                <p class="text-sm text-gray-400">Data processed on-site (Local AI) to protect sensitive user information vs cloud risks.</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="flex-shrink-0 w-8 h-8 rounded-full bg-white/10 flex items-center justify-center text-white font-bold">3</div>
                            <div class="ml-4">
                                <h4 class="font-bold text-white">Performance Velocity</h4>
                                <p class="text-sm text-gray-400">Optimized for remote infrastructure. No bloat, just strategic code.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Code Snippet Visualization (HTML/CSS) -->
                <div class="glass-card p-0 overflow-hidden font-code text-xs md:text-sm shadow-2xl">
                    <div class="bg-gray-900 px-4 py-2 flex items-center space-x-2 border-b border-gray-700">
                        <div class="w-3 h-3 rounded-full bg-red-500"></div>
                        <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
                        <div class="w-3 h-3 rounded-full bg-green-500"></div>
                        <span class="ml-2 text-gray-500">accessibility_audit.js</span>
                    </div>
                    <div class="p-6 bg-[#1e1e1e] text-gray-300 space-y-2">
                        <div class="flex"><span class="text-gray-500 mr-4">1</span><span class="text-purple-400">const</span> <span class="text-blue-400">announceChange</span> = (<span class="text-orange-300">lang</span>) => {</div>
                        <div class="flex"><span class="text-gray-500 mr-4">2</span>  <span class="text-purple-400">const</span> msg = lang === <span class="text-green-400">'es'</span> </div>
                        <div class="flex"><span class="text-gray-500 mr-4">3</span>    ? <span class="text-green-400">'Idioma cambiado a español'</span></div>
                        <div class="flex"><span class="text-gray-500 mr-4">4</span>    : <span class="text-green-400">'Language changed to English'</span>;</div>
                        <div class="flex"><span class="text-gray-500 mr-4">5</span>  <span class="text-gray-500">// ARIA Live Region for Screen Readers</span></div>
                        <div class="flex"><span class="text-gray-500 mr-4">6</span>  announcer.<span class="text-yellow-300">setAttribute</span>(<span class="text-green-400">'aria-live'</span>, <span class="text-green-400">'polite'</span>);</div>
                        <div class="flex"><span class="text-gray-500 mr-4">7</span>  announcer.<span class="text-blue-400">textContent</span> = msg;</div>
                        <div class="flex"><span class="text-gray-500 mr-4">8</span>}</div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="mt-24 border-t border-gray-800 bg-black/40 py-12">
        <div class="max-w-7xl mx-auto px-6 text-center">
            <h2 class="font-header text-2xl font-bold mb-4 text-white">Ready to bridge the gap?</h2>
            <p class="text-gray-400 mb-8">Join the "With Ease" Methodology: Listen & Learn -> Build & Teach -> Support & Grow.</p>
            <div class="flex justify-center space-x-4">
                <button class="vision-gradient-bg px-8 py-3 rounded-lg font-bold text-white hover:scale-105 transition shadow-lg">
                    Start Discovery
                </button>
                <button class="border border-white/20 px-8 py-3 rounded-lg font-bold text-white hover:bg-white/10 transition">
                    View Services
                </button>
            </div>
            <p class="text-xs text-gray-600 mt-12">
                © 2026 Digital Allies. Built for Kingman, AZ. No SVG graphics were used in this production.
            </p>
        </div>
    </footer>

    <!-- Chart Configuration Script -->
    <script>
        // --- 1. Label Wrapping Utility (Mandatory) ---
        function wrapLabels(label) {
            const MAX_LENGTH = 16;
            if (label.length <= MAX_LENGTH) return label;
            
            const words = label.split(' ');
            const lines = [];
            let currentLine = words[0];

            for (let i = 1; i < words.length; i++) {
                if ((currentLine + " " + words[i]).length <= MAX_LENGTH) {
                    currentLine += " " + words[i];
                } else {
                    lines.push(currentLine);
                    currentLine = words[i];
                }
            }
            lines.push(currentLine);
            return lines;
        }

        // --- 2. Tooltip Configuration (Mandatory) ---
        const commonOptions = {
            maintainAspectRatio: false,
            responsive: true,
            plugins: {
                legend: {
                    labels: { color: '#E0F2FE', font: { family: 'Inter' } }
                },
                tooltip: {
                    backgroundColor: 'rgba(15, 23, 42, 0.9)',
                    titleColor: '#206CD6',
                    bodyColor: '#fff',
                    borderColor: 'rgba(255,255,255,0.1)',
                    borderWidth: 1,
                    padding: 10,
                    callbacks: {
                        title: function(tooltipItems) {
                            const item = tooltipItems[0];
                            let label = item.chart.data.labels[item.dataIndex];
                            if (Array.isArray(label)) {
                                return label.join(' ');
                            } else {
                                return label;
                            }
                        }
                    }
                }
            },
            scales: {
                y: {
                    ticks: { color: '#94a3b8' },
                    grid: { color: 'rgba(255, 255, 255, 0.05)' }
                },
                x: {
                    ticks: { color: '#94a3b8' },
                    grid: { display: false }
                }
            }
        };

        // --- Chart 1: Kingman Age Demographics (Donut) ---
        // Justification: Inform/Proportion. Shows the significant portion of the population needing accessible design.
        const ctxAge = document.getElementById('ageChart').getContext('2d');
        const labelsAge = ['Residents Over 65', 'Under 65 (General)'];
        
        new Chart(ctxAge, {
            type: 'doughnut',
            data: {
                labels: labelsAge.map(wrapLabels),
                datasets: [{
                    data: [24.1, 75.9],
                    backgroundColor: ['#206CD6', '#1E293B'], // Royal Blue (Focus) vs Navy (Background)
                    borderColor: '#0F172A',
                    borderWidth: 2,
                    hoverOffset: 10
                }]
            },
            options: {
                ...commonOptions,
                cutout: '60%',
                plugins: {
                    ...commonOptions.plugins,
                    legend: { position: 'bottom', labels: { color: '#fff' } }
                },
                scales: { x: { display: false }, y: { display: false } }
            }
        });

        // --- Chart 2: Language Distribution (Horizontal Bar) ---
        // Justification: Compare. Shows the gap between English-only and the bilingual reality.
        const ctxLang = document.getElementById('languageChart').getContext('2d');
        const labelsLang = ['English Only Speakers', 'Hispanic / Latino (Potential Bilingual Need)'];

        new Chart(ctxLang, {
            type: 'bar',
            data: {
                labels: labelsLang.map(wrapLabels),
                datasets: [{
                    label: 'Population Percentage',
                    data: [83.4, 16.6],
                    backgroundColor: ['#334155', '#715CAB'], // Slate vs Deep Lavender (Highlight)
                    borderRadius: 4,
                    barThickness: 30
                }]
            },
            options: {
                ...commonOptions,
                indexAxis: 'y',
                scales: {
                    x: {
                        display: false,
                        max: 100
                    },
                    y: {
                        ticks: { color: '#E0F2FE', font: { weight: '600' } },
                        grid: { display: false }
                    }
                }
            }
        });

        // --- Chart 3: E17 Admin Efficiency (Grouped Bar) ---
        // Justification: Change/Compare. Before vs After implementation of the Intranet.
        const ctxEff = document.getElementById('efficiencyChart').getContext('2d');
        const labelsEff = ['Admin Hours / Week', 'Task Completion Rate (%)', 'Scheduling Conflicts'];

        new Chart(ctxEff, {
            type: 'bar',
            data: {
                labels: labelsEff.map(wrapLabels),
                datasets: [
                    {
                        label: 'Before Intranet',
                        data: [15, 65, 8],
                        backgroundColor: '#334155', // Muted
                        borderRadius: 4
                    },
                    {
                        label: 'After Intranet',
                        data: [3.75, 92, 0], // 75% reduction in time, 92% completion
                        backgroundColor: '#206CD6', // Vibrant Royal Blue
                        borderRadius: 4
                    }
                ]
            },
            options: commonOptions
        });

        // --- Chart 4: Engagement Trends (Line Chart) ---
        // Justification: Change/Trend. Shows the growth in community activity over time.
        const ctxEng = document.getElementById('engagementChart').getContext('2d');
        const labelsEng = ['Month 1 (Launch)', 'Month 2', 'Month 3', 'Month 4'];

        new Chart(ctxEng, {
            type: 'line',
            data: {
                labels: labelsEng,
                datasets: [{
                    label: 'Member-Hosted Events',
                    data: [3, 4, 5, 6], // Growth from 3-4 to 5-6 events
                    borderColor: '#715CAB', // Deep Lavender
                    backgroundColor: 'rgba(113, 92, 171, 0.2)',
                    fill: true,
                    tension: 0.4,
                    pointBackgroundColor: '#fff',
                    pointBorderColor: '#715CAB',
                    pointRadius: 6
                }]
            },
            options: commonOptions
        });

    </script>
</body>
</html>