# TQCLLC
Honest Automotive Testing And Repair 
```html
<!DOCTYPE html>
<html lang="en" class="dark scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TQC LLC | Master Automotive Diagnostics & Mobile Repair — Dayton, OH</title>
    <!-- Tailwind CSS via CDN (No build tools required) -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter (UI) & JetBrains Mono (Pricing/Specs) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=JetBrains+Mono:wght@500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        obsidian: {
                            950: '#0B0F17',
                            900: '#111827',
                            850: '#162033',
                            800: '#1E293B',
                            700: '#293548',
                        },
                        cobalt: {
                            300: '#93C5FD',
                            400: '#60A5FA',
                            500: '#3B82F6',
                            600: '#2563EB',
                            700: '#1D4ED8',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-obsidian-950 text-slate-100 font-sans antialiased selection:bg-cobalt-500 selection:text-white">

    <!-- =====================================================================
         TOP STICKY NAVIGATION
    ====================================================================== -->
    <nav class="sticky top-0 z-50 bg-obsidian-950/90 backdrop-blur-md border-b border-slate-800/90">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <a href="#" class="flex items-center space-x-3 group">
                <div class="w-10 h-10 rounded-xl bg-cobalt-500/15 border border-cobalt-500/40 flex items-center justify-center text-cobalt-400 group-hover:bg-cobalt-500/25 transition-colors shadow-sm shadow-cobalt-500/10">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M11.42 15.17L17.25 21A2.652 2.652 0 0021 17.25l-5.877-5.877M11.42 15.17l2.496-3.03c.317-.384.74-.626 1.208-.766M11.42 15.17l-4.655 5.653a2.548 2.548 0 11-3.586-3.586l6.837-5.63m5.108-.233c.55-.164 1.163-.188 1.743-.14a4.5 4.5 0 004.486-6.336l-3.276 3.277a3.004 3.004 0 01-2.25-2.25l3.276-3.276a4.5 4.5 0 00-6.336 4.486c.091 1.076-.071 2.264-.904 2.95l-.102.085m-1.745 1.437L5.909 7.5H4.5L2.25 3.75l1.5-1.5L7.5 4.5v1.409l4.26 4.26m-1.745 1.437l1.745-1.437m6.615 8.206L15.75 15.75M4.867 19.125h.008v.008h-.008v-.008z" />
                    </svg>
                </div>
                <div>
                    <div class="flex items-center space-x-2">
                        <span class="text-xl font-black tracking-tight text-white">TQC <span class="text-cobalt-400">LLC</span></span>
                        <span class="hidden sm:inline-block text-[11px] font-mono font-semibold text-cobalt-300 px-2 py-0.5 rounded bg-cobalt-500/15 border border-cobalt-500/30">DAYTON • BEAVERCREEK • CENTERVILLE</span>
                    </div>
                    <p class="text-[11px] text-slate-400 hidden sm:block">Master Diagnostics &amp; Mobile Repair</p>
                </div>
            </a>

            <div class="flex items-center space-x-2 sm:space-x-4">
                <a href="#philosophy" class="hidden md:inline-block text-sm font-medium text-slate-300 hover:text-cobalt-400 transition-colors px-2 py-1">Standards</a>
                <a href="#calculator" class="text-xs sm:text-sm font-bold bg-cobalt-600 hover:bg-cobalt-500 text-white px-3.5 sm:px-4 py-2 rounded-xl transition-all shadow-lg shadow-cobalt-600/25">
                    Mobile Estimate
                </a>
                <a href="#contact" class="text-xs sm:text-sm font-semibold bg-obsidian-800 hover:bg-obsidian-700 text-slate-100 border border-slate-700 px-3.5 sm:px-4 py-2 rounded-xl transition-all">
                    Book / Policy
                </a>
            </div>
        </div>
    </nav>

    <!-- =====================================================================
         SECTION 1: HERO & CREDENTIALS STRIP
    ====================================================================== -->
    <header class="relative overflow-hidden border-b border-slate-800/90 bg-gradient-to-b from-obsidian-900 via-obsidian-950 to-obsidian-950">
        <!-- Subtle Industrial Grid & Blue Glow -->
        <div class="absolute inset-0 bg-[linear-gradient(to_right,#1e293b_1px,transparent_1px),linear-gradient(to_bottom,#1e293b_1px,transparent_1px)] bg-[size:3rem_3rem] [mask-image:radial-gradient(ellipse_75%_55%_at_50%_0%,#000_70%,transparent_100%)] opacity-30 pointer-events-none"></div>
        <div class="absolute -top-32 left-1/2 -translate-x-1/2 w-[38rem] h-[18rem] bg-cobalt-600/15 blur-[110px] rounded-full pointer-events-none"></div>

        <div class="relative max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pt-12 pb-16 sm:pt-20 sm:pb-24">
            <div class="max-w-3xl">
                <div class="inline-flex flex-wrap items-center gap-2 px-3.5 py-1.5 rounded-full bg-cobalt-500/10 border border-cobalt-500/35 text-cobalt-300 text-xs font-mono font-semibold uppercase tracking-wider mb-6">
                    <span class="w-2 h-2 rounded-full bg-cobalt-400 animate-pulse"></span>
                    <span>TQC LLC — Master Automotive Diagnostics &amp; Mobile Repair (Dayton, Beavercreek &amp; Centerville)</span>
                </div>

                <h1 class="text-3xl sm:text-5xl lg:text-[3.35rem] font-black text-white tracking-tight leading-[1.12] mb-6">
                    Dealership-Level Master Diagnostics &amp; Honest Repair — <span class="text-cobalt-400">At Your Driveway or Our Garage.</span>
                </h1>

                <p class="text-base sm:text-xl text-slate-300 leading-relaxed mb-9 max-w-2xl">
                    Serving Dayton, Beavercreek, and Centerville with over 20 years of hands-on experience. No blanket diagnostic fee bullshit. No unnecessary upsells. Fully insured mobile service at <span class="text-cobalt-400 font-mono font-bold">$4.50/mile</span>, or garage drop-offs by request only.
                </p>

                <!-- Primary Call-to-Action Buttons -->
<!-- ... existing ... -->
                    <!-- Badge 5: Fully Insured -->
                    <div class="flex items-start space-x-3 p-4 rounded-xl bg-obsidian-900/95 border border-cobalt-500/45 shadow-sm shadow-cobalt-500/10">
                        <div class="p-2 rounded-lg bg-cobalt-500/20 text-cobalt-300 shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75m-3-7.036A11.959 11.959 0 013.598 6 11.99 11.99 0 003 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751h-.152c-3.196 0-6.1-1.248-8.25-3.285z" />
                            </svg>
                        </div>
                        <div>
                            <h3 class="text-sm font-bold text-white leading-snug">Fully Insured</h3>
                            <p class="text-xs text-slate-400 mt-0.5">Commercial Liability &amp; Non-Owned Auto</p>
                        </div>
                    </div>
                </div>

                <!-- Service Area Coverage Note -->
                <p class="mt-5 text-xs text-slate-400 font-mono">
                    Serving Dayton, Beavercreek, and Centerville areas • Driveway or garage service
                </p>
            </div>
        </div>
    </header>

    <!-- =====================================================================
         SECTION 2: STRAIGHT-SHOOTING SERVICE PHILOSOPHY
    ====================================================================== -->
    <section id="philosophy" class="py-16 sm:py-20 border-b border-slate-800/90 bg-obsidian-950">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="max-w-2xl mb-12">
                <span class="text-xs font-mono uppercase tracking-wider text-cobalt-400 font-bold">Straight-Shooting Service Philosophy</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-white mt-2">No Games. No Padded Bills.</h2>
                <p class="text-slate-400 mt-3 text-base">
                    You deal directly with a Master ASE technician—not a commissioned service advisor trying to hit a weekly sales quota.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Card 1: Honest Safety Inspections -->
                <div class="p-6 sm:p-7 rounded-2xl bg-obsidian-900 border border-slate-800 hover:border-cobalt-500/45 transition-colors flex flex-col justify-between">
                    <div>
                        <div class="w-12 h-12 rounded-xl bg-cobalt-500/15 border border-cobalt-500/30 flex items-center justify-center text-cobalt-400 mb-5">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M2.036 12.322a1.012 1.012 0 010-.639C3.423 7.51 7.36 4.5 12 4.5c4.638 0 8.573 3.007 9.963 7.178.07.207.07.431 0 .639C20.577 16.49 16.64 19.5 12 19.5c-4.638 0-8.573-3.007-9.963-7.178z" />
                                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                            </svg>
                        </div>
                        <h3 class="text-xl font-bold text-white mb-3">Honest Safety Inspections</h3>
                        <p class="text-slate-300 text-sm leading-relaxed">
                            We tell you honestly what needs attention now vs. what can wait. We don't have time to sell folks parts or services they don't need—and overselling only bites you in the rear end.
                        </p>
                    </div>
                    <div class="mt-6 pt-4 border-t border-slate-800/80 text-xs font-mono text-cobalt-400 font-semibold">
                        ZERO UPSELLING • SAFETY FIRST
                    </div>
                </div>

                <!-- Card 2: Fair, Transparent Testing -->
                <div class="p-6 sm:p-7 rounded-2xl bg-obsidian-900 border border-slate-800 hover:border-cobalt-500/45 transition-colors flex flex-col justify-between">
                    <div>
                        <div class="w-12 h-12 rounded-xl bg-cobalt-500/15 border border-cobalt-500/30 flex items-center justify-center text-cobalt-400 mb-5">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M8.25 3v1.5M4.5 8.25H3m18 0h-1.5M4.5 12H3m18 0h-1.5m-15 3.75H3m18 0h-1.5M8.25 19.5V21M12 3v1.5m0 15V21m3.75-18v1.5m0 15V21m-9-1.5h10.5a2.25 2.25 0 002.25-2.25V6.75a2.25 2.25 0 00-2.25-2.25H6.75A2.25 2.25 0 004.5 6.75v10.5a2.25 2.25 0 002.25 2.25zm.75-12h9v9h-9v-9z" />
                            </svg>
                        </div>
                        <h3 class="text-xl font-bold text-white mb-3">Fair, Transparent Testing</h3>
                        <p class="text-slate-300 text-sm leading-relaxed">
                            No blanket diagnostic charge bullshit. We charge appropriately only for the actual testing needed and explain the exact test process upfront before turning a wrench.
                        </p>
                    </div>
                    <div class="mt-6 pt-4 border-t border-slate-800/80 text-xs font-mono text-cobalt-400 font-semibold">
                        EXPLAINED UPFRONT • ROOT-CAUSE TESTING
                    </div>
                </div>

                <!-- Card 3: Insured & Accountable -->
                <div class="p-6 sm:p-7 rounded-2xl bg-obsidian-900 border border-slate-800 hover:border-cobalt-500/45 transition-colors flex flex-col justify-between">
                    <div>
                        <div class="w-12 h-12 rounded-xl bg-cobalt-500/15 border border-cobalt-500/30 flex items-center justify-center text-cobalt-400 mb-5">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75m-3-7.036A11.959 11.959 0 013.598 6 11.99 11.99 0 003 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751h-.152c-3.196 0-6.1-1.248-8.25-3.285z" />
                            </svg>
                        </div>
                        <h3 class="text-xl font-bold text-white mb-3">Insured &amp; Accountable</h3>
                        <p class="text-slate-300 text-sm leading-relaxed">
                            Unlike almost any other local mobile mechanics, TQC LLC carries full commercial general liability and non-owned auto coverage for complete peace of mind at your driveway or our garage.
                        </p>
                    </div>
                    <div class="mt-6 pt-4 border-t border-slate-800/80 text-xs font-mono text-cobalt-400 font-semibold">
                        COMMERCIAL LIABILITY &amp; NON-OWNED AUTO
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         SECTION 3: INTERACTIVE MOBILE SERVICE & ESTIMATE CALCULATOR
    ====================================================================== -->
    <section id="calculator" class="py-16 sm:py-24 border-b border-slate-800/90 bg-obsidian-900/45">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <!-- Section Header -->
            <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4 mb-10">
                <div class="max-w-2xl">
                    <span class="text-xs font-mono uppercase tracking-wider text-cobalt-400 font-bold">Live Distance &amp; Service Estimator</span>
                    <h2 class="text-3xl sm:text-4xl font-extrabold text-white mt-2">Mobile Service &amp; Estimate Calculator</h2>
                    <p class="text-slate-400 mt-2.5 text-base">
                        Serving Dayton, Beavercreek, and Centerville. Choose Mobile Service to your driveway (<strong class="text-cobalt-300 font-mono">$4.50/mile</strong>) or Garage Drop-Off (by request only), pick your vehicle type, and check the services you need.
                    </p>
                </div>

                <!-- Dispatch Coverage Badge (No exact garage street address revealed) -->
                <div class="inline-flex items-center space-x-3 px-4 py-3 rounded-xl bg-obsidian-900 border border-cobalt-500/35 shrink-0">
                    <div class="p-2 rounded-lg bg-cobalt-500/15 text-cobalt-400">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 10.5a3 3 0 11-6 0 3 3 0 016 0z" />
                            <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1115 0z" />
                        </svg>
                    </div>
                    <div>
                        <div class="text-[11px] font-mono uppercase text-slate-400">Service Coverage</div>
                        <div class="text-sm font-mono font-bold text-white">Dayton • Beavercreek • Centerville</div>
                    </div>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">

                <!-- Left Column: Step 1 (Mode/Distance), Step 2 (Vehicle Type), Step 3 (Jobs) -->
                <div class="lg:col-span-7 space-y-6">

                    <!-- Step 1: Service Mode Toggle & Distance Calculator -->
                    <div class="p-6 rounded-2xl bg-obsidian-900 border border-slate-800 shadow-xl">
                        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                            <div>
                                <span class="text-xs font-mono text-cobalt-400 font-bold uppercase tracking-wider">Step 01</span>
                                <h3 class="text-lg font-bold text-white">Service Mode &amp; Travel Distance</h3>
                            </div>
                            <span class="px-3 py-1 rounded-lg bg-cobalt-500/15 border border-cobalt-500/35 text-cobalt-300 font-mono text-xs font-bold">
                                Mobile Rate: $4.50 / mile
                            </span>
                        </div>

                        <!-- Service Mode Toggle Buttons -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-5">
                            <button
                                type="button"
                                id="mode-mobile-btn"
                                onclick="setServiceMode('mobile')"
                                class="p-4 rounded-xl border-2 text-left transition-all border-cobalt-500 bg-cobalt-500/15 shadow-md shadow-cobalt-500/10"
                            >
                                <div class="flex items-center justify-between">
                                    <span class="font-bold text-sm text-white">Mobile Service (Your Driveway)</span>
                                    <span class="w-3 h-3 rounded-full bg-cobalt-400" id="mode-mobile-dot"></span>
                                </div>
                                <div class="text-xs font-mono text-cobalt-300 mt-1">$4.50/mi • Dayton, Beavercreek &amp; Centerville</div>
                            </button>

                            <button
                                type="button"
                                id="mode-garage-btn"
                                onclick="setServiceMode('garage')"
                                class="p-4 rounded-xl border-2 text-left transition-all border-slate-800 bg-obsidian-950 hover:border-slate-700"
                            >
                                <div class="flex items-center justify-between">
                                    <span class="font-bold text-sm text-slate-200">Garage Drop-Off</span>
                                    <span class="w-3 h-3 rounded-full bg-slate-700" id="mode-garage-dot"></span>
                                </div>
                                <div class="text-xs font-mono text-slate-400 mt-1">By Request Only — $0 Travel</div>
                            </button>
                        </div>

                        <!-- Garage By-Request-Only & Storage Fee Notice (Shown when Garage Drop-Off selected) -->
                        <div id="garage-policy-panel" class="hidden p-4 rounded-xl bg-amber-500/10 border border-amber-500/35 text-xs text-amber-200 leading-relaxed space-y-1.5">
                            <div class="font-bold text-amber-300 uppercase font-mono tracking-wider flex items-cen