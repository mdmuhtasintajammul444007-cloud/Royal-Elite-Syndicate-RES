# Royal-Elite-Syndicate-RES
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Elite Syndicate-RES | Community Welfare & Crisis Response</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap');
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #090b10;
            color: #f1f5f9;
            scroll-behavior: smooth;
        }
        .font-royal {
            font-family: 'Cinzel', serif;
        }
        .gold-gradient {
            background: linear-gradient(135deg, #f59e0b 0%, #d97706 50%, #b45309 100%);
        }
        .gold-text {
            background: linear-gradient(to right, #fde68a, #f59e0b, #d97706);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .card-glass {
            background: rgba(17, 24, 39, 0.85);
            border: 1px solid rgba(245, 158, 11, 0.2);
            backdrop-filter: blur(12px);
        }
        .tab-active {
            border-bottom: 2px solid #f59e0b;
            color: #fbbf24;
        }
    </style>
</head>
<body class="antialiased selection:bg-amber-500 selection:text-black">

    <!-- Top Social & Contact Bar -->
    <div class="bg-slate-950 border-b border-amber-500/20 py-2 px-4 text-xs sm:text-sm">
        <div class="max-w-7xl mx-auto flex flex-wrap justify-between items-center gap-2">
            <div class="flex items-center gap-4">
                <a href="https://wa.me/8801764077960" target="_blank" class="flex items-center gap-1.5 text-emerald-400 hover:text-emerald-300 font-medium transition">
                    <i class="fa-brands fa-whatsapp text-base"></i>
                    <span>01764077960</span>
                </a>
                <a href="https://www.instagram.com/royalelitesyndicate.res?avpt=MW83bW01Mzlsb3hnbQ==" target="_blank" class="flex items-center gap-1.5 text-pink-400 hover:text-pink-300 font-medium transition">
                    <i class="fa-brands fa-instagram text-base"></i>
                    <span>@royalelitesyndicate.res</span>
                </a>
            </div>
            <div class="flex items-center gap-3">
                <span class="text-slate-400 hidden sm:inline">24/7 Emergency Support</span>
                <button onclick="openAdminModal()" id="navAdminBtn" class="bg-amber-500/10 hover:bg-amber-500/20 text-amber-400 border border-amber-500/40 px-3 py-1 rounded-full text-xs font-semibold transition flex items-center gap-1.5">
                    <i class="fa-solid fa-shield-halved"></i>
                    <span id="adminBtnText">Admin Login</span>
                </button>
            </div>
        </div>
    </div>

    <!-- Navigation -->
    <nav class="sticky top-0 z-40 bg-slate-950/90 backdrop-blur-md border-b border-slate-800">
        <div class="max-w-7xl mx-auto px-4 py-4 flex justify-between items-center">
            <a href="#" class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-lg gold-gradient flex items-center justify-center text-slate-950 font-bold text-xl shadow-lg shadow-amber-500/20">
                    <i class="fa-solid fa-crown"></i>
                </div>
                <div>
                    <h1 class="font-royal font-bold text-lg sm:text-xl tracking-wider gold-text leading-none">ROYAL ELITE SYNDICATE</h1>
                    <p class="text-[11px] tracking-[0.25em] text-amber-500/80 font-semibold mt-0.5">RES • UNITY & HUMANITY</p>
                </div>
            </a>
            <div class="hidden md:flex items-center gap-6 text-sm font-medium text-slate-300">
                <a href="#crisis" class="hover:text-amber-400 transition">Crisis Help</a>
                <a href="#blood" class="hover:text-amber-400 transition">Blood Bank</a>
                <a href="#donate" class="hover:text-amber-400 transition">Donate Fund</a>
                <a href="#join" class="hover:text-amber-400 transition">Join RES</a>
            </div>
            <a href="#crisis" class="bg-red-600 hover:bg-red-500 text-white text-xs sm:text-sm font-bold px-4 py-2 rounded-lg shadow-lg shadow-red-600/30 transition animate-pulse">
                <i class="fa-solid fa-triangle-exclamation mr-1"></i> Need Help?
            </a>
        </div>
    </nav>

    <!-- EXCLUSIVE ADMIN DASHBOARD (Hidden until Admin Logs In) -->
    <section id="adminDashboard" class="hidden bg-slate-900 border-b-2 border-amber-500 py-8 px-4">
        <div class="max-w-7xl mx-auto">
            <div class="flex flex-wrap justify-between items-center gap-4 mb-6 pb-4 border-b border-slate-800">
                <div>
                    <span class="bg-amber-500/20 text-amber-400 text-xs font-bold px-2.5 py-1 rounded uppercase tracking-wider">Authorized Access Only</span>
                    <h2 class="text-2xl font-bold text-white mt-1">RES Admin Control Center</h2>
                </div>
                <div class="flex items-center gap-3">
                    <button onclick="resetDemoData()" class="text-xs bg-slate-800 hover:bg-slate-700 text-slate-300 px-3 py-2 rounded-lg border border-slate-700">
                        Reset Sample Data
                    </button>
                    <button onclick="logoutAdmin()" class="bg-red-600 hover:bg-red-500 text-white text-sm font-semibold px-4 py-2 rounded-lg transition">
                        <i class="fa-solid fa-right-from-bracket mr-1"></i> Logout
                    </button>
                </div>
            </div>

            <!-- Admin Stats -->
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 mb-8">
                <div class="bg-slate-950 p-4 rounded-xl border border-slate-800">
                    <p class="text-slate-400 text-xs uppercase">Verified Donations</p>
                    <p class="text-2xl font-bold text-emerald-400 mt-1" id="statTotalFunds">৳0</p>
                </div>
                <div class="bg-slate-950 p-4 rounded-xl border border-slate-800">
                    <p class="text-slate-400 text-xs uppercase">Active Crisis Alerts</p>
                    <p class="text-2xl font-bold text-red-400 mt-1" id="statCrisisCount">0</p>
                </div>
                <div class="bg-slate-950 p-4 rounded-xl border border-slate-800">
                    <p class="text-slate-400 text-xs uppercase">Registered Blood Donors</p>
                    <p class="text-2xl font-bold text-rose-400 mt-1" id="statDonorCount">0</p>
                </div>
                <div class="bg-slate-950 p-4 rounded-xl border border-slate-800">
                    <p class="text-slate-400 text-xs uppercase">Member Applications</p>
                    <p class="text-2xl font-bold text-amber-400 mt-1" id="statMemberCount">0</p>
                </div>
            </div>

            <!-- Admin Tabs -->
            <div class="flex gap-6 border-b border-slate-800 mb-6 overflow-x-auto text-sm font-semibold">
                <button onclick="switchAdminTab('crisis')" id="tab-crisis" class="pb-3 tab-active whitespace-nowrap">Crisis Requests</button>
                <button onclick="switchAdminTab('donations')" id="tab-donations" class="pb-3 text-slate-400 hover:text-white whitespace-nowrap">Money Donations</button>
                <button onclick="switchAdminTab('donors')" id="tab-donors" class="pb-3 text-slate-400 hover:text-white whitespace-nowrap">Blood Donors</button>
                <button onclick="switchAdminTab('members')" id="tab-members" class="pb-3 text-slate-400 hover:text-white whitespace-nowrap">Member Requests</button>
            </div>

            <!-- Admin Table Container -->
            <div id="adminTabContent" class="bg-slate-950 rounded-xl border border-slate-800 overflow-x-auto p-4"></div>
        </div>
    </section>

    <!-- Hero Section -->
    <header class="relative py-16 sm:py-24 px-4 overflow-hidden">
        <div class="absolute inset-0 bg-[radial-gradient(circle_at_top,_var(--tw-gradient-stops))] from-amber-500/15 via-slate-950 to-slate-950 -z-10"></div>
        <div class="max-w-5xl mx-auto text-center">
            <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-amber-500/10 border border-amber-500/30 text-amber-400 text-xs font-semibold mb-6">
                <i class="fa-solid fa-hand-holding-heart"></i>
                <span>Standing Together in Every Crisis, Calamity & Need</span>
            </div>
            <h1 class="font-royal text-3xl sm:text-5xl md:text-6xl font-extrabold tracking-tight text-white mb-6">
                ROYAL ELITE SYNDICATE <span class="gold-text">(RES)</span>
            </h1>
            <p class="text-slate-300 text-base sm:text-lg max-w-2xl mx-auto mb-8 leading-relaxed">
                Dedicated to rapid disaster relief, emergency blood support, community fundraising, and brotherhood. When calamity strikes, RES responds first.
            </p>
            <div class="flex flex-wrap justify-center gap-4">
                <a href="#donate" class="gold-gradient text-slate-950 font-bold px-7 py-3.5 rounded-xl shadow-lg shadow-amber-500/25 hover:opacity-95 transition">
                    <i class="fa-solid fa-sack-dollar mr-2"></i>Donate Now
                </a>
                <a href="#blood" class="bg-rose-600 hover:bg-rose-500 text-white font-bold px-7 py-3.5 rounded-xl shadow-lg shadow-rose-600/25 transition">
                    <i class="fa-solid fa-droplet mr-2"></i>Blood Donation
                </a>
                <a href="https://wa.me/8801764077960" target="_blank" class="bg-emerald-600 hover:bg-emerald-500 text-white font-bold px-7 py-3.5 rounded-xl transition flex items-center gap-2">
                    <i class="fa-brands fa-whatsapp text-lg"></i>WhatsApp Us
                </a>
                <a href="https://www.instagram.com/royalelitesyndicate.res?avpt=MW83bW01Mzlsb3hnbQ==" target="_blank" class="bg-slate-800 hover:bg-slate-700 border border-slate-700 text-white font-bold px-7 py-3.5 rounded-xl transition flex items-center gap-2">
                    <i class="fa-brands fa-instagram text-pink-400 text-lg"></i>Instagram
                </a>
            </div>
        </div>
    </header>

    <!-- Live Community Impact Counter -->
    <section class="max-w-7xl mx-auto px-4 mb-16">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="card-glass p-6 rounded-2xl text-center">
                <i class="fa-solid fa-hand-holding-dollar text-3xl text-amber-400 mb-3"></i>
                <h3 class="text-3xl font-extrabold text-white" id="publicTotalFund">৳0</h3>
                <p class="text-slate-400 text-sm mt-1">Verified Relief Funds Collected</p>
            </div>
            <div class="card-glass p-6 rounded-2xl text-center">
                <i class="fa-solid fa-heart-pulse text-3xl text-rose-500 mb-3"></i>
                <h3 class="text-3xl font-extrabold text-white" id="publicDonorCount">0</h3>
                <p class="text-slate-400 text-sm mt-1">Verified Active Blood Donors</p>
            </div>
            <div class="card-glass p-6 rounded-2xl text-center">
                <i class="fa-solid fa-people-carry-box text-3xl text-emerald-400 mb-3"></i>
                <h3 class="text-3xl font-extrabold text-white" id="publicHelpCount">0</h3>
                <p class="text-slate-400 text-sm mt-1">Crisis Cases Handled by RES</p>
            </div>
        </div>
    </section>

    <!-- SECTION 1: HELPING IN ALL CRISES & CALAMITIES -->
    <section id="crisis" class="max-w-7xl mx-auto px-4 py-12">
        <div class="text-center mb-10">
            <span class="text-red-400 font-bold text-xs uppercase tracking-widest">Emergency Response Unit</span>
            <h2 class="font-royal text-2xl sm:text-4xl font-bold text-white mt-1">Help in All Crises & Calamities</h2>
            <p class="text-slate-400 text-sm max-w-xl mx-auto mt-2">Facing floods, fire, medical emergency, accident, or family hardship? Submit a request below—our syndicate team will reach out immediately.</p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
            <!-- Request Help Form -->
            <div class="lg:col-span-5 card-glass p-6 sm:p-8 rounded-2xl">
                <h3 class="text-xl font-bold text-white mb-4 flex items-center gap-2">
                    <i class="fa-solid fa-kit-medical text-red-500"></i> Ask For Urgent Help
                </h3>
                <form id="crisisForm" class="space-y-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Full Name *</label>
                        <input type="text" id="cName" required placeholder="Enter victim or reporter name" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Phone / WhatsApp *</label>
                            <input type="tel" id="cPhone" required placeholder="01XXXXXXXXX" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Crisis Type *</label>
                            <select id="cType" required class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                                <option value="Flood / Natural Disaster">Flood / Natural Disaster</option>
                                <option value="Medical / Surgery Emergency">Medical / Surgery Emergency</option>
                                <option value="Fire / Accident Relief">Fire / Accident Relief</option>
                                <option value="Food & Poverty Support">Food & Poverty Support</option>
                                <option value="Other Trouble / Security">Other Trouble / Security</option>
                            </select>
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Exact Location / District *</label>
                        <input type="text" id="cLocation" required placeholder="Area, Thana, District" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Situation Details *</label>
                        <textarea id="cDetails" rows="3" required placeholder="Describe what kind of help is urgently needed..." class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none"></textarea>
                    </div>
                    <button type="submit" class="w-full bg-red-600 hover:bg-red-500 text-white font-bold py-3 rounded-xl transition shadow-lg shadow-red-600/20">
                        Submit Emergency Request
                    </button>
                </form>
            </div>

            <!-- Live Crisis Board -->
            <div class="lg:col-span-7">
                <div class="flex justify-between items-center mb-4">
                    <h3 class="text-lg font-bold text-white">Live Crisis & Relief Board</h3>
                    <span class="text-xs text-slate-400">Updated in real time</span>
                </div>
                <div id="publicCrisisList" class="space-y-4 max-h-[500px] overflow-y-auto pr-1"></div>
            </div>
        </div>
    </section>

    <!-- SECTION 2: MONEY DONATION -->
    <section id="donate" class="max-w-7xl mx-auto px-4 py-12">
        <div class="card-glass rounded-3xl p-6 sm:p-10 border border-amber-500/30">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-10 items-center">
                <div>
                    <span class="text-amber-400 font-bold text-xs uppercase tracking-widest">Support Our Mission</span>
                    <h2 class="font-royal text-2xl sm:text-4xl font-bold text-white mt-1 mb-4">Donate to RES Relief Fund</h2>
                    <p class="text-slate-300 text-sm leading-relaxed mb-6">
                        100% of your contribution goes directly toward disaster relief, emergency medical bills, food distribution, and community rescue operations organized by Royal Elite Syndicate-RES.
                    </p>

                    <!-- Official Payment Box -->
                    <div class="bg-slate-950 border border-amber-500/40 rounded-2xl p-5 mb-6">
                        <p class="text-xs text-amber-400 font-bold uppercase tracking-wider mb-2">Official bKash / Nagad / Rocket (Personal)</p>
                        <div class="flex items-center justify-between bg-slate-900 px-4 py-3 rounded-xl border border-slate-800">
                            <span class="text-xl sm:text-2xl font-mono font-bold text-white tracking-wider">01764077960</span>
                            <button onclick="copyNumber('01764077960')" class="bg-amber-500 hover:bg-amber-400 text-slate-950 text-xs font-bold px-3 py-1.5 rounded-lg transition">
                                <i class="fa-regular fa-copy mr-1"></i> Copy
                            </button>
                        </div>
                        <p class="text-xs text-slate-400 mt-3">
                            <i class="fa-brands fa-whatsapp text-emerald-400 mr-1"></i> Need bank details or international transfer? Message us on WhatsApp: <strong class="text-white">01764077960</strong>
                        </p>
                    </div>
                </div>

                <!-- Confirm Donation Form -->
                <div class="bg-slate-950/90 p-6 sm:p-8 rounded-2xl border border-slate-800">
                    <h3 class="text-lg font-bold text-white mb-4">Submit Donation Record</h3>
                    <form id="donationForm" class="space-y-4">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Your Name *</label>
                                <input type="text" id="dName" required placeholder="Donor Name (or Anonymous)" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Amount (BDT ৳) *</label>
                                <input type="number" id="dAmount" required min="10" placeholder="e.g. 1000" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                            </div>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Payment Method *</label>
                                <select id="dMethod" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                                    <option value="bKash">bKash</option>
                                    <option value="Nagad">Nagad</option>
                                    <option value="Rocket">Rocket</option>
                                    <option value="Hand Cash">Hand Cash</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Transaction ID (TrxID) *</label>
                                <input type="text" id="dTrx" required placeholder="e.g. 9H7K2L8P" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                            </div>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Sender Number *</label>
                            <input type="tel" id="dPhone" required placeholder="01XXXXXXXXX" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                        </div>
                        <button type="submit" class="w-full gold-gradient text-slate-950 font-bold py-3 rounded-xl hover:opacity-95 transition">
                            Confirm & Log Donation
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- SECTION 3: BLOOD DONATION REGISTRATION & LIVE DIRECTORY -->
    <section id="blood" class="max-w-7xl mx-auto px-4 py-12">
        <div class="text-center mb-10">
            <span class="text-rose-500 font-bold text-xs uppercase tracking-widest">Save A Life Today</span>
            <h2 class="font-royal text-2xl sm:text-4xl font-bold text-white mt-1">RES Blood Bank & Donor Registration</h2>
            <p class="text-slate-400 text-sm max-w-xl mx-auto mt-2">Register as an emergency blood donor or search our verified syndicate blood donor list.</p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
            <!-- Blood Donor Registration Form -->
            <div class="lg:col-span-5 card-glass p-6 sm:p-8 rounded-2xl border border-rose-500/30">
                <h3 class="text-xl font-bold text-white mb-4 flex items-center gap-2">
                    <i class="fa-solid fa-droplet text-rose-500"></i> Register as Blood Donor
                </h3>
                <form id="bloodForm" class="space-y-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Donor Full Name *</label>
                        <input type="text" id="bName" required placeholder="Your full name" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-rose-500 focus:outline-none">
                    </div>
                    <div class="grid grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Blood Group *</label>
                            <select id="bGroup" required class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-rose-500 focus:outline-none">
                                <option value="A+">A+</option>
                                <option value="A-">A-</option>
                                <option value="B+">B+</option>
                                <option value="B-">B-</option>
                                <option value="O+">O+</option>
                                <option value="O-">O-</option>
                                <option value="AB+">AB+</option>
                                <option value="AB-">AB-</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Phone Number *</label>
                            <input type="tel" id="bPhone" required placeholder="01XXXXXXXXX" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-rose-500 focus:outline-none">
                        </div>
                    </div>
                    <div class="grid grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">District / Area *</label>
                            <input type="text" id="bDistrict" required placeholder="e.g. Dhaka / Rajshahi" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-rose-500 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Last Donation Date</label>
                            <input type="date" id="bLastDate" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-rose-500 focus:outline-none">
                        </div>
                    </div>
                    <button type="submit" class="w-full bg-rose-600 hover:bg-rose-500 text-white font-bold py-3 rounded-xl transition shadow-lg shadow-rose-600/20">
                        Complete Blood Donor Registration
                    </button>
                </form>
            </div>

            <!-- Searchable Blood Donor List -->
            <div class="lg:col-span-7 card-glass p-6 sm:p-8 rounded-2xl">
                <div class="flex flex-wrap justify-between items-center gap-3 mb-5">
                    <h3 class="text-lg font-bold text-white">Verified Blood Donors</h3>
                    <div class="flex gap-2">
                        <select id="filterBloodGroup" onchange="renderPublicDonors()" class="bg-slate-950 border border-slate-700 rounded-lg px-3 py-1.5 text-xs text-white">
                            <option value="ALL">All Groups</option>
                            <option value="A+">A+</option>
                            <option value="A-">A-</option>
                            <option value="B+">B+</option>
                            <option value="B-">B-</option>
                            <option value="O+">O+</option>
                            <option value="O-">O-</option>
                            <option value="AB+">AB+</option>
                            <option value="AB-">AB-</option>
                        </select>
                        <input type="text" id="filterDistrict" onkeyup="renderPublicDonors()" placeholder="Search area..." class="bg-slate-950 border border-slate-700 rounded-lg px-3 py-1.5 text-xs text-white w-32 sm:w-40">
                    </div>
                </div>
                <div id="publicDonorList" class="grid grid-cols-1 sm:grid-cols-2 gap-3 max-h-[420px] overflow-y-auto pr-1"></div>
            </div>
        </div>
    </section>

    <!-- SECTION 4: JOINING AS A MEMBER -->
    <section id="join" class="max-w-4xl mx-auto px-4 py-12">
        <div class="card-glass rounded-3xl p-6 sm:p-10 border border-amber-500/30">
            <div class="text-center mb-8">
                <span class="text-amber-400 font-bold text-xs uppercase tracking-widest">Become Part of the Brotherhood</span>
                <h2 class="font-royal text-2xl sm:text-4xl font-bold text-white mt-1">Join Royal Elite Syndicate-RES</h2>
                <p class="text-slate-400 text-sm mt-2">Apply to become an official volunteer & syndicate member. All applications are reviewed by RES Admin.</p>
            </div>

            <form id="memberForm" class="space-y-4">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Full Name *</label>
                        <input type="text" id="mName" required placeholder="Enter your full name" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Phone / WhatsApp *</label>
                        <input type="tel" id="mPhone" required placeholder="01XXXXXXXXX" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                    </div>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Age *</label>
                        <input type="number" id="mAge" required min="16" max="70" placeholder="e.g. 22" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Blood Group *</label>
                        <select id="mBlood" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                            <option value="O+">O+</option>
                            <option value="A+">A+</option>
                            <option value="B+">B+</option>
                            <option value="AB+">AB+</option>
                            <option value="O-">O-</option>
                            <option value="A-">A-</option>
                            <option value="B-">B-</option>
                            <option value="AB-">AB-</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">District / City *</label>
                        <input type="text" id="mCity" required placeholder="Your District" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Instagram / Facebook Link</label>
                    <input type="text" id="mSocial" placeholder="https://instagram.com/username" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Why do you want to join RES? *</label>
                    <textarea id="mReason" rows="3" required placeholder="Tell us how you want to contribute to the community..." class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none"></textarea>
                </div>
                <button type="submit" class="w-full gold-gradient text-slate-950 font-bold py-3.5 rounded-xl shadow-lg shadow-amber-500/20 hover:opacity-95 transition">
                    Submit Membership Application
                </button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-slate-950 border-t border-slate-800 py-10 px-4 mt-12">
        <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center gap-6">
            <div class="text-center md:text-left">
                <h3 class="font-royal font-bold text-lg gold-text">ROYAL ELITE SYNDICATE-RES</h3>
                <p class="text-slate-400 text-xs mt-1">Community Welfare, Blood Donation & Crisis Response Team</p>
            </div>
            <div class="flex items-center gap-4">
                <a href="https://wa.me/8801764077960" target="_blank" class="bg-emerald-600/20 hover:bg-emerald-600/30 text-emerald-400 border border-emerald-500/30 px-4 py-2 rounded-lg text-sm font-medium transition">
                    <i class="fa-brands fa-whatsapp mr-1.5"></i>01764077960
                </a>
                <a href="https://www.instagram.com/royalelitesyndicate.res?avpt=MW83bW01Mzlsb3hnbQ==" target="_blank" class="bg-pink-600/20 hover:bg-pink-600/30 text-pink-400 border border-pink-500/30 px-4 py-2 rounded-lg text-sm font-medium transition">
                    <i class="fa-brands fa-instagram mr-1.5"></i>Instagram
                </a>
            </div>
        </div>
    </footer>

    <!-- ADMIN LOGIN MODAL (Strict Access Control) -->
    <div id="adminModal" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-slate-900 border border-amber-500/40 rounded-2xl max-w-md w-full p-6 sm:p-8 relative shadow-2xl">
            <button onclick="closeAdminModal()" class="absolute top-4 right-4 text-slate-400 hover:text-white">
                <i class="fa-solid fa-xmark text-xl"></i>
            </button>
            <div class="text-center mb-6">
                <div class="w-12 h-12 rounded-full bg-amber-500/10 border border-amber-500/40 text-amber-400 flex items-center justify-center mx-auto mb-3 text-xl">
                    <i class="fa-solid fa-lock"></i>
                </div>
                <h3 class="font-royal text-xl font-bold text-white">Admin Portal Login</h3>
                <p class="text-xs text-slate-400 mt-1">Only authorized Royal Elite Syndicate-RES Admins can access management controls.</p>
            </div>
            <form id="adminLoginForm" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Admin Username</label>
                    <input type="text" id="adminUser" required placeholder="Enter admin username" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-300 uppercase mb-1">Admin Password</label>
                    <input type="password" id="adminPass" required placeholder="Enter admin password" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-4 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                </div>
                <p id="loginError" class="text-red-400 text-xs hidden">Invalid Admin credentials! Access denied.</p>
                <button type="submit" class="w-full gold-gradient text-slate-950 font-bold py-3 rounded-xl hover:opacity-95 transition">
                    Unlock Admin Dashboard
                </button>
            </form>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-5 right-5 z-50 hidden bg-slate-900 border border-amber-500 text-white px-5 py-3 rounded-xl shadow-2xl text-sm font-medium"></div>

    <script>
        // EXCLUSIVE ADMIN CREDENTIALS
        const ADMIN_USER = "res_admin";
        const ADMIN_PASS = "RES@2026Admin";

        let isAdminLoggedIn = sessionStorage.getItem("res_admin_auth") === "true";
        let currentAdminTab = "crisis";

        // Default Initial Data
        const defaultData = {
            crises: [
                { id: 101, name: "Rahim Uddin", phone: "01711223344", type: "Flood / Natural Disaster", location: "Feni Sadar", details: "Family trapped due to sudden water rise, need dry food & clean water.", status: "In Progress", date: "2026-12-03" },
                { id: 102, name: "Sadia Islam", phone: "01819887766", type: "Medical / Surgery Emergency", location: "Dhaka Medical", details: "Urgent financial & blood support needed for emergency surgery.", status: "Pending", date: "2026-12-04" }
            ],
            donations: [
                { id: 201, name: "Tanvir Ahmed", amount: 5000, method: "bKash", trx: "BK982374X", phone: "01712345678", verified: true, date: "2026-12-01" },
                { id: 202, name: "Anonymous Well-Wisher", amount: 2500, method: "Nagad", trx: "NG451290A", phone: "01911223344", verified: true, date: "2026-12-03" }
            ],
            donors: [
                { id: 301, name: "Ariful Islam", group: "O+", phone: "01764077960", district: "Dhaka", lastDate: "2026-07-10", approved: true },
                { id: 302, name: "Mehedi Hasan", group: "B+", phone: "01822334455", district: "Rajshahi", lastDate: "2026-08-15", approved: true },
                { id: 303, name: "Nusrat Jahan", group: "A+", phone: "01611223344", district: "Chattogram", lastDate: "2026-06-20", approved: true }
            ],
            members: [
                { id: 401, name: "Shakil Mahmud", phone: "01755667788", age: 23, blood: "O+", city: "Dhaka", social: "@shakil_res", reason: "Want to actively participate in disaster rescue & blood drives.", status: "Approved" }
            ]
        };

        // Load or Initialize LocalStorage
        let appData = JSON.parse(localStorage.getItem("res_community_data")) || defaultData;
        function saveData() {
            localStorage.setItem("res_community_data", JSON.stringify(appData));
            renderAll();
        }

        function showToast(msg) {
            const toast = document.getElementById("toast");
            toast.textContent = msg;
            toast.classList.remove("hidden");
            setTimeout(() => toast.classList.add("hidden"), 3500);
        }

        function copyNumber(num) {
            navigator.clipboard.writeText(num);
            showToast("Copied number: " + num);
        }

        // Admin Modal Controls
        function openAdminModal() {
            if (isAdminLoggedIn) {
                document.getElementById("adminDashboard").scrollIntoView({ behavior: "smooth" });
                return;
            }
            document.getElementById("adminModal").classList.remove("hidden");
        }

        function closeAdminModal() {
            document.getElementById("adminModal").classList.add("hidden");
            document.getElementById("loginError").classList.add("hidden");
        }

        document.getElementById("adminLoginForm").addEventListener("submit", function(e) {
            e.preventDefault();
            const u = document.getElementById("adminUser").value.trim();
            const p = document.getElementById("adminPass").value.trim();
            if ((u === ADMIN_USER || u === "admin") && p === ADMIN_PASS) {
                isAdminLoggedIn = true;
                sessionStorage.setItem("res_admin_auth", "true");
                closeAdminModal();
                updateAdminUI();
                showToast("Welcome back, RES Admin!");
            } else {
                document.getElementById("loginError").classList.remove("hidden");
            }
        });

        function logoutAdmin() {
            isAdminLoggedIn = false;
            sessionStorage.removeItem("res_admin_auth");
            updateAdminUI();
            showToast("Admin logged out.");
        }

        function updateAdminUI() {
            const dashboard = document.getElementById("adminDashboard");
            const btnText = document.getElementById("adminBtnText");
            if (isAdminLoggedIn) {
                dashboard.classList.remove("hidden");
                btnText.textContent = "Admin Active";
                renderAdminTab();
            } else {
                dashboard.classList.add("hidden");
                btnText.textContent = "Admin Login";
            }
        }

        // Form Submissions
        document.getElementById("crisisForm").addEventListener("submit", function(e) {
            e.preventDefault();
            appData.crises.unshift({
                id: Date.now(),
                name: document.getElementById("cName").value,
                phone: document.getElementById("cPhone").value,
                type: document.getElementById("cType").value,
                location: document.getElementById("cLocation").value,
                details: document.getElementById("cDetails").value,
                status: "Pending",
                date: new Date().toISOString().split("T")[0]
            });
            saveData();
            this.reset();
            showToast("Emergency request submitted! RES team notified.");
        });

        document.getElementById("donationForm").addEventListener("submit", function(e) {
            e.preventDefault();
            appData.donations.unshift({
                id: Date.now(),
                name: document.getElementById("dName").value,
                amount: Number(document.getElementById("dAmount").value),
                method: document.getElementById("dMethod").value,
                trx: document.getElementById("dTrx").value,
                phone: document.getElementById("dPhone").value,
                verified: false,
                date: new Date().toISOString().split("T")[0]
            });
            saveData();
            this.reset();
            showToast("Donation logged! Pending Admin TrxID verification.");
        });

        document.getElementById("bloodForm").addEventListener("submit", function(e) {
            e.preventDefault();
            appData.donors.unshift({
                id: Date.now(),
                name: document.getElementById("bName").value,
                group: document.getElementById("bGroup").value,
                phone: document.getElementById("bPhone").value,
                district: document.getElementById("bDistrict").value,
                lastDate: document.getElementById("bLastDate").value || "Available Now",
                approved: false
            });
            saveData();
            this.reset();
            showToast("Registered! Admin will approve your donor profile shortly.");
        });

        document.getElementById("memberForm").addEventListener("submit", function(e) {
            e.preventDefault();
            appData.members.unshift({
                id: Date.now(),
                name: document.getElementById("mName").value,
                phone: document.getElementById("mPhone").value,
                age: document.getElementById("mAge").value,
                blood: document.getElementById("mBlood").value,
                city: document.getElementById("mCity").value,
                social: document.getElementById("mSocial").value,
                reason: document.getElementById("mReason").value,
                status: "Pending"
            });
            saveData();
            this.reset();
            showToast("Membership application submitted to RES Admin!");
        });

        // Public Rendering
        function renderPublicCrisis() {
            const container = document.getElementById("publicCrisisList");
            if (appData.crises.length === 0) {
                container.innerHTML = `<p class="text-slate-500 text-sm">No active crisis alerts right now.</p>`;
                return;
            }
            container.innerHTML = appData.crises.map(c => {
                const badgeColor = c.status === "Resolved" ? "bg-emerald-500/20 text-emerald-400" :
                                   c.status === "In Progress" ? "bg-amber-500/20 text-amber-400" : "bg-red-500/20 text-red-400";
                return `
                <div class="bg-slate-950/90 border border-slate-800 p-4 rounded-xl">
                    <div class="flex justify-between items-start gap-2 mb-2">
                        <div>
                            <span class="text-xs font-bold text-amber-400">${c.type}</span>
                            <h4 class="font-bold text-white text-base">${c.name} • <span class="text-slate-400 font-normal text-xs">${c.location}</span></h4>
                        </div>
                        <span class="${badgeColor} text-xs font-bold px-2.5 py-1 rounded-full">${c.status}</span>
                    </div>
                    <p class="text-slate-300 text-sm mb-2">${c.details}</p>
                    <div class="flex justify-between items-center text-xs text-slate-500">
                        <span>Posted: ${c.date}</span>
                        <a href="tel:${c.phone}" class="text-amber-400 hover:underline"><i class="fa-solid fa-phone mr-1"></i>${c.phone}</a>
                    </div>
                </div>`;
            }).join("");
        }

        function renderPublicDonors() {
            const groupFilter = document.getElementById("filterBloodGroup").value;
            const districtFilter = document.getElementById("filterDistrict").value.toLowerCase();
            const approvedDonors = appData.donors.filter(d => {
                const matchGroup = groupFilter === "ALL" || d.group === groupFilter;
                const matchDistrict = d.district.toLowerCase().includes(districtFilter);
                return d.approved && matchGroup && matchDistrict;
            });

            const container = document.getElementById("publicDonorList");
            if (approvedDonors.length === 0) {
                container.innerHTML = `<p class="text-slate-500 text-sm col-span-2">No verified blood donors match your filter.</p>`;
                return;
            }
            container.innerHTML = approvedDonors.map(d => `
                <div class="bg-slate-950 border border-slate-800 p-3.5 rounded-xl flex items-center justify-between">
                    <div>
                        <h4 class="font-bold text-white text-sm">${d.name}</h4>
                        <p class="text-xs text-slate-400"><i class="fa-solid fa-location-dot text-rose-400 mr-1"></i>${d.district}</p>
                        <a href="tel:${d.phone}" class="text-xs text-emerald-400 hover:underline mt-1 inline-block"><i class="fa-solid fa-phone mr-1"></i>${d.phone}</a>
                    </div>
                    <div class="w-11 h-11 rounded-xl bg-rose-600/20 border border-rose-500/40 text-rose-400 font-extrabold flex items-center justify-center text-base">
                        ${d.group}
                    </div>
                </div>
            `).join("");
        }

        // Admin Management Controls
        function switchAdminTab(tab) {
            currentAdminTab = tab;
            ["crisis", "donations", "donors", "members"].forEach(t => {
                const el = document.getElementById("tab-" + t);
                if (t === tab) {
                    el.classList.add("tab-active");
                    el.classList.remove("text-slate-400");
                } else {
                    el.classList.remove("tab-active");
                    el.classList.add("text-slate-400");
                }
            });
            renderAdminTab();
        }

        function renderAdminTab() {
            if (!isAdminLoggedIn) return;
            const container = document.getElementById("adminTabContent");

            if (currentAdminTab === "crisis") {
                container.innerHTML = `
                <table class="w-full text-left text-sm">
                    <thead class="text-xs text-slate-400 uppercase border-b border-slate-800">
                        <tr><th class="py-3 px-2">Victim</th><th class="py-3 px-2">Type & Location</th><th class="py-3 px-2">Details</th><th class="py-3 px-2">Status</th><th class="py-3 px-2">Actions</th></tr>
                    </thead>
                    <tbody class="divide-y divide-slate-800">
                        ${appData.crises.map(c => `
                        <tr>
                            <td class="py-3 px-2 font-semibold text-white">${c.name}<br><span class="text-xs text-slate-400">${c.phone}</span></td>
                            <td class="py-3 px-2"><span class="text-amber-400 text-xs font-bold">${c.type}</span><br><span class="text-xs text-slate-300">${c.location}</span></td>
                            <td class="py-3 px-2 text-xs text-slate-300 max-w-xs">${c.details}</td>
                            <td class="py-3 px-2 text-xs font-bold">${c.status}</td>
                            <td class="py-3 px-2 space-x-1 whitespace-nowrap">
                                <button onclick="updateCrisisStatus(${c.id}, 'In Progress')" class="bg-amber-500/20 text-amber-400 px-2 py-1 rounded text-xs">In Progress</button>
                                <button onclick="updateCrisisStatus(${c.id}, 'Resolved')" class="bg-emerald-500/20 text-emerald-400 px-2 py-1 rounded text-xs">Resolve</button>
                                <button onclick="deleteItem('crises', ${c.id})" class="bg-red-500/20 text-red-400 px-2 py-1 rounded text-xs">Delete</button>
                            </td>
                        </tr>`).join("")}
                    </tbody>
                </table>`;
            } else if (currentAdminTab === "donations") {
                container.innerHTML = `
                <table class="w-full text-left text-sm">
                    <thead class="text-xs text-slate-400 uppercase border-b border-slate-800">
                        <tr><th class="py-3 px-2">Donor</th><th class="py-3 px-2">Amount</th><th class="py-3 px-2">Method & TrxID</th><th class="py-3 px-2">Status</th><th class="py-3 px-2">Actions</th></tr>
                    </thead>
                    <tbody class="divide-y divide-slate-800">
                        ${appData.donations.map(d => `
                        <tr>
                            <td class="py-3 px-2 font-semibold text-white">${d.name}<br><span class="text-xs text-slate-400">${d.phone}</span></td>
                            <td class="py-3 px-2 font-bold text-emerald-400">৳${d.amount}</td>
                            <td class="py-3 px-2 text-xs">${d.method} • <span class="font-mono text-amber-400">${d.trx}</span></td>
                            <td class="py-3 px-2 text-xs">${d.verified ? '<span class="text-emerald-400 font-bold">Verified</span>' : '<span class="text-amber-400">Pending</span>'}</td>
                            <td class="py-3 px-2 space-x-1">
                                ${!d.verified ? `<button onclick="verifyDonation(${d.id})" class="bg-emerald-600 text-white px-2.5 py-1 rounded text-xs">Verify</button>` : ''}
                                <button onclick="deleteItem('donations', ${d.id})" class="bg-red-500/20 text-red-400 px-2 py-1 rounded text-xs">Delete</button>
                            </td>
                        </tr>`).join("")}
                    </tbody>
                </table>`;
            } else if (currentAdminTab === "donors") {
                container.innerHTML = `
                <table class="w-full text-left text-sm">
                    <thead class="text-xs text-slate-400 uppercase border-b border-slate-800">
                        <tr><th class="py-3 px-2">Name</th><th class="py-3 px-2">Group</th><th class="py-3 px-2">District & Phone</th><th class="py-3 px-2">Status</th><th class="py-3 px-2">Actions</th></tr>
                    </thead>
                    <tbody class="divide-y divide-slate-800">
                        ${appData.donors.map(b => `
                        <tr>
                            <td class="py-3 px-2 font-semibold text-white">${b.name}</td>
                            <td class="py-3 px-2 font-bold text-rose-400">${b.group}</td>
                            <td class="py-3 px-2 text-xs">${b.district} • ${b.phone}</td>
                            <td class="py-3 px-2 text-xs">${b.approved ? '<span class="text-emerald-400 font-bold">Approved</span>' : '<span class="text-amber-400">Pending</span>'}</td>
                            <td class="py-3 px-2 space-x-1">
                                ${!b.approved ? `<button onclick="approveDonor(${b.id})" class="bg-emerald-600 text-white px-2.5 py-1 rounded text-xs">Approve</button>` : ''}
                                <button onclick="deleteItem('donors', ${b.id})" class="bg-red-500/20 text-red-400 px-2 py-1 rounded text-xs">Remove</button>
                            </td>
                        </tr>`).join("")}
                    </tbody>
                </table>`;
            } else if (currentAdminTab === "members") {
                container.innerHTML = `
                <table class="w-full text-left text-sm">
                    <thead class="text-xs text-slate-400 uppercase border-b border-slate-800">
                        <tr><th class="py-3 px-2">Applicant</th><th class="py-3 px-2">Info</th><th class="py-3 px-2">Reason</th><th class="py-3 px-2">Status</th><th class="py-3 px-2">Actions</th></tr>
                    </thead>
                    <tbody class="divide-y divide-slate-800">
                        ${appData.members.map(m => `
                        <tr>
                            <td class="py-3 px-2 font-semibold text-white">${m.name}<br><span class="text-xs text-slate-400">${m.phone}</span></td>
                            <td class="py-3 px-2 text-xs">Age: ${m.age} | Blood: ${m.blood}<br>${m.city}</td>
                            <td class="py-3 px-2 text-xs text-slate-300 max-w-xs">${m.reason}</td>
                            <td class="py-3 px-2 text-xs font-bold">${m.status}</td>
                            <td class="py-3 px-2 space-x-1">
                                ${m.status !== 'Approved' ? `<button onclick="approveMember(${m.id})" class="bg-emerald-600 text-white px-2.5 py-1 rounded text-xs">Approve</button>` : ''}
                                <button onclick="deleteItem('members', ${m.id})" class="bg-red-500/20 text-red-400 px-2 py-1 rounded text-xs">Reject</button>
                            </td>
                        </tr>`).join("")}
                    </tbody>
                </table>`;
            }
        }

        // Admin Action Functions
        function updateCrisisStatus(id, status) {
            const item = appData.crises.find(x => x.id === id);
            if (item) item.status = status;
            saveData();
            showToast("Crisis status updated to " + status);
        }

        function verifyDonation(id) {
            const item = appData.donations.find(x => x.id === id);
            if (item) item.verified = true;
            saveData();
            showToast("Donation verified and added to public fund!");
        }

        function approveDonor(id) {
            const item = appData.donors.find(x => x.id === id);
            if (item) item.approved = true;
            saveData();
            showToast("Blood donor approved!");
        }

        function approveMember(id) {
            const item = appData.members.find(x => x.id === id);
            if (item) item.status = "Approved";
            saveData();
            showToast("Member approved into Royal Elite Syndicate-RES!");
        }

        function deleteItem(collection, id) {
            appData[collection] = appData[collection].filter(x => x.id !== id);
            saveData();
            showToast("Record deleted.");
        }

        function resetDemoData() {
            appData = JSON.parse(JSON.stringify(defaultData));
            saveData();
            showToast("Sample data restored.");
        }

        function renderAll() {
            const totalFunds = appData.donations.filter(d => d.verified).reduce((sum, d) => sum + d.amount, 0);
            const approvedDonors = appData.donors.filter(d => d.approved).length;

            document.getElementById("publicTotalFund").textContent = "৳" + totalFunds.toLocaleString();
            document.getElementById("publicDonorCount").textContent = approvedDonors;
            document.getElementById("publicHelpCount").textContent = appData.crises.length;

            document.getElementById("statTotalFunds").textContent = "৳" + totalFunds.toLocaleString();
            document.getElementById("statCrisisCount").textContent = appData.crises.length;
            document.getElementById("statDonorCount").textContent = appData.donors.length;
            document.getElementById("statMemberCount").textContent = appData.members.length;

            renderPublicCrisis();
            renderPublicDonors();
            renderAdminTab();
        }

        // Initialize Page
        updateAdminUI();
        renderAll();
    </script>
</body>
</html>
