# html.apple
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>30-Day Glow Up Challenge</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/3.9.1/chart.min.js"></script>
    <style>
        :root {
            --gold: #d4af37;
            --rose: #f4c2c2;
            --peach: #ffdab9;
            --cream: #faf7f2;
            --sage: #9caf88;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #faf7f2 0%, #f4c2c2 50%, #ffdab9 100%);
            min-height: 100vh;
        }
        
        .serif {
            font-family: 'Playfair Display', serif;
        }
        
        .glass {
            background: rgba(255, 255, 255, 0.7);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.5);
        }
        
        .glow-card {
            background: linear-gradient(135deg, rgba(255,255,255,0.9), rgba(255,255,255,0.6));
            box-shadow: 0 8px 32px rgba(212, 175, 55, 0.15);
            transition: all 0.3s ease;
        }
        
        .glow-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 12px 40px rgba(212, 175, 55, 0.25);
        }
        
        .check-circle {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .check-circle.completed {
            background: linear-gradient(135deg, #d4af37, #f4c2c2);
            transform: scale(1.1);
        }
        
        .progress-ring {
            transform: rotate(-90deg);
        }
        
        .progress-ring-circle {
            transition: stroke-dashoffset 0.5s ease;
        }
        
        .routine-item {
            transition: all 0.2s ease;
        }
        
        .routine-item:hover {
            background: rgba(212, 175, 55, 0.1);
        }
        
        .routine-item.completed {
            opacity: 0.6;
            text-decoration: line-through;
        }
        
        @keyframes shimmer {
            0% { background-position: -1000px 0; }
            100% { background-position: 1000px 0; }
        }
        
        .shimmer {
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.6), transparent);
            background-size: 1000px 100%;
            animation: shimmer 2s infinite;
        }
        
        .tab-active {
            border-bottom: 2px solid #d4af37;
            color: #d4af37;
        }
        
        .day-cell {
            aspect-ratio: 1;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        
        .day-cell:hover {
            transform: scale(1.1);
            z-index: 10;
        }
        
        .day-cell.completed {
            background: linear-gradient(135deg, #d4af37, #f4c2c2);
            color: white;
        }
        
        .day-cell.today {
            border: 2px solid #d4af37;
            box-shadow: 0 0 0 4px rgba(212, 175, 55, 0.2);
        }
        
        .ingredient-card {
            background: linear-gradient(135deg, rgba(255,255,255,0.95), rgba(250,247,242,0.9));
        }
        
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(212, 175, 55, 0.1);
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(212, 175, 55, 0.5);
            border-radius: 4px;
        }
    </style>
</head>
<body class="text-gray-800 overflow-x-hidden">

    <!-- Navigation -->
    <nav class="fixed top-0 w-full z-50 glass border-b border-white/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex items-center space-x-2">
                    <div class="w-8 h-8 rounded-full bg-gradient-to-br from-yellow-400 to-rose-300 flex items-center justify-center">
                        <span class="text-white text-lg">✨</span>
                    </div>
                    <span class="serif text-xl font-bold text-gray-800">GlowUp</span>
                </div>
                <div class="flex space-x-6 text-sm font-medium">
                    <button onclick="showTab('dashboard')" class="tab-btn tab-active hover:text-yellow-600 transition" data-tab="dashboard">Dashboard</button>
                    <button onclick="showTab('routine')" class="tab-btn hover:text-yellow-600 transition" data-tab="routine">Routine</button>
                    <button onclick="showTab('ingredients')" class="tab-btn hover:text-yellow-600 transition" data-tab="ingredients">Ingredients</button>
                    <button onclick="showTab('progress')" class="tab-btn hover:text-yellow-600 transition" data-tab="progress">Progress</button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="pt-20 pb-12 px-4 max-w-7xl mx-auto">
        
        <!-- Dashboard Tab -->
        <div id="dashboard" class="tab-content space-y-6">
            <!-- Hero Section -->
            <div class="glass rounded-3xl p-8 md:p-12 relative overflow-hidden">
                <div class="absolute top-0 right-0 w-64 h-64 bg-gradient-to-br from-yellow-200/40 to-rose-200/40 rounded-full blur-3xl -mr-20 -mt-20"></div>
                
                <div class="relative z-10 grid md:grid-cols-2 gap-8 items-center">
                    <div>
                        <h1 class="serif text-4xl md:text-5xl font-bold mb-4 bg-gradient-to-r from-gray-800 to-gray-600 bg-clip-text text-transparent">
                            Your 30-Day<br/>Glow Journey
                        </h1>
                        <p class="text-gray-600 mb-6 text-lg">Transform your skin with science-backed routines, consistent habits, and natural ingredients. Track your daily progress and watch your skin radiate.</p>
                        
                        <div class="flex items-center space-x-4">
                            <div class="bg-white/80 rounded-2xl px-6 py-3 shadow-lg">
                                <div class="text-3xl font-bold text-yellow-600" id="currentDay">Day 1</div>
                                <div class="text-xs text-gray-500 uppercase tracking-wide">of 30</div>
                            </div>
                            <div class="bg-white/80 rounded-2xl px-6 py-3 shadow-lg">
                                <div class="text-3xl font-bold text-rose-500" id="streakCount">0</div>
                                <div class="text-xs text-gray-500 uppercase tracking-wide">Day Streak</div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Progress Circle -->
                    <div class="flex justify-center">
                        <div class="relative w-48 h-48">
                            <svg class="progress-ring w-48 h-48" viewBox="0 0 120 120">
                                <circle cx="60" cy="60" r="54" fill="none" stroke="#e5e7eb" stroke-width="8"/>
                                <circle id="progressCircle" cx="60" cy="60" r="54" fill="none" stroke="url(#gradient)" stroke-width="8" 
                                    stroke-linecap="round" stroke-dasharray="339.292" stroke-dashoffset="339.292"/>
                                <defs>
                                    <linearGradient id="gradient" x1="0%" y1="0%" x2="100%" y2="0%">
                                        <stop offset="0%" stop-color="#d4af37" />
                                        <stop offset="100%" stop-color="#f4c2c2" />
                                    </linearGradient>
                                </defs>
                            </svg>
                            <div class="absolute inset-0 flex flex-col items-center justify-center">
                                <span class="text-4xl font-bold text-gray-800" id="progressPercent">0%</span>
                                <span class="text-sm text-gray-500">Complete</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Today's Focus -->
            <div class="grid md:grid-cols-3 gap-6">
                <div class="glow-card rounded-2xl p-6 md:col-span-2">
                    <h3 class="serif text-2xl font-bold mb-4 flex items-center">
                        <span class="mr-2">🌅</span> Today's Focus
                    </h3>
                    <div id="dailyTip" class="bg-gradient-to-r from-yellow-50 to-rose-50 rounded-xl p-4 border-l-4 border-yellow-400 mb-4">
                        <p class="text-gray-700 italic">"Consistency is key. Your skin cells renew every 28 days—stay committed!"</p>
                    </div>
                    <div class="space-y-3" id="quickRoutines">
                        <!-- Populated by JS -->
                    </div>
                </div>

                <div class="glow-card rounded-2xl p-6 bg-gradient-to-br from-rose-50 to-white">
                    <h3 class="serif text-xl font-bold mb-4">Hydration Tracker</h3>
                    <div class="flex items-center justify-center mb-4">
                        <div class="text-5xl">💧</div>
                    </div>
                    <div class="flex justify-between text-sm text-gray-600 mb-2">
                        <span>0 glasses</span>
                        <span id="waterCount">0/8</span>
                    </div>
                    <div class="w-full bg-gray-200 rounded-full h-3 mb-4">
                        <div id="waterBar" class="bg-gradient-to-r from-blue-400 to-blue-500 h-3 rounded-full transition-all duration-500" style="width: 0%"></div>
                    </div>
                    <button onclick="addWater()" class="w-full py-2 bg-blue-500 hover:bg-blue-600 text-white rounded-lg transition font-medium">
                        + Add Glass
                    </button>
                </div>
            </div>

            <!-- Calendar Grid -->
            <div class="glass rounded-2xl p-6">
                <h3 class="serif text-2xl font-bold mb-6">30-Day Calendar</h3>
                <div class="grid grid-cols-7 gap-2 md:gap-4" id="calendarGrid">
                    <!-- Generated by JS -->
                </div>
            </div>
        </div>

        <!-- Routine Tab -->
        <div id="routine" class="tab-content hidden space-y-6">
            <div class="glass rounded-3xl p-8">
                <h2 class="serif text-3xl font-bold mb-6">Daily Skincare Routine</h2>
                
                <div class="grid md:grid-cols-2 gap-8">
                    <!-- Morning Routine -->
                    <div class="bg-gradient-to-br from-yellow-50/80 to-white rounded-2xl p-6 border border-yellow-200/50">
                        <div class="flex items-center mb-4">
                            <div class="w-12 h-12 rounded-full bg-gradient-to-br from-yellow-400 to-orange-300 flex items-center justify-center text-2xl mr-3">☀️</div>
                            <div>
                                <h3 class="text-xl font-bold text-gray-800">Morning Routine</h3>
                                <p class="text-sm text-gray-500">6:00 AM - 9:00 AM</p>
                            </div>
                        </div>
                        <div class="space-y-3" id="morningRoutine">
                            <!-- Populated by JS -->
                        </div>
                    </div>

                    <!-- Evening Routine -->
                    <div class="bg-gradient-to-br from-indigo-50/80 to-white rounded-2xl p-6 border border-indigo-200/50">
                        <div class="flex items-center mb-4">
                            <div class="w-12 h-12 rounded-full bg-gradient-to-br from-indigo-400 to-purple-300 flex items-center justify-center text-2xl mr-3">🌙</div>
                            <div>
                                <h3 class="text-xl font-bold text-gray-800">Evening Routine</h3>
                                <p class="text-sm text-gray-500">8:00 PM - 10:00 PM</p>
                            </div>
                        </div>
                        <div class="space-y-3" id="eveningRoutine">
                            <!-- Populated by JS -->
                        </div>
                    </div>
                </div>

                <!-- Weekly Treatments -->
                <div class="mt-8 bg-gradient-to-r from-rose-50 to-pink-50 rounded-2xl p-6 border border-rose-200/50">
                    <h3 class="text-xl font-bold mb-4 flex items-center">
                        <span class="mr-2">✨</span> Weekly Treatments
                    </h3>
                    <div class="grid md:grid-cols-3 gap-4" id="weeklyTreatments">
                        <!-- Populated by JS -->
                    </div>
                </div>
            </div>
        </div>

        <!-- Ingredients Tab -->
        <div id="ingredients" class="tab-content hidden space-y-6">
            <div class="glass rounded-3xl p-8">
                <h2 class="serif text-3xl font-bold mb-2">Power Ingredients</h2>
                <p class="text-gray-600 mb-8">Science-backed ingredients for radiant skin</p>
                
                <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6" id="ingredientsGrid">
                    <!-- Populated by JS -->
                </div>
            </div>
        </div>

        <!-- Progress Tab -->
        <div id="progress" class="tab-content hidden space-y-6">
            <div class="glass rounded-3xl p-8">
                <h2 class="serif text-3xl font-bold mb-6">Your Journey Stats</h2>
                
                <div class="grid md:grid-cols-2 gap-8 mb-8">
                    <div class="bg-white/60 rounded-2xl p-6">
                        <h3 class="font-bold text-lg mb-4">Completion Rate</h3>
                        <canvas id="completionChart" width="400" height="200"></canvas>
                    </div>
                    <div class="bg-white/60 rounded-2xl p-6">
                        <h3 class="font-bold text-lg mb-4">Skin Health Score</h3>
                        <div class="flex items-end space-x-2 mb-4">
                            <span class="text-6xl font-bold text-yellow-600" id="healthScore">85</span>
                            <span class="text-xl text-gray-500 mb-2">/100</span>
                        </div>
                        <div class="space-y-2">
                            <div class="flex justify-between text-sm">
                                <span>Hydration</span>
                                <span class="font-medium">92%</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-2">
                                <div class="bg-blue-400 h-2 rounded-full" style="width: 92%"></div>
                            </div>
                            <div class="flex justify-between text-sm">
                                <span>Consistency</span>
                                <span class="font-medium" id="consistencyScore">78%</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-2">
                                <div class="bg-yellow-400 h-2 rounded-full" style="width: 78%"></div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Milestones -->
                <div class="bg-gradient-to-r from-yellow-50 to-rose-50 rounded-2xl p-6">
                    <h3 class="font-bold text-lg mb-4">Achievements</h3>
                    <div class="grid grid-cols-2 md:grid-cols-4 gap-4" id="achievements">
                        <!-- Populated by JS -->
                    </div>
                </div>
            </div>
        </div>

    </main>

    <script>
        // Application State
        const state = {
            currentDay: 1,
            completedDays: new Set(),
            todayRoutines: {
                morning: [],
                evening: []
            },
            waterIntake: 0,
            streak: 0,
            startDate: new Date()
        };

        // Routine Data
        const routines = {
            morning: [
                { id: 'm1', text: 'Gentle Cleanser - Wash face with lukewarm water', icon: '💧', time: '2 min' },
                { id: 'm2', text: 'Vitamin C Serum - Brighten and protect', icon: '🍊', time: '1 min' },
                { id: 'm3', text: 'Moisturizer with SPF 30+ - Hydrate & protect', icon: '☀️', time: '1 min' },
                { id: 'm4', text: 'Eye Cream - Gentle pat around eyes', icon: '👁️', time: '30 sec' }
            ],
            evening: [
                { id: 'e1', text: 'Oil Cleanser - Remove makeup and sunscreen', icon: '🧴', time: '2 min' },
                { id: 'e2', text: 'Water-based Cleanser - Double cleanse', icon: '🫧', time: '1 min' },
                { id: 'e3', text: 'Exfoliate (2-3x/week) - Remove dead skin', icon: '✨', time: '1 min' },
                { id: 'e4', text: 'Hyaluronic Acid - Deep hydration', icon: '💦', time: '1 min' },
                { id: 'e5', text: 'Retinol or Peptide Serum (night only)', icon: '🌙', time: '1 min' },
                { id: 'e6', text: 'Rich Moisturizer - Lock in hydration', icon: '🌿', time: '1 min' }
            ],
            weekly: [
                { day: 'Monday', treatment: 'Clay Mask - Deep pore cleansing', icon: '🧖‍♀️' },
                { day: 'Wednesday', treatment: 'Hydrating Sheet Mask', icon: '💆‍♀️' },
                { day: 'Sunday', treatment: 'Gentle Chemical Exfoliation', icon: '✨' }
            ]
        };

        const ingredients = [
            { name: 'Vitamin C', benefit: 'Brightening & Antioxidant', desc: 'Reduces dark spots and boosts collagen', color: 'from-orange-100 to-yellow-50', icon: '🍊' },
            { name: 'Hyaluronic Acid', benefit: 'Hydration', desc: 'Holds 1000x its weight in water', color: 'from-blue-100 to-cyan-50', icon: '💧' },
            { name: 'Retinol', benefit: 'Anti-aging', desc: 'Accelerates cell turnover', color: 'from-yellow-100 to-orange-50', icon: '🌙' },
            { name: 'Niacinamide', benefit: 'Pore Minimizing', desc: 'Regulates sebum and reduces redness', color: 'from-green-100 to-emerald-50', icon: '🌿' },
            { name: 'AHA/BHA', benefit: 'Exfoliation', desc: 'Removes dead skin cells', color: 'from-pink-100 to-rose-50', icon: '✨' },
            { name: 'Ceramides', benefit: 'Barrier Repair', desc: 'Strengthens skin moisture barrier', color: 'from-purple-100 to-violet-50', icon: '🛡️' }
        ];

        const tips = [
            "Drink water before coffee in the morning",
            "Change your pillowcase every 3 days",
            "Never skip sunscreen, even on cloudy days",
            "Pat products in, don't rub",
            "Consistency beats intensity",
            "Sleep is when skin repairs itself",
            "Stress shows on your skin—practice mindfulness",
            "Eat colorful vegetables for antioxidants"
        ];

        const achievements = [
            { name: 'First Step', desc: 'Complete Day 1', icon: '👣', unlocked: false },
            { name: 'Week Warrior', desc: '7 day streak', icon: '🔥', unlocked: false },
            { name: 'Hydration Hero', desc: 'Drink 8 glasses', icon: '💧', unlocked: false },
            { name: 'Routine Master', desc: 'Complete all routines', icon: '⭐', unlocked: false }
        ];

        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            loadState();
            renderCalendar();
            renderRoutines();
            renderIngredients();
            renderAchievements();
            updateProgress();
            setDailyTip();
            
            // Set today's date
            const today = new Date();
            state.currentDay = Math.min(30, Math.max(1, Math.floor((today - state.startDate) / (1000 * 60 * 60 * 24)) + 1));
            document.getElementById('currentDay').textContent = `Day ${state.currentDay}`;
        });

        function loadState() {
            const saved = localStorage.getItem('glowUpState');
            if (saved) {
                const parsed = JSON.parse(saved);
                state.completedDays = new Set(parsed.completedDays);
                state.waterIntake = parsed.waterIntake || 0;
                state.streak = parsed.streak || 0;
                updateWaterUI();
            }
        }

        function saveState() {
            localStorage.setItem('glowUpState', JSON.stringify({
                completedDays: Array.from(state.completedDays),
                waterIntake: state.waterIntake,
                streak: state.streak,
                startDate: state.startDate.toISOString()
            }));
        }

        function showTab(tabName) {
            // Hide all tabs
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            document.querySelectorAll('.tab-btn').forEach(el => {
                el.classList.remove('tab-active');
                el.classList.remove('text-yellow-600');
            });
            
            // Show selected
            document.getElementById(tabName).classList.remove('hidden');
            event.target.classList.add('tab-active');
            event.target.classList.add('text-yellow-600');
        }

        function renderCalendar() {
            const grid = document.getElementById('calendarGrid');
            const days = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'];
            
            // Headers
            days.forEach(day => {
                const header = document.createElement('div');
                header.className = 'text-center text-xs font-bold text-gray-400 uppercase tracking-wide py-2';
                header.textContent = day;
                grid.appendChild(header);
            });
            
            // Days
            for (let i = 1; i <= 30; i++) {
                const dayEl = document.createElement('div');
                const isCompleted = state.completedDays.has(i);
                const isToday = i === state.currentDay;
                
                dayEl.className = `day-cell rounded-xl flex items-center justify-center text-sm font-medium border-2 border-transparent
                    ${isCompleted ? 'completed shadow-lg' : 'bg-white/50 hover:bg-white/80'}
                    ${isToday ? 'today' : ''}`;
                dayEl.textContent = i;
                dayEl.onclick = () => toggleDay(i);
                
                if (isCompleted) {
                    dayEl.innerHTML = `${i} <span class="ml-1 text-xs">✓</span>`;
                }
                
                grid.appendChild(dayEl);
            }
        }

        function toggleDay(day) {
            if (state.completedDays.has(day)) {
                state.completedDays.delete(day);
            } else {
                state.completedDays.add(day);
                celebrate();
            }
            saveState();
            updateProgress();
            renderCalendar();
            checkAchievements();
        }

        function renderRoutines() {
            // Morning
            const morningEl = document.getElementById('morningRoutine');
            routines.morning.forEach(item => {
                morningEl.appendChild(createRoutineItem(item, 'morning'));
            });
            
            // Evening
            const eveningEl = document.getElementById('eveningRoutine');
            routines.evening.forEach(item => {
                eveningEl.appendChild(createRoutineItem(item, 'evening'));
            });
            
            // Weekly
            const weeklyEl = document.getElementById('weeklyTreatments');
            routines.weekly.forEach(item => {
                const div = document.createElement('div');
                div.className = 'bg-white/60 rounded-xl p-4 border border-rose-100';
                div.innerHTML = `
                    <div class="text-2xl mb-2">${item.icon}</div>
                    <div class="font-bold text-gray-800">${item.day}</div>
                    <div class="text-sm text-gray-600">${item.treatment}</div>
                `;
                weeklyEl.appendChild(div);
            });

            // Quick routines for dashboard
            const quickEl = document.getElementById('quickRoutines');
            [...routines.morning.slice(0,2), ...routines.evening.slice(0,2)].forEach(item => {
                const div = document.createElement('div');
                div.className = 'routine-item flex items-center p-3 rounded-lg cursor-pointer';
                div.onclick = function() { this.classList.toggle('completed'); };
                div.innerHTML = `
                    <div class="w-6 h-6 rounded-full border-2 border-yellow-400 mr-3 flex items-center justify-center check-circle">
                        <span class="text-white text-xs opacity-0">✓</span>
                    </div>
                    <div class="flex-1">
                        <div class="font-medium text-gray-800">${item.text}</div>
                        <div class="text-xs text-gray-500">${item.time}</div>
                    </div>
                    <span class="text-xl">${item.icon}</span>
                `;
                quickEl.appendChild(div);
            });
        }

        function createRoutineItem(item, type) {
            const div = document.createElement('div');
            div.className = 'routine-item flex items-center p-3 rounded-lg cursor-pointer bg-white/40';
            div.onclick = function() { 
                this.classList.toggle('completed');
                const check = this.querySelector('.check-circle');
                const checkmark = check.querySelector('span');
                if (this.classList.contains('completed')) {
                    check.classList.add('completed');
                    checkmark.classList.remove('opacity-0');
                } else {
                    check.classList.remove('completed');
                    checkmark.classList.add('opacity-0');
                }
            };
            div.innerHTML = `
                <div class="w-6 h-6 rounded-full border-2 border-yellow-400 mr-3 flex items-center justify-center check-circle flex-shrink-0">
                    <span class="text-white text-xs opacity-0">✓</span>
                </div>
                <div class="flex-1 min-w-0">
                    <div class="font-medium text-gray-800 text-sm">${item.text}</div>
                    <div class="text-xs text-gray-500">${item.time}</div>
                </div>
                <span class="text-2xl ml-2">${item.icon}</span>
            `;
            return div;
        }

        function renderIngredients() {
            const grid = document.getElementById('ingredientsGrid');
            ingredients.forEach(ing => {
                const card = document.createElement('div');
                card.className = `ingredient-card rounded-2xl p-6 border border-white/50 hover:shadow-lg transition-all duration-300 hover:-translate-y-1 bg-gradient-to-br ${ing.color}`;
                card.innerHTML = `
                    <div class="text-4xl mb-3">${ing.icon}</div>
                    <h3 class="font-bold text-lg text-gray-800 mb-1">${ing.name}</h3>
                    <div class="text-xs font-semibold text-yellow-600 uppercase tracking-wide mb-2">${ing.benefit}</div>
                    <p class="text-sm text-gray-600">${ing.desc}</p>
                `;
                grid.appendChild(card);
            });
        }

        function renderAchievements() {
            const container = document.getElementById('achievements');
            achievements.forEach(ach => {
                const div = document.createElement('div');
                div.className = `text-center p-4 rounded-xl border-2 ${ach.unlocked ? 'bg-yellow-50 border-yellow-400' : 'bg-gray-50 border-gray-200 opacity-50'}`;
                div.innerHTML = `
                    <div class="text-3xl mb-2">${ach.icon}</div>
                    <div class="font-bold text-sm ${ach.unlocked ? 'text-gray-800' : 'text-gray-400'}">${ach.name}</div>
                    <div class="text-xs text-gray-500 mt-1">${ach.desc}</div>
                `;
                container.appendChild(div);
            });
        }

        function checkAchievements() {
            // Update logic based on state
            if (state.completedDays.has(1)) achievements[0].unlocked = true;
            if (state.streak >= 7) achievements[1].unlocked = true;
            if (state.waterIntake >= 8) achievements[2].unlocked = true;
            if (state.completedDays.size >= 30) achievements[3].unlocked = true;
            renderAchievements();
        }

        function addWater() {
            if (state.waterIntake < 8) {
                state.waterIntake++;
                updateWaterUI();
                saveState();
                checkAchievements();
            }
        }

        function updateWaterUI() {
            document.getElementById('waterCount').textContent = `${state.waterIntake}/8`;
            document.getElementById('waterBar').style.width = `${(state.waterIntake / 8) * 100}%`;
        }

        function updateProgress() {
            const percent = Math.round((state.completedDays.size / 30) * 100);
            document.getElementById('progressPercent').textContent = `${percent}%`;
            document.getElementById('consistencyScore').textContent = `${percent}%`;
            
            // Update circle
            const circle = document.getElementById('progressCircle');
            const circumference = 339.292;
            const offset = circumference - (percent / 100) * circumference;
            circle.style.strokeDashoffset = offset;
            
            // Update streak
            calculateStreak();
            document.getElementById('streakCount').textContent = state.streak;
        }

        function calculateStreak() {
            let streak = 0;
            for (let i = state.currentDay; i >= 1; i--) {
                if (state.completedDays.has(i)) {
                    streak++;
                } else {
                    break;
                }
            }
            state.streak = streak;
        }

        function setDailyTip() {
            const dayOfMonth = new Date().getDate();
            const tip = tips[dayOfMonth % tips.length];
            document.getElementById('dailyTip').querySelector('p').textContent = `"${tip}"`;
        }

        function celebrate() {
            // Simple celebration animation
            const btn = event.target;
            btn.style.transform = 'scale(1.2)';
            setTimeout(() => {
                btn.style.transform = 'scale(1)';
            }, 200);
        }

        // Initialize Chart for Progress Tab
        setTimeout(() => {
            const ctx = document.getElementById('completionChart');
            if (ctx) {
                new Chart(ctx, {
                    type: 'line',
                    data: {
                        labels: Array.from({length: 7}, (_, i) => `Day ${i + 1}`),
                        datasets: [{
                            label: 'Completion Rate',
                            data: [20, 35, 45, 60, 75, 85, 90],
                            borderColor: '#d4af37',
                            backgroundColor: 'rgba(212, 175, 55, 0.1)',
                            tension: 0.4,
                            fill: true
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: { display: false }
                        },
                        scales: {
                            y: {
                                beginAtZero: true,
                                max: 100
                            }
                        }
                    }
                });
            }
        }, 100);
    </script>
</body>
</html>
