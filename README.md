<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shubham | Pharmaceutical Chemistry, AI Drug Discovery &amp; Bioengineering</title>
    <meta name="description" content="Academic and research portfolio of Shubham, B.Tech Pharmaceutical Chemistry undergraduate at ICT Mumbai bridging generative AI drug design, organic synthesis, biocatalysis, and continuous flow reactor engineering.">

    <!-- Google Fonts: Inter (Primary UI/Editorial) & JetBrains Mono (Technical Metadata) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Tailwind Configuration for Theme, Typography & Custom Accents -->
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                        mono: ['JetBrains Mono', 'ui-monospace', 'SFMono-Regular', 'monospace'],
                    },
                    colors: {
                        lab: {
                            50: '#f0fdfa',
                            100: '#ccfbf1',
                            200: '#99f6e4',
                            500: '#14b8a6',
                            600: '#0d9488',
                            700: '#0f766e',
                            800: '#115e59',
                            900: '#134e4a',
                        }
                    }
                }
            }
        };
    </script>

    <!-- Prevent Theme Flash on Initial Load -->
    <script>
        (function () {
            try {
                const stored = localStorage.getItem('shubham-portfolio-theme');
                const prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
                if (stored === 'dark' || (!stored && prefersDark)) {
                    document.documentElement.classList.add('dark');
                }
            } catch (err) {
                // Fallback gracefully if localStorage is restricted in embedded frames
            }
        })();
    </script>
