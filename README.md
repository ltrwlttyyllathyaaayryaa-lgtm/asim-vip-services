# ASIM-
ASIM
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VORTEX ELITE | THE BLACK ERA</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&family=Orbitron:wght@900&display=swap" rel="stylesheet">
    <style>
        :root { --primary: #ff0000; --bg: #000000; --card: #080808; }
        body { font-family: 'Cairo', sans-serif; background: var(--bg); color: #fff; overflow-x: hidden; scroll-behavior: smooth; }
        .orbitron { font-family: 'Orbitron', sans-serif; }
        .neon-red { text-shadow: 0 0 10px var(--primary), 0 0 25px var(--primary); }
        .glass { background: rgba(8, 8, 8, 0.98); backdrop-filter: blur(20px); border: 1px solid rgba(255,0,0,0.1); }
        .btn-elite { background: linear-gradient(45deg, #700, #f00); clip-path: polygon(10% 0, 100% 0, 90% 100%, 0 100%); transition: 0.3s; cursor: pointer; border: none; }
        .btn-elite:hover { transform: scale(1.05) skewX(-3deg); box-shadow: 0 0 40px var(--primary); }
        .category-card { transition: 0.4s; border: 1px solid rgba(255,255,255,0.03); cursor: pointer; }
        .category-card:hover { border-color: var(--primary); transform: translateY(-10px); background: rgba(255,0,0,0.03); }
        .hidden-panel { display: none; }
        input, select, textarea { background: #0a0a0a !important; border: 1px solid #222 !important; color: white !important; padding: 12px; outline: none; border-radius: 8px; }
        @keyframes marquee { 0% { transform: translateX(100%); } 100% { transform: translateX(-100%); } }
        .animate-marquee { display: inline-block; animation: marquee 35s linear infinite; }
        .ai-bubble { background: rgba(255,0,0,0.08); border-right: 3px solid #f00; padding: 12px; border-radius: 0 15px 15px 15px; margin-bottom: 10px; font-size: 11px; }
        .radar-sweep { width: 100%; height: 100%; background: conic-gradient(from 0deg, rgba(255,0,0,0.1) 0%, transparent 30%); border-radius: 50%; animation: rotate 4s linear infinite; }
        @keyframes rotate { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
    </style>
</head>
<body>

    <!-- شاشة الحظر النهائية -->
    <div id="banScreen" class="fixed inset-0 z-[1000] bg-black flex flex-col items-center justify-center hidden animate__animated animate__fadeIn">
        <div class="text-red-600 text-9xl mb-8 orbitron font-black animate-pulse">X</div>
        <h1 class="orbitron text-4xl text-white font-black mb-4">ACCESS TERMINATED</h1>
        <p class="text-gray-500 font-bold text-sm uppercase tracking-[0.4em] mb-10 text-center">لقد تم طردك من النظام لمخالفة البروتوكولات الأمنية</p>
        <div class="bg-red-900/10 border border-red-600 p-6 rounded-xl text-center max-w-md">
            <p class="text-[10px] text-red-500 font-mono italic">IP_STATUS: BLACKLISTED | ACTION: PERMANENT BAN</p>
        </div>
    </div>

    <!-- Top News Feed -->
    <div class="fixed top-0 w-full z-[70] bg-black border-b border-red-900/30 py-1 overflow-hidden">
        <div class="animate-marquee whitespace-nowrap text-[9px] font-bold orbitron text-red-600 italic">
            • VORTEX ELITE INFINITY ONLINE • RADAR SCANNING BLOCKCHAIN... • 500 USDT EXCHANGED • NEW SHADOW_SCRIPT DEPLOYED • SYSTEM STATUS: STABLE •
        </div>
    </div>

    <!-- Navigation -->
    <nav class="fixed top-8 w-full z-50 px-8 flex justify-between items-center">
        <button onclick="accessAdmin()" class="glass p-3 rounded-full hover:bg-red-900/30 transition shadow-xl border border-red-600/10">
            <img src="https://cdn-icons-png.flaticon.com/512/3064/3064155.png" class="w-4 h-4 invert">
        </button>
        <div class="text-3xl md:text-4xl font-black orbitron italic neon-red tracking-tighter">VORTEX <span class="text-white">ELITE</span></div>
        <div class="flex items-center gap-6">
            <div class="text-left hidden md:block leading-tight">
                <span class="text-[8px] text-gray-500 font-bold uppercase tracking-widest leading-none">Shadow Balance</span>
                <p id="balanceView" class="text-xl font-black text-green-500 leading-none">0.00</p>
            </div>
            <button onclick="openModal('depositModal')" class="btn-elite px-8 py-3 text-[10px] font-black uppercase italic text-white">Deposit</button>
        </div>
    </nav>

    <!-- UI: USER INTERFACE -->
    <main id="userUI" class="pt-40 pb-24 px-6 container mx-auto">
        
        <!-- Welcome & Gift -->
        <div class="flex flex-col md:flex-row justify-between items-center gap-6 mb-16">
            <div class="text-right">
                <h2 class="text-5xl font-black italic orbitron mb-2 uppercase">COMMAND <span class="text-red-700">THE VOID</span></h2>
                <p class="text-[10px] text-gray-500 tracking-[0.5em] uppercase italic">الجيل القادم للسيطرة والحلول الرقمية</p>
            </div>
            <div onclick="dailyGift()" class="glass p-5 rounded-[2rem] flex items-center gap-4 cursor-pointer hover:bg-red-900/20 transition animate-pulse border border-red-600/20">
                <span class="text-3xl">🎁</span>
                <div><p class="text-[10px] font-bold">Daily Reward</p><p class="text-[8px] text-red-500 uppercase">Claim 1.00 EGP</p></div>
            </div>
        </div>

        <!-- Radar & Vault (Loot Box) -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-20">
            <div class="glass p-10 rounded-[3.5rem] flex items-center gap-10 relative overflow-hidden">
                <div class="w-32 h-32 relative flex-shrink-0 flex items-center justify-center">
                    <div class="absolute inset-0 border border-red-900/20 rounded-full"></div>
                    <div class="radar-sweep absolute"></div>
                    <div class="w-2 h-2 bg-red-600 rounded-full animate-ping"></div>
                </div>
                <div class="flex-1">
                    <h3 class="orbitron text-red-600 font-black italic">LIVE RADAR</h3>
                    <p id="radarLog" class="text-[9px] text-gray-400 font-mono mt-2 uppercase tracking-widest">> INITIALIZING SECTOR SCAN...</p>
                </div>
            </div>
            <div id="vaultSection" class="hidden glass p-10 rounded-[3.5rem] border-2 border-yellow-600/30 text-center animate__animated animate__zoomIn">
                <h4 class="orbitron text-yellow-500 font-black text-xs mb-4">THE GOLDEN VAULT UNLOCKED</h4>
                <div id="vaultChest" onclick="openVault()" class="text-6xl cursor-pointer hover:scale-110 transition mb-4">🎁</div>
                <button onclick="openVault()" class="bg-yellow-600 text-black px-8 py-2 rounded-full font-black text-[10px] uppercase italic">Unlock Shadow Prize</button>
            </div>
        </div>

        <!-- Operations Hub (Invoices) -->
        <div onclick="toggleInvoices()" class="glass p-10 rounded-[3.5rem] mb-20 flex items-center justify-between cursor-pointer hover:bg-red-950/10 transition border-r-8 border-red-700 shadow-2xl">
            <div>
                <p class="text-[10px] text-gray-500 font-bold uppercase tracking-widest italic">Operations Tracker</p>
                <h2 class="text-3xl font-black italic">فواتيري والبيانات المسلمة</h2>
            </div>
            <div class="text-4xl">📄</div>
        </div>
        <div id="invoiceSection" class="hidden-panel mb-24">
            <div id="invoiceList" class="grid grid-cols-1 md:grid-cols-2 gap-6"></div>
        </div>

        <!-- Category Grid -->
        <div class="space-y-24">
            <!-- 1. Bridge -->
            <section id="bridge">
                <h3 class="text-2xl font-black orbitron italic text-yellow-600 mb-8 border-r-4 border-yellow-600 pr-4 uppercase">Vortex Bridge | الصرافة</h3>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div onclick="openOrder('Bridge')" class="category-card glass p-8 rounded-[2.5rem] border-b-4 border-blue-500 flex items-center gap-4">
                        <img src="https://cdn-icons-png.flaticon.com/512/5968/5968331.png" class="w-10 invert">
                        <div><h4 class="font-bold text-sm">Payeer Recharge</h4><p class="text-[9px] text-gray-500">شحن بايير بالدولار</p></div>
                    </div>
                    <div onclick="openOrder('Bridge')" class="category-card glass p-8 rounded-[2.5rem] border-b-4 border-yellow-600 flex items-center gap-4">
                        <img src="https://cdn-icons-png.flaticon.com/512/11504/11504149.png" class="w-10">
                        <div><h4 class="font-bold text-sm">USDT / Binance</h4><p class="text-[9px] text-gray-500">بيع وشراء عملات رقمية</p></div>
                    </div>
                    <div onclick="openOrder('Bridge')" class="category-card glass p-8 rounded-[2.5rem] border-b-4 border-cyan-500 flex items-center gap-4">
                        <img src="https://cdn-icons-png.flaticon.com/512/174/174861.png" class="w-10">
                        <div><h4 class="font-bold text-sm">PayPal VCC</h4><p class="text-[9px] text-gray-500">تفعيل باي بال بالكامل</p></div>
                    </div>
                </div>
            </section>

            <!-- 2. SMM -->
            <section id="smm">
                <h3 class="text-2xl font-black orbitron italic text-red-600 mb-8 border-r-4 border-red-600 pr-4 uppercase">Social Domination | الرشق</h3>
                <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                    <div onclick="openOrder('Instagram')" class="category-card glass p-8 rounded-[2rem] text-center">
                        <img src="https://cdn-icons-png.flaticon.com/512/2111/2111463.png" class="w-10 mx-auto mb-4 grayscale">
                        <h4 class="font-bold orbitron text-xs">INSTA VIP</h4>
                    </div>
                    <div onclick="openOrder('TikTok')" class="category-card glass p-8 rounded-[2rem] text-center">
                        <img src="https://cdn-icons-png.flaticon.com/512/3046/3046121.png" class="w-10 mx-auto mb-4 grayscale">
                        <h4 class="font-bold orbitron text-xs">TIKTOK PRO</h4>
                    </div>
                </div>
            </section>

            <!-- 3. Accounts Market -->
            <section id="market">
                <h3 class="text-2xl font-black orbitron italic text-green-600 mb-8 border-r-4 border-green-600 pr-4 uppercase">Accounts & Channels | السوق</h3>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div onclick="openOrder('Market')" class="category-card glass p-8 rounded-[2.5rem] border-t-4 border-red-600">
                        <h4 class="font-black text-sm uppercase mb-2">Netflix 4K Screen</h4>
                        <p class="text-[10px] text-gray-500">شاشة خاصة شهر كامل</p>
                        <p class="text-red-500 font-bold mt-4">150 EGP</p>
                    </div>
                    <div onclick="openOrder('Market')" class="category-card glass p-8 rounded-[2.5rem] border-t-4 border-blue-400">
                        <h4 class="font-black text-sm uppercase mb-2">Telegram Channel 10k</h4>
                        <p class="text-[10px] text-gray-500">قناة تليجرام جاهزة نشطة</p>
                        <p class="text-blue-400 font-bold mt-4">1,400 EGP</p>
                    </div>
                </div>
            </section>

            <!-- 4. Scripts & Library -->
            <section id="scripts">
                <h3 class="text-2xl font-black orbitron italic text-cyan-500 mb-8 border-r-4 border-cyan-500 pr-4 uppercase">Shadow Scripts | الأدوات</h3>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div onclick="openOrder('Scripts')" class="category-card glass p-8 rounded-[2.5rem] border-l-4 border-cyan-500">
                        <h4 class="font-black text-sm mb-2 italic">Mass DM Automation</h4>
                        <p class="text-[10px] text-gray-500 italic">سكربت إرسال رسائل تلقائية للعملاء</p>
                        <p class="text-cyan-500 font-bold mt-4">550 EGP</p>
                    </div>
                </div>
            </section>
        </div>

        <!-- Proof of Power -->
        <section class="mt-40 mb-20 text-center">
            <h3 class="text-3xl font-black orbitron italic mb-16 uppercase tracking-[0.4em] neon-red">Proof of Power</h3>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">
                <div class="glass p-8 rounded-[2.5rem] border-b-4 border-green-600">
                    <p class="text-xs italic text-gray-400">"شحن الـ USDT والبيانات المسلمة في ثواني. أفضل خدمة مالية جربتها."</p>
                    <p class="text-[9px] font-black mt-4 text-green-500 uppercase">@BLOCKCHAIN_V8</p>
                </div>
                <div class="glass p-8 rounded-[2.5rem] border-b-4 border-red-600">
                    <p class="text-xs italic text-gray-400">"تم استرجاع حسابي وتأمينه بالدرع الرقمي. فورتكس هم الأقوى."</p>
                    <p class="text-[9px] font-black mt-4 text-red-500 uppercase">@CELEBRITY_77</p>
                </div>
            </div>
            <!-- Fake Form -->
            <div class="max-w-xl mx-auto glass p-8 rounded-[2.5rem]">
                <h4 class="text-[10px] font-bold text-gray-500 uppercase mb-4 italic">هل جربت خدماتنا؟ اترك بصمتك</h4>
                <div class="space-y-4">
                    <input type="text" id="fakeUser" placeholder="Username" class="w-full text-xs">
                    <textarea id="fakeMsg" placeholder="Your review..." class="w-full h-20 text-xs"></textarea>
                    <button onclick="submitFakeReview()" class="w-full py-3 bg-red-700 rounded-xl font-black italic uppercase text-[10px]">Send for Security Check</button>
                    <p id="fakeSuccess" class="hidden text-green-500 font-bold italic text-[9px] mt-4 animate__animated animate__fadeIn">Your review is under security review.</p>
                </div>
            </div>
        </section>
    </main>

    <!-- ADMIN PANEL (The Sovereign) -->
    <main id="adminUI" class="hidden-panel pt-40 pb-24 px-8 container mx-auto animate__animated animate__fadeIn">
        <div class="flex justify-between items-center mb-12">
            <h2 class="text-4xl font-black orbitron italic text-red-600 underline italic tracking-tighter">ELITE_COMMAND_NODE</h2>
            <button onclick="logoutAdmin()" class="bg-gray-800 px-6 py-2 rounded text-[10px] font-bold uppercase italic">Logoff</button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
            <!-- Node Settings -->
            <div class="glass p-8 rounded-3xl h-fit border border-blue-600/30">
                <h3 class="font-black italic mb-6 text-blue-500 uppercase text-xs">Access Settings</h3>
                <label class="text-[10px] text-gray-500 block mb-2 font-bold italic uppercase">Vodafone Cash Gateway:</label>
                <input type="text" id="adminNum" value="01207952269" class="w-full text-xs mb-6">
                <button onclick="updateSettings()" class="w-full py-3 bg-blue-600 rounded font-black text-[10px] uppercase italic mb-8">Update Payment Node</button>
                
                <h3 class="font-black italic mb-4 text-red-600 uppercase text-xs">User Control & Blacklist</h3>
                <div id="adminUserList" class="space-y-3">
                    <!-- User list for ban logic -->
                    <div class="flex justify-between items-center bg-white/5 p-3 rounded-xl border border-white/5">
                        <span class="text-[10px]">Client #7721</span>
                        <button onclick="terminateUser('7721')" class="bg-red-600 px-3 py-1 text-[8px] font-bold rounded">TERMINATE</button>
                    </div>
                </div>
            </div>

            <!-- Global Tasks -->
            <div class="lg:col-span-2 space-y-8">
                <div class="glass p-8 rounded-3xl border border-red-600/30">
                    <h3 class="font-black italic mb-6 text-red-600 uppercase text-xs italic tracking-widest">Execution Queue (طلبات)</h3>
                    <div id="adminOrders" class="space-y-4"></div>
                </div>
                <div class="glass p-8 rounded-3xl border border-green-600/30">
                    <h3 class="font-black italic mb-6 text-green-500 uppercase text-xs italic tracking-widest">Deposit Verifications (شحن)</h3>
                    <div id="adminDeposits" class="space-y-4"></div>
                </div>
            </div>
        </div>
    </main>

    <!-- Warm GPT Floating UI -->
    <div class="fixed bottom-6 left-6 z-[100]">
        <div id="warmGPT" class="hidden glass w-80 h-[450px] mb-4 rounded-[2.5rem] flex flex-col overflow-hidden border border-red-900/40 shadow-2xl">
            <div class="bg-red-950/40 p-4 border-b border-red-900/50 flex justify-between items-center">
                <span class="orbitron text-[10px] font-black text-red-500 tracking-widest italic">WARM GPT v7.0</span>
                <button onclick="toggleGPT()">✕</button>
            </div>
            <div id="chatBox" class="flex-1 p-4 overflow-y-auto custom-scrollbar flex flex-col space-y-3">
                <div class="ai-bubble">مرحباً بك في Dominator X. أنا <b>Warm GPT</b>. النظام الآن يدعم الصرافة وشحن بايير والـ USDT. كيف ننمي ثروتك الرقمية اليوم؟</div>
            </div>
            <div class="p-4 bg-black/50 border-t border-red-900/20">
                <input type="text" id="gptInput" onkeypress="handleGPT(event)" placeholder="اسألني أي شيء..." class="w-full bg-transparent border-none text-[12px] italic">
            </div>
        </div>
        <button onclick="toggleGPT()" class="bg-red-700 w-16 h-16 rounded-2xl flex items-center justify-center animate-pulse border border-red-500 shadow-2xl">
            <img src="https://cdn-icons-png.flaticon.com/512/4712/4712035.png" class="w-8 h-8 invert">
        </button>
    </div>

    <!-- Modals (Order, Deposit) -->
    <div id="orderModal" class="fixed inset-0 z-[100] hidden flex justify-center items-center bg-black/98 p-4">
        <div class="glass w-full max-w-md p-10 border-t-8 border-red-600 animate__animated animate__slideInDown">
            <h2 id="orderTitle" class="text-3xl font-black orbitron italic text-red-600 mb-8 uppercase italic tracking-tighter">Init_Mission</h2>
            <div class="space-y-6">
                <select id="serviceSelect" onchange="updatePrice()" class="w-full text-sm font-bold italic"></select>
                <input type="number" id="qty" value="1" min="1" oninput="updatePrice()" class="w-full" placeholder="Quantity">
                <div class="p-6 bg-red-950/10 border border-red-900/30 flex justify-between items-center">
                    <span class="text-xs font-bold text-gray-500 uppercase italic">Cost:</span>
                    <span id="priceDisplay" class="text-3xl font-black orbitron text-red-600 italic leading-none">0.00</span>
                </div>
                <input type="text" id="target" placeholder="Link / Wallet / Account" class="w-full">
                <button onclick="confirmOrder()" class="w-full py-5 btn-elite text-lg font-black uppercase italic">Execute Action</button>
            </div>
            <button onclick="closeModal('orderModal')" class="w-full mt-6 text-[10px] text-gray-700 uppercase tracking-widest">Abort</button>
        </div>
    </div>

    <div id="depositModal" class="fixed inset-0 z-[100] hidden flex justify-center items-center bg-black/98 p-4">
        <div class="glass w-full max-w-md p-10 border-t-8 border-green-600">
            <h2 class="text-3xl font-black orbitron italic text-green-600 mb-8 uppercase tracking-widest italic">Deposit Node</h2>
            <div class="space-y-6 text-center">
                <div class="bg-green-950/20 p-6 border border-green-900/30">
                    <p class="text-[10px] text-gray-400 mb-1 uppercase font-bold italic">Pay to Vodafone Cash:</p>
                    <p id="displayPayNum" class="text-3xl font-black orbitron tracking-widest text-white italic">01207952269</p>
                </div>
                <input type="number" id="depAmt" placeholder="Amount (EGP)" class="w-full">
                <div class="border border-dashed border-gray-800 p-4 text-[10px] text-gray-500 uppercase">
                    ارفع سكرين شوت هنا
                    <input type="file" class="mt-4">
                </div>
                <button onclick="requestDeposit()" class="w-full py-5 bg-green-600 font-black italic uppercase text-lg italic shadow-2xl">Send for Verification</button>
            </div>
            <button onclick="closeModal('depositModal')" class="w-full mt-6 text-[10px] text-gray-600 uppercase">Cancel</button>
        </div>
    </div>

    <script>
        // --- DATA & STATE ---
        let balance = 0; let totalSpent = 0; let paymentNum = "01207952269";
        let orders = []; let deposits = [];

        const services = {
            'Instagram': [{n: 'Elite VIP Followers', p: 150}, {n: 'Verified Likes', p: 90}],
            'TikTok': [{n: 'Viral Growth Boost', p: 250}],
            'Bridge': [{n: 'USDT / Binance (1$)', p: 58, d: true}, {n: 'Payeer (1$)', p: 60, d: true}, {n: 'PayPal VCC', p: 850, d: true}],
            'Market': [{n: 'Netflix 4K Screen', p: 150, d: true}, {n: 'TikTok 50k Acc', p: 3500, d: true}],
            'Scripts': [{n: 'Mass DM Script', p: 550, d: true}, {n: 'Account Scraper Pro', p: 400, d: true}],
            'Gaming': [{n: '60 UC PUBG', p: 90, f: true}],
            'Numbers': [{n: 'WhatsApp OTP Number', p: 130, d: true}]
        };

        // --- CORE UI ---
        function openModal(id) { document.getElementById(id).classList.remove('hidden'); }
        function closeModal(id) { document.getElementById(id).classList.add('hidden'); }
        function toggleGPT() { document.getElementById('warmGPT').classList.toggle('hidden'); }
        function toggleInvoices() { document.getElementById('invoiceSection').classList.toggle('hidden-panel'); renderInvoices(); }

        // --- BAN PROTOCOL ---
        function checkBanStatus() {
            if(localStorage.getItem('vortex_terminated') === 'true') {
                document.getElementById('userUI').style.display = 'none';
                document.getElementById('adminUI').style.display = 'none';
                document.getElementById('banScreen').classList.remove('hidden');
                document.body.style.overflow = 'hidden';
            }
        }
        checkBanStatus();

        function terminateUser(id) {
            if(confirm(`هل أنت متأكد من طرد العميل #${id} نهائياً؟`)) {
                localStorage.setItem('vortex_terminated', 'true');
                alert("تم تفعيل بروتوكول الطرد.");
            }
        }

        // --- ORDERING ---
        let curPlat = '';
        function openOrder(plat) {
            curPlat = plat;
            document.getElementById('orderTitle').innerText = plat + " Access";
            const sel = document.getElementById('serviceSelect'); sel.innerHTML = '';
            services[plat].forEach((s, i) => {
                let opt = document.createElement('option'); opt.value = i;
                opt.innerText = s.n + (s.f ? "" : " / 1000"); sel.appendChild(opt);
            });
            document.getElementById('qty').style.display = services[plat][0].f ? 'none' : 'block';
            updatePrice(); openModal('orderModal');
        }

        function updatePrice() {
            const idx = document.getElementById('serviceSelect').value;
            const s = services[curPlat][idx]; const q = document.getElementById('qty').value;
            let total = s.f ? s.p : (s.p * q);
            document.getElementById('finalPrice').innerText = total.toFixed(2);
        }

        function confirmOrder() {
            const cost = parseFloat(document.getElementById('finalPrice').innerText);
            if(balance < cost) { alert("Insufficient Credits."); return; }
            balance -= cost; totalSpent += cost;
            const idx = document.getElementById('serviceSelect').value;
            orders.push({
                id: Math.floor(Math.random()*900000)+100000, service: services[curPlat][idx].n, 
                plat: curPlat, target: document.getElementById('target').value,
                cost: cost, isData: services[curPlat][idx].d || false, status: 'Processing', delivery: ''
            });
            updateUI(); alert("Operation Injected. Check Invoices."); closeModal('orderModal');
        }

        // --- DEPOSITS & VAULT ---
        function requestDeposit() {
            const amt = parseFloat(document.getElementById('depAmt').value);
            if(!amt || amt < 10) return;
            deposits.push({amount: amt}); alert("Sent to Command Node."); closeModal('depositModal');
        }

        function approveDep(idx) {
            const amt = deposits[idx].amount; balance += amt; deposits.splice(idx, 1);
            if(amt >= 200) { document.getElementById('vaultSection').classList.remove('hidden'); }
            updateUI(); renderAdmin();
        }

        function openVault() {
            document.getElementById('vaultChest').innerText = "🔥";
            setTimeout(() => {
                const prizes = ["10.00 EGP", "5.00 EGP", "Shadow Discount", "1.00 EGP"];
                const p = prizes[Math.floor(Math.random()*prizes.length)];
                if(p.includes("EGP")) balance += parseFloat(p);
                alert("EMPIRE GIFT UNLOCKED: " + p); document.getElementById('vaultSection').classList.add('hidden');
                document.getElementById('vaultChest').innerText = "🎁"; updateUI();
            }, 800);
        }

        // --- ADMIN SYSTEMS ---
        function accessAdmin() {
            if(prompt("ROOT_KEY:") === "01208741192") {
                document.getElementById('userUI').style.display = 'none';
                document.getElementById('adminUI').classList.remove('hidden-panel'); renderAdmin();
            }
        }
        function logoutAdmin() { document.getElementById('adminUI').classList.add('hidden-panel'); document.getElementById('userUI').style.display = 'block'; }
        
        function updateSettings() {
            paymentNum = document.getElementById('adminNum').value;
            document.getElementById('displayPayNum').innerText = paymentNum; alert("Updated.");
        }

        function renderAdmin() {
            const ordDiv = document.getElementById('adminOrders'); ordDiv.innerHTML = '';
            orders.filter(o => o.status !== 'Completed').forEach(o => {
                ordDiv.innerHTML += `
                    <div class="glass p-6 rounded-xl border border-white/5">
                        <p class="font-bold text-xs uppercase text-red-600">${o.service}</p>
                        <p class="text-[10px] text-gray-500 mb-4">Target: ${o.target}</p>
                        ${o.isData ? `<textarea id="input_${o.id}" placeholder="أدخل بيانات التسليم..." class="w-full text-[10px] h-16 mb-2"></textarea>` : ''}
                        <button onclick="completeOrder(${o.id})" class="w-full py-2 bg-red-600 rounded text-[9px] font-bold uppercase italic">Deliver</button>
                    </div>
                `;
            });
            const depDiv = document.getElementById('adminDeposits'); depDiv.innerHTML = '';
            deposits.forEach((d, i) => {
                depDiv.innerHTML += `<div class="flex justify-between items-center bg-white/5 p-4 rounded-xl">
                    <span class="text-green-500 font-bold">${d.amount} EGP</span>
                    <button onclick="approveDep(${i})" class="bg-green-600 px-4 py-1 text-[10px] rounded uppercase font-bold italic">Approve</button>
                </div>`;
            });
        }

        function completeOrder(id) {
            const o = orders.find(x => x.id === id);
            if(o.isData) o.delivery = document.getElementById(`input_${id}`).value;
            o.status = 'Completed'; renderAdmin(); alert("Task Finished.");
        }

        function updateUI() {
            document.getElementById('balanceView').innerText = balance.toFixed(2) + " EGP";
        }

        function dailyGift() {
            const l = localStorage.getItem('vGift');
            if(l && new Date().getTime() - l < 86400000) return alert("Come back in 24 hours.");
            balance += 1; localStorage.setItem('vGift', new Date().getTime());
            updateUI(); alert("1 EGP Added to Shadow Wallet.");
        }

        function renderInvoices() {
            const l = document.getElementById('invoiceList'); l.innerHTML = '';
            orders.forEach(o => {
                l.innerHTML += `<div class="glass p-8 rounded-[2rem] border-r-4 ${o.status==='Completed'?'border-green-600':'border-yellow-600 animate-pulse'}">
                    <p class="text-[9px] text-gray-500 italic uppercase">Trace #${o.id}</p>
                    <h4 class="font-bold text-xs uppercase italic">${o.service}</h4>
                    ${o.delivery?`<div class="mt-4 p-4 bg-red-950/20 text-[10px] font-mono border border-red-900/50 text-red-500">ENCRYPTED DATA: ${o.delivery}</div>`:''}
                </div>`;
            });
        }

        function handleGPT(e) {
            if(e.key === 'Enter') {
                const v = e.target.value; e.target.value = '';
                const m = document.getElementById('chatBox');
                m.innerHTML += `<div class="user-bubble">${v}</div>`;
                setTimeout(() => {
                    let r = "بصفتي Warm GPT، أؤكد لك أن جميع أقسام Vortex الـ 11 تعمل بكامل طاقتها. نحن نسيطر على الصرافة المالية والخدمات الرقمية.";
                    if(v.includes("رقم")) r = "رقم الدفع الحالي هو: " + paymentNum;
                    if(v.includes("بايير") || v.includes("payeer")) r = "خدمة شحن بايير متوفرة؛ حول المبلغ لـ " + paymentNum + " وسنشحن حسابك في أقل من ساعة.";
                    if(v.includes("crypto") || v.includes("usdt")) r = "نبيع ونشتري USDT بأسعار السوق اليومية، اطلب من قسم Vortex Bridge وسيسلمك النظام العملة فوراً.";
                    m.innerHTML += `<div class="ai-bubble">${r}</div>`; m.scrollTop = m.scrollHeight;
                }, 1000);
            }
        }

        function submitFakeReview() {
            document.getElementById('fakeSuccess').classList.remove('hidden');
            document.getElementById('fakeUser').value = ''; document.getElementById('fakeMsg').value = '';
            setTimeout(() => document.getElementById('fakeSuccess').classList.add('hidden'), 5000);
        }

        setInterval(() => {
            const logs = ["> SCANNING SECTOR 7...", "> INJECTING DATA CLUSTERS...", "> ENCRYPTING GATEWAY...", "> ACCESS_LEVEL: ELITE"];
            document.getElementById('radarLog').innerText = logs[Math.floor(Math.random()*logs.length)];
        }, 3000);
    </script>
</body>
</html>
