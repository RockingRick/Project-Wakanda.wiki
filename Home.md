<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Project Wakanda - Wildlife Conservation System</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Stone & Emerald -->
    <!-- Application Structure Plan: A single-page, scrollable narrative that mimics a modern presentation. The structure guides the user through the story of Project Wakanda: the grand vision, the problem, the multi-stage solution (in interactive tabs), the process flow, and the measurable impact (visualized with a chart). This narrative flow is more engaging than a static document and allows users to explore sections at their own pace. -->
    <!-- Visualization & Content Choices: 1. Challenge: Info cards (HTML/CSS) to clearly segment the key problems. 2. Solution: Tabbed interface (JS) to organize the 3 stages, preventing information overload. 3. Impact: A grouped bar chart (Chart.js) to visually and dramatically compare "Before" vs. "With" Project Wakanda, making the benefits immediately understandable. This is far more effective than the text table in the source. NO SVG/Mermaid used. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f5f5f4; /* stone-100 */
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
            height: 24rem; /* h-96 */
            max-height: 450px;
        }
        .nav-link {
            transition: color 0.3s, border-bottom-color 0.3s;
        }
        .nav-link:hover, .nav-link.active {
            color: #059669; /* emerald-600 */
            border-bottom-color: #059669; /* emerald-600 */
        }
        .tab.active {
            border-color: #059669; /* emerald-600 */
            background-color: #d1fae5; /* emerald-100 */
            color: #065f46; /* emerald-800 */
        }
        .flow-step:hover .flow-icon {
            transform: scale(1.1);
            background-color: #059669;
        }
        .flow-step:hover .flow-text {
            color: #065f46;
        }
        .stat-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }
    </style>
