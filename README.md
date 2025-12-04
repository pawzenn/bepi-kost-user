# bepikost_user

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

lib/
├─ main.dart                       // Titik masuk aplikasi; inisialisasi & runApp(App)
├─ app.dart                        // Widget root (MaterialApp/GetMaterialApp, tema, routes)
├─ core/                           // Hal umum yang dipakai di semua fitur
│  ├─ config/
│  │  ├─ app_config.dart           // Konfigurasi global app (nama, versi, dsb.)
│  │  └─ env.dart                  // Nilai environment (base URL, key non-secret, dsb.)
│  ├─ theme/
│  │  ├─ app_colors.dart           // Definisi warna brand (primary, secondary, bg, dst.)
│  │  ├─ app_typography.dart       // Kumpulan TextStyle (heading, body, caption)
│  │  └─ app_theme.dart            // ThemeData utama yang dipakai MaterialApp
│  ├─ routing/
│  │  ├─ app_routes.dart           // Konstanta nama route ("/login", "/home", dst.)
│  │  └─ app_router.dart           // Logika routing / onGenerateRoute / GoRouter
│  ├─ widgets/
│  │  ├─ primary_button.dart       // Tombol utama dengan style konsisten di seluruh app
│  │  ├─ app_text_field.dart       // TextField standar (border, label, error) untuk semua form
│  │  ├─ status_badge.dart         // Badge kecil penanda status pesanan (PENDING, COMPLETED, dst.)
│  │  └─ empty_state.dart          // Tampilan “data kosong” (icon + pesan + optional tombol)
│  ├─ services/
│  │  ├─ firebase/
│  │  │  ├─ firebase_initializer.dart // Setup Firebase (initializeApp, opsi platform, dll.)
│  │  │  ├─ auth_service.dart      // Akses langsung ke Firebase Auth (login, register, logout)
│  │  │  └─ rtdb_service.dart      // Akses langsung ke RTDB (get/set/update/listen path)
│  │  ├─ connectivity_service.dart // Cek status jaringan (online/offline) untuk notifikasi di UI
│  │  └─ logger_service.dart       // Helper logging (print/log event penting, error, dsb.)
│  └─ utils/
│     ├─ validators.dart           // Fungsi validasi form (email valid, tidak boleh kosong, dst.)
│     ├─ formatters.dart           // Formatter tampilan (format tanggal, “Rp 50.000”, dll.)
│     └─ constants.dart            // Konstanta umum (string tetap, key, dll.)
├─ data/                           // Representasi & akses data (model + repository)
│  ├─ models/
│  │  ├─ user_model.dart           // Model user (id, nama, email, role, alamat, dll.)
│  │  ├─ order_model.dart          // Model pesanan (userId, workerId, jenis layanan, status, harga)
│  │  ├─ service_type.dart         // Enum/tipe untuk jenis layanan (CLEANING, MOVING, SELL_ITEM)
│  │  └─ address_model.dart        // Model alamat user (id, label, detail alamat, koordinat optional)
│  └─ repositories/
│     ├─ auth_repository.dart      // Jembatan UI ↔ auth_service (login/register + create user record)
│     ├─ user_repository.dart      // CRUD data user & alamat via RTDB
│     └─ order_repository.dart     // CRUD pesanan (buat, ambil list, detail, update status)
└─ features/                       // Modul fitur utama aplikasi
   ├─ auth/
   │  ├─ pages/
   │  │  ├─ splash_page.dart       // Cek login; redirect ke login/home
   │  │  ├─ login_page.dart        // Halaman login user (email + password)
   │  │  └─ register_page.dart     // Halaman daftar akun user baru
   │  ├─ controllers/
   │  │  └─ auth_controller.dart   // Logika login/register, state loading/error, simpan user aktif
   │  └─ widgets/
   │     ├─ auth_header.dart       // Bagian header (logo, judul, tagline) di login/register
   │     └─ auth_form.dart         // Form auth reusable (field + tombol submit)
   ├─ home/
   │  ├─ pages/
   │  │  └─ home_page.dart         // Home utama: greeting, kartu layanan, pesanan aktif
   │  ├─ controllers/
   │  │  └─ home_controller.dart   // Ambil data user & pesanan aktif, handle klik layanan
   │  └─ widgets/
   │     ├─ service_card.dart      // Kartu tombol layanan (Bersih Kost, Pindahan, Jual Barang)
   │     └─ active_order_card.dart // Kartu ringkas pesanan yang sedang berjalan
   ├─ services/
   │  ├─ pages/
   │  │  ├─ choose_service_page.dart  // (Opsional) halaman pilih jenis layanan kalau tidak dari Home
   │  │  ├─ cleaning_form_page.dart   // Form pemesanan bersih-bersih kost
   │  │  ├─ moving_form_page.dart     // Form pemesanan pindahan kost
   │  │  └─ sell_item_form_page.dart  // Form untuk jual barang kost (foto, nama, harga, dll.)
   │  ├─ controllers/
   │  │  ├─ choose_service_controller.dart // Logika pilih layanan & navigasi ke form yang tepat
   │  │  ├─ cleaning_form_controller.dart  // Handle input & submit order layanan cleaning
   │  │  ├─ moving_form_controller.dart    // Handle input & submit order layanan pindahan
   │  │  └─ sell_item_form_controller.dart // Handle input & submit order layanan jual barang
   │  └─ widgets/
   │     ├─ service_form_section.dart  // Bagian form reusable (section alamat, jadwal, catatan)
   │     ├─ address_picker.dart        // Widget pilih alamat tersimpan user
   │     └─ schedule_picker.dart       // Widget pilih tanggal & jam layanan
   ├─ orders/
   │  ├─ pages/
   │  │  ├─ orders_list_page.dart      // Daftar semua pesanan user (aktif & riwayat)
   │  │  └─ order_detail_page.dart     // Detail satu pesanan (info lengkap + status timeline)
   │  ├─ controllers/
   │  │  ├─ orders_controller.dart     // Ambil list pesanan dari order_repository
   │  │  └─ order_detail_controller.dart // Ambil detail 1 pesanan + aksi cancel (kalau diizinkan)
   │  └─ widgets/
   │     ├─ order_list_item.dart       // Tampilan 1 item pesanan di list (jenis, tanggal, status)
   │     └─ order_status_timeline.dart // Visualisasi langkah status pesanan (PENDING → COMPLETED)
   └─ profile/
      ├─ pages/
      │  ├─ profile_page.dart          // Halaman profil user (info diri, alamat, tombol logout)
      │  ├─ edit_profile_page.dart     // Form edit nama/field profil lainnya
      │  └─ addresses_page.dart        // Halaman kelola daftar alamat kost/user
      ├─ controllers/
      │  └─ profile_controller.dart    // Ambil & update data profil + alamat via user_repository
      └─ widgets/
         ├─ profile_header.dart        // Header profil (avatar, nama, email)
         └─ address_item.dart          // Tile/card untuk menampilkan satu alamat di list
