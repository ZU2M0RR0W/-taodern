<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TaoDern - ระบบจัดการร้านกาแฟ</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Sarabun -->
    <link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body { font-family: 'Sarabun', sans-serif; background-color: #f3f4f6; margin: 0; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body class="bg-stone-100 flex justify-center items-center h-screen overflow-hidden">

    <!-- Application Container -->
    <div id="app" class="h-screen w-full bg-stone-100 flex flex-col max-w-md mx-auto relative overflow-hidden shadow-2xl">
        
        <!-- Header -->
        <header class="bg-white px-4 py-3 flex justify-between items-center shadow-sm z-20 border-b border-amber-100">
            <div>
                <h1 class="font-bold text-xl text-[#8C520E]">TaoDern</h1>
                <p class="text-xs text-stone-400">จัดการร้านกาแฟง่ายๆ</p>
            </div>
            <div class="w-10 h-10 bg-[#FDF6E2] rounded-full flex items-center justify-center text-[#8C520E] font-bold border border-amber-200">
                TD
            </div>
        </header>

        <!-- Main Content Area -->
        <main id="main-content" class="flex-1 overflow-hidden relative">
            <!-- Dynamic Tab Content Rendered via JS -->
        </main>

        <!-- Bottom Navigation -->
        <nav class="bg-white border-t border-amber-100 flex justify-around items-center pt-2 absolute bottom-0 w-full z-30 pb-4 shadow-lg">
            <button onclick="switchTab('order')" id="nav-order" class="flex flex-col items-center p-2 min-w-[70px] transition-colors text-[#B36814] font-bold">
                <i data-lucide="coffee" class="w-6 h-6 mb-1"></i>
                <span class="text-[10px]">รับออเดอร์</span>
            </button>
            <button onclick="switchTab('queue')" id="nav-queue" class="flex flex-col items-center p-2 min-w-[70px] relative transition-colors text-stone-400 font-normal">
                <div class="relative">
                    <i data-lucide="list-ordered" class="w-6 h-6 mb-1"></i>
                    <span id="queue-badge" class="hidden absolute -top-1 -right-2 bg-rose-500 text-white text-[10px] w-4 h-4 flex items-center justify-center rounded-full font-bold">0</span>
                </div>
                <span class="text-[10px]">จัดการคิว</span>
            </button>
            <button onclick="switchTab('dashboard')" id="nav-dashboard" class="flex flex-col items-center p-2 min-w-[70px] transition-colors text-stone-400 font-normal">
                <i data-lucide="layout-dashboard" class="w-6 h-6 mb-1"></i>
                <span class="text-[10px]">ยอดขาย</span>
            </button>
        </nav>

        <!-- Cart Floating Button -->
        <div id="cart-floating-container" class="hidden fixed bottom-20 left-4 right-4 z-20">
            <button onclick="toggleCartModal(true)" class="w-full bg-[#B36814] text-white p-4 rounded-2xl shadow-lg flex justify-between items-center font-medium active:bg-[#94520F] transition-colors">
                <div class="flex items-center gap-2">
                    <i data-lucide="shopping-cart" class="w-5 h-5"></i>
                    <span id="cart-count-text">ตะกร้าสินค้า (0 รายการ)</span>
                </div>
                <span id="cart-total-text" class="text-lg font-bold">฿0</span>
            </button>
        </div>

        <!-- Cart Modal -->
        <div id="cart-modal" class="hidden fixed inset-0 z-50 flex flex-col bg-black bg-opacity-50 transition-opacity">
            <div class="flex-1" onclick="toggleCartModal(false)"></div>
            <div class="bg-white rounded-t-3xl shadow-xl flex flex-col max-h-[85vh]">
                <div class="p-4 border-b border-amber-100 flex justify-between items-center">
                    <h2 class="font-bold text-lg text-stone-800">สรุปออเดอร์</h2>
                    <button onclick="toggleCartModal(false)" class="text-stone-500 p-2 font-medium">ปิด</button>
                </div>
                
                <div class="p-4 overflow-y-auto flex-1">
                    <div class="mb-4">
                        <label class="block text-sm font-medium text-stone-700 mb-1">ชื่อลูกค้า (สำหรับเรียกคิว)</label>
                        <div class="flex items-center border border-amber-200 rounded-xl px-3 py-2.5 focus-within:border-[#B36814] focus-within:ring-1 focus-within:ring-[#B36814]">
                            <i data-lucide="user" class="w-4 h-4 text-amber-700 mr-2"></i>
                            <input type="text" id="customer-name-input" placeholder="ใส่ชื่อลูกค้าที่นี่..." class="w-full outline-none text-stone-800 bg-transparent text-sm">
                        </div>
                    </div>

                    <div id="cart-items-container" class="space-y-4">
                        <!-- Cart items rendered via JS -->
                    </div>
                </div>

                <div class="p-4 border-t border-amber-100 bg-[#FFFDF9]">
                    <div class="flex justify-between items-center mb-4">
                        <span class="font-medium text-stone-600">ยอดชำระสุทธิ</span>
                        <span id="cart-modal-total" class="font-bold text-2xl text-[#B36814]">฿0</span>
                    </div>
                    <button onclick="handleCheckout()" class="w-full py-3.5 rounded-2xl font-bold text-white transition-colors shadow-md bg-[#B36814] hover:bg-[#94520F]">
                        ชำระเงินและออกคิว
                    </button>
                </div>
            </div>
        </div>

    </div>

    <!-- Application Script -->
    <script>
        // Menu Items Data (40 Items)
        const MENU_ITEMS = [
            // กาแฟ 15 เมนู
            { id: 'c1', name: 'เอสเพรสโซ่ (Espresso)', category: 'Coffee', price: 50, color: 'bg-amber-100 text-amber-800' },
            { id: 'c2', name: 'อเมริกาโน่ (Americano)', category: 'Coffee', price: 55, color: 'bg-amber-100 text-amber-800' },
            { id: 'c3', name: 'ลาเต้ (Latte)', category: 'Coffee', price: 65, color: 'bg-amber-100 text-amber-800' },
            { id: 'c4', name: 'คาปูชิโน่ (Cappuccino)', category: 'Coffee', price: 65, color: 'bg-amber-100 text-amber-800' },
            { id: 'c5', name: 'มอคค่า (Mocha)', category: 'Coffee', price: 70, color: 'bg-amber-100 text-amber-800' },
            { id: 'c6', name: 'มัคคิอาโต้ (Macchiato)', category: 'Coffee', price: 75, color: 'bg-amber-100 text-amber-800' },
            { id: 'c7', name: 'แฟลตไวท์ (Flat White)', category: 'Coffee', price: 70, color: 'bg-amber-100 text-amber-800' },
            { id: 'c8', name: 'พิคโคโล่ (Piccolo)', category: 'Coffee', price: 60, color: 'bg-amber-100 text-amber-800' },
            { id: 'c9', name: 'เดอร์ตี้ (Dirty Coffee)', category: 'Coffee', price: 80, color: 'bg-amber-100 text-amber-800' },
            { id: 'c10', name: 'โคลด์บริว (Cold Brew)', category: 'Coffee', price: 90, color: 'bg-amber-100 text-amber-800' },
            { id: 'c11', name: 'คาราเมลมัคคิอาโต้', category: 'Coffee', price: 85, color: 'bg-amber-100 text-amber-800' },
            { id: 'c12', name: 'วานิลลาลาเต้', category: 'Coffee', price: 75, color: 'bg-amber-100 text-amber-800' },
            { id: 'c13', name: 'เฮเซลนัทลาเต้', category: 'Coffee', price: 75, color: 'bg-amber-100 text-amber-800' },
            { id: 'c14', name: 'กาแฟน้ำผึ้งมะนาว', category: 'Coffee', price: 80, color: 'bg-amber-100 text-amber-800' },
            { id: 'c15', name: 'อัฟโฟกาโต้ (Affogato)', category: 'Coffee', price: 95, color: 'bg-amber-100 text-amber-800' },
            
            // ชา 12 เมนู
            { id: 't1', name: 'ชาไทย (Thai Tea)', category: 'Tea', price: 50, color: 'bg-yellow-100 text-yellow-800' },
            { id: 't2', name: 'ชาเขียวมัทฉะ', category: 'Tea', price: 60, color: 'bg-yellow-100 text-yellow-800' },
            { id: 't3', name: 'ชามะนาว', category: 'Tea', price: 45, color: 'bg-yellow-100 text-yellow-800' },
            { id: 't4', name: 'ชาพีช', category: 'Tea', price: 55, color: 'bg-yellow-100 text-yellow-800' },
            { id: 't5', name: 'ชาเอิร์ลเกรย์', category: 'Tea', price: 60, color: 'bg-yellow-100 text-yellow-800' },
            { id: 't6', name: 'อิงลิชเบรกฟาสต์', category: 'Tea', price: 60, color: 'bg-yellow-100 text-yellow-800' },
            { id: 't7', name: 'มัทฉะลาเต้พรีเมียม', category: 'Tea', price: 85, color: 'bg-yellow-100 text-yellow-800' },
            { id: 't8', name: 'โฮจิฉะลาเต้', category: 'Tea', price: 80, color: 'bg-yellow-100 text-yellow-800' },
            { id: 't9', name: 'ชาอู่หลง', category: 'Tea', price: 55, color: 'bg-yellow-100 text-yellow-800' },
            { id: 't10', name: 'ชาคาโมมายล์', category: 'Tea', price: 65, color: 'bg-yellow-100 text-yellow-800' },
            { id: 't11', name: 'ชามะลิ', category: 'Tea', price: 50, color: 'bg-yellow-100 text-yellow-800' },
            { id: 't12', name: 'ชาแอปเปิ้ล', category: 'Tea', price: 55, color: 'bg-yellow-100 text-yellow-800' },

            // อิตาเลียนโซดา 8 เมนู
            { id: 's1', name: 'สตรอว์เบอร์รี่โซดา', category: 'Soda', price: 50, color: 'bg-orange-100 text-orange-800' },
            { id: 's2', name: 'บลูฮาวายโซดา', category: 'Soda', price: 55, color: 'bg-blue-100 text-blue-800' },
            { id: 's3', name: 'กีวี่โซดา', category: 'Soda', price: 50, color: 'bg-emerald-100 text-emerald-800' },
            { id: 's4', name: 'ลิ้นจี่โซดา', category: 'Soda', price: 55, color: 'bg-rose-100 text-rose-800' },
            { id: 's5', name: 'เสาวรสโซดา', category: 'Soda', price: 60, color: 'bg-amber-100 text-amber-800' },
            { id: 's6', name: 'มิกซ์เบอร์รี่โซดา', category: 'Soda', price: 65, color: 'bg-purple-100 text-purple-800' },
            { id: 's7', name: 'พีชโซดา', category: 'Soda', price: 55, color: 'bg-orange-100 text-orange-800' },
            { id: 's8', name: 'เมล่อนโซดา', category: 'Soda', price: 50, color: 'bg-emerald-100 text-emerald-800' },

            // ขนม 5 เมนู
            { id: 'd1', name: 'ครัวซองต์เนยสด', category: 'Snack', price: 65, color: 'bg-amber-50 text-amber-900' },
            { id: 'd2', name: 'บราวนี่ช็อกโกแลต', category: 'Snack', price: 55, color: 'bg-amber-50 text-amber-900' },
            { id: 'd3', name: 'นิวยอร์กชีสเค้ก', category: 'Snack', price: 95, color: 'bg-amber-50 text-amber-900' },
            { id: 'd4', name: 'ซอฟท์คุกกี้ช็อกชิพ', category: 'Snack', price: 35, color: 'bg-amber-50 text-amber-900' },
            { id: 'd5', name: 'บลูเบอร์รี่มัฟฟิน', category: 'Snack', price: 60, color: 'bg-amber-50 text-amber-900' },
        ];

        let currentTab = 'order';
        let selectedCategory = 'All';
        let cart = [];
        let orders = [];
        let queueNumber = 1;

        // Switch Tabs
        function switchTab(tab) {
            currentTab = tab;
            document.querySelectorAll('nav button').forEach(btn => {
                btn.className = "flex flex-col items-center p-2 min-w-[70px] transition-colors text-stone-400 font-normal";
            });
            document.getElementById(`nav-${tab}`).className = "flex flex-col items-center p-2 min-w-[70px] transition-colors text-[#B36814] font-bold";
            renderContent();
        }

        // Render Main Content based on active tab
        function renderContent() {
            const main = document.getElementById('main-content');
            if (currentTab === 'order') {
                main.innerHTML = renderOrderTab();
                document.getElementById('cart-floating-container').style.display = cart.length > 0 ? 'block' : 'hidden';
            } else {
                document.getElementById('cart-floating-container').style.display = 'none';
                if (currentTab === 'queue') {
                    main.innerHTML = renderQueueTab();
                } else if (currentTab === 'dashboard') {
                    main.innerHTML = renderDashboardTab();
                }
            }
            lucide.createIcons();
            updateCartUI();
        }

        // Order Tab HTML
        function renderOrderTab() {
            const categories = [
                { id: 'All', label: 'ทั้งหมด' },
                { id: 'Coffee', label: 'กาแฟ' },
                { id: 'Tea', label: 'ชา' },
                { id: 'Soda', label: 'อิตาเลียนโซดา' },
                { id: 'Snack', label: 'ขนมเบเกอรี่' }
            ];

            const filtered = selectedCategory === 'All' ? MENU_ITEMS : MENU_ITEMS.filter(i => i.category === selectedCategory);

            let catHtml = categories.map(c => `
                <button onclick="setCategory('${c.id}')" class="shrink-0 px-4 h-9 flex items-center justify-center rounded-full text-sm font-medium whitespace-nowrap transition-colors border ${selectedCategory === c.id ? 'bg-[#D9822B] text-white border-[#D9822B] shadow-sm' : 'bg-white text-amber-900 border-amber-200 hover:bg-[#FDF6E2]'}">
                    ${c.label}
                </button>
            `).join('');

            let itemsHtml = filtered.map(item => `
                <div onclick="addToCart('${item.id}')" class="bg-white rounded-2xl p-4 shadow-sm border border-amber-100 hover:border-[#D9822B] active:scale-95 transition-all flex flex-col justify-between cursor-pointer">
                    <div>
                        <span class="inline-block px-2.5 py-0.5 rounded-full text-xs font-semibold mb-2 ${item.color}">${item.category}</span>
                        <h3 class="font-semibold text-stone-800 text-sm md:text-base leading-tight mb-1">${item.name}</h3>
                    </div>
                    <div class="flex justify-between items-center mt-3">
                        <span class="text-[#B36814] font-bold text-base">฿${item.price}</span>
                        <div class="bg-[#FDF6E2] p-1.5 rounded-full text-[#B36814]">
                            <i data-lucide="plus" class="w-4 h-4"></i>
                        </div>
                    </div>
                </div>
            `).join('');

            return `
                <div class="flex flex-col h-full bg-[#FFFDF9]">
                    <div class="flex-none flex overflow-x-auto py-3 px-4 gap-2 no-scrollbar bg-[#FFFDF9] shadow-sm z-10 relative border-b border-amber-100">
                        ${catHtml}
                    </div>
                    <div class="flex-1 p-4 grid grid-cols-2 md:grid-cols-3 gap-4 overflow-y-auto pb-28">
                        ${itemsHtml}
                    </div>
                </div>
            `;
        }

        function setCategory(cat) {
            selectedCategory = cat;
            renderContent();
        }

        // Cart Actions
        function addToCart(itemId) {
            const item = MENU_ITEMS.find(i => i.id === itemId);
            const existing = cart.find(i => i.id === itemId);
            if (existing) {
                existing.quantity += 1;
            } else {
                cart.push({ ...item, quantity: 1 });
            }
            updateCartUI();
            if (currentTab === 'order') renderContent();
        }

        function updateQuantity(itemId, delta) {
            const item = cart.find(i => i.id === itemId);
            if (item) {
                item.quantity += delta;
                if (item.quantity <= 0) {
                    cart = cart.filter(i => i.id !== itemId);
                }
            }
            updateCartUI();
            if (currentTab === 'order') renderContent();
        }

        function removeFromCart(itemId) {
            cart = cart.filter(i => i.id !== itemId);
            updateCartUI();
            if (currentTab === 'order') renderContent();
        }

        function updateCartUI() {
            const totalCount = cart.reduce((acc, i) => acc + i.quantity, 0);
            const totalPrice = cart.reduce((acc, i) => acc + (i.price * i.quantity), 0);
            
            const floatingContainer = document.getElementById('cart-floating-container');
            if (totalCount > 0 && currentTab === 'order') {
                floatingContainer.classList.remove('hidden');
                document.getElementById('cart-count-text').innerText = `ตะกร้าสินค้า (${totalCount} รายการ)`;
                document.getElementById('cart-total-text').innerText = `฿${totalPrice}`;
            } else {
                floatingContainer.classList.add('hidden');
            }

            // Badge for queue
            const pendingCount = orders.filter(o => o.status === 'pending').length;
            const queueBadge = document.getElementById('queue-badge');
            if (pendingCount > 0) {
                queueBadge.classList.remove('hidden');
                queueBadge.innerText = pendingCount;
            } else {
                queueBadge.classList.add('hidden');
            }
        }

        function toggleCartModal(isOpen) {
            const modal = document.getElementById('cart-modal');
            if (isOpen) {
                modal.classList.remove('hidden');
                renderCartModalItems();
            } else {
                modal.classList.add('hidden');
            }
        }

        function renderCartModalItems() {
            const container = document.getElementById('cart-items-container');
            const totalPrice = cart.reduce((acc, i) => acc + (i.price * i.quantity), 0);
            document.getElementById('cart-modal-total').innerText = `฿${totalPrice}`;

            if (cart.length === 0) {
                container.innerHTML = '<div class="text-stone-400 text-center py-6">ตะกร้าว่างเปล่า</div>';
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex justify-between items-center bg-amber-50/50 p-3 rounded-xl border border-amber-100">
                    <div class="flex-1">
                        <div class="font-medium text-stone-800 text-sm">${item.name}</div>
                        <div class="text-xs text-[#B36814] font-semibold">฿${item.price}</div>
                    </div>
                    <div class="flex items-center gap-2">
                        <button onclick="updateQuantity('${item.id}', -1)" class="p-1 rounded-full bg-white text-stone-600 shadow-sm hover:bg-amber-100"><i data-lucide="minus" class="w-3.5 h-3.5"></i></button>
                        <span class="w-5 text-center font-bold text-stone-800 text-sm">${item.quantity}</span>
                        <button onclick="updateQuantity('${item.id}', 1)" class="p-1 rounded-full bg-[#FDF6E2] text-[#B36814] shadow-sm hover:bg-amber-200"><i data-lucide="plus" class="w-3.5 h-3.5"></i></button>
                        <button onclick="removeFromCart('${item.id}')" class="p-1 text-rose-500 ml-1 hover:bg-rose-50 rounded-full"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                    </div>
                </div>
            `).join('');
            lucide.createIcons();
        }

        function handleCheckout() {
            const nameInput = document.getElementById('customer-name-input').value.trim();
            if (!nameInput) {
                alert("กรุณาระบุชื่อลูกค้าเพื่อเรียกคิว");
                return;
            }

            const totalPrice = cart.reduce((acc, i) => acc + (i.price * i.quantity), 0);
            const newOrder = {
                id: `Q${String(queueNumber).padStart(3, '0')}`,
                queueInt: queueNumber,
                customerName: nameInput,
                items: [...cart],
                total: totalPrice,
                status: 'pending',
                time: new Date().toLocaleTimeString('th-TH', { hour: '2-digit', minute: '2-digit' })
            };

            orders.unshift(newOrder);
            queueNumber++;
            cart = [];
            document.getElementById('customer-name-input').value = '';
            toggleCartModal(false);
            switchTab('queue');
        }

        // Queue Tab HTML
        function renderQueueTab() {
            const pendingOrders = orders.filter(o => o.status === 'pending').sort((a, b) => a.queueInt - b.queueInt);
            const completedOrders = orders.filter(o => o.status === 'completed').sort((a, b) => b.queueInt - a.queueInt).slice(0, 5);

            let pendingHtml = pendingOrders.length === 0 ? 
                '<div class="text-stone-400 text-center py-12 bg-white rounded-2xl border border-dashed border-amber-200">ยังไม่มีออเดอร์ใหม่ในขณะนี้</div>' :
                pendingOrders.map(order => `
                    <div class="bg-white rounded-2xl p-4 shadow-sm border border-amber-100 border-l-4 border-l-[#D9822B]">
                        <div class="flex justify-between items-start mb-3 border-b border-amber-50 pb-3">
                            <div>
                                <span class="text-xs text-stone-400 flex items-center gap-1"><i data-lucide="clock" class="w-3.5 h-3.5"></i> ${order.time}</span>
                                <div class="font-bold text-lg text-stone-800 mt-0.5">คิว ${order.id} : คุณ ${order.customerName}</div>
                            </div>
                            <span class="bg-[#FDF6E2] text-[#B36814] text-xs px-2.5 py-1 rounded-full font-semibold">รอเครื่องดื่ม</span>
                        </div>
                        <div class="space-y-1.5 mb-4">
                            ${order.items.map(i => `<div class="flex justify-between text-sm text-stone-700"><span><span class="font-semibold text-[#B36814]">${i.quantity}x</span> ${i.name}</span></div>`).join('')}
                        </div>
                        <button onclick="completeOrder('${order.id}')" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-semibold py-2.5 rounded-xl flex items-center justify-center gap-2 transition-colors shadow-sm text-sm">
                            <i data-lucide="check" class="w-4 h-4"></i> เสิร์ฟเรียบร้อยแล้ว
                        </button>
                    </div>
                `).join('');

            let completedHtml = completedOrders.length === 0 ? '' : `
                <div class="mt-8">
                    <h3 class="text-lg font-bold text-stone-700 mb-3">เสิร์ฟแล้วล่าสุด</h3>
                    <div class="space-y-3">
                        ${completedOrders.map(order => `
                            <div class="bg-white rounded-xl p-3.5 shadow-sm border border-amber-100 flex justify-between items-center opacity-75">
                                <div>
                                    <div class="font-semibold text-stone-700 text-sm">${order.id} - คุณ ${order.customerName}</div>
                                    <div class="text-xs text-stone-400">${order.items.length} รายการ • ฿${order.total}</div>
                                </div>
                                <span class="bg-stone-100 text-stone-600 text-xs px-2.5 py-1 rounded-full font-medium">เสร็จสิ้น</span>
                            </div>
                        `).join('')}
                    </div>
                </div>
            `;

            return `
                <div class="p-4 h-full overflow-y-auto pb-24 bg-[#FFFDF9]">
                    <h2 class="text-xl font-bold text-stone-800 mb-4 flex items-center gap-2"><i data-lucide="list-ordered" class="w-5 h-5 text-[#B36814]"></i> คิวที่ต้องทำ (Pending)</h2>
                    <div class="space-y-4">${pendingHtml}</div>
                    ${completedHtml}
                </div>
            `;
        }

        function completeOrder(orderId) {
            const order = orders.find(o => o.id === orderId);
            if (order) order.status = 'completed';
            renderContent();
        }

        // Dashboard Tab HTML
        function renderDashboardTab() {
            const totalRevenue = orders.reduce((sum, o) => sum + o.total, 0);
            const completedCount = orders.filter(o => o.status === 'completed').length;
            const pendingCount = orders.filter(o => o.status === 'pending').length;

            const itemCounts = {};
            orders.forEach(o => {
                o.items.forEach(i => {
                    itemCounts[i.name] = (itemCounts[i.name] || 0) + i.quantity;
                });
            });
            const topItems = Object.entries(itemCounts).sort((a, b) => b[1] - a[1]).slice(0, 5);

            let topItemsHtml = topItems.length === 0 ? 
                '<div class="text-sm text-stone-400 text-center py-6">ยังไม่มีข้อมูลการขายในขณะนี้</div>' :
                topItems.map(([name, count], index) => `
                    <div class="flex justify-between items-center py-1">
                        <div class="flex items-center gap-3">
                            <span class="w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold ${index === 0 ? 'bg-[#D9822B] text-white' : index === 1 ? 'bg-[#E5A959] text-white' : index === 2 ? 'bg-[#F2D094] text-stone-800' : 'bg-stone-100 text-stone-600'}">${index + 1}</span>
                            <span class="text-sm font-medium text-stone-700">${name}</span>
                        </div>
                        <span class="text-sm font-bold text-[#B36814]">${count} แก้ว/ชิ้น</span>
                    </div>
                `).join('');

            return `
                <div class="p-4 h-full overflow-y-auto pb-24 bg-[#FFFDF9]">
                    <h2 class="text-xl font-bold text-stone-800 mb-4 flex items-center gap-2"><i data-lucide="store" class="w-5 h-5 text-[#B36814]"></i> สรุปยอดขายวันนี้</h2>
                    <div class="grid grid-cols-2 gap-4 mb-6">
                        <div class="bg-white p-4 rounded-2xl shadow-sm border border-amber-100">
                            <div class="text-stone-400 text-xs font-medium mb-1">ยอดขายรวม (บาท)</div>
                            <div class="text-2xl font-bold text-[#B36814]">฿${totalRevenue.toLocaleString()}</div>
                        </div>
                        <div class="bg-white p-4 rounded-2xl shadow-sm border border-amber-100">
                            <div class="text-stone-400 text-xs font-medium mb-1">จำนวนบิลทั้งหมด</div>
                            <div class="text-2xl font-bold text-stone-800">${orders.length}</div>
                        </div>
                        <div class="bg-white p-4 rounded-2xl shadow-sm border border-amber-100">
                            <div class="text-stone-400 text-xs font-medium mb-1">เสิร์ฟแล้ว</div>
                            <div class="text-xl font-bold text-emerald-600">${completedCount}</div>
                        </div>
                        <div class="bg-white p-4 rounded-2xl shadow-sm border border-amber-100">
                            <div class="text-stone-400 text-xs font-medium mb-1">รอคิว</div>
                            <div class="text-xl font-bold text-amber-600">${pendingCount}</div>
                        </div>
                    </div>
                    <div class="bg-white rounded-2xl shadow-sm border border-amber-100 p-4">
                        <h3 class="font-bold text-stone-800 mb-3 border-b border-amber-50 pb-2">5 อันดับเมนูขายดี</h3>
                        <div class="space-y-3">${topItemsHtml}</div>
                    </div>
                </div>
            `;
        }

        // Initialize App
        window.onload = () => {
            renderContent();
        };
    </script>
</body>
</html>