</head>
<body class="text-stone-800">

    <header class="bg-stone-100/80 backdrop-blur-lg sticky top-0 z-50 border-b border-stone-200">
        <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <div class="flex items-center">
                    <span class="font-bold text-xl text-emerald-700">Project Wakanda</span>
                </div>
                <div class="hidden md:block">
                    <div class="ml-10 flex items-baseline space-x-4">
                        <a href="#vision" class="nav-link text-stone-600 hover:text-emerald-600 px-3 py-2 rounded-md text-sm font-medium border-b-2 border-transparent">Vision</a>
                        <a href="#challenge" class="nav-link text-stone-600 hover:text-emerald-600 px-3 py-2 rounded-md text-sm font-medium border-b-2 border-transparent">Challenge</a>
                        <a href="#solution" class="nav-link text-stone-600 hover:text-emerald-600 px-3 py-2 rounded-md text-sm font-medium border-b-2 border-transparent">Solution</a>
                        <a href="#impact" class="nav-link text-stone-600 hover:text-emerald-600 px-3 py-2 rounded-md text-sm font-medium border-b-2 border-transparent">Impact</a>
                    </div>
                </div>
            </div>
        </nav>
    </header>

    <main>
        
        <section id="vision" class="relative text-white min-h-[60vh] flex items-center justify-center text-center bg-cover bg-center" style="background-image: url('https://placehold.co/1920x1080/1c3d2e/333333?text=');">
            <div class="absolute inset-0 bg-black/50"></div>
            <div class="relative z-10 p-4">
                <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight" style="text-shadow: 2px 2px 8px #000000;">
                    Project Wakanda
                </h1>
                <p class="mt-4 text-xl md:text-2xl font-medium" style="text-shadow: 1px 1px 4px #000000;">
                    A Next-Generation Wildlife Conservation & Anti-Poaching System
                </p>
                <p class="mt-8 max-w-3xl mx-auto text-lg md:text-xl text-stone-200">
                    "T'Challa stands in the heart of Wakanda... connected to every corner of his nation through a vast, invisible network... that alerts him to any intrusion."
                </p>
                <p class="mt-4 text-xl text-stone-100 font-semibold">Our mission is to build that network.</p>
            </div>
        </section>

        <section id="challenge" class="py-16 scroll-mt-20 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center">
                    <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">The Silent Threat</h2>
                    <p class="mt-4 text-lg text-stone-600">Poaching and illegal encroachment are cancers in our world's most vulnerable ecosystems. The challenges are immense.</p>
                </div>
                <div class="mt-12 grid gap-8 md:grid-cols-3">
                    <div class="stat-card bg-stone-50 p-8 rounded-xl shadow-sm border border-stone-200 transition-transform duration-300">
                        <h3 class="text-xl font-semibold text-emerald-700">Vast, Unseen Areas</h3>
                        <p class="mt-2 text-stone-600">Rangers can't be everywhere at once, leaving huge territories vulnerable.</p>
                    </div>
                    <div class="stat-card bg-stone-50 p-8 rounded-xl shadow-sm border border-stone-200 transition-transform duration-300">
                        <h3 class="text-xl font-semibold text-emerald-700">Delayed Reactions</h3>
                        <p class="mt-2 text-stone-600">Threats are often discovered hours or days too late, after damage is done.</p>
                    </div>
                    <div class="stat-card bg-stone-50 p-8 rounded-xl shadow-sm border border-stone-200 transition-transform duration-300">
                        <h3 class="text-xl font-semibold text-emerald-700">Extreme Danger</h3>
                        <p class="mt-2 text-stone-600">Patrols without prior intelligence are high-risk missions for conservation officers.</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="solution" class="py-16 bg-stone-50 rounded-2xl my-16 max-w-7xl mx-auto shadow-lg border border-stone-200 scroll-mt-20">
            <div class="text-center px-4">
                <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Our 3-Stage Solution</h2>
                <p class="mt-4 max-w-2xl mx-auto text-lg text-stone-600">We deploy a multi-layered system that turns passive monitoring into proactive, intelligent protection. Explore the three core stages.</p>
            </div>
            <div class="mt-12 max-w-4xl mx-auto">
                <div class="flex flex-col sm:flex-row justify-center border-b border-stone-200">
                    <button data-tab="stage1" class="tab active flex-1 py-4 px-2 text-lg font-medium text-stone-600 border-b-4 border-transparent text-center transition">Stage 1: Detect</button>
                    <button data-tab="stage2" class="tab flex-1 py-4 px-2 text-lg font-medium text-stone-600 border-b-4 border-transparent text-center transition">Stage 2: Analyze</button>
                    <button data-tab="stage3" class="tab flex-1 py-4 px-2 text-lg font-medium text-stone-600 border-b-4 border-transparent text-center transition">Stage 3: Act</button>
                </div>
                <div id="tab-content" class="p-6 md:p-10 bg-white rounded-b-lg">
                    <div id="stage1" class="tab-pane active">
                        <h3 class="text-2xl font-bold text-emerald-800">The Eyes & Ears of the Forest</h3>
                        <p class="mt-2 text-stone-600">We deploy a network of smart sensors that act as the forest's nervous system.</p>
                        <ul class="mt-6 space-y-4">
                            <li class="flex items-start"><span class="mr-3 mt-1 text-emerald-500 font-bold">✓</span><div><strong class="text-stone-700">AI Camera Traps:</strong> 24/7 motion-activated cameras that intelligently identify threats.</div></li>
                            <li class="flex items-start"><span class="mr-3 mt-1 text-emerald-500 font-bold">✓</span><div><strong class="text-stone-700">Drone Surveillance:</strong> Autonomous drones provide aerial coverage of inaccessible terrain.</div></li>
                            <li class="flex items-start"><span class="mr-3 mt-1 text-emerald-500 font-bold">✓</span><div><strong class="text-stone-700">Acoustic Sensors:</strong> A network of sensors listens for gunshots, vehicles, or chainsaws.</div></li>
                        </ul>
                    </div>
                    <div id="stage2" class="tab-pane hidden">
                        <h3 class="text-2xl font-bold text-emerald-800">The Digital Command Center</h3>
                        <p class="mt-2 text-stone-600">From raw data to actionable intelligence in seconds.</p>
                         <ul class="mt-6 space-y-4">
                            <li class="flex items-start"><span class="mr-3 mt-1 text-emerald-500 font-bold">✓</span><div><strong class="text-stone-700">Unified Dashboard:</strong> A single screen for total situational awareness.</div></li>
                            <li class="flex items-start"><span class="mr-3 mt-1 text-emerald-500 font-bold">✓</span><div><strong class="text-stone-700">Intelligent Analysis:</strong> Our AI distinguishes between poachers and wildlife, eliminating 95% of false alarms.</div></li>
                            <li class="flex items-start"><span class="mr-3 mt-1 text-emerald-500 font-bold">✓</span><div><strong class="text-stone-700">Instant Ranger Alerts:</strong> Geotagged alerts sent directly to patrol teams.</div></li>
                        </ul>
                    </div>
                    <div id="stage3" class="tab-pane hidden">
                        <h3 class="text-2xl font-bold text-emerald-800">Proactive & Predictive Action</h3>
                        <p class="mt-2 text-stone-600">We don't just react to threats—we anticipate them.</p>
                        <ul class="mt-6 space-y-4">
                            <li class="flex items-start"><span class="mr-3 mt-1 text-emerald-500 font-bold">✓</span><div><strong class="text-stone-700">Autonomous Verification:</strong> Drones are automatically dispatched to verify threats, providing live video feeds to rangers.</div></li>
                            <li class="flex items-start"><span class="mr-3 mt-1 text-emerald-500 font-bold">✓</span><div><strong class="text-stone-700">Predictive Patrols:</strong> AI analyzes historical data to generate unpredictable, optimized patrol routes that maximize deterrence.</div></li>
                            <li class="flex items-start"><span class="mr-3 mt-1 text-emerald-500 font-bold">✓</span><div><strong class="text-stone-700">Data-Driven Strategy:</strong> Long-term analytics help identify trends for smarter resource deployment.</div></li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <section id="workflow" class="py-16">
             <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center">
                    <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">How It Works: The Response Flow</h2>
                    <p class="mt-4 max-w-2xl mx-auto text-lg text-stone-600">Our system creates a seamless workflow, closing the response gap from hours to minutes.</p>
                </div>
                <div class="mt-16 grid md:grid-cols-7 gap-4 items-center">
                    <div class="flow-step text-center p-4 transition duration-300 rounded-lg">
                        <div class="flow-icon w-20 h-20 mx-auto rounded-full bg-emerald-500 flex items-center justify-center text-white text-3xl font-bold transition-transform duration-300">1</div>
                        <h4 class="mt-4 text-xl font-semibold flow-text">Detect</h4>
                    </div>
                    <div class="hidden md:flex items-center justify-center"><div class="w-full h-1 bg-stone-300 rounded-full"></div></div>
                    <div class="flow-step text-center p-4 transition duration-300 rounded-lg">
                         <div class="flow-icon w-20 h-20 mx-auto rounded-full bg-emerald-500 flex items-center justify-center text-white text-3xl font-bold transition-transform duration-300">2</div>
                        <h4 class="mt-4 text-xl font-semibold flow-text">Analyze</h4>
                    </div>
                     <div class="hidden md:flex items-center justify-center"><div class="w-full h-1 bg-stone-300 rounded-full"></div></div>
                     <div class="flow-step text-center p-4 transition duration-300 rounded-lg">
                         <div class="flow-icon w-20 h-20 mx-auto rounded-full bg-emerald-500 flex items-center justify-center text-white text-3xl font-bold transition-transform duration-300">3</div>
                        <h4 class="mt-4 text-xl font-semibold flow-text">Alert</h4>
                    </div>
                     <div class="hidden md:flex items-center justify-center"><div class="w-full h-1 bg-stone-300 rounded-full"></div></div>
                     <div class="flow-step text-center p-4 transition duration-300 rounded-lg">
                         <div class="flow-icon w-20 h-20 mx-auto rounded-full bg-emerald-500 flex items-center justify-center text-white text-3xl font-bold transition-transform duration-300">4</div>
                        <h4 class="mt-4 text-xl font-semibold flow-text">Respond</h4>
                    </div>
                </div>
            </div>
        </section>

        <section id="impact" class="py-16 bg-white scroll-mt-20">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center">
                    <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">A Force Multiplier for Conservation</h2>
                    <p class="mt-4 max-w-2xl mx-auto text-lg text-stone-600">This isn't just an improvement. It's a revolution in how we protect our wildlife.</p>
                </div>
                <div class="mt-12">
                     <div class="chart-container">
                        <canvas id="impactChart"></canvas>
                    </div>
                </div>
            </div>
        </section>
        
    </main>
    
    <footer class="bg-stone-800 text-stone-300 mt-16">
        <div class="max-w-7xl mx-auto py-12 px-4 sm:px-6 lg:px-8 text-center">
            <h3 class="text-2xl font-bold">The Future of Conservation is Here.</h3>
            <p class="mt-4">Q&A</p>
        </div>
    </footer>

