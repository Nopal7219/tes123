# Praktikum Modul 4 — Langkah tes 1–10

Proyek GNS3 **Praktikum4** memakai MikroTik CHR 7.24.6 dan awalan IP `10.83`. Mulai dari nomor 1 jika kamu membuat ulang lab. Untuk mengulang tes dari proyek yang sudah dikonfigurasi, duplikat proyek terlebih dahulu. Nomor 4 memerlukan kondisi sebelum routing dinamis, dan nomor 7 memerlukan RIP saja.

## 1. Periksa topologi

1. Buka proyek GNS3. Periksa bahwa ada **15 node dan 20 link**.
2. Pastikan R1 melayani Ruang Dosen (Lungmen dan Laterano), R2 melayani IF-106 (Yan), R3 melayani IF-105 (Kazdel), dan R4 melayani Ruang Baca (Higashi). Setiap LAN memakai switch sendiri dan port `ether1` router.
3. Hubungkan semua router melalui `ether4` ke Switch Backbone A dan melalui `ether5` ke Switch Backbone B.
4. Periksa tiga link langsung. R1 `ether2` ↔ R2 `ether2`, R2 `ether3` ↔ R3 `ether2`, dan R3 `ether3` ↔ R1 `ether3`.
5. Gunakan `netics-pc-desktop` untuk Laterano dan `netics-pc` untuk empat host lain. Aktifkan **Show interface labels** di GNS3 untuk memudahkan pengecekan port.

Tabel Assignment IP di soal menukar label IF-105 dan IF-106. Proyek mengikuti pemetaan node R2–Yan untuk IF-106 dan R3–Kazdel untuk IF-105.

## 2. Periksa pembagian subnet VLSM

Pilih ukuran blok terkecil dengan `2^h − 2 ≥ kebutuhan host`. Alokasikan blok dalam urutan tabel soal, mulai dari `10.83.20.0`. Untuk setiap blok, cari alamat kosong terendah yang sejajar dengan ukuran blok. Subnet backbone dan link langsung mengisi celah yang tersisa setelah alokasi LAN.

| Segmen | Network/prefix | Broadcast |
|---|---|---|
| Ruang Dosen | 10.83.20.0/28 | 10.83.20.15 |
| IF-106 | 10.83.20.64/26 | 10.83.20.127 |
| IF-105 | 10.83.20.128/26 | 10.83.20.191 |
| Ruang Baca | 10.83.20.192/26 | 10.83.20.255 |
| Backbone A | 10.83.20.16/29 | 10.83.20.23 |
| Backbone B | 10.83.20.24/29 | 10.83.20.31 |
| Link R1–R2 | 10.83.20.32/30 | 10.83.20.35 |
| Link R2–R3 | 10.83.20.36/30 | 10.83.20.39 |
| Link R3–R1 | 10.83.20.40/30 | 10.83.20.43 |

## 3. Periksa alamat dan gateway setiap node

Di console setiap router, jalankan `/ip address print` dan cocokkan dengan tabel berikut. Saat membangun dari nol, contoh untuk port LAN R1 adalah `/ip address add address=10.83.20.1/28 interface=ether1`.

| Router | ether1 | ether2 | ether3 | ether4 | ether5 |
|---|---|---|---|---|---|
| R1 | 10.83.20.1/28 | 10.83.20.33/30 | 10.83.20.41/30 | 10.83.20.17/29 | 10.83.20.25/29 |
| R2 | 10.83.20.65/26 | 10.83.20.34/30 | 10.83.20.37/30 | 10.83.20.18/29 | 10.83.20.26/29 |
| R3 | 10.83.20.129/26 | 10.83.20.38/30 | 10.83.20.42/30 | 10.83.20.19/29 | 10.83.20.27/29 |
| R4 | 10.83.20.193/26 | — | — | 10.83.20.20/29 | 10.83.20.28/29 |

Di terminal setiap host, jalankan `ip -4 -br addr`, `ip route`, lalu `ping -c 3 <gateway>`. Buka terminal di desktop Laterano melalui console VNC.

| Host | eth0 | Gateway |
|---|---|---|
| Lungmen | 10.83.20.10/28 | 10.83.20.1 |
| Laterano | 10.83.20.11/28 | 10.83.20.1 |
| Yan | 10.83.20.74/26 | 10.83.20.65 |
| Kazdel | 10.83.20.138/26 | 10.83.20.129 |
| Higashi | 10.83.20.202/26 | 10.83.20.193 |

Jika host dibuat ulang dari template, tambahkan blok `auto eth0` dan `iface eth0 inet static` beserta `address`, `netmask`, dan `gateway` di akhir `/etc/network/interfaces`. Pertahankan semua isi bawaan, termasuk baris `#`. Netmask `/28` adalah `255.255.255.240`, sedangkan `/26` adalah `255.255.255.192`.

## 4. Verifikasi rute connected

Pada tahap sebelum RIP dan OSPF aktif, jalankan `/ip route print` di keempat router. Jika memakai duplikat proyek yang sudah jadi, nonaktifkan instance `rip1` dan `ospf4` di bagian **Routing** pada keempat router, lalu tunggu rute dinamis hilang.

Hasil awal yang diharapkan adalah **5 rute `DAc`** pada masing-masing R1, R2, dan R3, serta **3 rute `DAc`** pada R4. Semuanya memiliki distance 0.

## 5. Aktifkan RIP di keempat router

