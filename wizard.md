Oh, paham! Berarti kita mulai dari kategori utama dulu—jenis pesan paling awal yang masuk ke WhatsApp sebelum ngobrol lebih dalam ke sub-kategori teknisnya.

Dari contoh yang kamu kasih, kategori utamanya bisa dibagi jadi seperti ini:

Nanya harga / estimasi — contoh: "Mas, ganti LCD kena berapa?", "Kalau ganti baterai tipe ini berapaan?"

Konsultasi kerusakan / bisa dibenerin nggak — contoh: "Mas, HP-ku kecemplung, bisa bantu?", "HP mati total nggak mau ngecas, masih bisa diservis nggak?"

Niat langsung servis / booking — contoh: "Mas, mau servis HP", "Bisa bawa ke konter jam berapa?", "Hari ini buka nggak?"

Cek status pengerjaan — contoh: "Mas, HP saya sudah selesai belum?", "Kira-kira kapan bisa diambil?"

Komplain / garansi — contoh: "Mas, ini layar yang kemarin diganti kok error lagi?" (nah, daftar kita yang awal tadi nanti masuk ke sub-kategori sini).

Menurutmu kategori utama ini sudah pas buat jadi fondasi langkah pertama di wizard nanti, atau ada jenis chat pembuka lain yang sering masuk?
Sip, fondasi kategori utamanya sudah klop. Sekarang kita pecah ke **sub-kategori** di tiap kategori utama biar draf jawabannya nanti jauh lebih tepat sasaran.

### 1. Nanya harga / estimasi

* **Harga sparepart umum** — LCD, baterai, konektor cas, kamera, backdoor.
* **Harga jasa / non-sparepart** — software/FRP, ganti IC, cleaning, pindah data.
* **Perbandingan kualitas harga** — bedanya original/ori cabutan, OEM/OLED, dan KW.
* **Nego / minta diskon** — minta potongan harga atau tanya apakah sudah termasuk pasang.

### 2. Konsultasi kerusakan / bisa dibenerin nggak

* **Kena air / kecemplung** — air tawar, air laut/asin, atau ketumpahan cairan manis.
* **Mati total / no power** — habis jatuh, ngecas semalaman, atau tiba-tiba mati sendiri.
* **Layar & sentuh** — bergaris, hijau/blank, *ghost touch*, pecah kaca saja.
* **Daya & pengisian** — cepat habis, *slow charging*, *temperature too low/high*, gembung.
* **Sinyal, suara & kamera** — *no service*/IMEI, mic/speaker mati, kamera blur/bergetar.
* **Software / akun** — *bootloop*, lupa pola/sandi, mentok logo.

### 3. Niat langsung servis / booking

* **Tanya jam operasional & lokasi** — buka hari ini, alamat/shareloc, antrean ramai atau tidak.
* **Servis tunggu / *same-day*** — bisa ditunggu di tempat atau harus ditinggal.
* **Antar-jemput / kirim paket** — kurir ojol, COD, atau kirim luar kota.

### 4. Cek status pengerjaan

* **Sudah dicek / diagnosa** — menanyakan hasil pengecekan dan estimasi biaya final.
* **Sedang dikerjakan** — menanyakan progres atau antrean teknisi.
* **Estimasi selesai & ambil** — kapan siap diambil, total bayar, dan syarat nota.

### 5. Komplain / garansi

* **Hasil servis belum tuntas** — keluhan lama muncul lagi setelah diambil.
* **Muncul kendala baru** — ada fungsi lain yang ikut bermasalah setelah dibongkar.
* **Klaim & syarat garansi** — cek masa aktif, human error, atau penolakan klaim.
* **Selisih biaya / ketidakpuasan layanan** — merasa harga berubah atau komunikasi kurang pas.

---

Ada sub-kategori yang mau ditambah (misalnya khusus *trade-in* atau *data recovery*), atau lanjut ke **langkah berikutnya**—variabel data yang wajib diisi di draf (seperti tipe HP, estimasi biaya, atau catatan teknisi)?

Sip, kita tambahkan **`link_tracking`** ke daftar variabel—tepatnya masuk ke **Variabel Waktu & Alur Servis**, dan otomatis muncul terutama di kategori **Cek status pengerjaan** serta **Niat langsung servis / booking** (setelah unit masuk).

### Detail variabel `link_tracking`

* **Tipe data:** URL / teks singkat (contoh: `https://.../cek?nota=SRV-042` atau kosongkan jika belum aktif).
* **Aturan tampil di draf:**
* Jika **terisi** → sisipkan baris cek mandiri di balasan (misal: *"Cek progres real-time di sini: [link_tracking]"*).
* Jika **kosong** → sembunyikan baris link agar tidak muncul placeholder jelek seperti `[link_tracking]` atau `undefined`.


* **Pendamping opsional:** `kode_nota` (untuk mempermudah pelanggan memasukkan nomor antrean di halaman tracking).

### Contoh penempatan di draf

* **Cek status pengerjaan:** *"Halo Kak [nama_pelanggan], unit [tipe_hp] saat ini [status_progres]. Estimasi selesai [estimasi_waktu]. Pantau progresnya di [link_tracking]."*
* **Komplain / garansi:** *"Mohon maaf atas kendalanya. Unit sudah masuk antrean cek ulang dengan nota [kode_nota] — detailnya bisa dipantau di [link_tracking]."*

Sudah pas masuk di blok alur servis, atau lanjut ke **aturan template & logika per cabang** (termasuk versi *widget* wizard yang sudah pakai struktur kategori → sub-kategori → variabel + `link_tracking` ini)?
