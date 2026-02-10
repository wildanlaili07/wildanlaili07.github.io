<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sinergi Portal | Bandung Synergy FC</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script defer src="https://unpkg.com"></script>
    <link href="https://fonts.googleapis.com" rel="stylesheet">
    <style>
        [x-cloak] { display: none !important; }
        body { font-family: 'Inter', sans-serif; }
        h1, h2, nav { font-family: 'Oswald', sans-serif; }
    </style>
</head>
<body class="bg-gray-100" x-data="synergyApp()">

    <!-- NAVBAR -->
    <nav class="bg-black text-white sticky top-0 z-50 shadow-xl">
        <div class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="text-2xl font-bold tracking-tighter italic">BANDUNG <span class="text-blue-500">SYNERGY</span></div>
            <div class="flex items-center gap-4">
                <template x-if="!isLoggedIn">
                    <button @click="showLogin = true" class="bg-blue-600 px-5 py-1 rounded-full text-sm font-semibold hover:bg-blue-700 transition">LOGIN</button>
                </template>
                <template x-if="isLoggedIn">
                    <div class="flex items-center gap-4">
                        <span class="text-sm text-gray-400 hidden md:block">Halo, <strong class="text-white" x-text="userRole"></strong></span>
                        <button @click="logout()" class="text-sm text-red-500 font-bold border border-red-500 px-3 py-1 rounded hover:bg-red-500 hover:text-white transition">OUT</button>
                    </div>
                </template>
            </div>
        </div>
    </nav>

    <!-- MAIN CONTENT -->
    <main class="container mx-auto px-4 py-8">
        
        <!-- PUBLIC & MEMBER VIEW: JADWAL -->
        <section class="mb-12">
            <div class="flex justify-between items-end mb-6">
                <h2 class="text-3xl font-bold italic uppercase border-l-4 border-blue-600 pl-3">Jadwal Latihan & Tanding</h2>
                <template x-if="userRole === 'PENGURUS'">
                    <button @click="addMatch()" class="bg-green-600 text-white px-3 py-1 rounded text-xs font-bold">+ TAMBAH JADWAL</button>
                </template>
            </div>
            
            <div class="grid gap-4">
                <template x-for="(match, index) in matches" :key="index">
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-200 flex flex-wrap justify-between items-center hover:shadow-md transition">
                        <div class="w-full md:w-auto mb-3 md:mb-0">
                            <span class="block font-bold text-blue-600" x-text="match.date"></span>
                            <span class="text-xs text-gray-500 uppercase tracking-widest" x-text="match.type"></span>
                        </div>
                        <div class="flex-1 text-center font-bold text-lg italic uppercase" x-text="match.opponent"></div>
                        <div class="flex items-center gap-3">
                            <span class="text-sm font-semibold bg-gray-100 px-3 py-1 rounded" x-text="match.time"></span>
                            <template x-if="userRole === 'PENGURUS'">
                                <button @click="deleteMatch(index)" class="text-red-500 hover:bg-red-50 px-2 rounded">✕</button>
                            </template>
                        </div>
                    </div>
                </template>
            </div>
        </section>

        <!-- MEMBER ONLY: AREA PEMBAYARAN & STATUS -->
        <template x-if="isLoggedIn">
            <section class="bg-blue-900 text-white rounded-2xl p-8 shadow-2xl">
                <h2 class="text-2xl font-bold mb-4 italic">PORTAL MEMBER</h2>
                <div class="grid md:grid-cols-3 gap-6">
                    <div class="bg-white/10 p-4 rounded-lg">
                        <p class="text-xs opacity-60 uppercase">Status Keanggotaan</p>
                        <p class="text-xl font-bold text-green-400 italic">AKTIF</p>
                    </div>
                    <div class="bg-white/10 p-4 rounded-lg">
                        <p class="text-xs opacity-60 uppercase">Iuran Bulanan</p>
                        <p class="text-xl font-bold">LUNAS (Feb)</p>
                    </div>
                    <div class="bg-white/10 p-4 rounded-lg">
                        <p class="text-xs opacity-60 uppercase">Kehadiran Latihan</p>
                        <p class="text-xl font-bold italic">90%</p>
                    </div>
                </div>
            </section>
        </template>
    </main>

    <!-- MODAL LOGIN -->
    <div x-show="showLogin" x-cloak class="fixed inset-0 bg-black/80 backdrop-blur-sm flex items-center justify-center z-[60] p-4">
        <div class="bg-white w-full max-w-md rounded-2xl p-8 shadow-2xl" @click.away="showLogin = false">
            <h3 class="text-2xl font-bold mb-6 text-center italic">MASUK KE SINERGI PORTAL</h3>
            <div class="space-y-4">
                <input type="text" x-model="loginForm.username" placeholder="Username" class="w-full border p-3 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                <input type="password" x-model="loginForm.password" placeholder="Password" class="w-full border p-3 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                <button @click="handleLogin()" class="w-full bg-blue-600 text-white font-bold py-3 rounded-lg hover:bg-blue-700 transition">MASUK SEKARANG</button>
                <p class="text-[10px] text-gray-400 text-center uppercase tracking-tighter">Gunakan user: <strong>admin</strong> | pass: <strong>synergy123</strong></p>
            </div>
        </div>
    </div>

    <script>
        function synergyApp() {
            return {
                isLoggedIn: false,
                userRole: null, // MEMBER atau PENGURUS
                showLogin: false,
                loginForm: { username: '', password: '' },
                
                // Data Statis (Bisa dikembangkan jadi API)
                matches: [
                    { date: '15 Feb 2026', type: 'Latihan Rutin', opponent: 'Internal Game', time: '16:00' },
                    { date: '22 Feb 2026', type: 'Friendly Match', opponent: 'Bandung United', time: '08:00' }
                ],

                handleLogin() {
                    // Logic Simple Login
                    if(this.loginForm.username === 'admin' && this.loginForm.password === 'synergy123') {
                        this.isLoggedIn = true;
                        this.userRole = 'PENGURUS';
                        this.showLogin = false;
                    } else if(this.loginForm.username === 'member' && this.loginForm.password === 'synergy123') {
                        this.isLoggedIn = true;
                        this.userRole = 'MEMBER';
                        this.showLogin = false;
                    } else {
                        alert('Login Gagal! Cek panduan di bawah form.');
                    }
                },

                logout() {
                    this.isLoggedIn = false;
                    this.userRole = null;
                },

                addMatch() {
                    const opp = prompt("Nama Lawan/Agenda:");
                    if(opp) {
                        this.matches.push({
                            date: 'Baru ditambahkan',
                            type: 'Update Pengurus',
                            opponent: opp,
                            time: 'TBA'
                        });
                    }
                },

                deleteMatch(index) {
                    if(confirm("Hapus jadwal ini?")) {
                        this.matches.splice(index, 1);
                    }
                }
            }
        }
    </script>
</body>
</html>