Di lab baru, jalankan perintah berikut di R1–R4. Di duplikat proyek yang sudah memiliki konfigurasi, aktifkan kembali instance `rip1` saja. Biarkan `ospf4` nonaktif sampai nomor 8.

```routeros
/routing rip instance add name=rip1 redistribute=connected,rip
/routing rip interface-template add instance=rip1 interfaces=ether4,ether5
/routing rip interface-template print detail
```

RouterOS 7.24.6 menolak parameter `comment` pada perintah penambahan RIP interface template. Perintah di atas cocok dengan versi yang dipakai proyek.

## 6. Uji neighbor RIP dan konektivitas antarruang

Di R1, jalankan perintah berikut setelah pertukaran rute berjalan.

```routeros
/routing rip neighbor print
/ip route print where rip
/ip route print detail where dst-address="10.83.20.128/26"
```

Sebelum uji gangguan, cari dua jalur `DAr+` ke IF-105, melalui `10.83.20.19%ether4` dan `10.83.20.27%ether5`, dengan distance 120. Jika baru saja mengaktifkan link atau RIP, tunggu sampai kedua jalur terlihat.

Di Lungmen, uji ketiga ruangan. Target awalnya **3 dari 3 balasan** untuk tiap perintah.

```bash
ping -c 3 10.83.20.74
ping -c 3 10.83.20.138
ping -c 3 10.83.20.202
```

## 7. Ukur failover RIP

1. Di Lungmen, mulai `ping -D -O -i 0.25 10.83.20.138`. Opsi `-D` mencatat timestamp. Opsi `-O` memperlihatkan permintaan yang belum dibalas.
2. Jalankan `/ip route print detail where dst-address="10.83.20.128/26"` di R1. Pastikan kedua gateway terlihat sebagai jalur aktif.
3. Klik kanan link **R3 ether4 ↔ SW-Backbone-A**, pilih **Suspend**, lalu mulai stopwatch.
4. Ulangi perintah rute di R1 sampai jalur RIP melalui `10.83.20.19%ether4` hilang. Catat waktu tersebut dan cek bahwa `10.83.20.27%ether5` masih aktif.
5. Hitung estimasi downtime dari jumlah nomor urut ping yang hilang berturut-turut dikali 0,25 detik. Hentikan ping dengan `Ctrl+C`.
6. Aktifkan kembali link. Verifikasi kedua gateway kembali. Jika status link sudah aktif tetapi ping langsung dari R3 ke `10.83.20.17` melalui `ether4` masih gagal, sambungkan kembali kabel itu pada port yang sama dan ulangi verifikasi.

## 8. Aktifkan OSPF, lalu periksa rute aktif

Biarkan RIP aktif. Di duplikat yang sudah dikonfigurasi, aktifkan kembali instance `ospf4`. Untuk lab baru, jalankan contoh berikut pada R1 dan ganti router ID dengan `10.83.20.18` pada R2, `10.83.20.19` pada R3, dan `10.83.20.20` pada R4. Jalankan baris terakhir hanya pada R1–R3.

```routeros
/routing ospf instance add name=ospf4 version=2 router-id=10.83.20.17
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf4
/routing ospf interface-template add area=backbone interfaces=ether4,ether5
/routing ospf interface-template add area=backbone interfaces=ether1 passive
/routing ospf interface-template add area=backbone interfaces=ether2,ether3 passive
```

Di R1, cek `/routing ospf neighbor print`, `/ip route print where ospf`, dan `/ip route print detail where dst-address="10.83.20.128/26"`. Pada prefix IF-105, `DAo+` menandakan kedua jalur OSPF aktif, dengan distance 110. Entri RIP distance 120 tetap terlihat.

## 9. Ukur dan bandingkan konvergensi

Dengan RIP dan OSPF aktif, ulangi langkah nomor 7. Stop stopwatch ketika gateway `10.83.20.19%ether4` hilang dari **jalur aktif OSPF**. Entri RIP melalui gateway tersebut masih bisa tercantum. Setelah link pulih, ulangi ping nomor 6.

| Uji | Gateway Backbone A hilang dari jalur aktif | Paket hilang berturut-turut | Estimasi downtime |
|---|---:|---:|---:|
| RIP saja | 175,73 detik | 21 | 5,25 detik |
| OSPF aktif bersama RIP | 37,26 detik | 20 | 5,00 detik |

Angka di atas adalah hasil satu kali uji pada proyek ini. RIP memakai pembaruan distance-vector dan menunggu informasi jalur lama kedaluwarsa. OSPF mendeteksi adjacencynya putus melalui dead interval, menyebarkan perubahan link-state, lalu menghitung ulang jalur dengan SPF. Waktu hingga gateway hilang dan durasi putusnya ping diukur secara terpisah karena Backbone B menyediakan jalur cadangan selama uji.

## 10. Verifikasi pemilihan rute saat RIP dan OSPF aktif

1. Setelah kedua backbone kembali aktif, jalankan `/ip route print detail where dst-address="10.83.20.128/26"` di R1.
2. Cocokkan prefix dan routing table `main` pada entri RIP dan OSPF. Periksa bahwa flag `A` ada pada entri OSPF dengan distance 110. Entri RIP untuk prefix tersebut memiliki distance 120.
3. Catat bahwa RouterOS memilih administrative distance terendah untuk prefix yang sama. Rute connected untuk subnet lokal tetap memiliki distance 0.

