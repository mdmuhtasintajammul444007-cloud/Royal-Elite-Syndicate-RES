# Royal-Elite-Syndicate-RES
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Royal Elite Syndicate - RES | Community Funding, Blood & Crisis Relief</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap');
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: #09090b;
      color: #f4f4f5;
      scroll-behavior: smooth;
    }
    .font-royal { font-family: 'Cinzel', serif; }
    .gold-gradient {
      background: linear-gradient(135deg, #f59e0b 0%, #fbbf24 50%, #d97706 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .gold-btn {
      background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
      transition: all 0.25s ease;
    }
    .gold-btn:hover {
      transform: translateY(-1px);
      box-shadow: 0 10px 25px -5px rgba(245, 158, 11, 0.45);
    }
  </style>
</head>
<body class="antialiased selection:bg-amber-500 selection:text-black">

  <!-- Top Emergency Bar -->
  <div class="bg-red-950/80 border-b border-red-800/50 text-xs py-2 px-4">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2 text-red-200">
        <span class="inline-block w-2 h-2 rounded-full bg-red-500 animate-ping"></span>
        <span>24/7 Emergency Crisis & Blood Response Active</span>
      </div>
      <div class="flex items-center gap-4">
        <a href="https://wa.me/8801764077960" target="_blank" class="text-emerald-400 hover:text-emerald-300 font-semibold flex items-center gap-1.5">
          <i class="fa-brands fa-whatsapp text-sm"></i> +880 1764-077960
        </a>
        <a href="https://www.instagram.com/royalelitesyndicate.res?avpt=MW83bW01Mzlsb3hnbQ==" target="_blank" class="text-pink-400 hover:text-pink-300 font-semibold flex items-center gap-1.5">
          <i class="fa-brands fa-instagram text-sm"></i> @royalelitesyndicate.res
        </a>
      </div>
    </div>
  </div>

  <!-- Navbar -->
  <nav class="sticky top-0 z-40 bg-zinc-950/90 backdrop-blur-md border-b border-zinc-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <a href="#" class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-lg bg-gradient-to-br from-amber-500 to-amber-700 flex items-center justify-center text-black font-bold text-lg shadow-lg shadow-amber-500/20">
          RES
        </div>
        <div>
          <span class="font-royal font-bold text-base sm:text-lg tracking-wider gold-gradient block leading-none">ROYAL ELITE SYNDICATE</span>
          <span class="text-[10px] tracking-[0.2em] text-zinc-400 uppercase">Unity • Humanity • Action</span>
        </div>
      </a>

      <div class="hidden md:flex items-center gap-6 text-sm font-medium text-zinc-300">
        <a href="#crisis" class="hover:text-amber-400 transition">Crisis Help</a>
        <a href="#donate" class="hover:text-amber-400 transition">Donate Fund</a>
        <a href="#blood" class="hover:text-amber-400 transition">Blood Bank</a>
        <a href="#join" class="hover:text-amber-400 transition">Join RES</a>
      </div>

      <div class="flex items-center gap-2.5">
        <button onclick="openAdminModal()" class="px-3.5 py-1.5 rounded-lg bg-zinc-900 hover:bg-zinc-800 border border-amber-500/40 text-amber-400 text-xs sm:text-sm font-semibold flex items-center gap-2 transition">
          <i class="fa-solid fa-shield-halved"></i> Admin Panel
        </button>
      </div>
    </div>
  </nav>

  <!-- Hero Section -->
  <header class="relative overflow-hidden py-16 sm:py-24 px-4 border-b border-zinc-800/80">
    <div class="absolute inset-0 bg-[radial-gradient(circle_at_top,_rgba(245,158,11,0.12),_transparent_60%)] pointer-events-none"></div>
    <div class="max-w-5xl mx-auto text-center relative z-10">
      <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-500/10 border border-amber-500/30 text-amber-400 text-xs font-semibold mb-6">
        <i class="fa-solid fa-crown"></i> OFFICIAL COMMUNITY RELIEF & SYNDICATE PORTAL
      </div>
      <h1 class="font-royal text-3xl sm:text-5xl md:text-6xl font-extrabold tracking-tight text-white mb-6 leading-tight">
        Standing Together in Every <span class="gold-gradient">Crisis & Calamity</span>
      </h1>
      <p class="text-zinc-400 text-base sm:text-lg max-w-2xl mx-auto mb-8">
        <strong>Royal Elite Syndicate - RES</strong> is dedicated to rapid emergency disaster response, life-saving blood donation, financial relief for families in trouble, and youth empowerment.
      </p>
      <div class="flex flex-wrap items-center justify-center gap-4">
        <a href="#crisis" class="px-6 py-3.5 rounded-xl bg-red-600 hover:bg-red-500 text-white font-bold text-sm flex items-center gap-2 shadow-lg shadow-red-600/25 transition">
          <i class="fa-solid fa-triangle-exclamation"></i> Ask For Emergency Help
        </a>
        <a href="#donate" class="gold-btn px-6 py-3.5 rounded-xl text-black font-bold text-sm flex items-center gap-2">
          <i class="fa-solid fa-hand-holding-heart"></i> Donate Money
        </a>
        <a href="#blood" class="px-6 py-3.5 rounded-xl bg-zinc-900 hover:bg-zinc-800 border border-zinc-700 text-white font-semibold text-sm flex items-center gap-2 transition">
          <i class="fa-solid fa-droplet text-red-500"></i> Find / Donate Blood
        </a>
      </div>

      <!-- Quick Stats -->
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 mt-14 max-w-4xl mx-auto">
        <div class="bg-zinc-900/70 border border-zinc-800 p-4 rounded-2xl">
          <div id="stat-funds" class="text-2xl font-bold text-amber-400">৳ 1,45,000</div>
          <div class="text-xs text-zinc-400 mt-1">Relief Fund Raised</div>
        </div>
        <div class="bg-zinc-900/70 border border-zinc-800 p-4 rounded-2xl">
          <div id="stat-donors" class="text-2xl font-bold text-red-400">0</div>
          <div class="text-xs text-zinc-400 mt-1">Registered Blood Donors</div>
        </div>
        <div class="bg-zinc-900/70 border border-zinc-800 p-4 rounded-2xl">
          <div id="stat-crisis" class="text-2xl font-bold text-emerald-400">0</div>
          <div class="text-xs text-zinc-400 mt-1">Crisis Cases Handled</div>
        </div>
        <div class="bg-zinc-900/70 border border-zinc-800 p-4 rounded-2xl">
          <div id="stat-members" class="text-2xl font-bold text-sky-400">0</div>
          <div class="text-xs text-zinc-400 mt-1">Active RES Members</div>
        </div>
      </div>
    </div>
  </header>

  <!-- Section 1: Helping in All Crisis & Calamities -->
  <section id="crisis" class="py-16 px-4 max-w-7xl mx-auto border-b border-zinc-800/80">
    <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 gap-4">
      <div>
        <span class="text-red-400 font-bold text-xs uppercase tracking-widest">Emergency Response Unit</span>
        <h2 class="font-royal text-2xl sm:text-4xl font-bold text-white mt-1">Ask For Help in Any Crisis or Calamity</h2>
        <p class="text-zinc-400 text-sm mt-2 max-w-2xl">Flood, fire, medical emergency, accident, food shortage, or personal trouble—submit an alert below. Our syndicate volunteers respond immediately.</p>
      </div>
      <a href="https://wa.me/8801764077960?text=Assalamu%20Alaikum%20RES%20Team,%20I%20need%20urgent%20emergency%20help!" target="_blank" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-sm font-semibold w-fit transition">
        <i class="fa-brands fa-whatsapp text-lg"></i> Direct WhatsApp SOS
      </a>
    </div>

    <div class="grid lg:grid-cols-12 gap-8">
      <!-- Crisis Request Form -->
      <div class="lg:col-span-5 bg-zinc-900/80 border border-zinc-800 rounded-2xl p-6">
        <h3 class="text-lg font-bold text-white mb-4 flex items-center gap-2">
          <i class="fa-solid fa-bullhorn text-red-500"></i> Submit Emergency Help Request
        </h3>
        <form id="crisisForm" class="space-y-4">
          <div>
            <label class="block text-xs font-medium text-zinc-400 mb-1">Full Name *</label>
            <input type="text" id="cName" required placeholder="Enter victim or reporter name" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none" />
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-medium text-zinc-400 mb-1">Phone / WhatsApp *</label>
              <input type="tel" id="cPhone" required placeholder="017XXXXXXXX" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none" />
            </div>
            <div>
              <label class="block text-xs font-medium text-zinc-400 mb-1">Crisis Type *</label>
              <select id="cType" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                <option value="Flood / Natural Calamity">Flood / Natural Calamity</option>
                <option value="Medical / Hospital Emergency">Medical / Hospital Emergency</option>
                <option value="Fire / Accident Rescue">Fire / Accident Rescue</option>
                <option value="Food / Financial Distress">Food / Financial Distress</option>
                <option value="Security / Social Trouble">Security / Social Trouble</option>
              </select>
            </div>
          </div>
          <div>
            <label class="block text-xs font-medium text-zinc-400 mb-1">Exact Location / District *</label>
            <input type="text" id="cLocation" required placeholder="e.g., Shaheb Bazar, Rajshahi" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none" />
          </div>
          <div>
            <label class="block text-xs font-medium text-zinc-400 mb-1">Situation Details *</label>
            <textarea id="cDetails" rows="3" required placeholder="Describe what kind of help, medicine, rescue, or support is needed urgently..." class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none"></textarea>
          </div>
          <button type="submit" class="w-full py-3 rounded-xl bg-red-600 hover:bg-red-500 text-white font-bold text-sm transition">
            Send Distress Alert to RES Team
          </button>
        </form>
      </div>

      <!-- Live Crisis Feed -->
      <div class="lg:col-span-7">
        <div class="flex items-center justify-between mb-4">
          <h3 class="text-lg font-bold text-white">Live Crisis & Relief Feed</h3>
          <span class="text-xs text-zinc-400">Real-time syndicate response tracker</span>
        </div>
        <div id="crisisList" class="space-y-3 max-h-[470px] overflow-y-auto pr-1"></div>
      </div>
    </div>
  </section>

  <!-- Section 2: Money Donation & Funding -->
  <section id="donate" class="py-16 px-4 max-w-7xl mx-auto border-b border-zinc-800/80">
    <div class="text-center max-w-2xl mx-auto mb-12">
      <span class="text-amber-400 font-bold text-xs uppercase tracking-widest">Community Relief Treasury</span>
      <h2 class="font-royal text-2xl sm:text-4xl font-bold text-white mt-1">Fund & Donate For Humanity</h2>
      <p class="text-zinc-400 text-sm mt-2">100% of your contribution goes directly toward disaster relief packs, emergency medical bills, and orphan/family welfare.</p>
    </div>

    <div class="grid lg:grid-cols-12 gap-8">
      <!-- Donation Form -->
      <div class="lg:col-span-7 bg-zinc-900/80 border border-zinc-800 rounded-2xl p-6 sm:p-8">
        <div class="mb-6">
          <div class="flex justify-between text-xs font-semibold mb-2">
            <span class="text-amber-400">Emergency Relief Target: ৳ 2,50,000</span>
            <span id="fundPercent" class="text-zinc-300">58% Funded</span>
          </div>
          <div class="w-full h-3 bg-zinc-950 rounded-full overflow-hidden border border-zinc-800">
            <div id="fundProgressBar" class="h-full bg-gradient-to-r from-amber-500 to-yellow-400 rounded-full transition-all duration-500" style="width: 58%"></div>
          </div>
        </div>

        <!-- Payment Numbers Box -->
        <div class="bg-zinc-950 border border-amber-500/30 rounded-xl p-4 mb-6 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <div class="text-xs text-zinc-400">Official bKash / Nagad / Rocket (Personal/Send Money)</div>
            <div class="text-lg font-bold text-amber-400 tracking-wider mt-0.5">01764077960</div>
          </div>
          <button type="button" onclick="copyNumber('01764077960')" class="px-3.5 py-2 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-xs font-semibold text-white flex items-center gap-2 w-fit">
            <i class="fa-regular fa-copy"></i> Copy Number
          </button>
        </div>

        <form id="donationForm" class="space-y-4">
          <div>
            <label class="block text-xs font-medium text-zinc-400 mb-2">Select Amount (BDT ৳)</label>
            <div class="grid grid-cols-4 gap-2 mb-3">
              <button type="button" onclick="setAmount(500)" class="amt-btn py-2 rounded-lg bg-zinc-950 border border-zinc-800 hover:border-amber-500 text-sm font-semibold">৳ 500</button>
              <button type="button" onclick="setAmount(1000)" class="amt-btn py-2 rounded-lg bg-zinc-950 border border-zinc-800 hover:border-amber-500 text-sm font-semibold">৳ 1,000</button>
              <button type="button" onclick="setAmount(2500)" class="amt-btn py-2 rounded-lg bg-zinc-950 border border-zinc-800 hover:border-amber-500 text-sm font-semibold">৳ 2,500</button>
              <button type="button" onclick="setAmount(5000)" class="amt-btn py-2 rounded-lg bg-zinc-950 border border-zinc-800 hover:border-amber-500 text-sm font-semibold">৳ 5,000</button>
            </div>
            <input type="number" id="dAmount" required min="10" placeholder="Or enter custom amount in BDT" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none" />
          </div>

          <div class="grid sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-medium text-zinc-400 mb-1">Donor Name *</label>
              <input type="text" id="dName" required placeholder="Your Name (or Anonymous)" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none" />
            </div>
            <div>
              <label class="block text-xs font-medium text-zinc-400 mb-1">Payment Method *</label>
              <select id="dMethod" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                <option value="bKash">bKash</option>
                <option value="Nagad">Nagad</option>
                <option value="Rocket">Rocket</option>
                <option value="Bank Transfer">Bank Transfer</option>
              </select>
            </div>
          </div>

          <div class="grid sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-medium text-zinc-400 mb-1">Transaction ID (TrxID) *</label>
              <input type="text" id="dTrx" required placeholder="e.g., 9H7K2L8P" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none" />
            </div>
            <div>
              <label class="block text-xs font-medium text-zinc-400 mb-1">Fund Purpose</label>
              <select id="dPurpose" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none">
                <option value="General Crisis Relief">General Crisis Relief</option>
                <option value="Flood & Disaster Aid">Flood & Disaster Aid</option>
                <option value="Medical Treatment Fund">Medical Treatment Fund</option>
                <option value="Food & Winter Drive">Food & Winter Drive</option>
              </select>
            </div>
          </div>

          <button type="submit" class="gold-btn w-full py-3.5 rounded-xl text-black font-bold text-sm">
            Confirm & Submit Donation Record
          </button>
        </form>
      </div>

      <!-- Recent Contributors -->
      <div class="lg:col-span-5 bg-zinc-900/50 border border-zinc-800 rounded-2xl p-6">
        <h3 class="text-lg font-bold text-white mb-4 flex items-center gap-2">
          <i class="fa-solid fa-award text-amber-400"></i> Recent Generous Donors
        </h3>
        <div id="donationList" class="space-y-3 max-h-[430px] overflow-y-auto pr-1"></div>
      </div>
    </div>
  </section>

  <!-- Section 3: Blood Donation Registration & Live Donor Search -->
  <section id="blood" class="py-16 px-4 max-w-7xl mx-auto border-b border-zinc-800/80">
    <div class="mb-10">
      <span class="text-red-500 font-bold text-xs uppercase tracking-widest">Life Saver Network</span>
      <h2 class="font-royal text-2xl sm:text-4xl font-bold text-white mt-1">Blood Donation & Emergency Donor Bank</h2>
      <p class="text-zinc-400 text-sm mt-2">Register as a voluntary blood donor or search our verified community directory for urgent blood needs.</p>
    </div>

    <div class="grid lg:grid-cols-12 gap-8">
      <!-- Blood Donor Registration Form -->
      <div class="lg:col-span-5 bg-zinc-900/80 border border-zinc-800 rounded-2xl p-6">
        <h3 class="text-lg font-bold text-white mb-4 flex items-center gap-2">
          <i class="fa-solid fa-heart-pulse text-red-500"></i> Register as Blood Donor
        </h3>
        <form id="bloodForm" class="space-y-4">
          <div>
            <label class="block text-xs font-medium text-zinc-400 mb-1">Donor Full Name *</label>
            <input type="text" id="bName" required placeholder="Enter your full name" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-red-500 focus:outline-none" />
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-medium text-zinc-400 mb-1">Blood Group *</label>
              <select id="bGroup" required class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-red-500 focus:outline-none">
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
              <label class="block text-xs font-medium text-zinc-400 mb-1">Phone Number *</label>
              <input type="tel" id="bPhone" required placeholder="017XXXXXXXX" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-red-500 focus:outline-none" />
            </div>
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-medium text-zinc-400 mb-1">District / Area *</label>
              <input type="text" id="bDistrict" required placeholder="e.g., Rajshahi / Dhaka" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-red-500 focus:outline-none" />
            </div>
            <div>
              <label class="block text-xs font-medium text-zinc-400 mb-1">Last Donation Date</label>
              <input type="date" id="bLastDate" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-red-500 focus:outline-none" />
            </div>
          </div>
          <button type="submit" class="w-full py-3 rounded-xl bg-red-600 hover:bg-red-500 text-white font-bold text-sm transition">
            Complete Donor Registration
          </button>
        </form>
      </div>

      <!-- Donor Directory & Filter -->
      <div class="lg:col-span-7 bg-zinc-900/50 border border-zinc-800 rounded-2xl p-6">
        <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
          <h3 class="text-lg font-bold text-white">Available Blood Donors</h3>
          <div class="flex items-center gap-2">
            <select id="filterBloodGroup" onchange="renderDonors()" class="bg-zinc-950 border border-zinc-800 rounded-lg px-3 py-1.5 text-xs text-white">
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
            <input type="text" id="filterBloodCity" onkeyup="renderDonors()" placeholder="Search area..." class="bg-zinc-950 border border-zinc-800 rounded-lg px-3 py-1.5 text-xs text-white w-32 sm:w-40" />
          </div>
        </div>
        <div id="donorList" class="grid sm:grid-cols-2 gap-3 max-h-[380px] overflow-y-auto pr-1"></div>
      </div>
    </div>
  </section>

  <!-- Section 4: Join as a Member -->
  <section id="join" class="py-16 px-4 max-w-4xl mx-auto">
    <div class="bg-gradient-to-br from-zinc-900 to-zinc-950 border border-amber-500/30 rounded-3xl p-6 sm:p-10 shadow-2xl">
      <div class="text-center mb-8">
        <span class="text-amber-400 font-bold text-xs uppercase tracking-widest">Become Part of the Brotherhood</span>
        <h2 class="font-royal text-2xl sm:text-4xl font-bold text-white mt-1">Join Royal Elite Syndicate - RES</h2>
        <p class="text-zinc-400 text-sm mt-2">Apply to become an official volunteer and member. Serve humanity, lead relief missions, and stand for justice.</p>
      </div>

      <form id="memberForm" class="space-y-4">
        <div class="grid sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-medium text-zinc-400 mb-1">Full Name *</label>
            <input type="text" id="mName" required placeholder="Your Full Name" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-4 py-3 text-sm text-white focus:border-amber-500 focus:outline-none" />
          </div>
          <div>
            <label class="block text-xs font-medium text-zinc-400 mb-1">WhatsApp / Phone Number *</label>
            <input type="tel" id="mPhone" required placeholder="017XXXXXXXX" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-4 py-3 text-sm text-white focus:border-amber-500 focus:outline-none" />
          </div>
        </div>

        <div class="grid sm:grid-cols-3 gap-4">
          <div>
            <label class="block text-xs font-medium text-zinc-400 mb-1">Age *</label>
            <input type="number" id="mAge" required min="16" max="65" placeholder="e.g., 22" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-4 py-3 text-sm text-white focus:border-amber-500 focus:outline-none" />
          </div>
          <div>
            <label class="block text-xs font-medium text-zinc-400 mb-1">Blood Group *</label>
            <select id="mBlood" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-4 py-3 text-sm text-white focus:border-amber-500 focus:outline-none">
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
            <label class="block text-xs font-medium text-zinc-400 mb-1">City / District *</label>
            <input type="text" id="mCity" required placeholder="Your District" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-4 py-3 text-sm text-white focus:border-amber-500 focus:outline-none" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-medium text-zinc-400 mb-1">Preferred Wing / Role *</label>
          <select id="mRole" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-4 py-3 text-sm text-white focus:border-amber-500 focus:outline-none">
            <option value="Disaster & Crisis Rescue Volunteer">Disaster & Crisis Rescue Volunteer</option>
            <option value="Blood Donation & Medical Wing">Blood Donation & Medical Wing</option>
            <option value="Fundraising & Relief Distribution">Fundraising & Relief Distribution</option>
            <option value="Media, IT & Social Awareness">Media, IT & Social Awareness</option>
          </select>
        </div>

        <div>
          <label class="block text-xs font-medium text-zinc-400 mb-1">Why do you want to join Royal Elite Syndicate-RES?</label>
          <textarea id="mReason" rows="3" required placeholder="Tell us briefly about your motivation to help the community..." class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-4 py-3 text-sm text-white focus:border-amber-500 focus:outline-none"></textarea>
        </div>

        <button type="submit" class="gold-btn w-full py-3.5 rounded-xl text-black font-bold text-sm">
          Submit Membership Application
        </button>
      </form>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-zinc-950 border-t border-zinc-800 py-12 px-4 mt-12">
    <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6">
      <div>
        <div class="font-royal text-xl font-bold gold-gradient">ROYAL ELITE SYNDICATE - RES</div>
        <p class="text-xs text-zinc-400 mt-1">Community Funding, Blood Donation & Rapid Crisis Response Network.</p>
      </div>
      <div class="flex flex-wrap items-center gap-4">
        <a href="https://wa.me/8801764077960" target="_blank" class="px-4 py-2 rounded-xl bg-emerald-600/20 border border-emerald-500/40 text-emerald-400 hover:bg-emerald-600/30 text-sm font-semibold flex items-center gap-2 transition">
          <i class="fa-brands fa-whatsapp"></i> WhatsApp: 01764077960
        </a>
        <a href="https://www.instagram.com/royalelitesyndicate.res?avpt=MW83bW01Mzlsb3hnbQ==" target="_blank" class="px-4 py-2 rounded-xl bg-pink-600/20 border border-pink-500/40 text-pink-400 hover:bg-pink-600/30 text-sm font-semibold flex items-center gap-2 transition">
          <i class="fa-brands fa-instagram"></i> Instagram Official
        </a>
      </div>
    </div>
    <div class="text-center text-xs text-zinc-600 mt-8">
      © 2026 Royal Elite Syndicate - RES. All Rights Reserved.
    </div>
  </footer>

  <!-- Admin Dashboard Modal -->
  <div id="adminModal" class="fixed inset-0 z-50 hidden bg-black/85 backdrop-blur-sm overflow-y-auto p-4">
    <div class="max-w-6xl mx-auto bg-zinc-900 border border-zinc-700 rounded-2xl shadow-2xl my-8 overflow-hidden">
      <!-- Admin Header -->
      <div class="bg-zinc-950 px-6 py-4 border-b border-zinc-800 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <i class="fa-solid fa-shield-halved text-amber-400 text-xl"></i>
          <div>
            <h3 class="font-royal font-bold text-white text-lg">RES Command & Admin Dashboard</h3>
            <p class="text-xs text-zinc-400">Manage Crisis Requests, Donations, Blood Donors & Member Approvals</p>
          </div>
        </div>
        <button onclick="closeAdminModal()" class="w-8 h-8 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-zinc-300 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <!-- Login Gate -->
      <div id="adminLoginBox" class="p-8 max-w-md mx-auto text-center">
        <div class="w-14 h-14 rounded-2xl bg-amber-500/10 border border-amber-500/30 text-amber-400 flex items-center justify-center text-2xl mx-auto mb-4">
          <i class="fa-solid fa-lock"></i>
        </div>
        <h4 class="text-lg font-bold text-white mb-1">Admin Authentication</h4>
        <p class="text-xs text-zinc-400 mb-4">Enter Syndicate Admin Passcode (Default: <code class="text-amber-400">RES2026</code>)</p>
        <input type="password" id="adminPassInput" placeholder="Enter Passcode" class="w-full bg-zinc-950 border border-zinc-800 rounded-xl px-4 py-2.5 text-sm text-white text-center mb-3 focus:border-amber-500 focus:outline-none" />
        <div class="flex gap-2">
          <button onclick="verifyAdmin()" class="gold-btn flex-1 py-2.5 rounded-xl text-black font-bold text-sm">Unlock Dashboard</button>
          <button onclick="demoUnlock()" class="px-4 py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-xs font-semibold text-zinc-200">Quick Demo</button>
        </div>
      </div>

      <!-- Admin Content Area -->
      <div id="adminContent" class="hidden p-6">
        <div class="flex flex-wrap gap-2 border-b border-zinc-800 pb-4 mb-6">
          <button onclick="switchAdminTab('crisis')" class="admin-tab-btn px-4 py-2 rounded-lg bg-amber-500 text-black font-bold text-xs" data-tab="crisis">Crisis Alerts</button>
          <button onclick="switchAdminTab('donations')" class="admin-tab-btn px-4 py-2 rounded-lg bg-zinc-800 text-zinc-300 font-semibold text-xs" data-tab="donations">Donations</button>
          <button onclick="switchAdminTab('members')" class="admin-tab-btn px-4 py-2 rounded-lg bg-zinc-800 text-zinc-300 font-semibold text-xs" data-tab="members">Member Applications</button>
          <button onclick="switchAdminTab('donors')" class="admin-tab-btn px-4 py-2 rounded-lg bg-zinc-800 text-zinc-300 font-semibold text-xs" data-tab="donors">Blood Donors</button>
        </div>
        <div id="adminTabView" class="overflow-x-auto"></div>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden bg-zinc-900 border border-amber-500/50 text-white px-5 py-3.5 rounded-xl shadow-2xl text-sm font-medium flex items-center gap-3">
    <i class="fa-solid fa-circle-check text-amber-400 text-lg"></i>
    <span id="toastMsg">Action successful!</span>
  </div>

  <script>
    // Initial Seed Data stored in localStorage
    const defaultData = {
      crisis: [
        { id: 1, name: "Tariqul Islam", phone: "01711223344", type: "Flood / Natural Calamity", location: "Bagmara, Rajshahi", details: "12 families stranded due to embankment overflow; urgent dry food and drinking water needed.", status: "Dispatched", time: "2 hours ago" },
        { id: 2, name: "Sumaiya Akter", phone: "01819887766", type: "Medical / Hospital Emergency", location: "Rajshahi Medical College", details: "Urgent surgery support and 2 bags of O- blood required for accident patient.", status: "Resolved", time: "5 hours ago" }
      ],
      donations: [
        { id: 1, name: "Farhan Sadik", amount: 5000, method: "bKash", trx: "9A8B7C6D", purpose: "Flood & Disaster Aid", verified: true },
        { id: 2, name: "Anonymous Member", amount: 10000, method: "Nagad", trx: "4X5Y6Z1W", purpose: "General Crisis Relief", verified: true },
        { id: 3, name: "Nusrat Jahan", amount: 2500, method: "bKash", trx: "7M3N9P2Q", purpose: "Medical Treatment Fund", verified: false }
      ],
      donors: [
        { id: 1, name: "Ariful Islam", group: "O+", phone: "01764077960", district: "Rajshahi", lastDate: "2025-11-10", available: true },
        { id: 2, name: "Tanvir Ahmed", group: "A+", phone: "01712345678", district: "Dhaka", lastDate: "2026-01-15", available: true },
        { id: 3, name: "Sabbir Hossain", group: "B+", phone: "01987654321", district: "Rajshahi", lastDate: "2025-12-01", available: true },
        { id: 4, name: "Mehedi Hasan", group: "O-", phone: "01611223344", district: "Bogura", lastDate: "2026-02-02", available: true }
      ],
      members: [
        { id: 1, name: "Rafiqul Alam", phone: "01755443322", age: 23, blood: "B+", city: "Rajshahi", role: "Disaster & Crisis Rescue Volunteer", reason: "Want to stand beside helpless people during floods and emergencies.", status: "Approved" }
      ],
      baseFund: 127500
    };

    let state = JSON.parse(localStorage.getItem('res_portal_data')) || defaultData;
    let currentAdminTab = 'crisis';

    function saveState() {
      localStorage.setItem('res_portal_data', JSON.stringify(state));
      updateAllUI();
    }

    function showToast(msg) {
      const toast = document.getElementById('toast');
      document.getElementById('toastMsg').textContent = msg;
      toast.classList.remove('hidden');
      setTimeout(() => toast.classList.add('hidden'), 3500);
    }

    function copyNumber(num) {
      navigator.clipboard.writeText(num);
      showToast('Copied ' + num + ' to clipboard!');
    }

    function setAmount(val) {
      document.getElementById('dAmount').value = val;
    }

    // Render Crisis Feed
    function renderCrisis() {
      const container = document.getElementById('crisisList');
      container.innerHTML = state.crisis.map(c => {
        const badgeColor = c.status === 'Resolved' ? 'bg-emerald-500/20 text-emerald-400 border-emerald-500/30'
          : c.status === 'Dispatched' ? 'bg-amber-500/20 text-amber-400 border-amber-500/30'
          : 'bg-red-500/20 text-red-400 border-red-500/30';
        return `
          <div class="bg-zinc-900/90 border border-zinc-800 rounded-xl p-4">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
              <span class="text-xs font-bold text-red-400 uppercase tracking-wider">${c.type}</span>
              <span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold border ${badgeColor}">${c.status}</span>
            </div>
            <p class="text-sm text-zinc-200 mb-3">${c.details}</p>
            <div class="flex flex-wrap items-center justify-between text-xs text-zinc-400 gap-2 pt-2 border-t border-zinc-800/80">
              <span><i class="fa-solid fa-location-dot text-amber-400 mr-1"></i> ${c.location} • <strong>${c.name}</strong></span>
              <a href="tel:${c.phone}" class="text-emerald-400 hover:underline font-semibold"><i class="fa-solid fa-phone mr-1"></i> ${c.phone}</a>
            </div>
          </div>
        `;
      }).join('');
    }

    // Render Donations & Fund Stats
    function renderDonations() {
      const totalDonated = state.baseFund + state.donations.reduce((sum, d) => sum + Number(d.amount), 0);
      const target = 250000;
      const pct = Math.min(100, Math.round((totalDonated / target) * 100));

      document.getElementById('stat-funds').textContent = '৳ ' + totalDonated.toLocaleString();
      document.getElementById('fundPercent').textContent = pct + '% Funded';
      document.getElementById('fundProgressBar').style.width = pct + '%';

      const container = document.getElementById('donationList');
      container.innerHTML = state.donations.map(d => `
        <div class="bg-zinc-950 border border-zinc-800/90 rounded-xl p-3.5 flex items-center justify-between">
          <div>
            <div class="font-bold text-sm text-white flex items-center gap-2">
              ${d.name}
              ${d.verified ? '<i class="fa-solid fa-circle-check text-emerald-400 text-xs" title="Verified"></i>' : '<span class="text-[10px] text-amber-400">(Pending)</span>'}
            </div>
            <div class="text-xs text-zinc-400 mt-0.5">${d.purpose} • via ${d.method}</div>
          </div>
          <div class="text-right">
            <div class="font-bold text-amber-400 text-sm">৳ ${Number(d.amount).toLocaleString()}</div>
            <div class="text-[10px] text-zinc-500">Trx: ${d.trx}</div>
          </div>
        </div>
      `).join('');
    }

    // Render Blood Donors
    function renderDonors() {
      const groupFilter = document.getElementById('filterBloodGroup').value;
      const cityFilter = document.getElementById('filterBloodCity').value.toLowerCase();

      const filtered = state.donors.filter(d => {
        const matchGroup = groupFilter === 'ALL' || d.group === groupFilter;
        const matchCity = d.district.toLowerCase().includes(cityFilter);
        return matchGroup && matchCity;
      });

      const container = document.getElementById('donorList');
      if (filtered.length === 0) {
        container.innerHTML = `<div class="col-span-2 text-center text-sm text-zinc-500 py-8">No donors found matching this filter.</div>`;
        return;
      }

      container.innerHTML = filtered.map(d => `
        <div class="bg-zinc-950 border border-zinc-800 rounded-xl p-3.5 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <div class="w-11 h-11 rounded-xl bg-red-600/20 border border-red-500/40 text-red-400 font-extrabold text-sm flex items-center justify-center">
              ${d.group}
            </div>
            <div>
              <div class="font-bold text-sm text-white">${d.name}</div>
              <div class="text-xs text-zinc-400"><i class="fa-solid fa-location-dot text-zinc-500 mr-1"></i>${d.district}</div>
              <span class="inline-block mt-1 text-[10px] px-2 py-0.5 rounded-full ${d.available ? 'bg-emerald-500/15 text-emerald-400' : 'bg-zinc-800 text-zinc-400'}">
                ${d.available ? 'Ready to Donate' : 'Resting'}
              </span>
            </div>
          </div>
          <a href="tel:${d.phone}" class="w-9 h-9 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white flex items-center justify-center transition" title="Call Donor">
            <i class="fa-solid fa-phone text-xs"></i>
          </a>
        </div>
      `).join('');
    }

    function updateAllUI() {
      renderCrisis();
      renderDonations();
      renderDonors();
      document.getElementById('stat-donors').textContent = state.donors.length;
      document.getElementById('stat-crisis').textContent = state.crisis.length;
      document.getElementById('stat-members').textContent = state.members.filter(m => m.status === 'Approved').length;
      if (!document.getElementById('adminContent').classList.contains('hidden')) {
        renderAdminTab();
      }
    }

    // Form Submissions
    document.getElementById('crisisForm').addEventListener('submit', e => {
      e.preventDefault();
      state.crisis.unshift({
        id: Date.now(),
        name: document.getElementById('cName').value,
        phone: document.getElementById('cPhone').value,
        type: document.getElementById('cType').value,
        location: document.getElementById('cLocation').value,
        details: document.getElementById('cDetails').value,
        status: 'Urgent Pending',
        time: 'Just now'
      });
      e.target.reset();
      saveState();
      showToast('Emergency alert dispatched to Royal Elite Syndicate!');
    });

    document.getElementById('donationForm').addEventListener('submit', e => {
      e.preventDefault();
      state.donations.unshift({
        id: Date.now(),
        name: document.getElementById('dName').value,
        amount: Number(document.getElementById('dAmount').value),
        method: document.getElementById('dMethod').value,
        trx: document.getElementById('dTrx').value,
        purpose: document.getElementById('dPurpose').value,
        verified: false
      });
      e.target.reset();
      saveState();
      showToast('Thank you! Donation submitted for admin verification.');
    });

    document.getElementById('bloodForm').addEventListener('submit', e => {
      e.preventDefault();
      state.donors.unshift({
        id: Date.now(),
        name: document.getElementById('bName').value,
        group: document.getElementById('bGroup').value,
        phone: document.getElementById('bPhone').value,
        district: document.getElementById('bDistrict').value,
        lastDate: document.getElementById('bLastDate').value || 'N/A',
        available: true
      });
      e.target.reset();
      saveState();
      showToast('Registered as an official RES Blood Donor!');
    });

    document.getElementById('memberForm').addEventListener('submit', e => {
      e.preventDefault();
      state.members.unshift({
        id: Date.now(),
        name: document.getElementById('mName').value,
        phone: document.getElementById('mPhone').value,
        age: document.getElementById('mAge').value,
        blood: document.getElementById('mBlood').value,
        city: document.getElementById('mCity').value,
        role: document.getElementById('mRole').value,
        reason: document.getElementById('mReason').value,
        status: 'Pending'
      });
      e.target.reset();
      saveState();
      showToast('Membership application received! Admin will review shortly.');
    });

    // Admin Modal Controls
    function openAdminModal() {
      document.getElementById('adminModal').classList.remove('hidden');
    }
    function closeAdminModal() {
      document.getElementById('adminModal').classList.add('hidden');
    }
    function verifyAdmin() {
      const pass = document.getElementById('adminPassInput').value;
      if (pass === 'RES2026' || pass === 'admin') {
        demoUnlock();
      } else {
        showToast('Invalid passcode! Hint: RES2026');
      }
    }
    function demoUnlock() {
      document.getElementById('adminLoginBox').classList.add('hidden');
      document.getElementById('adminContent').classList.remove('hidden');
      renderAdminTab();
      showToast('Welcome to RES Admin Command Center');
    }

    function switchAdminTab(tab) {
      currentAdminTab = tab;
      document.querySelectorAll('.admin-tab-btn').forEach(btn => {
        if (btn.dataset.tab === tab) {
          btn.className = 'admin-tab-btn px-4 py-2 rounded-lg bg-amber-500 text-black font-bold text-xs';
        } else {
          btn.className = 'admin-tab-btn px-4 py-2 rounded-lg bg-zinc-800 text-zinc-300 font-semibold text-xs';
        }
      });
      renderAdminTab();
    }

    function renderAdminTab() {
      const view = document.getElementById('adminTabView');
      if (currentAdminTab === 'crisis') {
        view.innerHTML = `
          <table class="w-full text-left text-xs">
            <thead class="bg-zinc-950 text-zinc-400 uppercase">
              <tr><th class="p-3">Victim/Reporter</th><th class="p-3">Type & Location</th><th class="p-3">Details</th><th class="p-3">Status</th><th class="p-3">Actions</th></tr>
            </thead>
            <tbody class="divide-y divide-zinc-800">
              ${state.crisis.map(c => `
                <tr>
                  <td class="p-3 font-semibold text-white">${c.name}<br><span class="text-zinc-400 font-normal">${c.phone}</span></td>
                  <td class="p-3"><span class="text-red-400 font-semibold">${c.type}</span><br>${c.location}</td>
                  <td class="p-3 max-w-xs text-zinc-300">${c.details}</td>
                  <td class="p-3 font-bold text-amber-400">${c.status}</td>
                  <td class="p-3 space-x-1">
                    <button onclick="updateCrisisStatus(${c.id}, 'Dispatched')" class="px-2 py-1 rounded bg-amber-600 text-black font-bold">Dispatch</button>
                    <button onclick="updateCrisisStatus(${c.id}, 'Resolved')" class="px-2 py-1 rounded bg-emerald-600 text-white font-bold">Resolve</button>
                    <button onclick="deleteItem('crisis', ${c.id})" class="px-2 py-1 rounded bg-red-600/30 text-red-400">Delete</button>
                  </td>
                </tr>
              `).join('')}
            </tbody>
          </table>
        `;
      } else if (currentAdminTab === 'donations') {
        view.innerHTML = `
          <table class="w-full text-left text-xs">
            <thead class="bg-zinc-950 text-zinc-400 uppercase">
              <tr><th class="p-3">Donor</th><th class="p-3">Amount</th><th class="p-3">Method & TrxID</th><th class="p-3">Purpose</th><th class="p-3">Action</th></tr>
            </thead>
            <tbody class="divide-y divide-zinc-800">
              ${state.donations.map(d => `
                <tr>
                  <td class="p-3 font-bold text-white">${d.name}</td>
                  <td class="p-3 text-amber-400 font-bold">৳ ${d.amount}</td>
                  <td class="p-3">${d.method} • <code class="text-zinc-300">${d.trx}</code></td>
                  <td class="p-3">${d.purpose}</td>
                  <td class="p-3 space-x-1">
                    <button onclick="toggleVerifyDonation(${d.id})" class="px-2.5 py-1 rounded ${d.verified ? 'bg-emerald-600 text-white' : 'bg-amber-500 text-black font-bold'}">
                      ${d.verified ? 'Verified' : 'Verify Now'}
                    </button>
                    <button onclick="deleteItem('donations', ${d.id})" class="px-2 py-1 rounded bg-red-600/30 text-red-400">Remove</button>
                  </td>
                </tr>
              `).join('')}
            </tbody>
          </table>
        `;
      } else if (currentAdminTab === 'members') {
        view.innerHTML = `
          <table class="w-full text-left text-xs">
            <thead class="bg-zinc-950 text-zinc-400 uppercase">
              <tr><th class="p-3">Applicant</th><th class="p-3">Info</th><th class="p-3">Wing</th><th class="p-3">Status</th><th class="p-3">Action</th></tr>
            </thead>
            <tbody class="divide-y divide-zinc-800">
              ${state.members.map(m => `
                <tr>
                  <td class="p-3 font-bold text-white">${m.name}<br><span class="text-zinc-400 font-normal">${m.phone}</span></td>
                  <td class="p-3">Age: ${m.age} | Blood: <strong class="text-red-400">${m.blood}</strong><br>${m.city}</td>
                  <td class="p-3">${m.role}</td>
                  <td class="p-3 font-bold ${m.status === 'Approved' ? 'text-emerald-400' : 'text-amber-400'}">${m.status}</td>
                  <td class="p-3 space-x-1">
                    <button onclick="approveMember(${m.id})" class="px-2.5 py-1 rounded bg-emerald-600 text-white font-bold">Approve</button>
                    <button onclick="deleteItem('members', ${m.id})" class="px-2 py-1 rounded bg-red-600/30 text-red-400">Reject</button>
                  </td>
                </tr>
              `).join('')}
            </tbody>
          </table>
        `;
      } else if (currentAdminTab === 'donors') {
        view.innerHTML = `
          <table class="w-full text-left text-xs">
            <thead class="bg-zinc-950 text-zinc-400 uppercase">
              <tr><th class="p-3">Donor Name</th><th class="p-3">Group</th><th class="p-3">District</th><th class="p-3">Phone</th><th class="p-3">Action</th></tr>
            </thead>
            <tbody class="divide-y divide-zinc-800">
              ${state.donors.map(d => `
                <tr>
                  <td class="p-3 font-bold text-white">${d.name}</td>
                  <td class="p-3 text-red-400 font-bold">${d.group}</td>
                  <td class="p-3">${d.district}</td>
                  <td class="p-3">${d.phone}</td>
                  <td class="p-3 space-x-1">
                    <button onclick="toggleDonorAvail(${d.id})" class="px-2.5 py-1 rounded bg-zinc-800 text-zinc-200">
                      ${d.available ? 'Set Resting' : 'Set Ready'}
                    </button>
                    <button onclick="deleteItem('donors', ${d.id})" class="px-2 py-1 rounded bg-red-600/30 text-red-400">Delete</button>
                  </td>
                </tr>
              `).join('')}
            </tbody>
          </table>
        `;
      }
    }

    function updateCrisisStatus(id, status) {
      const item = state.crisis.find(c => c.id === id);
      if (item) item.status = status;
      saveState();
    }
    function toggleVerifyDonation(id) {
      const item = state.donations.find(d => d.id === id);
      if (item) item.verified = !item.verified;
      saveState();
    }
    function approveMember(id) {
      const item = state.members.find(m => m.id === id);
      if (item) item.status = 'Approved';
      saveState();
    }
    function toggleDonorAvail(id) {
      const item = state.donors.find(d => d.id === id);
      if (item) item.available = !item.available;
      saveState();
    }
    function deleteItem(collection, id) {
      state[collection] = state[collection].filter(x => x.id !== id);
      saveState();
    }

    // Initialize
    updateAllUI();
  </script>
</body>
</html>