<script>
document.addEventListener('DOMContentLoaded', () => {

    const tabs = document.querySelectorAll('.tab');
    const tabPanes = document.querySelectorAll('.tab-pane');
    tabs.forEach(tab => {
        tab.addEventListener('click', () => {
            tabs.forEach(t => t.classList.remove('active'));
            tab.classList.add('active');
            const target = tab.getAttribute('data-tab');
            tabPanes.forEach(pane => {
                if(pane.id === target) {
                    pane.classList.remove('hidden');
                    pane.classList.add('active');
                } else {
                    pane.classList.add('hidden');
                    pane.classList.remove('active');
                }
            });
        });
    });

    const navLinks = document.querySelectorAll('.nav-link');
    const sections = document.querySelectorAll('section');
    window.addEventListener('scroll', () => {
        let current = '';
        sections.forEach(section => {
            const sectionTop = section.offsetTop;
            if (pageYOffset >= sectionTop - 80) {
                current = section.getAttribute('id');
            }
        });

        navLinks.forEach(link => {
            link.classList.remove('active');
            if(link.getAttribute('href') === #${current}) {
                link.classList.add('active');
            }
        });
    });

    const ctxImpact = document.getElementById('impactChart').getContext('2d');
    const impactChart = new Chart(ctxImpact, {
        type: 'bar',
        data: {
            labels: ['Threat Response Time (Hours)', 'Patrol Area Coverage (%)', 'Deterrence Rate (Index)'],
            datasets: [
                {
                    label: 'Before Project Wakanda',
                    data: [3, 25, 20],
                    backgroundColor: 'rgba(120, 113, 108, 0.7)', // stone-500
                    borderColor: 'rgba(120, 113, 108, 1)',
                    borderWidth: 1,
                    borderRadius: 5,
                },
                {
                    label: 'With Project Wakanda',
                    data: [0.16, 90, 85], // 10 minutes = 0.16 hours
                    backgroundColor: 'rgba(16, 185, 129, 0.7)', // emerald-500
                    borderColor: 'rgba(16, 185, 129, 1)',
                    borderWidth: 1,
                    borderRadius: 5,
                }
            ]
        },
        options: {
            indexAxis: 'y',
            scales: {
                x: {
                    beginAtZero: true,
                    grid: { display: false }
                },
                y: {
                     grid: { display: false }
                }
            },
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                legend: { position: 'bottom' },
                tooltip: {
                     callbacks: {
                        label: function(context) {
                            let label = context.dataset.label || '';
                            if (label) {
                                label += ': ';
                            }
                            if (context.parsed.x !== null) {
                                const metric = context.label;
                                if (metric.includes('Hours')) {
                                    label += (context.parsed.x * 60).toFixed(0) + ' mins';
                                } else if (metric.includes('%')) {
                                     label += context.parsed.x + '%';
                                } else {
                                     label += context.parsed.x;
                                }
                            }
                            return label;
                        }
                    }
                },
                title: {
                    display: true,
                    text: 'Conservation Efficiency Gains',
                    font: { size: 18, family: 'Inter' },
                    color: '#44403c', // stone-700
                    padding: { bottom: 20 }
                }
            }
        }
    });
});
</script>
</body>
</html>
