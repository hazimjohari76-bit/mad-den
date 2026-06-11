[integration_calculator.html](https://github.com/user-attachments/files/28825838/integration_calculator.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Integration Calculator</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500&family=Inter:wght@300;400;500;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
        }
        .code-font {
            font-family: 'Fira Code', monospace;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
        .dark ::-webkit-scrollbar-thumb {
            background: #475569;
        }
    </style>
</head>
<body class="bg-slate-50 dark:bg-slate-950 text-slate-800 dark:text-slate-100 min-h-screen flex flex-col transition-colors duration-200">

    <!-- Header -->
    <header class="border-b border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 px-6 py-4 flex flex-wrap justify-between items-center gap-4 sticky top-0 z-50">
        <div class="flex items-center gap-3">
            <div class="bg-indigo-600 text-white p-2 rounded-lg shadow-md shadow-indigo-500/20">
                <i data-lucide="calculator" class="w-6 h-6"></i>
            </div>
            <div>
                <h1 class="text-xl font-bold tracking-tight bg-gradient-to-r from-indigo-600 to-violet-500 bg-clip-text text-transparent dark:from-indigo-400 dark:to-violet-400">
                    IntegralCraft
                </h1>
                <p class="text-xs text-slate-500 dark:text-slate-400">Interactive Integration & Riemann Visualizer</p>
            </div>
        </div>
        
        <div class="flex items-center gap-4">
            <!-- Theme Toggle -->
            <button id="themeToggle" class="p-2 rounded-lg bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition" title="Toggle Theme">
                <i data-lucide="sun" class="w-5 h-5 dark:hidden"></i>
                <i data-lucide="moon" class="w-5 h-5 hidden dark:block text-indigo-400"></i>
            </button>
            <a href="https://desmos.com" target="_blank" class="text-xs text-slate-400 hover:text-indigo-500 flex items-center gap-1 transition">
                <span>Inspired by Desmos</span>
                <i data-lucide="external-link" class="w-3.5 h-3.5"></i>
            </a>
        </div>
    </header>

    <!-- Main Workspace -->
    <main class="flex-1 max-w-[1600px] w-full mx-auto p-4 lg:p-6 grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
        
        <!-- Controls Column -->
        <section class="lg:col-span-4 flex flex-col gap-6">
            
            <!-- Presets & Input Card -->
            <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col gap-4">
                <div class="flex items-center justify-between">
                    <h2 class="text-sm font-semibold uppercase tracking-wider text-slate-400 flex items-center gap-2">
                        <i data-lucide="pencil" class="w-4 h-4"></i> Function Entry
                    </h2>
                    <span id="equationStatus" class="px-2 py-0.5 text-xs rounded-full bg-emerald-100 text-emerald-800 dark:bg-emerald-950/40 dark:text-emerald-400 flex items-center gap-1">
                        <span class="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse"></span> Ready
                    </span>
                </div>

                <!-- Presets Dropdown -->
                <div>
                    <label class="block text-xs font-medium text-slate-500 dark:text-slate-400 mb-1">Preset Equations</label>
                    <select id="presetSelect" class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-800 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                        <option value="x^2">Parabola: f(x) = x²</option>
                        <option value="sin(x)">Sine Wave: f(x) = sin(x)</option>
                        <option value="e^(-x^2)" selected>Gaussian / Bell Curve: f(x) = e^(-x²)</option>
                        <option value="0.1x^3 - x^2 + 2x + 2">Cubic: f(x) = 0.1x³ - x² + 2x + 2</option>
                        <option value="1/x">Hyperbola: f(x) = 1/x</option>
                        <option value="sin(x)*cos(x/2)">Interfering Waves: f(x) = sin(x) · cos(x/2)</option>
                    </select>
                </div>

                <!-- Custom Input -->
                <div class="relative">
                    <label class="block text-xs font-medium text-slate-500 dark:text-slate-400 mb-1">Interactive Expression</label>
                    <div class="flex items-center">
                        <span class="absolute left-3 text-slate-400 italic font-serif text-lg pointer-events-none">f(x) =</span>
                        <input id="formulaInput" type="text" value="e^(-x^2)" 
                            class="w-full pl-14 pr-10 py-3 bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-800 rounded-xl text-base font-medium code-font focus:outline-none focus:ring-2 focus:ring-indigo-500 transition"
                            placeholder="e.g., 3x^2 - sin(x)">
                        <button id="clearInput" class="absolute right-3 text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 transition">
                            <i data-lucide="x" class="w-4 h-4"></i>
                        </button>
                    </div>
                    <div id="parseError" class="hidden text-xs text-rose-500 mt-2 flex items-center gap-1">
                        <i data-lucide="alert-circle" class="w-3.5 h-3.5"></i>
                        <span id="errorMsg">Invalid expression</span>
                    </div>
                </div>
            </div>

            <!-- Limits & Parameters Card -->
            <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col gap-5">
                <h2 class="text-sm font-semibold uppercase tracking-wider text-slate-400 flex items-center gap-2">
                    <i data-lucide="sliders" class="w-4 h-4"></i> Bounds & Density
                </h2>

                <!-- Limit a -->
                <div>
                    <div class="flex justify-between items-center mb-1">
                        <span class="text-xs font-medium text-slate-500 dark:text-slate-400 flex items-center gap-1.5">
                            <span class="w-3 h-3 rounded-full bg-rose-500 inline-block"></span>
                            Lower Limit (<span class="italic font-serif">a</span>)
                        </span>
                        <input id="limitANum" type="number" step="0.1" class="w-20 px-2 py-0.5 text-right text-xs rounded border border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-800" value="-1.5">
                    </div>
                    <input id="limitASlider" type="range" min="-10" max="10" step="0.05" value="-1.5" class="w-full accent-rose-500 cursor-pointer h-1.5 bg-slate-100 dark:bg-slate-800 rounded-lg appearance-none">
                </div>

                <!-- Limit b -->
                <div>
                    <div class="flex justify-between items-center mb-1">
                        <span class="text-xs font-medium text-slate-500 dark:text-slate-400 flex items-center gap-1.5">
                            <span class="w-3 h-3 rounded-full bg-emerald-500 inline-block"></span>
                            Upper Limit (<span class="italic font-serif font-semibold">b</span>)
                        </span>
                        <input id="limitBNum" type="number" step="0.1" class="w-20 px-2 py-0.5 text-right text-xs rounded border border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-800" value="1.5">
                    </div>
                    <input id="limitBSlider" type="range" min="-10" max="10" step="0.05" value="1.5" class="w-full accent-emerald-500 cursor-pointer h-1.5 bg-slate-100 dark:bg-slate-800 rounded-lg appearance-none">
                </div>

                <div class="border-t border-slate-100 dark:border-slate-800/60 my-1"></div>

                <!-- Visual Approximation Mode -->
                <div>
                    <label class="block text-xs font-medium text-slate-500 dark:text-slate-400 mb-1.5 flex items-center gap-1">
                        <i data-lucide="layers" class="w-3.5 h-3.5 text-indigo-500"></i> Riemann Sum Visualization
                    </label>
                    <div class="grid grid-cols-2 gap-2">
                        <button class="riemann-btn px-3 py-2 text-xs font-medium rounded-lg border text-center transition" data-type="none">
                            None (Exact Area)
                        </button>
                        <button class="riemann-btn px-3 py-2 text-xs font-medium rounded-lg border text-center transition" data-type="left">
                            Left Sum
                        </button>
                        <button class="riemann-btn px-3 py-2 text-xs font-medium rounded-lg border text-center transition" data-type="right">
                            Right Sum
                        </button>
                        <button class="riemann-btn px-3 py-2 text-xs font-medium rounded-lg border text-center transition bg-indigo-50 dark:bg-indigo-950/40 border-indigo-200 dark:border-indigo-900 text-indigo-600 dark:text-indigo-400" data-type="midpoint">
                            Midpoint Sum
                        </button>
                        <button class="riemann-btn px-3 py-2 text-xs font-medium rounded-lg border text-center transition col-span-2" data-type="trapezoid">
                            Trapezoidal Rule
                        </button>
                    </div>
                </div>

                <!-- Number of Partitions (N) -->
                <div id="partitionContainer">
                    <div class="flex justify-between items-center mb-1">
                        <span class="text-xs font-medium text-slate-500 dark:text-slate-400">
                            Subdivisions (<span class="italic font-serif">N</span>)
                        </span>
                        <span id="partitionValue" class="text-xs font-semibold code-font text-indigo-600 dark:text-indigo-400">16</span>
                    </div>
                    <input id="partitionSlider" type="range" min="4" max="200" step="1" value="16" class="w-full accent-indigo-600 cursor-pointer h-1.5 bg-slate-100 dark:bg-slate-800 rounded-lg appearance-none">
                </div>
            </div>

            <!-- Calculated Metrics -->
            <div class="bg-gradient-to-br from-slate-900 to-indigo-950 text-white p-5 rounded-2xl shadow-xl flex flex-col gap-4">
                <h3 class="text-xs font-bold uppercase tracking-widest text-indigo-300 flex items-center gap-1.5">
                    <i data-lucide="activity" class="w-4 h-4"></i> Integration Dashboard
                </h3>

                <div class="space-y-4">
                    <!-- Exact Numerical Value -->
                    <div class="flex justify-between items-end border-b border-white/10 pb-3">
                        <div>
                            <p class="text-[10px] text-indigo-200/70 font-semibold tracking-wider uppercase">Theoretical Integral</p>
                            <p class="text-[11px] text-slate-400 font-mono italic">∫[a→b] f(x) dx</p>
                        </div>
                        <div class="text-right">
                            <span id="exactVal" class="text-xl lg:text-2xl font-bold code-font text-white">0.0000</span>
                        </div>
                    </div>

                    <!-- Selected Sum value -->
                    <div id="approxRow" class="flex justify-between items-end border-b border-white/10 pb-3">
                        <div>
                            <p class="text-[10px] text-amber-200/70 font-semibold tracking-wider uppercase">Riemann Approximation</p>
                            <p id="approxLabel" class="text-[11px] text-slate-400 font-mono">Midpoint Sum (N=16)</p>
                        </div>
                        <div class="text-right">
                            <span id="approxVal" class="text-xl lg:text-2xl font-bold code-font text-amber-400">0.0000</span>
                        </div>
                    </div>

                    <!-- Integration Error rate -->
                    <div id="errorRow" class="flex justify-between items-center">
                        <span class="text-xs text-indigo-200/70">Approximation Error</span>
                        <span id="errorVal" class="text-xs font-semibold code-font bg-indigo-900/50 px-2 py-1 rounded text-rose-300">0.00%</span>
                    </div>
                </div>
            </div>

        </section>

        <!-- Visualization Canvas Column -->
        <section class="lg:col-span-8 flex flex-col gap-4">
            
            <!-- Canvas Window -->
            <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-sm flex flex-col overflow-hidden flex-1 min-h-[480px] relative">
                
                <!-- Graph Options Header -->
                <div class="px-5 py-3 border-b border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-900/50 flex flex-wrap justify-between items-center gap-3">
                    <div class="flex items-center gap-2">
                        <span class="w-2.5 h-2.5 rounded-full bg-indigo-600"></span>
                        <span class="text-sm font-semibold tracking-wide">Interactive Graph Viewport</span>
                    </div>

                    <div class="flex items-center gap-2">
                        <button id="btnZoomIn" class="p-1.5 rounded bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:bg-slate-100 transition" title="Zoom In">
                            <i data-lucide="zoom-in" class="w-4 h-4"></i>
                        </button>
                        <button id="btnZoomOut" class="p-1.5 rounded bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:bg-slate-100 transition" title="Zoom Out">
                            <i data-lucide="zoom-out" class="w-4 h-4"></i>
                        </button>
                        <button id="btnResetView" class="px-2.5 py-1 text-xs rounded bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:bg-slate-100 transition flex items-center gap-1">
                            <i data-lucide="refresh-cw" class="w-3.5 h-3.5"></i> Auto-scale
                        </button>
                    </div>
                </div>

                <!-- The Interactive Canvas Container -->
                <div class="relative flex-1 bg-slate-50 dark:bg-slate-950 cursor-crosshair">
                    <canvas id="graphCanvas" class="absolute inset-0 w-full h-full block"></canvas>
                    
                    <!-- Dragging tooltip helper -->
                    <div id="dragTooltip" class="absolute pointer-events-none bg-slate-900/95 text-white text-xs px-2.5 py-1 rounded shadow-md border border-slate-700/50 hidden">
                        Drag limit
                    </div>
                </div>

                <!-- Footer Stats / Instructions -->
                <div class="px-5 py-2.5 bg-slate-50 dark:bg-slate-900/30 border-t border-slate-200 dark:border-slate-800 text-xs text-slate-500 dark:text-slate-400 flex flex-wrap justify-between gap-2">
                    <span class="flex items-center gap-1.5">
                        <i data-lucide="info" class="w-3.5 h-3.5 text-indigo-500"></i>
                        <span>Hover over the graph to read values. Drag red and green dots on the x-axis to alter integration boundaries.</span>
                    </span>
                    <span id="coordDisplay" class="font-mono text-slate-600 dark:text-slate-300 font-semibold">X: 0.00 | Y: 0.00</span>
                </div>
            </div>

        </section>

    </main>

    <!-- Detailed Explanation Panel -->
    <section class="max-w-[1600px] w-full mx-auto p-4 lg:p-6 grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800">
            <h4 class="text-sm font-semibold text-slate-850 dark:text-slate-200 mb-2 flex items-center gap-1.5">
                <span class="p-1 rounded bg-indigo-50 dark:bg-indigo-950 text-indigo-600 dark:text-indigo-400">
                    <i data-lucide="function-square" class="w-4 h-4"></i>
                </span>
                How to Write Functions
            </h4>
            <p class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed mb-2">
                Use common algebraic representations. Implied multiplication is smart: typing <code class="bg-slate-100 dark:bg-slate-800 px-1 py-0.5 rounded text-rose-500">2x</code> automatically becomes <code class="italic">2 * x</code>.
            </p>
            <ul class="text-[11px] space-y-1 text-slate-500 dark:text-slate-400 font-mono">
                <li>• Powers: <code class="text-indigo-500">x^2</code>, <code class="text-indigo-500">x^3</code></li>
                <li>• Trigs: <code class="text-indigo-500">sin(x)</code>, <code class="text-indigo-500">cos(x)</code>, <code class="text-indigo-500">tan(x)</code></li>
                <li>• Logs/Exponents: <code class="text-indigo-500">ln(x)</code>, <code class="text-indigo-500">e^x</code> or <code class="text-indigo-500">exp(x)</code></li>
                <li>• Math constants: <code class="text-indigo-500">pi</code>, <code class="text-indigo-500">e</code></li>
            </ul>
        </div>

        <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800">
            <h4 class="text-sm font-semibold text-slate-850 dark:text-slate-200 mb-2 flex items-center gap-1.5">
                <span class="p-1 rounded bg-amber-50 dark:bg-amber-950 text-amber-600 dark:text-amber-400">
                    <i data-lucide="help-circle" class="w-4 h-4"></i>
                </span>
                Understanding Riemann Sums
            </h4>
            <p class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed">
                Integration is the limit of Riemann Sums as partitions (<span class="italic font-serif">N</span>) approach infinity. 
                By selecting different sums, you can see how rectangulation methods (left vs right vs mid-point vs trapezoids) converge differently towards the exact theoretical value of the integral.
            </p>
        </div>

        <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800">
            <h4 class="text-sm font-semibold text-slate-850 dark:text-slate-200 mb-2 flex items-center gap-1.5">
                <span class="p-1 rounded bg-rose-50 dark:bg-rose-950 text-rose-600 dark:text-rose-400">
                    <i data-lucide="sparkles" class="w-4 h-4"></i>
                </span>
                Pro Tips
            </h4>
            <ul class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed space-y-2">
                <li>💡 <strong>Autoscale</strong> resets and fits the viewport perfectly to encompass your function's graph between limits <span class="italic font-serif">a</span> and <span class="italic font-serif">b</span>.</li>
                <li>💡 Hover over the graph curves to track high precision coordinates instantly.</li>
            </ul>
        </div>
    </section>

    <!-- JavaScript logic -->
    <script>
        // System Preference Dark Mode Detection
        if (localStorage.theme === 'dark' || (!('theme' in localStorage) && window.matchMedia('(pre-prefer-color-scheme: dark)').matches)) {
            document.documentElement.classList.add('dark');
        } else {
            document.documentElement.classList.remove('dark');
        }

        // Initialize Lucide Icons
        lucide.createIcons();

        // Constants & Global State
        const canvas = document.getElementById('graphCanvas');
        const ctx = canvas.getContext('2d');

        let compiledFunction = null;
        let originalExpression = "e^(-x^2)";
        let limitA = -1.5;
        let limitB = 1.5;
        let riemannType = 'midpoint'; // 'none', 'left', 'right', 'midpoint', 'trapezoid'
        let partitionsN = 16;

        // Viewport bounds
        let xMin = -4;
        let xMax = 4;
        let yMin = -1;
        let yMax = 2;

        // Interactivity States
        let isDragging = null; // 'a' or 'b'
        let mouseX = 0;
        let mouseY = 0;
        let isMouseOverCanvas = false;

        // Colors configurations (adapted for light/dark mode)
        const getThemeColors = () => {
            const isDark = document.documentElement.classList.contains('dark');
            return {
                grid: isDark ? '#1e293b' : '#e2e8f0',
                axis: isDark ? '#475569' : '#94a3b8',
                axisText: isDark ? '#64748b' : '#64748b',
                functionLine: isDark ? '#818cf8' : '#4f46e5',
                fillExact: isDark ? 'rgba(99, 102, 241, 0.12)' : 'rgba(79, 70, 229, 0.08)',
                riemannFill: isDark ? 'rgba(245, 158, 11, 0.15)' : 'rgba(217, 119, 6, 0.12)',
                riemannStroke: isDark ? 'rgba(245, 158, 11, 0.5)' : 'rgba(217, 119, 6, 0.6)',
                text: isDark ? '#f1f5f9' : '#0f172a',
                handleA: '#ef4444',
                handleB: '#10b981',
                crosshair: isDark ? '#38bdf8' : '#0284c7'
            };
        };

        // --- SAFE MATHEMATICAL EXPRESSION PARSING ---
        // Prepares raw formula strings into safely executable JavaScript equations.
        function parseExpression(str) {
            let s = str.toLowerCase();
            s = s.replace(/\s+/g, '');
            
            // Replaces constants
            s = s.replace(/\bpi\b/g, 'Math.PI');
            s = s.replace(/\be\b/g, 'Math.E');

            // List of supported mathematical functions
            const funcs = ['arcsin', 'arccos', 'arctan', 'sin', 'cos', 'tan', 'sqrt', 'exp', 'abs', 'ln', 'log'];
            funcs.forEach(f => {
                // Safely translate ln/log into Math.log
                const target = (f === 'ln' || f === 'log') ? 'Math.log' : `Math.${f}`;
                const regex = new RegExp(`\\b${f}\\(`, 'g');
                s = s.replace(regex, `${target}(`);
            });

            // Implied multiplication between digits and variables/parentheses
            s = s.replace(/(\d+)([a-zA-Z\(])/g, '$1*$2');
            s = s.replace(/\)([\d\(a-zA-Z])/g, ')*$1');

            // Exponent translation (e.g., x^2 -> Math.pow(x,2))
            // Iterate outward matching innermost exponent groups to handle compound exponents
            let powerRegex = /([a-zA-Z0-9\.\(\)]+)\^([a-zA-Z0-9\.\(\)\-]+)/;
            let iterations = 0;
            while (powerRegex.test(s) && iterations < 10) {
                s = s.replace(powerRegex, 'Math.pow($1,$2)');
                iterations++;
            }

            // Test if compiled string can run with a mock value
            try {
                const testFn = new Function('x', `return ${s};`);
                const val = testFn(1);
                if (isNaN(val) && s.includes('x')) {
                    // Might be NaN due to math boundaries, let's test another number
                    const val2 = testFn(0.5);
                    if (isNaN(val2)) throw new Error("Result is NaN");
                }
                return testFn;
            } catch (e) {
                throw new Error("Unable to parse. Check syntax!");
            }
        }

        // --- MATHEMATICAL MATH OPERATIONS ---
        function evaluateFunction(x) {
            if (!compiledFunction) return 0;
            try {
                const val = compiledFunction(x);
                return isFinite(val) ? val : 0;
            } catch (e) {
                return 0;
            }
        }

        // Integrates f(x) from a to b using Adaptive Simpson's approximation or fine integration slices
        function calculateExactIntegral(a, b) {
            const steps = 2000;
            const h = (b - a) / steps;
            let sum = evaluateFunction(a) + evaluateFunction(b);
            
            for (let i = 1; i < steps; i++) {
                const x = a + i * h;
                sum += (i % 2 === 0 ? 2 : 4) * evaluateFunction(x);
            }
            return (sum * h) / 3;
        }

        // Computes the requested Riemann visual sum method
        function calculateRiemannSum(a, b, N, type) {
            const dx = (b - a) / N;
            let sum = 0;

            for (let i = 0; i < N; i++) {
                let xEval = a;
                if (type === 'left') {
                    xEval = a + i * dx;
                    sum += evaluateFunction(xEval) * dx;
                } else if (type === 'right') {
                    xEval = a + (i + 1) * dx;
                    sum += evaluateFunction(xEval) * dx;
                } else if (type === 'midpoint') {
                    xEval = a + (i + 0.5) * dx;
                    sum += evaluateFunction(xEval) * dx;
                } else if (type === 'trapezoid') {
                    const xL = a + i * dx;
                    const xR = a + (i + 1) * dx;
                    sum += ((evaluateFunction(xL) + evaluateFunction(xR)) / 2) * dx;
                }
            }
            return sum;
        }

        // --- COORDINATE & PIXEL CONVERSIONS ---
        function getPixelX(x) {
            return ((x - xMin) / (xMax - xMin)) * canvas.width;
        }

        function getPixelY(y) {
            return canvas.height - ((y - yMin) / (yMax - yMin)) * canvas.height;
        }

        function getMathX(pixelX) {
            return xMin + (pixelX / canvas.width) * (xMax - xMin);
        }

        function getMathY(pixelY) {
            return yMin + ((canvas.height - pixelY) / canvas.height) * (yMax - yMin);
        }

        // Automatically fits the y-bounds to show full height of function between limits a and b
        function autoScaleY() {
            let maxVal = -Infinity;
            let minVal = Infinity;
            
            // Check points inside and slightly outside integration limits
            const span = Math.max(0.5, Math.abs(limitB - limitA));
            const startX = Math.min(limitA, limitB) - span * 0.2;
            const endX = Math.max(limitA, limitB) + span * 0.2;
            
            for (let i = 0; i <= 200; i++) {
                const x = startX + (i / 200) * (endX - startX);
                const y = evaluateFunction(x);
                if (isFinite(y) && !isNaN(y)) {
                    maxVal = Math.max(maxVal, y);
                    minVal = Math.min(minVal, y);
                }
            }

            // Fallback for flatlines
            if (minVal === maxVal) {
                minVal -= 1;
                maxVal += 1;
            }

            // Margins
            const heightDiff = maxVal - minVal;
            yMin = minVal - heightDiff * 0.15;
            yMax = maxVal + heightDiff * 0.15;

            // X scale adjustments
            xMin = startX;
            xMax = endX;

            draw();
        }

        // --- DRAWING PIPELINE ---
        function draw() {
            // Set up device pixel ratio for super crisp rendering
            const dpr = window.devicePixelRatio || 1;
            const rect = canvas.getBoundingClientRect();
            canvas.width = rect.width * dpr;
            canvas.height = rect.height * dpr;
            ctx.scale(dpr, dpr);

            // Fetch adaptive theme colors
            const colors = getThemeColors();

            // Clear Background
            ctx.fillStyle = document.documentElement.classList.contains('dark') ? '#020617' : '#f8fafc';
            ctx.fillRect(0, 0, rect.width, rect.height);

            // Draw grid lines
            drawGrid(rect.width, rect.height, colors);

            // Draw Axes
            drawAxes(rect.width, rect.height, colors);

            // Shade Theoretical Integral Area (if Riemann is None)
            if (riemannType === 'none') {
                shadeTheoreticalArea(colors);
            } else {
                // Draw Riemann Sum Visual Bars
                drawRiemannSumVisuals(colors);
            }

            // Draw Curve f(x)
            drawCurve(rect.width, rect.height, colors);

            // Draw Limit Lines & Draggable Handles
            drawHandles(colors);

            // Draw Interactive Mouse Track-Lines & Coordinates (Crosshair)
            if (isMouseOverCanvas && isDragging === null) {
                drawMouseTracker(colors);
            }

            // Refresh analytical calculation panels
            updateDashboard();
        }

        // Draws the background coordinates grid
        function drawGrid(w, h, colors) {
            ctx.strokeStyle = colors.grid;
            ctx.lineWidth = 1;
            ctx.fillStyle = colors.axisText;
            ctx.font = '10px "Fira Code", monospace';

            // Find sensible step size
            const xRange = xMax - xMin;
            let xStep = Math.pow(10, Math.floor(Math.log10(xRange / 5)));
            if (xRange / xStep > 12) xStep *= 2;
            if (xRange / xStep < 4) xStep /= 2;

            const startXGrid = Math.floor(xMin / xStep) * xStep;
            for (let x = startXGrid; x <= xMax; x += xStep) {
                const px = getPixelX(x) / (window.devicePixelRatio || 1);
                ctx.beginPath();
                ctx.moveTo(px, 0);
                ctx.lineTo(px, h);
                ctx.stroke();

                // Draw x tick numbers
                if (Math.abs(x) > 0.0001) {
                    const pyAxis = getPixelY(0) / (window.devicePixelRatio || 1);
                    const labelY = Math.min(Math.max(pyAxis + 14, 15), h - 8);
                    ctx.fillText(x.toFixed(xStep < 1 ? 2 : 0), px - 10, labelY);
                }
            }

            const yRange = yMax - yMin;
            let yStep = Math.pow(10, Math.floor(Math.log10(yRange / 5)));
            if (yRange / yStep > 12) yStep *= 2;
            if (yRange / yStep < 4) yStep /= 2;

            const startYGrid = Math.floor(yMin / yStep) * yStep;
            for (let y = startYGrid; y <= yMax; y += yStep) {
                const py = getPixelY(y) / (window.devicePixelRatio || 1);
                ctx.beginPath();
                ctx.moveTo(0, py);
                ctx.lineTo(w, py);
                ctx.stroke();

                // Draw y tick numbers
                if (Math.abs(y) > 0.0001) {
                    const pxAxis = getPixelX(0) / (window.devicePixelRatio || 1);
                    const labelX = Math.min(Math.max(pxAxis - 22, 5), w - 30);
                    ctx.fillText(y.toFixed(yStep < 1 ? 2 : 0), labelX, py + 4);
                }
            }
        }

        // Draw major vertical and horizontal X/Y axes lines
        function drawAxes(w, h, colors) {
            ctx.strokeStyle = colors.axis;
            ctx.lineWidth = 1.8;

            const pyAxis = getPixelY(0) / (window.devicePixelRatio || 1);
            const pxAxis = getPixelX(0) / (window.devicePixelRatio || 1);

            // Draw X Axis
            if (pyAxis >= 0 && pyAxis <= h) {
                ctx.beginPath();
                ctx.moveTo(0, pyAxis);
                ctx.lineTo(w, pyAxis);
                ctx.stroke();
            }

            // Draw Y Axis
            if (pxAxis >= 0 && pxAxis <= w) {
                ctx.beginPath();
                ctx.moveTo(pxAxis, 0);
                ctx.lineTo(pxAxis, h);
                ctx.stroke();
            }

            // Draw Origin (0,0) marker
            if (pyAxis >= 0 && pyAxis <= h && pxAxis >= 0 && pxAxis <= w) {
                ctx.fillStyle = colors.axisText;
                ctx.fillText("0", pxAxis - 12, pyAxis + 14);
            }
        }

        // Draws the master analytical continuous line for the parsed function
        function drawCurve(w, h, colors) {
            ctx.strokeStyle = colors.functionLine;
            ctx.lineWidth = 3;
            ctx.shadowBlur = 0;
            ctx.beginPath();

            let first = true;
            for (let px = 0; px <= w; px++) {
                const x = getMathX(px * (window.devicePixelRatio || 1));
                const y = evaluateFunction(x);
                const py = getPixelY(y) / (window.devicePixelRatio || 1);

                if (isFinite(py) && !isNaN(py) && py >= -100 && py <= h + 100) {
                    if (first) {
                        ctx.moveTo(px, py);
                        first = false;
                    } else {
                        ctx.lineTo(px, py);
                    }
                }
            }
            ctx.stroke();
        }

        // Fills the exact mathematical area beneath f(x) and the x-axis
        function shadeTheoreticalArea(colors) {
            const startX = Math.min(limitA, limitB);
            const endX = Math.max(limitA, limitB);
            const startPx = Math.floor(getPixelX(startX) / (window.devicePixelRatio || 1));
            const endPx = Math.ceil(getPixelX(endX) / (window.devicePixelRatio || 1));

            ctx.fillStyle = colors.fillExact;
            ctx.beginPath();

            // Bottom-right start
            const yZeroPx = getPixelY(0) / (window.devicePixelRatio || 1);
            ctx.moveTo(startPx, yZeroPx);

            for (let px = startPx; px <= endPx; px++) {
                const x = getMathX(px * (window.devicePixelRatio || 1));
                const y = evaluateFunction(x);
                const py = getPixelY(y) / (window.devicePixelRatio || 1);
                if (isFinite(py)) {
                    ctx.lineTo(px, py);
                }
            }

            ctx.lineTo(endPx, yZeroPx);
            ctx.closePath();
            ctx.fill();
        }

        // Draws Riemann approximations visual slices (rectangles / trapezoids)
        function drawRiemannSumVisuals(colors) {
            const startX = Math.min(limitA, limitB);
            const endX = Math.max(limitA, limitB);
            const dx = (endX - startX) / partitionsN;
            const yZeroPx = getPixelY(0) / (window.devicePixelRatio || 1);

            ctx.fillStyle = colors.riemannFill;
            ctx.strokeStyle = colors.riemannStroke;
            ctx.lineWidth = 1.2;

            for (let i = 0; i < partitionsN; i++) {
                const xL = startX + i * dx;
                const xR = startX + (i + 1) * dx;
                
                const pxL = getPixelX(xL) / (window.devicePixelRatio || 1);
                const pxR = getPixelX(xR) / (window.devicePixelRatio || 1);
                const width = pxR - pxL;

                let heightMath = 0;
                
                if (riemannType === 'left') {
                    heightMath = evaluateFunction(xL);
                    const pyH = getPixelY(heightMath) / (window.devicePixelRatio || 1);
                    ctx.beginPath();
                    ctx.rect(pxL, Math.min(pyH, yZeroPx), width, Math.abs(yZeroPx - pyH));
                    ctx.fill();
                    ctx.stroke();
                } else if (riemannType === 'right') {
                    heightMath = evaluateFunction(xR);
                    const pyH = getPixelY(heightMath) / (window.devicePixelRatio || 1);
                    ctx.beginPath();
                    ctx.rect(pxL, Math.min(pyH, yZeroPx), width, Math.abs(yZeroPx - pyH));
                    ctx.fill();
                    ctx.stroke();
                } else if (riemannType === 'midpoint') {
                    heightMath = evaluateFunction(startX + (i + 0.5) * dx);
                    const pyH = getPixelY(heightMath) / (window.devicePixelRatio || 1);
                    ctx.beginPath();
                    ctx.rect(pxL, Math.min(pyH, yZeroPx), width, Math.abs(yZeroPx - pyH));
                    ctx.fill();
                    ctx.stroke();
                } else if (riemannType === 'trapezoid') {
                    const pyL = getPixelY(evaluateFunction(xL)) / (window.devicePixelRatio || 1);
                    const pyR = getPixelY(evaluateFunction(xR)) / (window.devicePixelRatio || 1);
                    
                    ctx.beginPath();
                    ctx.moveTo(pxL, yZeroPx);
                    ctx.lineTo(pxL, pyL);
                    ctx.lineTo(pxR, pyR);
                    ctx.lineTo(pxR, yZeroPx);
                    ctx.closePath();
                    ctx.fill();
                    ctx.stroke();
                }
            }
        }

        // Draw Interactive bounds on graph with draggable dots
        function drawHandles(colors) {
            const h = canvas.height / (window.devicePixelRatio || 1);
            const yZeroPx = getPixelY(0) / (window.devicePixelRatio || 1);

            const pxA = getPixelX(limitA) / (window.devicePixelRatio || 1);
            const pxB = getPixelX(limitB) / (window.devicePixelRatio || 1);

            // Draw Bound 'a' Vertical Line
            ctx.setLineDash([4, 4]);
            ctx.strokeStyle = colors.handleA;
            ctx.lineWidth = 1.5;
            ctx.beginPath();
            ctx.moveTo(pxA, 0);
            ctx.lineTo(pxA, h);
            ctx.stroke();

            // Draw Bound 'b' Vertical Line
            ctx.strokeStyle = colors.handleB;
            ctx.beginPath();
            ctx.moveTo(pxB, 0);
            ctx.lineTo(pxB, h);
            ctx.stroke();
            ctx.setLineDash([]); // Reset dashed state

            // Draggable Handles Dots (Anchor on the X-axis line)
            const handleRadius = 8;
            
            // Limit a node
            ctx.fillStyle = colors.handleA;
            ctx.shadowColor = 'rgba(0, 0, 0, 0.3)';
            ctx.shadowBlur = 4;
            ctx.beginPath();
            ctx.arc(pxA, yZeroPx, handleRadius, 0, Math.PI * 2);
            ctx.fill();

            // Limit b node
            ctx.fillStyle = colors.handleB;
            ctx.beginPath();
            ctx.arc(pxB, yZeroPx, handleRadius, 0, Math.PI * 2);
            ctx.fill();

            // Reset Shadows
            ctx.shadowBlur = 0;

            // Letter Label overlays
            ctx.fillStyle = '#ffffff';
            ctx.font = 'bold 9px "Inter", sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText('a', pxA, yZeroPx + 3);
            ctx.fillText('b', pxB, yZeroPx + 3);
            ctx.textAlign = 'start'; // restore
        }

        // Tracks current mouse coordinate and paints reference lines
        function drawMouseTracker(colors) {
            const dpr = window.devicePixelRatio || 1;
            const w = canvas.width / dpr;
            const h = canvas.height / dpr;

            const mathX = getMathX(mouseX * dpr);
            const mathY = evaluateFunction(mathX);
            const py = getPixelY(mathY) / dpr;

            if (py >= 0 && py <= h) {
                // Crosshair coordinate line
                ctx.strokeStyle = colors.crosshair;
                ctx.lineWidth = 1;
                ctx.setLineDash([2, 3]);

                // Horizontal guide
                ctx.beginPath();
                ctx.moveTo(0, py);
                ctx.lineTo(w, py);
                ctx.stroke();

                // Vertical guide
                ctx.beginPath();
                ctx.moveTo(mouseX, 0);
                ctx.lineTo(mouseX, h);
                ctx.stroke();
                ctx.setLineDash([]);

                // Intersection Tracker circle
                ctx.fillStyle = colors.crosshair;
                ctx.beginPath();
                ctx.arc(mouseX, py, 5, 0, Math.PI * 2);
                ctx.fill();
            }
        }

        // --- DASHBOARD VALUE UPDATES ---
        function updateDashboard() {
            // Real Exact Integral Calculation
            const exactVal = calculateExactIntegral(limitA, limitB);
            document.getElementById('exactVal').textContent = exactVal.toFixed(5);

            // Approximation
            const approxRow = document.getElementById('approxRow');
            const errorRow = document.getElementById('errorRow');

            if (riemannType === 'none') {
                approxRow.classList.add('hidden');
                errorRow.classList.add('hidden');
            } else {
                approxRow.classList.remove('hidden');
                errorRow.classList.remove('hidden');

                const approxVal = calculateRiemannSum(limitA, limitB, partitionsN, riemannType);
                document.getElementById('approxVal').textContent = approxVal.toFixed(5);

                const labelMap = {
                    left: 'Left Riemann Sum',
                    right: 'Right Riemann Sum',
                    midpoint: 'Midpoint Riemann Sum',
                    trapezoid: 'Trapezoidal Rule'
                };
                document.getElementById('approxLabel').textContent = `${labelMap[riemannType]} (N=${partitionsN})`;

                // Compute percent error
                let errorPctStr = "0.00%";
                if (Math.abs(exactVal) > 1e-7) {
                    const percentError = (Math.abs(approxVal - exactVal) / Math.abs(exactVal)) * 100;
                    errorPctStr = percentError > 1000 ? '> 999%' : `${percentError.toFixed(2)}%`;
                } else if (Math.abs(approxVal) > 1e-7) {
                    errorPctStr = "Infinite %";
                }
                
                document.getElementById('errorVal').textContent = errorPctStr;
            }
        }

        // --- INTERACTION HANDLERS & INPUT SYNC ---

        // Load visual limits state back to input boxes
        function syncControls() {
            document.getElementById('limitASlider').value = limitA.toFixed(2);
            document.getElementById('limitBSlider').value = limitB.toFixed(2);
            document.getElementById('limitANum').value = limitA.toFixed(2);
            document.getElementById('limitBNum').value = limitB.toFixed(2);
        }

        // Safely updates the formula state
        function updateFormula(exprStr) {
            const errBadge = document.getElementById('parseError');
            const statusBadge = document.getElementById('equationStatus');
            
            try {
                const compiled = parseExpression(exprStr);
                compiledFunction = compiled;
                originalExpression = exprStr;
                errBadge.classList.add('hidden');
                statusBadge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse"></span> Ready`;
                statusBadge.className = "px-2 py-0.5 text-xs rounded-full bg-emerald-100 text-emerald-800 dark:bg-emerald-950/40 dark:text-emerald-400 flex items-center gap-1";
                draw();
            } catch (e) {
                document.getElementById('errorMsg').textContent = e.message;
                errBadge.classList.remove('hidden');
                statusBadge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-rose-500"></span> Error`;
                statusBadge.className = "px-2 py-0.5 text-xs rounded-full bg-rose-100 text-rose-800 dark:bg-rose-950/40 dark:text-rose-400 flex items-center gap-1";
            }
        }

        // --- USER EVENT LISTENERS ---

        // Preset Selector
        document.getElementById('presetSelect').addEventListener('change', (e) => {
            const formulaInput = document.getElementById('formulaInput');
            formulaInput.value = e.target.value;
            updateFormula(e.target.value);
            autoScaleY();
        });

        // Custom inputs
        document.getElementById('formulaInput').addEventListener('input', (e) => {
            updateFormula(e.target.value);
        });

        document.getElementById('clearInput').addEventListener('click', () => {
            const formulaInput = document.getElementById('formulaInput');
            formulaInput.value = "";
            formulaInput.focus();
        });

        // Dual boundary limits synchronizations
        const sliderA = document.getElementById('limitASlider');
        const numA = document.getElementById('limitANum');
        const sliderB = document.getElementById('limitBSlider');
        const numB = document.getElementById('limitBNum');

        function handleAUpdate(val) {
            limitA = Math.max(-15, Math.min(15, parseFloat(val)));
            if (isNaN(limitA)) limitA = 0;
            syncControls();
            draw();
        }

        function handleBUpdate(val) {
            limitB = Math.max(-15, Math.min(15, parseFloat(val)));
            if (isNaN(limitB)) limitB = 0;
            syncControls();
            draw();
        }

        sliderA.addEventListener('input', (e) => handleAUpdate(e.target.value));
        numA.addEventListener('change', (e) => handleAUpdate(e.target.value));
        sliderB.addEventListener('input', (e) => handleBUpdate(e.target.value));
        numB.addEventListener('change', (e) => handleBUpdate(e.target.value));

        // Partitions adjustments
        const partSlider = document.getElementById('partitionSlider');
        const partValue = document.getElementById('partitionValue');
        partSlider.addEventListener('input', (e) => {
            partitionsN = parseInt(e.target.value);
            partValue.textContent = partitionsN;
            draw();
        });

        // Riemann buttons selectors
        const riemannButtons = document.querySelectorAll('.riemann-btn');
        riemannButtons.forEach(btn => {
            btn.addEventListener('click', () => {
                riemannType = btn.getAttribute('data-type');
                
                // Style updates
                riemannButtons.forEach(b => {
                    b.className = "riemann-btn px-3 py-2 text-xs font-medium rounded-lg border text-center transition dark:border-slate-800 hover:bg-slate-50 dark:hover:bg-slate-800 text-slate-600 dark:text-slate-350";
                });
                
                // Highlight active
                if (btn.classList.contains('col-span-2')) {
                    btn.className = "riemann-btn px-3 py-2 text-xs font-medium rounded-lg border text-center transition col-span-2 bg-indigo-50 dark:bg-indigo-950/40 border-indigo-200 dark:border-indigo-900 text-indigo-600 dark:text-indigo-400 font-semibold";
                } else {
                    btn.className = "riemann-btn px-3 py-2 text-xs font-medium rounded-lg border text-center transition bg-indigo-50 dark:bg-indigo-950/40 border-indigo-200 dark:border-indigo-900 text-indigo-600 dark:text-indigo-400 font-semibold";
                }

                // Show/hide partitions slider based on selection
                const partitionContainer = document.getElementById('partitionContainer');
                if (riemannType === 'none') {
                    partitionContainer.style.opacity = '0.35';
                    partitionContainer.style.pointerEvents = 'none';
                } else {
                    partitionContainer.style.opacity = '1';
                    partitionContainer.style.pointerEvents = 'auto';
                }

                draw();
            });
        });

        // Zoom & Scale buttons
        document.getElementById('btnZoomIn').addEventListener('click', () => {
            const dx = (xMax - xMin) * 0.15;
            const dy = (yMax - yMin) * 0.15;
            xMin += dx; xMax -= dx;
            yMin += dy; yMax -= dy;
            draw();
        });

        document.getElementById('btnZoomOut').addEventListener('click', () => {
            const dx = (xMax - xMin) * 0.15;
            const dy = (yMax - yMin) * 0.15;
            xMin -= dx; xMax += dx;
            yMin -= dy; yMax += dy;
            draw();
        });

        document.getElementById('btnResetView').addEventListener('click', () => {
            autoScaleY();
        });

        // Theme Toggle Handler
        document.getElementById('themeToggle').addEventListener('click', () => {
            if (document.documentElement.classList.contains('dark')) {
                document.documentElement.classList.remove('dark');
                localStorage.theme = 'light';
            } else {
                document.documentElement.classList.add('dark');
                localStorage.theme = 'dark';
            }
            draw();
        });

        // --- INTERACTIVE CANVAS ACTIONS ---

        // Get coordinates inside element
        function getMousePos(e) {
            const rect = canvas.getBoundingClientRect();
            return {
                x: e.clientX - rect.left,
                y: e.clientY - rect.top
            };
        }

        // Returns which limit handle the mouse is hovering over (if any)
        function getClickedHandle(pos) {
            const dpr = window.devicePixelRatio || 1;
            const mouseMathX = getMathX(pos.x * dpr);
            const mouseMathY = getMathY(pos.y * dpr);
            const yZeroPx = getPixelY(0) / dpr;

            const pxA = getPixelX(limitA) / dpr;
            const pxB = getPixelX(limitB) / dpr;

            // Distance calculations in pixels
            const distToA = Math.sqrt(Math.pow(pos.x - pxA, 2) + Math.pow(pos.y - yZeroPx, 2));
            const distToB = Math.sqrt(Math.pow(pos.x - pxB, 2) + Math.pow(pos.y - yZeroPx, 2));

            const triggerRadius = 15; // friendly hover margin
            if (distToA < triggerRadius && distToA < distToB) return 'a';
            if (distToB < triggerRadius) return 'b';
            return null;
        }

        // Mouse Down / Touch Start
        function startDrag(pos) {
            const clicked = getClickedHandle(pos);
            if (clicked) {
                isDragging = clicked;
                const tip = document.getElementById('dragTooltip');
                tip.classList.remove('hidden');
                tip.textContent = `Dragging boundary ${clicked}`;
                updateTooltipPosition(pos);
            }
        }

        // Update Tooltip Box placement
        function updateTooltipPosition(pos) {
            const tip = document.getElementById('dragTooltip');
            tip.style.left = `${pos.x + 12}px`;
            tip.style.top = `${pos.y - 30}px`;
        }

        // Move event
        function moveDrag(pos) {
            mouseX = pos.x;
            mouseY = pos.y;
            const dpr = window.devicePixelRatio || 1;
            const currentMathX = getMathX(pos.x * dpr);

            if (isDragging) {
                // Keep inside bounds
                const boundedX = Math.max(xMin, Math.min(xMax, currentMathX));
                if (isDragging === 'a') {
                    limitA = parseFloat(boundedX.toFixed(2));
                } else if (isDragging === 'b') {
                    limitB = parseFloat(boundedX.toFixed(2));
                }
                syncControls();
                updateTooltipPosition(pos);
                draw();
            } else {
                // Update Coordinate displays on bottom bar
                const preciseY = evaluateFunction(currentMathX);
                document.getElementById('coordDisplay').textContent = `X: ${currentMathX.toFixed(3)} | Y: ${preciseY.toFixed(3)}`;
                
                // Show hover styling if mouse is near a draggable anchor
                const hovered = getClickedHandle(pos);
                if (hovered) {
                    canvas.style.cursor = 'ew-resize';
                } else {
                    canvas.style.cursor = 'crosshair';
                }
                draw();
            }
        }

        // Mouse Up / Touch End
        function stopDrag() {
            isDragging = null;
            document.getElementById('dragTooltip').classList.add('hidden');
            draw();
        }

        // Setup Events
        canvas.addEventListener('mousedown', (e) => {
            const pos = getMousePos(e);
            startDrag(pos);
        });

        canvas.addEventListener('mousemove', (e) => {
            const pos = getMousePos(e);
            moveDrag(pos);
        });

        window.addEventListener('mouseup', stopDrag);

        canvas.addEventListener('mouseenter', () => {
            isMouseOverCanvas = true;
        });

        canvas.addEventListener('mouseleave', () => {
            isMouseOverCanvas = false;
            draw();
        });

        // Mobile Touch Gestures mapping
        canvas.addEventListener('touchstart', (e) => {
            if (e.touches.length === 1) {
                const touch = e.touches[0];
                const pos = getMousePos(touch);
                startDrag(pos);
            }
        }, { passive: true });

        canvas.addEventListener('touchmove', (e) => {
            if (e.touches.length === 1) {
                const touch = e.touches[0];
                const pos = getMousePos(touch);
                moveDrag(pos);
            }
        }, { passive: true });

        canvas.addEventListener('touchend', stopDrag);

        // Window resize
        let resizeTimer;
        window.addEventListener('resize', () => {
            clearTimeout(resizeTimer);
            resizeTimer = setTimeout(() => {
                draw();
            }, 100);
        });

        // Initialize First Run
        updateFormula(originalExpression);
        autoScaleY();
    </script>
</body>
</html>
