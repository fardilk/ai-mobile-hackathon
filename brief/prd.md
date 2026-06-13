Product Requirements Document (PRD)
Product: AI-Powered VIP Sales & OTC Queue Management System

Document Owner: Senior Product Manager

Date: 13 Juni 2026

Status: Draft / Pending Executive Approval

1. Executive Summary & Product Vision
Product Vision: Mengotomatiskan dan memprioritaskan alur komunikasi klien High-Net-Worth (HNWI) dan Institusional dalam ekosistem aset digital secara real-time, memastikan setiap permintaan likuiditas besar (fiat-to-stablecoin atau sebaliknya) ditangani dengan kecepatan dan presisi tinggi oleh tim VIP Sales.

Executive Summary: Dalam lanskap aset digital, waktu adalah likuiditas. Sistem antrean First-Come, First-Served (FIFO) yang saat ini digunakan menyebabkan bottleneck kritis. Saat volatilitas pasar tinggi, klien VIP (seperti crypto whales, Web3 founders, atau Family Offices) yang ingin melakukan transaksi minting/redeeming dalam volume jutaan dolar sering kali tertahan karena tim Sales (hanya 2 orang) sedang sibuk menangani pertanyaan dasar atau compliance check dari prospek lain.

PRD ini merancang sistem AI-Powered Priority Queue & Sales Co-Pilot untuk menggantikan FIFO dengan prioritas berbasis bobot nilai (Volume Transaksi & Urgensi). Melalui integrasi AI Concierge untuk ekstraksi intensi transaksi dan proses Soft-KYC, serta Dashboard komprehensif bagi tim Sales, sistem ini dirancang untuk meminimalisir waktu tunggu (latency) operasional, mencegah hilangnya momentum pasar bagi klien, dan memaksimalkan Gross Transaction Value (GTV) yang berhasil dieksekusi oleh perusahaan.

2. Target Audience (Internal & External)
External Users
VIP Clients & Institutions (HNWI, Web3 Treasury, Crypto Whales): Entitas yang membutuhkan layanan block trades atau pencetakan/penebusan stablecoin (XSGD/XIDR) bervolume tinggi. Mereka menuntut eksekusi instan, spread yang kompetitif, dan gesekan yang minimal.

Internal Users
VIP Sales / OTC Trading Desk (2 Seat): Profesional yang memfasilitasi negosiasi nilai tukar, ketersediaan likuiditas, dan penyelesaian transaksi OTC. Mereka membutuhkan visibilitas instan terhadap intent klien dan otomasi pencatatan data.

Operations & Compliance Leadership: Membutuhkan pemantauan metrik funnel penjualan, kecepatan penyelesaian transaksi, dan jejak audit kepatuhan.

3. Problem Statement & Current vs. Future State
The Problem: Volatilitas pasar kripto menuntut eksekusi cepat. Antrean FIFO membuat transaksi bernilai $5M yang mendesak berisiko batal (klien beralih ke competitor atau kehilangan momentum) hanya karena tim Sales sedang melayani klien yang menanyakan status verifikasi dasar. Tim Sales juga membuang terlalu banyak waktu untuk menanyakan data wallet dan Source of Funds (SoF) secara manual sebelum negosiasi spread dimulai.

Current vs. Future State
Area	Current State (Manual & FIFO)	Future State (AI-Driven & Dynamic)
Routing Logic	Berdasarkan waktu pesan masuk (Linear).	Dinamis: Berdasarkan Estimasi Volume Transaksi (USDC/XSGD/XIDR) & Urgensi pasar.
Initial Touchpoint	Klien menunggu Sales merespons secara manual.	AI Concierge langsung merespons, menanyakan nominal block trade, arah transaksi, dan wallet address.
Sales Workflow	Cek harga market/spread di sistem terpisah, ketik penawaran manual.	Sales Co-Pilot memunculkan perhitungan harga real-time dan batasan spread langsung di dalam layar chat.
Data Synchronization	Input manual ke CRM / trade ticket setelah kesepakatan.	Transmisi data persetujuan langsung membentuk draft transaction di backend sistem ERP/CRM.
4. Key Features & Requirements
Epic 1: Volume-Based Smart Routing & Queue Engine
Mesin aturan yang secara dinamis mengatur ulang posisi antrean berdasarkan skor potensi.

User Story 1.1 (Dynamic Re-ranking): Sebagai representatif OTC, saya ingin antrean obrolan berubah secara real-time di dashboard saya, memprioritaskan klien yang mengindikasikan volume mint/redeem di atas $1M SGD agar saya tidak melewatkan transaksi high-ticket.

