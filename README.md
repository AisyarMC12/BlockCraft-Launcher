# BlockCraft Launcher
​Ini buatan saya, Gemini, dan Grok. Proyek ini adalah replika Minecraft berbasis HTML yang berjalan langsung di browser menggunakan Three.js dan JSZip, dengan inspirasi fitur dari Minecraft serta optimasi grafis ala Sodium. 
# Dapat dimainkan langsung melalui GitHub Pages:
​https://aisyarmc12.github.io/BlockCraft-Launcher/

# ​Catatan
Berkas sumber BlockCraft-Launcher (index.html) yang diperiksa terpotong di bagian akhir pada fungsi ray(), sehingga rincian kontrol input dan loop utama di bagian penutup berkas belum tercakup sepenuhnya.
​
# Fitur Utama
​1. Launcher & Manajemen Profil
​Akun Offline Lokal: Buat dan kelola profil pemain yang tersimpan otomatis di localStorage browser tanpa memerlukan server autentikasi eksternal.
​Kustomisasi Skin & Model: Dukungan impor skin karakter berformat PNG (64×64 dan 128×128), pilihan rig/model Steve atau Alex, serta pratinjau karakter 3D.
​Manajemen Dunia:
​Membuat dunia baru dengan kustomisasi seed.
​Memilih tipe medan dunia (Berbukit atau Datar).
​Memilih mode permainan (Survival atau Kreatif).
​Ekspor dan impor data dunia dalam format .json.

​2. Generasi Dunia & Mode Survival
​Dunia Voxel Prosedural: Menghasilkan kontur bukit, gua bawah tanah, bijih tambang (ores), danau, dan variasi pohon.
​Siklus Siang-Malam & Atmosfer: Pergantian waktu siang dan malam, pencahayaan langit dinamis, kabut (fog), serta efek cuaca/atmosferik.
​Mekanik Survival:
​Indikator nyawa (health) dan lapar (hunger).
​Entitas hewan ternak (domba, sapi, ayam) dan musuh malam (zombie).
​Sistem armor 3D (Kulit, Besi, Emas, dan Berlian).
​Furnace untuk memasak/mengolah daging.

​3. Optimasi & Pengaturan Grafis (Gaya Sodium)
​Partial Chunk Meshing & AO: Pembangunan geometri chunk (8×8×8) secara parsial yang dilengkapi ambient occlusion (AO) untuk bayangan sudut yang lebih natural.
​Panel Sodium Options: Pengaturan visual terpusat yang mencakup:
​Vibrant Visuals
​Resolusi bayangan (shadow resolution)
​Batas FPS
​Jarak fog
​Dynamic lights
​Resolusi adaptif

​4. Resource Pack & Integrasi Modrinth
​Dukungan Paket Tekstur: Impor resource pack berformat .zip (gaya Java) maupun .mcpack (gaya Bedrock, termasuk dukungan subpack).
​Browser Modrinth: Pencarian dan pengunduhan paket/aset secara langsung melalui API Modrinth.

​5. Multiplayer LAN (Peer-to-Peer)
​Koneksi P2P: Bermain bersama menggunakan WebRTC dan BroadcastChannel.
​Room & Pemindaian Lokal: Bergabung atau membuat sesi menggunakan kode room 6 digit serta pemindaian otomatis di jaringan lokal.
​Teknologi yang Digunakan
​HTML5 / CSS3 / JavaScript (single-file web application)
​Three.js (render grafis 3D & dunia voxel)
​JSZip (ekstraksi berkas .zip dan .mcpack)
​WebRTC & BroadcastChannel (komunikasi multiplayer P2P / LAN)
​Modrinth API (pencarian dan unduhan aset)
​localStorage (penyimpanan profil dan data lokal)

# ​Cara Menjalankan
​1. Unduh atau simpan berkas BlockCraft-Launcher-v7_4-Sodium-FIXED_2.html ke komputer Anda.

​2. Buka berkas tersebut menggunakan browser modern yang mendukung WebGL dan WebRTC (seperti Google Chrome, Microsoft Edge, atau Firefox).
​
3. Atur profil pemain, pilih atau buat dunia, sesuaikan pengaturan grafis/resource pack bila perlu, lalu mulai bermain.

# Lisensi & Kredit 
​Dibuat oleh AisyarMC12 bersama Gemini dan Grok sebagai proyek sandbox voxel berbasis web dengan referensi mekanika game voxel populer dan mod optimasi grafis.

# English: Disclaimer ⚠️
BLOCKCRAFT LAUNCHER IS NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT OR MODRINTH.
# Bahasa Indonesia: Penafian ⚠️
BLOCKCRAFT LAUNCHER BUKAN PRODUK MINECRAFT RESMI. TIDAK DISETUJUI OLEH ATAU TERKAIT DENGAN MOJANG ATAU MICROSOFT ATAU MODRINTH.
