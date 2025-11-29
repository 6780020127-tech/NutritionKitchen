<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nutrition Kitchen</title>
    
    <!-- Google Fonts: Kanit for Thai support -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Kanit', 'sans-serif'],
                    },
                    colors: {
                        'primary': '#4ade80', // green-400
                        'primary-dark': '#22c55e', // green-500
                        'secondary': '#facc15', // yellow-400
                    },
                    animation: {
                        'shake': 'shake 0.5s cubic-bezier(.36,.07,.19,.97) both infinite',
                    },
                    keyframes: {
                        shake: {
                            '0%, 100%': { transform: 'translate3d(0, 0, 0)' },
                            '10%, 90%': { transform: 'translate3d(-1px, 0, 0)' },
                            '20%, 80%': { transform: 'translate3d(2px, 0, 0)' },
                            '30%, 50%, 70%': { transform: 'translate3d(-4px, 0, 0)' },
                            '40%, 60%': { transform: 'translate3d(4px, 0, 0)' }
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            font-family: 'Kanit', sans-serif;
            /* Soft gradient background */
            background: linear-gradient(135deg, #f0fdf4 0%, #fef9c3 100%);
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Custom scrollbar for food list */
        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #f1f1f1;
            border-radius: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #cbd5e1; 
            border-radius: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #94a3b8; 
        }

        /* Glassmorphism utility */
        .glass-panel {
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.5);
        }

        /* Animations */
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-5px); }
            100% { transform: translateY(0px); }
        }
        .animate-float {
            animation: float 3s ease-in-out infinite;
        }

        .pop-in {
            animation: popIn 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        @keyframes popIn {
            0% { transform: scale(0.9); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }
    </style>
</head>
<body class="text-gray-800 text-sm">

    <div id="app" class="relative min-h-screen flex flex-col items-center justify-center p-2">

        <!-- ==================== START SCREEN ==================== -->
        <!-- Compacted size: max-w-sm, p-5 -->
        <div id="start-screen" class="w-full max-w-sm glass-panel p-5 rounded-3xl shadow-2xl transition-all duration-500">
            <div class="text-center mb-4">
                <div class="text-5xl mb-2 animate-float">🥗</div>
                <h1 class="text-2xl font-bold text-green-600 mb-1">Nutrition Kitchen</h1>
                <p class="text-gray-500 text-xs">มาเป็นเชฟโภชนาการมือโปรกันเถอะ!</p>
            </div>

            <div class="space-y-4">
                <!-- Name Input -->
                <div>
                    <label class="block text-xs font-medium text-gray-700 mb-1">ชื่อเชฟ (Player Name)</label>
                    <input type="text" id="player-name" placeholder="ใส่ชื่อของคุณ..." class="w-full px-3 py-2 text-sm rounded-xl border border-gray-200 focus:border-green-500 focus:ring-2 focus:ring-green-200 outline-none transition-all">
                </div>

                <!-- Gender Selection -->
                <div>
                    <label class="block text-xs font-medium text-gray-700 mb-1">เพศ (Gender)</label>
                    <div class="grid grid-cols-3 gap-2">
                        <button type="button" onclick="selectGender('male')" class="gender-btn px-2 py-1.5 text-xs rounded-lg border-2 border-gray-200 text-gray-500 hover:border-blue-400 hover:text-blue-500 transition-all" data-value="male">ชาย</button>
                        <button type="button" onclick="selectGender('female')" class="gender-btn px-2 py-1.5 text-xs rounded-lg border-2 border-gray-200 text-gray-500 hover:border-pink-400 hover:text-pink-500 transition-all" data-value="female">หญิง</button>
                        <button type="button" onclick="selectGender('na')" class="gender-btn px-2 py-1.5 text-xs rounded-lg border-2 border-green-400 bg-green-50 text-green-600 font-bold transition-all" data-value="na">ไม่ระบุ</button>
                    </div>
                </div>

                <!-- Difficulty Selection -->
                <div>
                    <label class="block text-xs font-medium text-gray-700 mb-1">ระดับความยาก (Difficulty)</label>
                    <div class="grid grid-cols-3 gap-2">
                        <button type="button" onclick="selectDifficulty('easy')" class="diff-btn px-2 py-2 rounded-xl border-2 border-green-500 bg-green-50 text-green-700 font-bold shadow-sm transition-all" data-value="easy">
                            <span class="text-xs">ง่าย</span>
                            <span class="block text-[10px] font-normal opacity-75">±20%</span>
                        </button>
                        <button type="button" onclick="selectDifficulty('medium')" class="diff-btn px-2 py-2 rounded-xl border-2 border-gray-200 text-gray-500 hover:border-yellow-400 hover:bg-yellow-50 transition-all" data-value="medium">
                            <span class="text-xs">ปานกลาง</span>
                            <span class="block text-[10px] font-normal opacity-75">±15%</span>
                        </button>
                        <button type="button" onclick="selectDifficulty('hard')" class="diff-btn px-2 py-2 rounded-xl border-2 border-gray-200 text-gray-500 hover:border-red-400 hover:bg-red-50 transition-all" data-value="hard">
                            <span class="text-xs">ยาก</span>
                            <span class="block text-[10px] font-normal opacity-75">±10%</span>
                        </button>
                    </div>
                </div>

                <!-- Start Button -->
                <button onclick="startGame()" class="w-full py-2 mt-2 bg-gradient-to-r from-emerald-500 to-lime-500 hover:from-emerald-600 hover:to-lime-600 text-white font-bold text-lg rounded-xl shadow-lg transform active:scale-95 transition-all">
                    เริ่มเล่นเกม 🚀
                </button>
            </div>
        </div>

        <!-- ==================== GAME SCREEN ==================== -->
        <div id="game-screen" class="hidden w-full max-w-6xl h-[98vh] flex flex-col gap-2">
            
            <!-- HUD Header (Compacted) -->
            <div class="glass-panel py-1 px-3 rounded-xl shadow-md flex justify-between items-center flex-wrap gap-2 shrink-0">
                <div class="flex items-center gap-2">
                    <div class="w-8 h-8 rounded-full bg-green-100 flex items-center justify-center text-lg">👨‍🍳</div>
                    <div>
                        <h2 id="hud-name" class="font-bold text-gray-800 text-sm leading-tight">Chef Name</h2>
                        <div class="text-[10px] text-gray-500 flex gap-2">
                            <span id="hud-difficulty" class="px-1.5 py-0.5 bg-gray-100 rounded">Easy</span>
                            <span id="hud-orders" class="px-1.5 py-0.5 bg-blue-50 text-blue-600 rounded">Order #1</span>
                        </div>
                    </div>
                </div>
                
                <div class="flex items-center gap-4">
                    <div class="text-center">
                        <div class="text-[10px] text-gray-500">คะแนน</div>
                        <div id="hud-score" class="text-xl font-bold text-green-600 leading-none">0</div>
                    </div>
                    <button onclick="toggleHelp()" class="p-1.5 rounded-full hover:bg-gray-100 text-gray-500 transition-colors" title="วิธีเล่น">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                        </svg>
                    </button>
                </div>
            </div>

            <!-- Customer Order Panel (Moved to TOP & Compacted) -->
            <div class="glass-panel py-2 px-3 rounded-xl shadow-md border-l-4 border-yellow-400 shrink-0">
                <!-- Header: Name & Timer -->
                <div class="flex justify-between items-center mb-1">
                    <div class="flex items-center gap-2">
                        <div class="text-2xl animate-bounce">🙋‍♂️</div>
                        <div>
                            <p class="text-[10px] text-gray-500 font-medium leading-none">ลูกค้าสั่งเมนู:</p>
                            <h3 id="order-menu-name" class="text-lg font-bold text-green-700 leading-tight">...</h3>
                        </div>
                    </div>
                    
                    <div id="timer-container" class="bg-gray-100 rounded-lg px-2 py-0.5 flex items-center justify-center gap-1 transition-colors duration-300 shrink-0 shadow-sm">
                        <span class="text-lg">⏰</span>
                        <span id="timer-display" class="text-lg font-mono font-bold text-gray-700">60</span>
                        <span class="text-[10px] text-gray-500">วิ</span>
                    </div>
                </div>

                <!-- Nutrients Bars (Compacted) -->
                <div class="w-full grid grid-cols-3 gap-2">
                        <!-- Protein -->
                        <div class="bg-red-50 px-2 py-1 rounded-lg border border-red-100">
                            <div class="flex justify-between items-center text-xs">
                                <span class="font-bold text-red-600 text-[10px] sm:text-xs">🥩 โปรตีน</span>
                                <span class="text-[10px] text-gray-500"><span id="current-p">0</span>/<span id="target-p" class="font-bold text-gray-800">0</span></span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-1.5 mt-0.5">
                                <div id="bar-p" class="bg-red-500 h-1.5 rounded-full transition-all duration-500" style="width: 0%"></div>
                            </div>
                        </div>
                        <!-- Carbs -->
                        <div class="bg-amber-50 px-2 py-1 rounded-lg border border-amber-100">
                            <div class="flex justify-between items-center text-xs">
                                <span class="font-bold text-amber-600 text-[10px] sm:text-xs">🍚 คาร์บ</span>
                                <span class="text-[10px] text-gray-500"><span id="current-c">0</span>/<span id="target-c" class="font-bold text-gray-800">0</span></span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-1.5 mt-0.5">
                                <div id="bar-c" class="bg-amber-500 h-1.5 rounded-full transition-all duration-500" style="width: 0%"></div>
                            </div>
                        </div>
                        <!-- Fat -->
                        <div class="bg-yellow-50 px-2 py-1 rounded-lg border border-yellow-100">
                            <div class="flex justify-between items-center text-xs">
                                <span class="font-bold text-yellow-600 text-[10px] sm:text-xs">🧀 ไขมัน</span>
                                <span class="text-[10px] text-gray-500"><span id="current-f">0</span>/<span id="target-f" class="font-bold text-gray-800">0</span></span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-1.5 mt-0.5">
                                <div id="bar-f" class="bg-yellow-500 h-1.5 rounded-full transition-all duration-500" style="width: 0%"></div>
                            </div>
                        </div>
                </div>
            </div>

            <!-- Main Content Grid -->
            <div class="flex-1 grid grid-cols-1 lg:grid-cols-12 gap-3 overflow-hidden min-h-0">
                
                <!-- Left Column: Plate Summary -->
                <div class="lg:col-span-4 flex flex-col h-full overflow-hidden">
                    <div class="glass-panel p-3 rounded-xl shadow-lg flex-1 flex flex-col h-full overflow-hidden">
                        <div class="flex justify-between items-center mb-2 shrink-0">
                            <h3 class="text-base font-bold text-gray-800">🍽️ ในจานอาหาร</h3>
                            <button onclick="clearPlate()" class="text-[10px] text-red-500 hover:text-red-700 underline">ล้างจาน</button>
                        </div>
                        
                        <!-- Plate Items List -->
                        <div id="plate-list" class="flex-1 overflow-y-auto custom-scrollbar space-y-1.5 mb-2 pr-1 min-h-[100px]">
                            <!-- Items will be injected here -->
                            <div class="text-center text-gray-400 text-xs mt-8">ยังไม่ได้เลือกอาหาร...</div>
                        </div>

                        <!-- Serve Button -->
                        <button onclick="checkOrder()" class="shrink-0 w-full py-2.5 bg-gradient-to-r from-green-600 to-green-500 hover:from-green-700 hover:to-green-600 text-white font-bold rounded-xl shadow-lg transform active:scale-95 transition-all flex items-center justify-center gap-2 text-sm">
                            <span>✅</span> ส่งจานให้ลูกค้า
                        </button>
                    </div>
                </div>

                <!-- Right Column: Kitchen / Food Selection -->
                <div class="lg:col-span-8 glass-panel p-3 rounded-xl shadow-lg flex flex-col h-full overflow-hidden">
                    <h3 class="text-base font-bold text-gray-800 mb-2 shrink-0">🍳 ห้องครัว (Kitchen)</h3>
                    
                    <!-- Filters -->
                    <div class="flex gap-1.5 mb-2 overflow-x-auto pb-1 custom-scrollbar shrink-0">
                        <button onclick="filterFoods('all')" class="filter-btn active px-2.5 py-1 bg-green-100 text-green-700 border border-green-200 rounded-full text-[10px] font-medium whitespace-nowrap transition-colors">ทั้งหมด</button>
                        <button onclick="filterFoods('โปรตีน')" class="filter-btn px-2.5 py-1 bg-white border border-gray-200 text-gray-600 rounded-full text-[10px] whitespace-nowrap hover:bg-gray-50 transition-colors">โปรตีน</button>
                        <button onclick="filterFoods('คาร์โบไฮเดรต')" class="filter-btn px-2.5 py-1 bg-white border border-gray-200 text-gray-600 rounded-full text-[10px] whitespace-nowrap hover:bg-gray-50 transition-colors">คาร์โบไฮเดรต</button>
                        <button onclick="filterFoods('ไขมันผสม')" class="filter-btn px-2.5 py-1 bg-white border border-gray-200 text-gray-600 rounded-full text-[10px] whitespace-nowrap hover:bg-gray-50 transition-colors">ไขมันผสม</button>
                        <button onclick="filterFoods('ผัก/ผลไม้')" class="filter-btn px-2.5 py-1 bg-white border border-gray-200 text-gray-600 rounded-full text-[10px] whitespace-nowrap hover:bg-gray-50 transition-colors">ผัก/ผลไม้</button>
                        <button onclick="filterFoods('ของหวาน')" class="filter-btn px-2.5 py-1 bg-white border border-gray-200 text-gray-600 rounded-full text-[10px] whitespace-nowrap hover:bg-gray-50 transition-colors">ของหวาน</button>
                        <button onclick="filterFoods('เครื่องดื่ม')" class="filter-btn px-2.5 py-1 bg-white border border-gray-200 text-gray-600 rounded-full text-[10px] whitespace-nowrap hover:bg-gray-50 transition-colors">เครื่องดื่ม</button>
                    </div>

                    <!-- Food Grid -->
                    <div id="food-grid" class="flex-1 grid grid-cols-2 sm:grid-cols-3 xl:grid-cols-4 gap-2 overflow-y-auto custom-scrollbar pb-1 content-start">
                        <!-- Food Cards Injected via JS -->
                    </div>
                </div>
            </div>
        </div>

        <!-- ==================== FEEDBACK MODAL ==================== -->
        <div id="modal-overlay" class="hidden fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center backdrop-blur-sm px-4">
            <div class="bg-white rounded-3xl p-8 max-w-md w-full shadow-2xl transform transition-all scale-100 animate-pop-in">
                <div id="modal-icon" class="text-6xl text-center mb-4">🏆</div>
                <h2 id="modal-title" class="text-2xl font-bold text-center text-gray-800 mb-2">ยอดเยี่ยม!</h2>
                <p id="modal-message" class="text-center text-gray-600 mb-6">คุณจัดจานได้ตรงตามความต้องการของลูกค้าเป๊ะๆ</p>
                
                <div class="bg-gray-50 rounded-xl p-4 mb-6 text-sm space-y-2">
                    <div class="flex justify-between border-b pb-2">
                        <span>คะแนนรอบนี้:</span>
                        <span id="modal-round-score" class="font-bold text-green-600">+100</span>
                    </div>
                    <div class="flex justify-between pt-1">
                        <span>คะแนนรวม:</span>
                        <span id="modal-total-score" class="font-bold text-gray-800">1250</span>
                    </div>
                </div>

                <div class="flex gap-3">
                    <button onclick="location.reload()" class="flex-1 py-2 border-2 border-gray-200 text-gray-500 rounded-xl hover:bg-gray-50 font-medium">จบเกม</button>
                    <button onclick="nextOrder()" class="flex-1 py-2 bg-green-500 text-white rounded-xl hover:bg-green-600 font-bold shadow-md">ออเดอร์ถัดไป ➡️</button>
                </div>
            </div>
        </div>

        <!-- ==================== HELP MODAL ==================== -->
        <div id="help-modal" class="hidden fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center backdrop-blur-sm px-4">
            <div class="bg-white rounded-3xl p-6 max-w-md w-full shadow-2xl">
                <h3 class="text-xl font-bold mb-4 text-green-600">วิธีเล่น (How to Play)</h3>
                <ul class="space-y-3 text-gray-600 text-sm">
                    <li class="flex items-start gap-2">
                        <span class="bg-green-100 text-green-700 font-bold rounded-full w-6 h-6 flex items-center justify-center flex-shrink-0">1</span>
                        <span>ดูค่าสารอาหาร (P, C, F) ที่ลูกค้าต้องการ</span>
                    </li>
                    <li class="flex items-start gap-2">
                        <span class="bg-green-100 text-green-700 font-bold rounded-full w-6 h-6 flex items-center justify-center flex-shrink-0">2</span>
                        <span>เลือกอาหารจากครัวทางขวาเพื่อเติมลงในจาน</span>
                    </li>
                    <li class="flex items-start gap-2">
                        <span class="bg-green-100 text-green-700 font-bold rounded-full w-6 h-6 flex items-center justify-center flex-shrink-0">3</span>
                        <span>พยายามให้สารอาหารใกล้เคียงเป้าหมายที่สุด</span>
                    </li>
                    <li class="flex items-start gap-2">
                        <span class="bg-red-100 text-red-700 font-bold rounded-full w-6 h-6 flex items-center justify-center flex-shrink-0">4</span>
                        <span>กดปุ่ม "ส่งจานให้ลูกค้า" ภายในเวลา <b class="ml-1">60 วินาที!</b> ⏰</span>
                    </li>
                </ul>
                <button onclick="toggleHelp()" class="mt-6 w-full py-2 bg-gray-200 rounded-xl font-bold text-gray-700 hover:bg-gray-300">เข้าใจแล้ว</button>
            </div>
        </div>

    </div>

    <!-- ==================== JAVASCRIPT LOGIC ==================== -->
    <script>
        // --- Data & Config ---
        const FOODS = [
            // Protein
            { id: 1, name: "ไก่ย่าง 1 ชิ้น", icon: "🍗", cat: "โปรตีน", p: 25, c: 0, f: 5 },
            { id: 2, name: "อกไก่นึ่ง", icon: "🐔", cat: "โปรตีน", p: 28, c: 0, f: 2 },
            { id: 3, name: "แซลมอนย่าง", icon: "🐟", cat: "โปรตีน", p: 22, c: 0, f: 12 },
            { id: 4, name: "เต้าหู้ผัด", icon: "🥘", cat: "โปรตีน", p: 8, c: 4, f: 6 },
            { id: 5, name: "ไข่ต้ม 1 ฟอง", icon: "🥚", cat: "โปรตีน", p: 6, c: 0, f: 5 },
            { id: 6, name: "ไข่ดาว", icon: "🍳", cat: "โปรตีน", p: 6, c: 0, f: 8 },
            
            // Carbs
            { id: 7, name: "ข้าวสวย 1 ทัพพี", icon: "🍚", cat: "คาร์โบไฮเดรต", p: 3, c: 35, f: 0 },
            { id: 8, name: "ข้าวกล้อง", icon: "🍘", cat: "คาร์โบไฮเดรต", p: 3, c: 32, f: 1 },
            { id: 9, name: "มันฝรั่งอบ", icon: "🥔", cat: "คาร์โบไฮเดรต", p: 3, c: 20, f: 0 },
            { id: 10, name: "สปาเกตตี", icon: "🍝", cat: "คาร์โบไฮเดรต", p: 5, c: 40, f: 2 },
            { id: 11, name: "ขนมปังโฮลวีต", icon: "🍞", cat: "คาร์โบไฮเดรต", p: 4, c: 12, f: 1 },
            
            // Mixed / High Fat
            { id: 12, name: "ผัดไทย", icon: "🍤", cat: "ไขมันผสม", p: 10, c: 45, f: 15 },
            { id: 13, name: "ข้าวผัดหมู", icon: "🍛", cat: "ไขมันผสม", p: 12, c: 40, f: 10 },
            { id: 14, name: "แกงเขียวหวาน", icon: "🍲", cat: "ไขมันผสม", p: 15, c: 10, f: 20 },
            { id: 15, name: "พิซซ่า 1 ชิ้น", icon: "🍕", cat: "ไขมันผสม", p: 10, c: 25, f: 12 },
            
            // Veg / Fruit
            { id: 16, name: "สลัดผัก", icon: "🥗", cat: "ผัก/ผลไม้", p: 1, c: 5, f: 0 },
            { id: 17, name: "ผัดผักรวม", icon: "🥦", cat: "ผัก/ผลไม้", p: 2, c: 8, f: 4 },
            { id: 18, name: "ผลไม้รวม", icon: "🍎", cat: "ผัก/ผลไม้", p: 1, c: 15, f: 0 },
            
            // Drink / Dessert
            { id: 19, name: "นมจืด 1 แก้ว", icon: "🥛", cat: "เครื่องดื่ม", p: 8, c: 12, f: 8 },
            { id: 20, name: "โยเกิร์ต", icon: "🥣", cat: "ของหวาน", p: 4, c: 15, f: 2 },
            { id: 21, name: "น้ำผลไม้", icon: "🍹", cat: "เครื่องดื่ม", p: 0, c: 25, f: 0 },
            { id: 22, name: "ไอศกรีม", icon: "🍦", cat: "ของหวาน", p: 2, c: 20, f: 10 },
        ];

        const DIFFICULTY_CONFIG = {
            easy: { tolerance: 0.20, rangeMul: 1.0, label: "ง่าย" },
            medium: { tolerance: 0.15, rangeMul: 1.5, label: "ปานกลาง" },
            hard: { tolerance: 0.10, rangeMul: 2.0, label: "ยาก" }
        };

        const MENU_NAMES = [
            "💪 ชุดสร้างกล้าม (Muscle Builder)",
            "🥗 มื้อเช้าคลีนๆ (Clean Breakfast)",
            "⚡ ชุดพลังงานสูง (High Energy)",
            "🌙 มื้อเย็นเบาบาย (Light Dinner)",
            "🧠 ชุดบำรุงสมอง (Smart Brain)",
            "🏃‍♂️ ชุดนักกีฬา (Athlete Set)",
            "🧘‍♀️ มื้อเพื่อสุขภาพ (Healthy Balance)",
            "🥑 คีโตพาวเวอร์ (Keto Power)",
            "🍗 โปรตีนจัดเต็ม (Protein Max)",
            "🥕 วีแกนเลิฟเวอร์ (Veggie Lover)",
            "🍛 ข้าวแกงกะหรี่สุขภาพ (Healthy Curry)",
            "🍱 เบนโตะลดพุง (Diet Bento)",
            "🦸‍♂️ ซุปเปอร์ฮีโร่มีล (Superhero Meal)",
            "🏖️ ชุดซีฟู้ดพาราไดซ์ (Seafood Paradise)",
            "🌶️ แซ่บอีหลีเซ็ต (Spicy Thai Set)"
        ];

        const MAX_TIME = 60; // seconds

        // --- Game State ---
        let state = {
            player: { name: "", gender: "na" },
            difficulty: "easy", // easy, medium, hard
            score: 0,
            orderCount: 1,
            currentOrder: { p: 0, c: 0, f: 0, name: "" },
            plate: [], // array of food objects
            timeLeft: MAX_TIME,
            timerInterval: null
        };

        // --- Setup Logic ---

        function selectGender(val) {
            state.player.gender = val;
            document.querySelectorAll('.gender-btn').forEach(btn => {
                if(btn.dataset.value === val) {
                    btn.classList.remove('border-gray-200', 'text-gray-500');
                    btn.classList.add('border-green-400', 'bg-green-50', 'text-green-600', 'font-bold');
                } else {
                    btn.classList.add('border-gray-200', 'text-gray-500');
                    btn.classList.remove('border-green-400', 'bg-green-50', 'text-green-600', 'font-bold');
                }
            });
        }

        function selectDifficulty(val) {
            state.difficulty = val;
            document.querySelectorAll('.diff-btn').forEach(btn => {
                if(btn.dataset.value === val) {
                    btn.classList.remove('border-gray-200', 'text-gray-500');
                    btn.classList.add('border-green-500', 'bg-green-50', 'text-green-700', 'font-bold');
                } else {
                    btn.classList.add('border-gray-200', 'text-gray-500');
                    btn.classList.remove('border-green-500', 'bg-green-50', 'text-green-700', 'font-bold');
                }
            });
        }

        function startGame() {
            const nameInput = document.getElementById('player-name').value.trim();
            state.player.name = nameInput || "Chef ผู้เล่น";

            // Hide Start, Show Game
            document.getElementById('start-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.remove('hidden');
            document.getElementById('game-screen').classList.add('flex'); // Enable flex layout

            // Init HUD
            document.getElementById('hud-name').innerText = state.player.name;
            document.getElementById('hud-difficulty').innerText = DIFFICULTY_CONFIG[state.difficulty].label;
            
            // Init Game
            renderKitchen('all');
            generateNewOrder();
        }

        // --- Timer Logic ---

        function startTimer() {
            stopTimer();
            state.timeLeft = MAX_TIME;
            updateTimerUI();
            
            state.timerInterval = setInterval(() => {
                state.timeLeft--;
                updateTimerUI();
                
                if (state.timeLeft <= 0) {
                    handleTimeout();
                }
            }, 1000);
        }

        function stopTimer() {
            if (state.timerInterval) {
                clearInterval(state.timerInterval);
                state.timerInterval = null;
            }
        }

        function updateTimerUI() {
            const display = document.getElementById('timer-display');
            const container = document.getElementById('timer-container');
            
            display.innerText = state.timeLeft;
            
            // Reset classes
            container.className = "bg-gray-100 rounded-lg px-2 py-0.5 flex items-center justify-center gap-1 transition-colors duration-300 shrink-0 shadow-sm";
            
            if (state.timeLeft > 20) {
                // Normal
                container.classList.add('bg-green-100', 'text-green-800');
            } else if (state.timeLeft > 10) {
                // Warning
                container.classList.add('bg-amber-100', 'text-amber-800');
            } else {
                // Critical
                container.classList.add('bg-red-500', 'text-white', 'animate-shake');
            }
        }

        function handleTimeout() {
            stopTimer();
            
            // Fail state
            const scoreEarned = 0;
            const title = "หมดเวลา! (Time's Up)";
            const message = "คุณทำอาหารไม่ทันเวลาที่กำหนด... ลูกค้ารอนานเกินไป";
            const icon = "⌛";

            showModal(title, message, icon, scoreEarned, false);
        }

        // --- Core Game Logic ---

        function generateNewOrder() {
            const config = DIFFICULTY_CONFIG[state.difficulty];
            const multiplier = config.rangeMul;

            // Random targets based on difficulty
            // Base ranges: P(20-40), C(40-80), F(10-30)
            const targetP = Math.floor((Math.random() * 20 + 20) * multiplier);
            const targetC = Math.floor((Math.random() * 40 + 40) * multiplier);
            const targetF = Math.floor((Math.random() * 20 + 10) * multiplier);
            
            // Random Menu Name
            const menuName = MENU_NAMES[Math.floor(Math.random() * MENU_NAMES.length)];

            state.currentOrder = { p: targetP, c: targetC, f: targetF, name: menuName };
            
            // Update UI
            document.getElementById('order-menu-name').innerText = menuName;
            document.getElementById('target-p').innerText = `${targetP}`;
            document.getElementById('target-c').innerText = `${targetC}`;
            document.getElementById('target-f').innerText = `${targetF}`;
            
            document.getElementById('hud-orders').innerText = `Order #${state.orderCount}`;
            
            clearPlate();
            updateStatsUI();
            
            // Start Timer for new order
            startTimer();
        }

        function renderKitchen(filterCat) {
            const grid = document.getElementById('food-grid');
            grid.innerHTML = "";
            
            // Update active filter button
            document.querySelectorAll('.filter-btn').forEach(btn => {
                if ((filterCat === 'all' && btn.innerText === 'ทั้งหมด') || btn.innerText === filterCat) {
                    btn.classList.add('bg-green-100', 'text-green-700', 'border-green-200');
                    btn.classList.remove('bg-white', 'text-gray-600', 'border-gray-200');
                } else {
                    btn.classList.remove('bg-green-100', 'text-green-700', 'border-green-200');
                    btn.classList.add('bg-white', 'text-gray-600', 'border-gray-200');
                }
            });

            const filteredFoods = filterCat === 'all' 
                ? FOODS 
                : FOODS.filter(f => f.cat === filterCat);
            
            filteredFoods.forEach(food => {
                const el = document.createElement('div');
                el.className = "bg-white p-2 rounded-lg border border-gray-100 shadow-sm hover:shadow-md hover:border-green-300 transition-all cursor-pointer group";
                el.onclick = () => addToPlate(food);
                
                el.innerHTML = `
                    <div class="flex justify-between items-start mb-1">
                        <div class="text-2xl group-hover:scale-110 transition-transform">${food.icon}</div>
                        <div class="text-[9px] font-bold text-gray-400 uppercase tracking-wider truncate">${food.cat}</div>
                    </div>
                    <h4 class="font-bold text-gray-800 text-xs mb-1 truncate">${food.name}</h4>
                    <div class="flex flex-wrap gap-0.5 text-[9px] text-gray-500">
                        <span class="bg-red-50 text-red-600 px-1 rounded">P:${food.p}</span>
                        <span class="bg-amber-50 text-amber-600 px-1 rounded">C:${food.c}</span>
                        <span class="bg-yellow-50 text-yellow-600 px-1 rounded">F:${food.f}</span>
                    </div>
                    <button class="mt-1 w-full py-0.5 bg-gray-50 text-green-600 text-[10px] font-bold rounded hover:bg-green-500 hover:text-white transition-colors">
                        + เพิ่ม
                    </button>
                `;
                grid.appendChild(el);
            });
        }

        function filterFoods(cat) {
            renderKitchen(cat);
        }

        function addToPlate(food) {
            state.plate.push(food);
            renderPlate();
            updateStatsUI();
        }

        function removeFromPlate(index) {
            state.plate.splice(index, 1);
            renderPlate();
            updateStatsUI();
        }

        function clearPlate() {
            state.plate = [];
            renderPlate();
            updateStatsUI();
        }

        function renderPlate() {
            const list = document.getElementById('plate-list');
            
            if (state.plate.length === 0) {
                list.innerHTML = `<div class="text-center text-gray-400 text-xs mt-8 flex flex-col items-center gap-1">
                    <span class="text-xl opacity-50">🍽️</span>
                    <span>จานว่างเปล่า...<br>เลือกอาหารจากครัวได้เลย!</span>
                </div>`;
                return;
            }

            list.innerHTML = "";
            state.plate.forEach((food, idx) => {
                const el = document.createElement('div');
                el.className = "flex items-center justify-between bg-white p-1.5 rounded-lg border border-gray-100 shadow-sm animate-pop-in";
                el.innerHTML = `
                    <div class="flex items-center gap-2 overflow-hidden">
                        <span class="text-lg flex-shrink-0">${food.icon}</span>
                        <div class="min-w-0">
                            <div class="text-xs font-bold text-gray-700 truncate">${food.name}</div>
                            <div class="text-[9px] text-gray-400">P:${food.p} C:${food.c} F:${food.f}</div>
                        </div>
                    </div>
                    <button onclick="removeFromPlate(${idx})" class="w-5 h-5 rounded-full bg-red-50 text-red-500 flex-shrink-0 flex items-center justify-center hover:bg-red-500 hover:text-white transition-all text-xs">✕</button>
                `;
                list.appendChild(el);
            });
        }

        function getTotals() {
            return state.plate.reduce((acc, item) => {
                acc.p += item.p;
                acc.c += item.c;
                acc.f += item.f;
                return acc;
            }, { p: 0, c: 0, f: 0 });
        }

        function updateStatsUI() {
            const totals = getTotals();
            const targets = state.currentOrder;

            // Helper to set bar styles
            const updateBar = (type, current, target) => {
                const pct = Math.min((current / target) * 100, 100);
                const elBar = document.getElementById(`bar-${type}`);
                const elText = document.getElementById(`current-${type}`);
                
                elBar.style.width = `${pct}%`;
                elText.innerText = current;

                // Color Logic based on proximity
                const ratio = current / target;
                if (ratio > 1.2) {
                    elBar.classList.remove('bg-red-500', 'bg-amber-500', 'bg-yellow-500', 'bg-green-500');
                    elBar.classList.add('bg-red-600'); // Way too much
                } else if (ratio >= 0.8 && ratio <= 1.2) {
                    elBar.classList.remove('bg-red-500', 'bg-amber-500', 'bg-yellow-500', 'bg-red-600');
                    elBar.classList.add('bg-green-500'); // Good
                } else {
                    // Default colors
                     if(type === 'p') elBar.className = "h-1.5 rounded-full transition-all duration-500 bg-red-500";
                     if(type === 'c') elBar.className = "h-1.5 rounded-full transition-all duration-500 bg-amber-500";
                     if(type === 'f') elBar.className = "h-1.5 rounded-full transition-all duration-500 bg-yellow-500";
                }
            };

            updateBar('p', totals.p, targets.p);
            updateBar('c', totals.c, targets.c);
            updateBar('f', totals.f, targets.f);
        }

        function checkOrder() {
            if (state.plate.length === 0) {
                alert("กรุณาเลือกอาหารใส่จานก่อนส่ง!");
                return;
            }
            
            stopTimer(); // Stop timer when checking

            const totals = getTotals();
            const targets = state.currentOrder;
            const tolerance = DIFFICULTY_CONFIG[state.difficulty].tolerance;

            // Calculate percentage difference for each
            const diffP = Math.abs((totals.p - targets.p) / targets.p);
            const diffC = Math.abs((totals.c - targets.c) / targets.c);
            const diffF = Math.abs((totals.f - targets.f) / targets.f);

            // Scoring Logic
            const isPass = diffP <= tolerance && diffC <= tolerance && diffF <= tolerance;
            const isClose = !isPass && (diffP <= tolerance*1.5 && diffC <= tolerance*1.5 && diffF <= tolerance*1.5);
            
            let scoreEarned = 0;
            let title = "";
            let message = "";
            let icon = "";

            if (isPass) {
                // Perfect/Good
                const totalDiff = diffP + diffC + diffF;
                scoreEarned = Math.max(100 - Math.floor(totalDiff * 100), 50);
                if (state.difficulty === 'hard') scoreEarned *= 2;
                if (state.difficulty === 'medium') scoreEarned *= 1.5;
                
                scoreEarned = Math.floor(scoreEarned);
                
                title = "ยอดเยี่ยม! (Excellent)";
                message = "คุณจัดจานได้ตรงตามความต้องการของลูกค้าเป๊ะๆ";
                icon = "🏆";
            } else if (isClose) {
                // Almost
                scoreEarned = 20;
                title = "เกือบได้แล้ว (Almost)";
                message = "สารอาหารคลาดเคลื่อนไปนิดหน่อย แต่ลูกค้ายอมรับได้";
                icon = "🙂";
            } else {
                // Fail
                scoreEarned = 5;
                title = "ยังไม่ผ่าน (Try Again)";
                message = "สารอาหารไม่ตรงตามเป้าหมาย ลองใหม่อีกครั้งนะ";
                icon = "😞";
            }

            showModal(title, message, icon, scoreEarned, isPass || isClose);
        }

        function showModal(title, message, icon, scoreEarned, isSuccess) {
            state.score += scoreEarned;
            document.getElementById('hud-score').innerText = state.score;

            // Show Modal
            const modal = document.getElementById('modal-overlay');
            document.getElementById('modal-title').innerText = title;
            document.getElementById('modal-message').innerText = message;
            document.getElementById('modal-icon').innerText = icon;
            document.getElementById('modal-round-score').innerText = `+${scoreEarned}`;
            document.getElementById('modal-total-score').innerText = state.score;
            
            // Adjust modal color based on result
            const titleEl = document.getElementById('modal-title');
            if (icon === "🏆") titleEl.className = "text-2xl font-bold text-center text-green-600 mb-2";
            else if (icon === "🙂") titleEl.className = "text-2xl font-bold text-center text-yellow-600 mb-2";
            else titleEl.className = "text-2xl font-bold text-center text-red-600 mb-2";

            modal.classList.remove('hidden');
        }

        function nextOrder() {
            document.getElementById('modal-overlay').classList.add('hidden');
            state.orderCount++;
            generateNewOrder();
        }

        function toggleHelp() {
            const modal = document.getElementById('help-modal');
            modal.classList.toggle('hidden');
        }

    </script>
</body>
</html>