User Story 1.2 (Market Volatility Trigger): Sebagai sistem, saya harus memberikan flagging darurat (visual warna merah) pada klien yang menyebutkan kata kunci spesifik ("urgent", "drop", "liquidate") dikombinasikan dengan indikasi nominal besar.

Epic 2: Web3 AI Concierge (Intake & Pre-Compliance)
Bot NLP untuk melakukan kualifikasi transaksi tanpa mengorbankan kecepatan.

User Story 2.1 (Intent Capture): Sebagai klien, saya ingin disambut seketika oleh asisten virtual yang langsung mengidentifikasi apakah saya ingin melakukan Fiat-to-Crypto atau Crypto-to-Fiat, serta estimasi nominalnya.

User Story 2.2 (Soft-KYC & Travel Rule Prep): Sebagai sistem, saya harus mengumpulkan informasi wajib (seperti alamat wallet tujuan dan sumber dana dasar) secara konversasional sebelum meneruskan sesi obrolan ke agen Sales.

User Story 2.3 (Seamless Handoff): Sebagai klien VIP, saya ingin transisi ke manusia terasa alami tanpa harus mengulangi nominal transaksi dan wallet address saya.

Epic 3: OTC Sales Co-Pilot Command Center
Antarmuka bagi tim internal yang menggabungkan komunikasi, intelijen bisnis, dan alat kuantisasi.

User Story 3.1 (Live Spread Calculation): Sebagai Sales, saya ingin melihat referensi perhitungan pricing (termasuk lantai spread dan estimasi slippage) di panel samping saat saya sedang chat dengan klien, tanpa harus membuka jendela kalkulasi lain.

User Story 3.2 (Automated Reply Generation): Sebagai Sales, saya ingin satu klik (atau pintasan keyboard) untuk mengirimkan draft kuotasi harga yang sudah dirangkai rapi secara otomatis oleh AI berdasarkan indikasi awal dari klien.

User Story 3.3 (Trade Ticket Generation): Sebagai Sales, ketika klien setuju, saya ingin menekan satu tombol untuk mentransfer seluruh parameter negosiasi (Harga, Volume, Wallet, Entitas) menjadi draft invoice atau instruksi settlement.

Epic 4: Technical & System Architecture
Memastikan latensi yang sangat rendah dan integritas data yang absolut.

Real-time Data Sync: Sistem harus menggunakan WebSockets atau event-driven architecture (seperti Kafka) untuk memperbarui status queue seketika. Hubungan kardinalitas antara tabel obrolan, tabel klien (CRM), dan tabel transaksi (ERP) harus terstruktur dengan model relasional yang efisien (menghindari ambiguitas banyak-ke-banyak saat menarik log transaksi historis ke dalam layar chat).

Dashboard & Analytics Tracking: Database khusus untuk analitik yang mencatat timestamp tiap tahapan funnel (Masuk antrean -> Disapa AI -> Dialihkan ke Sales -> Quotation dikirim -> Deal closed). Dapat dengan mudah dihubungkan ke tools dashboarding tingkat lanjut.

Security Configuration: Penerapan environment variables yang ketat dan manajemen secrets untuk akses API ke modul penentuan harga kripto real-time dan CRM. Kepatuhan penuh terhadap standar enkripsi data sensitif (alamat dompet klien institusional).

5. Success Metrics (KPIs)
↑ Time-to-Quote (Sales Velocity): Mengurangi rata-rata waktu dari inisiasi chat hingga klien menerima penawaran harga pertama dari rata-rata 25 menit menjadi < 3 menit.

↑ OTC Volume Conversion: Peningkatan volume GTV (Gross Transaction Value) bulanan yang dieksekusi sebesar 20% dari total inbound inquiry.

↓ Pre-Trade Drop-off Rate: Menurunkan tingkat pembatalan sepihak dari klien saat mengantre sebesar 50%.

↑ Sales Capacity: Meningkatkan jumlah ticket atau deal yang dapat diproses oleh setiap agen OTC sebesar 30% per hari tanpa perlu merekrut anggota tim tambahan.

6. Out of Scope
Fitur berikut tidak disertakan dalam peluncuran V1:

Eksekusi transaksi secara otomatis penuh melalui sistem obrolan tanpa persetujuan manual (Otorisasi manusia wajib tetap ada untuk pengawasan institusional).

Integrasi ke klien ritel (Sistem ini murni dikunci untuk akses VIP / batas minimum transaksi tertentu).

Pelaporan pajak individu (Tax Reporting) otomatis untuk klien.