</head>
<body class="bg-stone-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 font-sans antialiased selection:bg-lab-500/20 selection:text-lab-700 dark:selection:text-lab-200 overflow-x-hidden transition-colors duration-300">

    <!-- ==================== STICKY NAVIGATION BAR ==================== -->
    <header class="sticky top-0 z-40 w-full backdrop-blur-md bg-stone-50/85 dark:bg-slate-950/85 border-b border-slate-200/80 dark:border-slate-800/80">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <!-- Brand Identity -->
                <a href="#top" class="flex items-center gap-3 group focus:outline-none">
                    <span class="w-9 h-9 rounded-xl bg-slate-900 dark:bg-lab-500 text-white dark:text-slate-950 flex items-center justify-center font-bold text-sm tracking-tight shadow-sm group-hover:scale-105 transition-transform">
                        SH
                    </span>
                    <div class="flex flex-col">
                        <span class="font-bold text-base tracking-tight leading-none text-slate-900 dark:text-white">Shubham</span>
                        <span class="font-mono text-[11px] text-slate-500 dark:text-slate-400 mt-0.5">ICT Mumbai &bull; Research</span>
                    </div>
                </a>

                <!-- Desktop Navigation Links -->
                <nav aria-label="Primary Navigation" class="hidden md:flex items-center gap-1">
                    <a href="#pillars" class="px-3 py-2 rounded-lg text-sm font-medium text-slate-600 hover:text-slate-900 hover:bg-slate-200/60 dark:text-slate-300 dark:hover:text-white dark:hover:bg-slate-800/70 transition-colors">Focus</a>
                    <a href="#projects" class="px-3 py-2 rounded-lg text-sm font-medium text-slate-600 hover:text-slate-900 hover:bg-slate-200/60 dark:text-slate-300 dark:hover:text-white dark:hover:bg-slate-800/70 transition-colors">Research</a>
                    <a href="#training" class="px-3 py-2 rounded-lg text-sm font-medium text-slate-600 hover:text-slate-900 hover:bg-slate-200/60 dark:text-slate-300 dark:hover:text-white dark:hover:bg-slate-800/70 transition-colors">Training</a>
                    <a href="#manuscripts" class="px-3 py-2 rounded-lg text-sm font-medium text-slate-600 hover:text-slate-900 hover:bg-slate-200/60 dark:text-slate-300 dark:hover:text-white dark:hover:bg-slate-800/70 transition-colors">Manuscripts</a>
                    <a href="#skills" class="px-3 py-2 rounded-lg text-sm font-medium text-slate-600 hover:text-slate-900 hover:bg-slate-200/60 dark:text-slate-300 dark:hover:text-white dark:hover:bg-slate-800/70 transition-colors">Toolkit</a>
                    <a href="#leadership" class="px-3 py-2 rounded-lg text-sm font-medium text-slate-600 hover:text-slate-900 hover:bg-slate-200/60 dark:text-slate-300 dark:hover:text-white dark:hover:bg-slate-800/70 transition-colors">Leadership</a>
                </nav>

                <!-- Action Buttons (Theme Toggle + Contact + Mobile Menu) -->
                <div class="flex items-center gap-2">
                    <button id="theme-toggle" type="button" aria-label="Toggle Light and Dark Theme" class="p-2.5 rounded-xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-300 hover:border-lab-500 dark:hover:border-lab-500 transition-colors">
                        <!-- Sun Icon (shown in dark mode) -->
                        <svg id="icon-sun" class="w-4 h-4 hidden dark:block" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <circle cx="12" cy="12" r="4"></circle>
                            <path d="M12 2v2m0 16v2M4.93 4.93l1.41 1.41m11.32 11.32l1.41 1.41M2 12h2m16 0h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41"></path>
                        </svg>
                        <!-- Moon Icon (shown in light mode) -->
                        <svg id="icon-moon" class="w-4 h-4 block dark:hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"></path>
                        </svg>
                    </button>

                    <a href="#contact" class="hidden sm:inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-slate-900 dark:bg-lab-500 text-white dark:text-slate-950 text-sm font-semibold hover:bg-lab-700 dark:hover:bg-lab-200 transition-colors shadow-sm">
                        Contact
                    </a>

                    <button id="mobile-menu-btn" type="button" aria-label="Open Navigation Menu" aria-expanded="false" class="md:hidden p-2.5 rounded-xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-200">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"></path>
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Dropdown Navigation Drawer -->
        <div id="mobile-menu" class="hidden md:hidden border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-950 px-4 py-3 space-y-1">
            <a href="#pillars" class="mobile-nav-link block px-3 py-2.5 rounded-xl text-sm font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-900">Research Focus</a>
            <a href="#projects" class="mobile-nav-link block px-3 py-2.5 rounded-xl text-sm font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-900">Research &amp; Projects</a>
            <a href="#training" class="mobile-nav-link block px-3 py-2.5 rounded-xl text-sm font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-900">Education &amp; AI Training</a>
            <a href="#manuscripts" class="mobile-nav-link block px-3 py-2.5 rounded-xl text-sm font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-900">Manuscripts in Prep</a>
            <a href="#skills" class="mobile-nav-link block px-3 py-2.5 rounded-xl text-sm font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-900">Technical Toolkit</a>
            <a href="#leadership" class="mobile-nav-link block px-3 py-2.5 rounded-xl text-sm font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-900">Leadership &amp; Service</a>
            <a href="#contact" class="mobile-nav-link block px-3 py-2.5 rounded-xl text-sm font-semibold text-lab-700 dark:text-lab-200 bg-lab-50 dark:bg-lab-900/40">Contact &amp; Links</a>
        </div>
    </header>

    <!-- ==================== HERO SECTION WITH INTERACTIVE MOLECULAR CANVAS ==================== -->
    <main id="top">
        <section class="relative overflow-hidden border-b border-slate-200/80 dark:border-slate-800/80">
            <!-- Responsive Animated Molecular Graph Background -->
            <div id="hero-canvas-container" class="absolute inset-0 pointer-events-none opacity-45 dark:opacity-35">
                <canvas id="molecular-canvas" class="w-full h-full block"></canvas>
            </div>

            <div class="relative max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pt-16 pb-20 sm:pt-24 sm:pb-28">
                <div class="max-w-3xl">
                    <!-- Availability Status Badge -->
                    <div class="inline-flex items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-white/90 dark:bg-slate-900/90 border border-slate-200 dark:border-slate-800 shadow-sm mb-6">
                        <span class="relative flex h-2.5 w-2.5">
                            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-lab-500 opacity-75"></span>
                            <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-lab-600 dark:bg-lab-500"></span>
                        </span>
                        <span class="font-mono text-xs font-medium text-slate-700 dark:text-slate-300">Open to Global Research Internships, RA Roles &amp; Graduate Studies</span>
                    </div>

                    <!-- Primary Headline -->
                    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 dark:text-white leading-[1.08]">
                        Bridging <span class="text-lab-700 dark:text-lab-500">AI-Driven Drug Design</span> with Benchtop Synthesis &amp; Flow Hardware.
                    </h1>

                    <!-- Core Bio Narrative -->
                    <p class="mt-6 text-lg sm:text-xl text-slate-600 dark:text-slate-300 leading-relaxed max-w-2xl">
                        I am <strong class="font-semibold text-slate-900 dark:text-white">Shubham</strong>, an undergraduate in Pharmaceutical Chemistry &amp; Technology at the <strong class="font-semibold text-slate-900 dark:text-white">Institute of Chemical Technology (ICT), Mumbai</strong>. My research integrates deep generative modeling and structure-based drug discovery with multi-step organic synthesis, biocatalysis, and custom microcontroller-driven continuous flow reactors.
                    </p>

                    <!-- Primary Call-to-Actions -->
                    <div class="mt-8 flex flex-wrap items-center gap-3">
                        <a href="#projects" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-slate-900 dark:bg-lab-500 text-white dark:text-slate-950 font-semibold text-sm hover:bg-lab-700 dark:hover:bg-lab-200 transition-all shadow-md hover:shadow-lg">
                            <span>Explore Research Portfolio</span>
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M17 8l4 4m0 0l-4 4m4-4H3"></path>
                            </svg>
                        </a>
                        <a href="#manuscripts" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 text-slate-800 dark:text-slate-100 font-semibold text-sm hover:border-lab-600 dark:hover:border-lab-500 transition-colors">
                            <span>Manuscripts in Prep (3)</span>
                        </a>
                        <button type="button" id="hero-copy-email" class="inline-flex items-center justify-center gap-2 px-5 py-3.5 rounded-xl bg-stone-100 dark:bg-slate-800/80 border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-200 font-medium text-sm hover:bg-slate-200/70 dark:hover:bg-slate-800 transition-colors">
                            <svg class="w-4 h-4 text-lab-600 dark:text-lab-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
                                <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
                            </svg>
                            <span>Copy Email</span>
                        </button>
                    </div>
                </div>

                <!-- Key Academic & Research Snapshot Metrics -->
                <div class="mt-14 grid grid-cols-2 lg:grid-cols-4 gap-4">
                    <div class="p-4 sm:p-5 rounded-2xl bg-white/90 dark:bg-slate-900/90 backdrop-blur border border-slate-200 dark:border-slate-800 shadow-sm">
                        <p class="font-mono text-xs uppercase tracking-wider text-slate-500 dark:text-slate-400">Home Institute</p>
                        <p class="mt-1.5 text-lg font-bold text-slate-900 dark:text-white">ICT Mumbai</p>
                        <p class="text-xs text-slate-600 dark:text-slate-400 mt-0.5">B.Tech Pharm. Chemistry</p>
                    </div>
                    <div class="p-4 sm:p-5 rounded-2xl bg-white/90 dark:bg-slate-900/90 backdrop-blur border border-slate-200 dark:border-slate-800 shadow-sm">
                        <p class="font-mono text-xs uppercase tracking-wider text-slate-500 dark:text-slate-400">Research Experience</p>
                        <p class="mt-1.5 text-lg font-bold text-slate-900 dark:text-white">IIT Madras &amp; ICT</p>
                        <p class="text-xs text-slate-600 dark:text-slate-400 mt-0.5">Wet-Lab &amp; Computational</p>
                    </div>
                    <div class="p-4 sm:p-5 rounded-2xl bg-white/90 dark:bg-slate-900/90 backdrop-blur border border-slate-200 dark:border-slate-800 shadow-sm">
                        <p class="font-mono text-xs uppercase tracking-wider text-slate-500 dark:text-slate-400">Scholarly Pipeline</p>
                        <p class="mt-1.5 text-lg font-bold text-slate-900 dark:text-white">3 Manuscripts</p>
                        <p class="text-xs text-slate-600 dark:text-slate-400 mt-0.5">Currently in Preparation</p>
                    </div>
                    <div class="p-4 sm:p-5 rounded-2xl bg-white/90 dark:bg-slate-900/90 backdrop-blur border border-slate-200 dark:border-slate-800 shadow-sm">
                        <p class="font-mono text-xs uppercase tracking-wider text-slate-500 dark:text-slate-400">Global Programs</p>
                        <p class="mt-1.5 text-lg font-bold text-slate-900 dark:text-white">iGEM &amp; Aspire</p>
                        <p class="text-xs text-slate-600 dark:text-slate-400 mt-0.5">iGEM 2025 &bull; Harvard Aspire</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== INTERDISCIPLINARY PILLARS ==================== -->
        <section id="pillars" class="py-16 sm:py-24 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-12">
                <div>
                    <p class="font-mono text-xs font-semibold uppercase tracking-widest text-lab-700 dark:text-lab-500">01 // Scientific Identity</p>
                    <h2 class="mt-2 text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 dark:text-white">An End-to-End Therapeutic Workflow</h2>
                </div>
                <p class="text-slate-600 dark:text-slate-400 max-w-md text-sm sm:text-base">
                    Modern drug discovery stalls at the handoff between algorithms and laboratory reality. My work connects all three physical and digital layers.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Pillar 1 -->
                <article class="p-6 sm:p-7 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm hover:border-lab-500/70 transition-all">
                    <div class="w-11 h-11 rounded-xl bg-lab-50 dark:bg-lab-900/40 text-lab-700 dark:text-lab-200 flex items-center justify-center mb-5">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9.75 3.104v5.714a2.25 2.25 0 0 1-.659 1.591L5 14.5M9.75 3.104c-.251.023-.501.05-.75.082m.75-.082a24.301 24.301 0 0 1 4.5 0m0 0v5.714c0 .597.237 1.17.659 1.591L19.8 15.3M14.25 3.104c.251.023.501.05.75.082M19.8 15.3l-1.57.393A9.065 9.065 0 0 1 12 15a9.065 9.065 0 0 0-6.23-.693L5 14.5m14.8.8 1.402 1.402c1.232 1.232.65 3.318-1.067 3.611A48.309 48.309 0 0 1 12 21c-2.773 0-5.491-.235-8.135-.687-1.718-.293-2.3-2.379-1.067-3.61L5 14.5"></path>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 dark:text-white">Wet-Lab Synthesis &amp; Biocatalysis</h3>
                    <p class="mt-3 text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                        Hands-on multi-step synthesis of biologically active heterocycles including <strong class="text-slate-800 dark:text-slate-200 font-medium">indolizines</strong> and <strong class="text-slate-800 dark:text-slate-200 font-medium">coumarin derivatives</strong>, alongside biocatalytic green synthesis and lipid nanoemulsion formulation engineering.
                    </p>
                </article>

                <!-- Pillar 2 -->
                <article class="p-6 sm:p-7 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm hover:border-lab-500/70 transition-all">
                    <div class="w-11 h-11 rounded-xl bg-indigo-50 dark:bg-indigo-950/60 text-indigo-700 dark:text-indigo-300 flex items-center justify-center mb-5">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M8.25 3v1.5M4.5 8.25H3m18 0h-1.5M4.5 12H3m18 0h-1.5m-15 3.75H3m18 0h-1.5M8.25 19.5V21M12 3v1.5m0 15V21m3.75-18v1.5m0 15V21m-9-1.5h10.5a2.25 2.25 0 0 0 2.25-2.25V6.75a2.25 2.25 0 0 0-2.25-2.25H6.75A2.25 2.25 0 0 0 4.5 6.75v10.5a2.25 2.25 0 0 0 2.25 2.25Zm.75-12h9v9h-9v-9Z"></path>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 dark:text-white">AI &amp; Computational Drug Design</h3>
                    <p class="mt-3 text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                        Deploying deep generative architectures (<strong class="text-slate-800 dark:text-slate-200 font-medium">GANs, VAEs, GNNs, RNNs</strong>), AI-assisted molecular docking, Schrödinger modeling, MD trajectory analysis, ADMET profiling, and solubility prediction for rapid lead optimization.
                    </p>
                </article>

                <!-- Pillar 3 -->
                <article class="p-6 sm:p-7 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm hover:border-lab-500/70 transition-all">
                    <div class="w-11 h-11 rounded-xl bg-amber-50 dark:bg-amber-950/60 text-amber-700 dark:text-amber-300 flex items-center justify-center mb-5">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M11.42 15.17 17.25 21A2.652 2.652 0 0 0 21 17.25l-5.877-5.877M11.42 15.17l2.496-3.03c.317-.384.74-.626 1.208-.766M11.42 15.17l-4.655 5.653a2.548 2.548 0 1 1-3.586-3.586l6.837-5.63m5.108-.233c.55-.164 1.163-.188 1.743-.14a4.5 4.5 0 0 0 4.486-6.336l-3.276 3.277a3.004 3.004 0 0 1-2.25-2.25l3.276-3.276a4.5 4.5 0 0 0-6.336 4.486c.091 1.076-.071 2.264-.904 2.95l-.102.085m-1.745 1.437L5.909 7.5H4.5L2.25 3.75l1.5-1.5L7.5 4.5v1.409l4.26 4.26m-1.745 1.437 1.745-1.437m6.615 8.206L15.75 15.75M4.867 19.125h.008v.008h-.008v-.008Z"></path>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 dark:text-white">Hardware Automation &amp; SynBio</h3>
                    <p class="mt-3 text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                        Building laboratory-scale <strong class="text-slate-800 dark:text-slate-200 font-medium">Arduino-controlled continuous flow reactors</strong> to automate chemical synthesis, paired with synthetic biology circuit design through <strong class="text-slate-800 dark:text-slate-200 font-medium">iGEM 2025</strong>.
                    </p>
                </article>
            </div>
        </section>

        <!-- ==================== RESEARCH & PROJECTS SECTION ==================== -->
        <section id="projects" class="py-16 sm:py-24 bg-white dark:bg-slate-900/50 border-y border-slate-200/80 dark:border-slate-800/80">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-10">
                    <div>
                        <p class="font-mono text-xs font-semibold uppercase tracking-widest text-lab-700 dark:text-lab-500">02 // Research &amp; Engineering</p>
                        <h2 class="mt-2 text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 dark:text-white">Selected Projects &amp; Lab Work</h2>
                    </div>

                    <!-- Interactive Category Filter Tabs -->
                    <div role="tablist" aria-label="Filter Research Projects" class="flex flex-wrap gap-2">
                        <button type="button" data-filter="all" class="filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-slate-900 text-white dark:bg-lab-500 dark:text-slate-950 shadow-sm">
                            All Work
                        </button>
                        <button type="button" data-filter="ai" class="filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-stone-100 text-slate-700 hover:bg-slate-200 dark:bg-slate-800 dark:text-slate-300 dark:hover:bg-slate-700">
                            AI &amp; In Silico
                        </button>
                        <button type="button" data-filter="wetlab" class="filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-stone-100 text-slate-700 hover:bg-slate-200 dark:bg-slate-800 dark:text-slate-300 dark:hover:bg-slate-700">
                            Wet-Lab &amp; Formulations
                        </button>
                        <button type="button" data-filter="hardware" class="filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-stone-100 text-slate-700 hover:bg-slate-200 dark:bg-slate-800 dark:text-slate-300 dark:hover:bg-slate-700">
                            Hardware &amp; SynBio
                        </button>
                    </div>
                </div>

                <!-- Project Cards Grid (Rendered Dynamically via JS for Clean Modal Binding) -->
                <div id="projects-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
            </div>
        </section>

        <!-- ==================== EDUCATION & SPECIALIZED TRAINING ==================== -->
        <section id="training" class="py-16 sm:py-24 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="mb-12">
                <p class="font-mono text-xs font-semibold uppercase tracking-widest text-lab-700 dark:text-lab-500">03 // Academic Foundation</p>
                <h2 class="mt-2 text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 dark:text-white">Education, Certifications &amp; Honors</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- Left Column: Degree & Core Programs -->
                <div class="lg:col-span-5 space-y-6">
                    <!-- ICT Mumbai Degree Card -->
                    <div class="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
                        <div class="flex items-center justify-between gap-2">
                            <span class="px-2.5 py-1 rounded-lg bg-lab-50 dark:bg-lab-900/40 text-lab-700 dark:text-lab-200 font-mono text-xs font-medium">Undergraduate Degree</span>
                            <span class="font-mono text-xs text-slate-500 dark:text-slate-400">Mumbai, India</span>
                        </div>
                        <h3 class="mt-4 text-xl font-bold text-slate-900 dark:text-white">Institute of Chemical Technology (ICT)</h3>
                        <p class="mt-1 text-sm font-medium text-lab-700 dark:text-lab-500">B.Tech in Pharmaceutical Chemistry &amp; Technology</p>
                        <p class="mt-3 text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                            Rigorous engineering and chemical sciences curriculum combining organic synthesis, medicinal chemistry, chemical thermodynamics, fluid dynamics, and pharmaceutical formulation science.
                        </p>
                    </div>

                    <!-- CCPCT & Harvard Aspire Cards -->
                    <div class="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm space-y-5">
                        <div>
                            <div class="flex items-center justify-between">
                                <h4 class="font-bold text-slate-900 dark:text-white">15-Week CCPCT Program</h4>
                                <span class="font-mono text-xs text-slate-500 dark:text-slate-400">Completed</span>
                            </div>
                            <p class="mt-1.5 text-sm text-slate-600 dark:text-slate-400">
                                Intensive 15-week applied chemical &amp; pharmaceutical technology certification strengthening practical industrial process execution and laboratory proficiency.
                            </p>
                        </div>
                        <div class="border-t border-slate-200 dark:border-slate-800 pt-5">
                            <div class="flex items-center justify-between">
                                <h4 class="font-bold text-slate-900 dark:text-white">Harvard Aspire Leaders Program</h4>
                                <span class="font-mono text-xs text-indigo-600 dark:text-indigo-400">Global Fellow</span>
                            </div>
                            <p class="mt-1.5 text-sm text-slate-600 dark:text-slate-400">
                                Selected for the international leadership cohort founded by Harvard faculty, focused on cross-cultural communication, global problem-solving, and strategic impact.
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Right Column: Featured NPTEL AI Drug Discovery Deep-Dive -->
                <div class="lg:col-span-7 p-6 sm:p-8 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col justify-between">
                    <div>
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <span class="px-3 py-1 rounded-lg bg-indigo-50 dark:bg-indigo-950/60 text-indigo-700 dark:text-indigo-300 font-mono text-xs font-semibold">12-Week Intensive Certification</span>
                            <span class="font-mono text-xs text-slate-500 dark:text-slate-400">IIT (BHU) Varanasi &bull; NPTEL</span>
                        </div>
                        <h3 class="mt-4 text-2xl font-bold text-slate-900 dark:text-white">
                            Artificial Intelligence in Drug Discovery &amp; Development
                        </h3>
                        <p class="mt-1 text-sm text-slate-500 dark:text-slate-400">
                            Instructed by Prof. Rajnish Kumar, IIT (BHU) Varanasi
                        </p>
                        <p class="mt-4 text-sm sm:text-base text-slate-600 dark:text-slate-300 leading-relaxed">
                            Completed an advanced, hands-on 12-week computational pipeline covering end-to-end Python ML workflows for therapeutic design—from biological target validation and structure prediction to deep generative <em>de novo</em> molecule synthesis and ultra-large virtual screening.
                        </p>

                        <!-- Interactive Curriculum Highlights Grid -->
                        <div class="mt-6 grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div class="p-3.5 rounded-xl bg-stone-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/60">
                                <p class="font-mono text-[11px] font-semibold text-lab-700 dark:text-lab-500">WEEKS 3–4 // TARGETS &amp; ML</p>
                                <p class="mt-1 text-xs sm:text-sm font-medium text-slate-800 dark:text-slate-200">Feature Engineering, Neural Networks, Omics Integration &amp; AI Protein Structure Prediction</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-stone-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/60">
                                <p class="font-mono text-[11px] font-semibold text-lab-700 dark:text-lab-500">WEEKS 5–6 // DOCKING &amp; MD</p>
                                <p class="mt-1 text-xs sm:text-sm font-medium text-slate-800 dark:text-slate-200">AI-Assisted Molecular Docking, QSAR Modeling &amp; MD Trajectory Analysis</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-stone-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/60">
                                <p class="font-mono text-[11px] font-semibold text-lab-700 dark:text-lab-500">WEEKS 7–8 // ADMET &amp; CLINICAL</p>
                                <p class="mt-1 text-xs sm:text-sm font-medium text-slate-800 dark:text-slate-200">AI-Enabled ADMET Profiling &amp; Clinical Trial Outcome Prediction</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-stone-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/60">
                                <p class="font-mono text-[11px] font-semibold text-lab-700 dark:text-lab-500">WEEK 9 // GENERATIVE AI</p>
                                <p class="mt-1 text-xs sm:text-sm font-medium text-slate-800 dark:text-slate-200">Deep Generative Models (GAN, GNN, RNN, VAE) for De Novo Drug Design</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-stone-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/60">
                                <p class="font-mono text-[11px] font-semibold text-lab-700 dark:text-lab-500">WEEKS 10–11 // SYSTEMS &amp; XAI</p>
                                <p class="mt-1 text-xs sm:text-sm font-medium text-slate-800 dark:text-slate-200">Network Pharmacology, Multi-Target Discovery, Drug Repurposing &amp; Explainable AI</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-stone-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/60">
                                <p class="font-mono text-[11px] font-semibold text-lab-700 dark:text-lab-500">WEEK 12 // CAPSTONE WORKFLOW</p>
                                <p class="mt-1 text-xs sm:text-sm font-medium text-slate-800 dark:text-slate-200">ML Solubility &amp; Bioactivity Prediction + Pharmacophore Ultra-Large Screening</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== MANUSCRIPTS & RESEARCH OUTPUT ==================== -->
        <section id="manuscripts" class="py-16 sm:py-24 bg-white dark:bg-slate-900/50 border-y border-slate-200/80 dark:border-slate-800/80">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-12">
                    <div>
                        <p class="font-mono text-xs font-semibold uppercase tracking-widest text-lab-700 dark:text-lab-500">04 // Scholarly Pipeline</p>
                        <h2 class="mt-2 text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 dark:text-white">Manuscripts in Preparation</h2>
                    </div>
                    <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 font-mono text-xs text-slate-600 dark:text-slate-300 w-fit">
                        3 Active Undergraduate Manuscripts
                    </span>
                </div>

                <div class="space-y-4">
                    <!-- Manuscript 1 -->
                    <div class="p-6 rounded-2xl bg-stone-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <div class="space-y-1.5">
                            <div class="flex flex-wrap items-center gap-2">
                                <span class="px-2.5 py-0.5 rounded-md bg-amber-100 dark:bg-amber-900/40 text-amber-800 dark:text-amber-300 font-mono text-[11px] font-semibold">IN PREPARATION</span>
                                <span class="font-mono text-xs text-slate-500 dark:text-slate-400">Track: Organic Synthesis &amp; Medicinal Chemistry</span>
                            </div>
                            <h3 class="text-lg font-bold text-slate-900 dark:text-white">
                                Synthetic Pathways &amp; Computational Evaluation of Indolizine &amp; Coumarin Scaffolds
                            </h3>
                            <p class="text-sm text-slate-600 dark:text-slate-400">
                                Integrating benchtop heterocyclic synthesis and biocatalytic optimization with AI-assisted docking and structure-activity profiling.
                            </p>
                        </div>
                        <div class="shrink-0 font-mono text-xs text-slate-500 dark:text-slate-400 sm:text-right">
                            <span class="block font-semibold text-slate-700 dark:text-slate-300">ICT Mumbai</span>
                            <span>Preprint Pending</span>
                        </div>
                    </div>

                    <!-- Manuscript 2 -->
                    <div class="p-6 rounded-2xl bg-stone-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <div class="space-y-1.5">
                            <div class="flex flex-wrap items-center gap-2">
                                <span class="px-2.5 py-0.5 rounded-md bg-amber-100 dark:bg-amber-900/40 text-amber-800 dark:text-amber-300 font-mono text-[11px] font-semibold">IN PREPARATION</span>
                                <span class="font-mono text-xs text-slate-500 dark:text-slate-400">Track: Computational Modeling &amp; Formulations</span>
                            </div>
                            <h3 class="text-lg font-bold text-slate-900 dark:text-white">
                                Predictive Machine Learning &amp; In Silico Profiling for Lipid Nanoemulsion Systems
                            </h3>
                            <p class="text-sm text-slate-600 dark:text-slate-400">
                                Bridging ADMET/solubility prediction and thermodynamic stability modeling to resolve downstream pharmaceutical formulation bottlenecks.
                            </p>
                        </div>
                        <div class="shrink-0 font-mono text-xs text-slate-500 dark:text-slate-400 sm:text-right">
                            <span class="block font-semibold text-slate-700 dark:text-slate-300">Computational Lab</span>
                            <span>Preprint Pending</span>
                        </div>
                    </div>

                    <!-- Manuscript 3 -->
                    <div class="p-6 rounded-2xl bg-stone-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <div class="space-y-1.5">
                            <div class="flex flex-wrap items-center gap-2">
                                <span class="px-2.5 py-0.5 rounded-md bg-amber-100 dark:bg-amber-900/40 text-amber-800 dark:text-amber-300 font-mono text-[11px] font-semibold">IN PREPARATION</span>
                                <span class="font-mono text-xs text-slate-500 dark:text-slate-400">Track: Process Automation &amp; Flow Chemistry</span>
                            </div>
                            <h3 class="text-lg font-bold text-slate-900 dark:text-white">
                                Microcontroller-Automated Continuous Flow Reactor Systems for Scalable Synthesis
                            </h3>
                            <p class="text-sm text-slate-600 dark:text-slate-400">
                                Hardware design, fluid-dynamic parameter control, and integration pathways for automated benchtop chemical synthesis.
                            </p>
                        </div>
                        <div class="shrink-0 font-mono text-xs text-slate-500 dark:text-slate-400 sm:text-right">
                            <span class="block font-semibold text-slate-700 dark:text-slate-300">Hardware &amp; Synthesis</span>
                            <span>Preprint Pending</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== TECHNICAL TOOLKIT ==================== -->
        <section id="skills" class="py-16 sm:py-24 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="mb-12">
                <p class="font-mono text-xs font-semibold uppercase tracking-widest text-lab-700 dark:text-lab-500">05 // Technical Competencies</p>
                <h2 class="mt-2 text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 dark:text-white">Cross-Disciplinary Toolkit</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Computational & AI -->
                <div class="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
                    <h3 class="font-mono text-xs font-bold uppercase tracking-wider text-indigo-600 dark:text-indigo-400 mb-4">Computational &amp; Generative AI</h3>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Python ML Pipelines</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Schr&ouml;dinger Suite</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">GAN / VAE / GNN / RNN</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">De Novo Drug Design</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">AI-Assisted Docking</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">MD Trajectory Analysis</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">QSAR &amp; ADMET Modeling</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Pharmacophore Screening</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Network Pharmacology</span>
                    </div>
                </div>

                <!-- Wet-Lab & Formulations -->
                <div class="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
                    <h3 class="font-mono text-xs font-bold uppercase tracking-wider text-lab-700 dark:text-lab-500 mb-4">Wet-Lab &amp; Pharmaceutical Chemistry</h3>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Multi-Step Organic Synthesis</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Heterocycle Synthesis</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Indolizines &amp; Coumarins</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Biocatalysis &amp; Green Chem</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Lipid Nanoemulsions</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Solubility &amp; Stability Assays</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Process Scale-Up (CCPCT)</span>
                    </div>
                </div>

                <!-- Hardware & Synthetic Biology -->
                <div class="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
                    <h3 class="font-mono text-xs font-bold uppercase tracking-wider text-amber-600 dark:text-amber-400 mb-4">Hardware &amp; Bioengineering</h3>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Continuous Flow Reactors</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Arduino Microcontrollers</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Fluid Dynamics &amp; Control</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Synthetic Biology (iGEM)</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Genetic Circuit Design</span>
                        <span class="px-3 py-1.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-medium text-slate-800 dark:text-slate-200">Lab Instrumentation</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== LEADERSHIP & INSTITUTIONAL OPERATIONS ==================== -->
        <section id="leadership" class="py-16 sm:py-24 bg-white dark:bg-slate-900/50 border-y border-slate-200/80 dark:border-slate-800/80">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="mb-12">
                    <p class="font-mono text-xs font-semibold uppercase tracking-widest text-lab-700 dark:text-lab-500">06 // Leadership &amp; Community</p>
                    <h2 class="mt-2 text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 dark:text-white">Operational Leadership &amp; Industry Engagement</h2>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="p-6 rounded-2xl bg-stone-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                        <span class="font-mono text-xs font-semibold text-lab-700 dark:text-lab-500">ICT MUMBAI</span>
                        <h3 class="mt-2 text-lg font-bold text-slate-900 dark:text-white">Central Placement Cell</h3>
                        <p class="text-xs font-medium text-slate-500 dark:text-slate-400 mt-0.5">Apper Representative &amp; Jobber Coordinator</p>
                        <p class="mt-3 text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                            Directed central placement logistics, coordinated multi-company interview schedules, represented graduate-study candidates ("appers"), and negotiated directly with corporate recruiters and trade-show exhibitors.
                        </p>
                    </div>

                    <div class="p-6 rounded-2xl bg-stone-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                        <span class="font-mono text-xs font-semibold text-lab-700 dark:text-lab-500">INTERNATIONAL COMPETITION</span>
                        <h3 class="mt-2 text-lg font-bold text-slate-900 dark:text-white">iGEM 2025 Team</h3>
                        <p class="text-xs font-medium text-slate-500 dark:text-slate-400 mt-0.5">Synthetic Biology &amp; Hardware Contributor</p>
                        <p class="mt-3 text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                            Collaborated across disciplines to engineer synthetic biology circuits, integrating computational modeling and hardware prototyping for global peer review.
                        </p>
                    </div>

                    <div class="p-6 rounded-2xl bg-stone-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                        <span class="font-mono text-xs font-semibold text-lab-700 dark:text-lab-500">GLOBAL COHORT</span>
                        <h3 class="mt-2 text-lg font-bold text-slate-900 dark:text-white">Harvard Aspire Leaders</h3>
                        <p class="text-xs font-medium text-slate-500 dark:text-slate-400 mt-0.5">Selected Participant</p>
                        <p class="mt-3 text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                            Engaged with a global peer network in leadership workshops, honing scientific communication, cross-cultural teamwork, and translational research strategy.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== CONTACT & COLLABORATION SECTION ==================== -->
        <section id="contact" class="py-16 sm:py-24 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="rounded-3xl bg-slate-900 dark:bg-slate-900 border border-slate-800 p-8 sm:p-12 text-white relative overflow-hidden">
                <!-- Subtle Decorative Gradient Glow -->
                <div class="absolute -top-24 -right-24 w-72 h-72 rounded-full bg-lab-500/20 blur-3xl pointer-events-none"></div>

                <div class="relative grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <div class="lg:col-span-7">
                        <p class="font-mono text-xs uppercase tracking-widest text-lab-500">07 // Collaborate</p>
                        <h2 class="mt-2 text-3xl sm:text-4xl font-bold tracking-tight">Let&rsquo;s Talk Research.</h2>
                        <p class="mt-4 text-slate-300 text-sm sm:text-base leading-relaxed max-w-xl">
                            I am actively seeking <strong class="text-white">Research Assistant (RA)</strong> positions, international research internships, and <strong class="text-white">Master&rsquo;s / PhD</strong> opportunities in AI-driven drug discovery, biocatalysis, computational bioengineering, and automated continuous flow chemistry.
                        </p>
                        <p class="mt-3 font-mono text-xs text-slate-400">
                            Based in Mumbai, Maharashtra, India &bull; Available for Global Relocation
                        </p>
                    </div>

                    <div class="lg:col-span-5 flex flex-col gap-3">
                        <!-- Copy Email Action Card -->
                        <div class="p-4 rounded-2xl bg-slate-800/80 border border-slate-700 flex items-center justify-between gap-3">
                            <div class="min-w-0">
                                <p class="font-mono text-[11px] uppercase text-slate-400">Direct Email</p>
                                <p id="contact-email-text" class="text-sm font-semibold text-white truncate">shubham.research@ictmumbai.edu.in</p>
                            </div>
                            <button type="button" id="footer-copy-email" class="shrink-0 px-3.5 py-2.5 rounded-xl bg-lab-500 text-slate-950 font-semibold text-xs hover:bg-lab-200 transition-colors">
                                Copy
                            </button>
                        </div>

                        <!-- Academic Profile Links (Update hrefs with your live profiles) -->
                        <div class="grid grid-cols-3 gap-2.5">
                            <a href="https://www.linkedin.com" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 p-3 rounded-xl bg-slate-800/80 border border-slate-700 text-xs font-semibold text-slate-200 hover:border-lab-500 hover:text-white transition-colors">
                                LinkedIn
                            </a>
                            <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 p-3 rounded-xl bg-slate-800/80 border border-slate-700 text-xs font-semibold text-slate-200 hover:border-lab-500 hover:text-white transition-colors">
                                GitHub
                            </a>
                            <a href="https://orcid.org" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 p-3 rounded-xl bg-slate-800/80 border border-slate-700 text-xs font-semibold text-slate-200 hover:border-lab-500 hover:text-white transition-colors">
                                ORCID
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER ==================== -->
    <footer class="border-t border-slate-200 dark:border-slate-800 py-8">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500 dark:text-slate-400">
            <p>&copy; <span id="current-year">2026</span> Shubham &bull; Pharmaceutical Chemistry &amp; Computational Bioengineering</p>
            <p class="font-mono">ICT Mumbai &bull; Wet-Lab &times; Generative AI &times; Flow Hardware</p>
        </div>
    </footer>

    <!-- ==================== PROJECT DETAIL MODAL ==================== -->
    <div id="project-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/70 backdrop-blur-sm" role="dialog" aria-modal="true" aria-labelledby="modal-title">
        <div class="relative w-full max-w-2xl max-h-[88vh] overflow-y-auto rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl p-6 sm:p-8">
            <button id="modal-close-btn" type="button" aria-label="Close Project Details" class="absolute top-5 right-5 p-2.5 rounded-xl bg-stone-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition-colors">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
                </svg>
            </button>

            <span id="modal-tag" class="inline-block px-3 py-1 rounded-lg bg-lab-50 dark:bg-lab-900/40 text-lab-700 dark:text-lab-200 font-mono text-xs font-semibold"></span>
            <h3 id="modal-title" class="mt-3 text-2xl font-bold text-slate-900 dark:text-white pr-10"></h3>
            <p id="modal-context" class="mt-1 font-mono text-xs text-slate-500 dark:text-slate-400"></p>

            <p id="modal-description" class="mt-5 text-sm sm:text-base text-slate-600 dark:text-slate-300 leading-relaxed"></p>

            <div class="mt-6">
                <h4 class="font-mono text-xs font-bold uppercase tracking-wider text-slate-900 dark:text-white mb-3">Key Technical Contributions</h4>
                <ul id="modal-bullets" class="space-y-2.5 text-sm text-slate-600 dark:text-slate-300"></ul>
            </div>

            <div class="mt-6 pt-5 border-t border-slate-200 dark:border-slate-800">
                <h4 class="font-mono text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2.5">Tools &amp; Methods</h4>
                <div id="modal-stack" class="flex flex-wrap gap-2"></div>
            </div>
        </div>
    </div>

    <!-- ==================== NON-BLOCKING TOAST NOTIFICATION ==================== -->
    <div id="toast" role="status" aria-live="polite" class="fixed bottom-5 right-5 z-50 translate-y-20 opacity-0 pointer-events-none transition-all duration-300 px-4 py-3 rounded-xl bg-slate-900 dark:bg-white text-white dark:text-slate-950 text-xs sm:text-sm font-semibold shadow-xl flex items-center gap-2.5">
        <svg class="w-4 h-4 text-lab-500 dark:text-lab-600 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path>
        </svg>
        <span id="toast-message">Email copied to clipboard</span>
    </div>

    <!-- ==================== APPLICATION LOGIC & INTERACTIVE CANVAS ==================== -->
    <script>
        (function () {
            'use strict';

            /* ----------------------------------------------------------------
               1. RESEARCH & PROJECT DATASET
               All entries strictly reflect Shubham's documented research profile.
               ---------------------------------------------------------------- */
            const PROJECTS = [
                {
                    id: 'flow-reactor',
                    category: 'hardware',
                    tag: 'Hardware & Automation',
                    title: 'Arduino-Based Continuous Flow Chemical Reactor',
                    context: 'Independent Lab Hardware Project • ICT Mumbai',
                    summary: 'Engineered a microcontroller-regulated continuous flow reactor platform to transition benchtop organic synthesis toward automated, reproducible fluidic control.',
                    description: 'Designed and assembled an independent laboratory-scale continuous flow reactor controlled via Arduino microcontrollers. The system bridges chemical process engineering with accessible hardware automation, enabling precise management of residence time, reagent delivery, and reaction parameters.',
                    bullets: [
                        'Integrated Arduino microcontroller control loops with fluidic delivery components for continuous benchtop operation.',
                        'Applied chemical engineering fluid dynamics principles to improve reaction reproducibility and heat/mass transfer over batch setups.',
                        'Established a modular foundation for future AI-driven real-time parameter optimization in continuous chemical synthesis.'
                    ],
                    stack: ['Arduino', 'Continuous Flow Chemistry', 'Fluid Dynamics', 'Process Automation', 'Hardware Prototyping']
                },
                {
                    id: 'generative-ai-drug',
                    category: 'ai',
                    tag: 'AI & In Silico',
                    title: 'Generative AI & High-Throughput Virtual Screening Pipeline',
                    context: 'NPTEL IIT (BHU) Varanasi Capstone & Independent Computational Work',
                    summary: 'Deployed deep generative architectures (GAN, VAE, GNN, RNN), AI-assisted docking, and MD trajectory analysis for end-to-end de novo lead optimization.',
                    description: 'Built and executed end-to-end machine learning workflows in Python for computer-aided drug discovery. Combined structure-based modeling (Schrödinger and AI-assisted docking) with deep generative architectures to propose, filter, and optimize novel drug-like chemical scaffolds.',
                    bullets: [
                        'Implemented deep generative models (GANs, VAEs, GNNs, RNNs) for de novo molecular generation and multi-parameter optimization.',
                        'Executed AI-assisted molecular docking and Molecular Dynamics (MD) trajectory analysis to evaluate high-fidelity binding affinities.',
                        'Conducted pharmacophore- and similarity-based ultra-large virtual screening paired with ML-assisted ADMET, bioactivity, and solubility prediction.'
                    ],
                    stack: ['Python', 'GAN / VAE / GNN', 'Schrödinger', 'AI Docking', 'MD Trajectories', 'ADMET Modeling']
                },
                {
                    id: 'heterocycle-synthesis',
                    category: 'wetlab',
                    tag: 'Wet-Lab & Biocatalysis',
                    title: 'Multi-Step Synthesis of Indolizine & Coumarin Derivatives',
                    context: 'Medicinal & Organic Chemistry Research • ICT Mumbai',
                    summary: 'Executed benchtop multi-step organic synthesis and biocatalytic pathways for biologically relevant heterocyclic therapeutic scaffolds.',
                    description: 'Synthesized structurally diverse indolizine and coumarin derivatives at the laboratory bench, incorporating green biocatalytic transformations alongside traditional organic synthesis to connect computational ligand predictions with physical execution.',
                    bullets: [
                        'Performed multi-step benchtop synthesis and purification of indolizine and coumarin heterocyclic scaffolds.',
                        'Explored biocatalyst-assisted green synthesis routes to improve selectivity and environmental sustainability.',
                        'Paired physical synthesis outputs with computational docking and structure-activity evaluation.'
                    ],
                    stack: ['Organic Synthesis', 'Indolizines', 'Coumarins', 'Biocatalysis', 'Green Chemistry']
                },
                {
                    id: 'lipid-nanoemulsions',
                    category: 'wetlab',
                    tag: 'Formulations & AI',
                    title: 'Lipid Nanoemulsion Formulation & Predictive Stability',
                    context: 'Pharmaceutical Technology & Predictive Modeling',
                    summary: 'Investigated physical formulation bottlenecks in lipid nanoemulsions, combining wet-lab formulation science with ML-assisted solubility and stability profiling.',
                    description: 'Addressed post-discovery pharmaceutical development challenges by focusing on lipid-based drug delivery systems. Combined formulation chemistry principles with predictive ML frameworks for aqueous solubility and thermodynamic stability.',
                    bullets: [
                        'Evaluated formulation parameters governing the physical and thermodynamic stability of lipid nanoemulsions.',
                        'Integrated ML-assisted aqueous solubility and ADMET predictions to streamline early formulation screening.',
                        'Developing manuscript insights bridging computational drug discovery with real-world formulation viability.'
                    ],
                    stack: ['Lipid Nanoemulsions', 'Thermodynamic Stability', 'ML Solubility Prediction', 'ADMET', 'Formulation Science']
                },
                {
                    id: 'igem-2025',
                    category: 'hardware',
                    tag: 'Synthetic Biology',
                    title: 'iGEM 2025 Synthetic Biology Engineering',
                    context: 'International Genetically Engineered Machine (iGEM) 2025',
                    summary: 'Contributed to synthetic biology circuit design, interdisciplinary modeling, and team execution for the global iGEM 2025 competition.',
                    description: 'Represented ICT Mumbai in the global iGEM 2025 synthetic biology arena, working across molecular biology, computational modeling, and engineering design to build and validate functional biological systems under international standards.',
                    bullets: [
                        'Collaborated on the conceptual design and modeling of synthetic biological circuits.',
                        'Connected pharmaceutical chemistry and hardware engineering perspectives within a multidisciplinary student research team.',
                        'Communicated complex bioengineering deliverables to international judges and scientific stakeholders.'
                    ],
                    stack: ['Synthetic Biology', 'iGEM 2025', 'Genetic Circuits', 'Interdisciplinary Modeling', 'Science Communication']
                },
                {
                    id: 'iit-madras-ict',
                    category: 'ai',
                    tag: 'Research Internships',
                    title: 'Academic Research Internships — IIT Madras & ICT Mumbai',
                    context: 'Undergraduate Research Appointments',
                    summary: 'Executed independent and collaborative research across Tier-1 Indian technical institutes, resulting in three manuscripts currently in preparation.',
                    description: 'Conducted intensive academic research across laboratory and computational environments at IIT Madras and ICT Mumbai, developing the end-to-end experimental rigor, literature synthesis, and technical writing required for peer-reviewed publication.',
                    bullets: [
                        'Completed research training at IIT Madras and ICT Mumbai spanning chemical technology and computational pharmaceutical sciences.',
                        'Progressed three distinct undergraduate research streams to the active manuscript-in-preparation stage.',
                        'Built an integrated research narrative connecting molecular design, wet-lab verification, and process automation.'
                    ],
                    stack: ['IIT Madras', 'ICT Mumbai', 'Experimental Design', 'Scientific Writing', '3 Manuscripts in Prep']
                }
            ];

            /* ----------------------------------------------------------------
               2. RENDER PROJECTS & HANDLE CATEGORY FILTERING
               ---------------------------------------------------------------- */
            const projectsGrid = document.getElementById('projects-grid');
            const filterButtons = document.querySelectorAll('.filter-btn');

            function renderProjects(filterCategory) {
                if (!projectsGrid) return;
                const filtered = filterCategory === 'all'
                    ? PROJECTS
                    : PROJECTS.filter(function (p) { return p.category === filterCategory; });

                projectsGrid.innerHTML = '';

                filtered.forEach(function (project) {
                    const card = document.createElement('article');
                    card.className = 'group flex flex-col justify-between p-6 rounded-2xl bg-stone-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:border-lab-500 dark:hover:border-lab-500 shadow-sm hover:shadow-md transition-all cursor-pointer';
                    card.setAttribute('tabindex', '0');
                    card.setAttribute('role', 'button');
                    card.setAttribute('aria-label', 'View details for ' + project.title);

                    const stackHTML = project.stack.slice(0, 3).map(function (tech) {
                        return '<span class="px-2.5 py-1 rounded-lg bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 font-mono text-[11px] text-slate-600 dark:text-slate-300">' + tech + '</span>';
                    }).join('');

                    card.innerHTML =
                        '<div>' +
                            '<div class="flex items-center justify-between gap-2">' +
                                '<span class="px-2.5 py-1 rounded-lg bg-lab-50 dark:bg-lab-900/40 text-lab-700 dark:text-lab-200 font-mono text-[11px] font-semibold">' + project.tag + '</span>' +
                                '<svg class="w-4 h-4 text-slate-400 group-hover:text-lab-600 dark:group-hover:text-lab-500 group-hover:translate-x-0.5 transition-all" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">' +
                                    '<path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M7 7h10v10"></path>' +
                                '</svg>' +
                            '</div>' +
                            '<h3 class="mt-4 text-lg font-bold text-slate-900 dark:text-white group-hover:text-lab-700 dark:group-hover:text-lab-500 transition-colors">' + project.title + '</h3>' +
                            '<p class="mt-1 font-mono text-[11px] text-slate-500 dark:text-slate-400">' + project.context + '</p>' +
                            '<p class="mt-3 text-sm text-slate-600 dark:text-slate-400 leading-relaxed">' + project.summary + '</p>' +
                        '</div>' +
                        '<div class="mt-5 pt-4 border-t border-slate-200/80 dark:border-slate-800 flex flex-wrap gap-1.5">' +
                            stackHTML +
                        '</div>';

                    card.addEventListener('click', function () { openModal(project); });
                    card.addEventListener('keydown', function (e) {
                        if (e.key === 'Enter' || e.key === ' ') {
                            e.preventDefault();
                            openModal(project);
                        }
                    });

                    projectsGrid.appendChild(card);
                });
            }

            filterButtons.forEach(function (btn) {
                btn.addEventListener('click', function () {
                    const selected = btn.getAttribute('data-filter');
                    filterButtons.forEach(function (b) {
                        b.className = 'filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-stone-100 text-slate-700 hover:bg-slate-200 dark:bg-slate-800 dark:text-slate-300 dark:hover:bg-slate-700';
                    });
                    btn.className = 'filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-slate-900 text-white dark:bg-lab-500 dark:text-slate-950 shadow-sm';
                    renderProjects(selected);
                });
            });

            /* ----------------------------------------------------------------
               3. ACCESSIBLE PROJECT MODAL LOGIC
               ---------------------------------------------------------------- */
            const modal = document.getElementById('project-modal');
            const modalCloseBtn = document.getElementById('modal-close-btn');
            const modalTag = document.getElementById('modal-tag');
            const modalTitle = document.getElementById('modal-title');
            const modalContext = document.getElementById('modal-context');
            const modalDesc = document.getElementById('modal-description');
            const modalBullets = document.getElementById('modal-bullets');
            const modalStack = document.getElementById('modal-stack');

            function openModal(project) {
                if (!modal) return;
                modalTag.textContent = project.tag;
                modalTitle.textContent = project.title;
                modalContext.textContent = project.context;
                modalDesc.textContent = project.description;

                modalBullets.innerHTML = project.bullets.map(function (item) {
                    return '<li class="flex items-start gap-2.5">' +
                        '<span class="mt-1.5 w-1.5 h-1.5 rounded-full bg-lab-600 dark:bg-lab-500 shrink-0"></span>' +
                        '<span>' + item + '</span>' +
                    '</li>';
                }).join('');

                modalStack.innerHTML = project.stack.map(function (tech) {
                    return '<span class="px-3 py-1 rounded-xl bg-stone-100 dark:bg-slate-800 text-xs font-mono font-medium text-slate-700 dark:text-slate-300">' + tech + '</span>';
                }).join('');

                modal.classList.remove('hidden');
                modal.classList.add('flex');
                document.body.style.overflow = 'hidden';
                if (modalCloseBtn) modalCloseBtn.focus();
            }

            function closeModal() {
                if (!modal) return;
                modal.classList.add('hidden');
                modal.classList.remove('flex');
                document.body.style.overflow = '';
            }

            if (modalCloseBtn) modalCloseBtn.addEventListener('click', closeModal);
            if (modal) {
                modal.addEventListener('click', function (e) {
                    if (e.target === modal) closeModal();
                });
            }
            document.addEventListener('keydown', function (e) {
                if (e.key === 'Escape' && modal && !modal.classList.contains('hidden')) {
                    closeModal();
                }
            });

            /* ----------------------------------------------------------------
               4. THEME TOGGLE, MOBILE DRAWER & CLIPBOARD COPY WITH TOAST
               ---------------------------------------------------------------- */
            const themeToggle = document.getElementById('theme-toggle');
            if (themeToggle) {
                themeToggle.addEventListener('click', function () {
                    const isDark = document.documentElement.classList.toggle('dark');
                    try {
                        localStorage.setItem('shubham-portfolio-theme', isDark ? 'dark' : 'light');
                    } catch (err) {
                        // Ignore storage errors in sandboxed iframes
                    }
                });
            }

            const mobileMenuBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');
            const mobileLinks = document.querySelectorAll('.mobile-nav-link');

            if (mobileMenuBtn && mobileMenu) {
                mobileMenuBtn.addEventListener('click', function () {
                    const expanded = mobileMenu.classList.toggle('hidden') === false;
                    mobileMenuBtn.setAttribute('aria-expanded', String(expanded));
                });

                mobileLinks.forEach(function (link) {
                    link.addEventListener('click', function () {
                        mobileMenu.classList.add('hidden');
                        mobileMenuBtn.setAttribute('aria-expanded', 'false');
                    });
                });
            }

            let toastTimer = null;
            function showToast(message) {
                const toast = document.getElementById('toast');
                const toastMsg = document.getElementById('toast-message');
                if (!toast || !toastMsg) return;

                toastMsg.textContent = message;
                toast.classList.remove('translate-y-20', 'opacity-0');
                toast.classList.add('translate-y-0', 'opacity-100');

                clearTimeout(toastTimer);
                toastTimer = setTimeout(function () {
                    toast.classList.add('translate-y-20', 'opacity-0');
                    toast.classList.remove('translate-y-0', 'opacity-100');
                }, 2600);
            }

            function copyEmailToClipboard() {
                const emailEl = document.getElementById('contact-email-text');
                const emailText = emailEl ? emailEl.textContent.trim() : 'shubham.research@ictmumbai.edu.in';

                try {
                    const tempInput = document.createElement('textarea');
                    tempInput.value = emailText;
                    tempInput.setAttribute('readonly', '');
                    tempInput.style.position = 'fixed';
                    tempInput.style.opacity = '0';
                    document.body.appendChild(tempInput);
                    tempInput.select();
                    document.execCommand('copy');
                    document.body.removeChild(tempInput);
                    showToast('Copied: ' + emailText);
                } catch (err) {
                    showToast('Email: ' + emailText);
                }
            }

            const heroCopyBtn = document.getElementById('hero-copy-email');
            const footerCopyBtn = document.getElementById('footer-copy-email');
            if (heroCopyBtn) heroCopyBtn.addEventListener('click', copyEmailToClipboard);
            if (footerCopyBtn) footerCopyBtn.addEventListener('click', copyEmailToClipboard);

            /* ----------------------------------------------------------------
               5. RESPONSIVE MOLECULAR GRAPH CANVAS (HERO BACKGROUND)
               Dynamically scales to container dimensions and redraws on resize.
               ---------------------------------------------------------------- */
            const canvas = document.getElementById('molecular-canvas');
            const canvasContainer = document.getElementById('hero-canvas-container');
            let nodes = [];
            let animFrameId = null;

            function initMolecularNodes(width, height) {
                const count = Math.min(36, Math.max(16, Math.floor((width * height) / 26000)));
                nodes = [];
                for (let i = 0; i < count; i++) {
                    nodes.push({
                        x: Math.random() * width,
                        y: Math.random() * height,
                        vx: (Math.random() - 0.5) * 0.35,
                        vy: (Math.random() - 0.5) * 0.35,
                        r: Math.random() * 2 + 2
                    });
                }
            }

            function resizeCanvas() {
                if (!canvas || !canvasContainer) return;
                const dpr = Math.min(window.devicePixelRatio || 1, 2);
                const rect = canvasContainer.getBoundingClientRect();
                canvas.width = Math.max(1, Math.floor(rect.width * dpr));
                canvas.height = Math.max(1, Math.floor(rect.height * dpr));
                const ctx = canvas.getContext('2d');
                if (ctx) {
                    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
                }
                initMolecularNodes(rect.width, rect.height);
            }

            function animateMolecules() {
                if (!canvas || !canvasContainer) return;
                const ctx = canvas.getContext('2d');
                if (!ctx) return;

                const rect = canvasContainer.getBoundingClientRect();
                const width = rect.width;
                const height = rect.height;
                const isDark = document.documentElement.classList.contains('dark');

                ctx.clearRect(0, 0, width, height);

                const nodeColor = isDark ? 'rgba(20, 184, 166, 0.7)' : 'rgba(15, 118, 110, 0.55)';
                const maxDist = 140;

                for (let i = 0; i < nodes.length; i++) {
                    const n = nodes[i];
                    n.x += n.vx;
                    n.y += n.vy;

                    if (n.x < 0 || n.x > width) n.vx *= -1;
                    if (n.y < 0 || n.y > height) n.vy *= -1;

                    // Draw chemical bond edges between nearby nodes
                    for (let j = i + 1; j < nodes.length; j++) {
                        const m = nodes[j];
                        const dx = n.x - m.x;
                        const dy = n.y - m.y;
                        const dist = Math.sqrt(dx * dx + dy * dy);
                        if (dist < maxDist) {
                            const alpha = (1 - dist / maxDist) * (isDark ? 0.32 : 0.25);
                            ctx.strokeStyle = isDark
                                ? 'rgba(45, 212, 191, ' + alpha.toFixed(3) + ')'
                                : 'rgba(15, 118, 110, ' + alpha.toFixed(3) + ')';
                            ctx.lineWidth = 1;
                            ctx.beginPath();
                            ctx.moveTo(n.x, n.y);
                            ctx.lineTo(m.x, m.y);
                            ctx.stroke();
                        }
                    }

                    // Draw atom node
                    ctx.fillStyle = nodeColor;
                    ctx.beginPath();
                    ctx.arc(n.x, n.y, n.r, 0, Math.PI * 2);
                    ctx.fill();
                }

                animFrameId = window.requestAnimationFrame(animateMolecules);
            }

            /* ----------------------------------------------------------------
               6. INITIALIZE ON WINDOW LOAD
               ---------------------------------------------------------------- */
            window.addEventListener('load', function () {
                const yearEl = document.getElementById('current-year');
                if (yearEl) yearEl.textContent = String(new Date().getFullYear());

                renderProjects('all');
                resizeCanvas();
                animateMolecules();
            });

            window.addEventListener('resize', function () {
                resizeCanvas();
            });
        })();
    </script>
</body>
</html>
