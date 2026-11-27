PRAKTIKUM MODUL 4
IP Addressing, Komunikasi Data & Routing Antar Subnet
Proyek GNS3 Praktikum4 | Awalan IP 10.83

1. Topologi dan pemetaan

Empat router MikroTik CHR (R1–R4), enam Ethernet switch, dan lima host.
Ruang Dosen terhubung ke R1 melalui SW-Dosen. Lungmen memakai netics-pc
dan Laterano memakai netics-pc-desktop. Yan, Kazdel, dan Higashi memakai
netics-pc. Setiap router terhubung ke Backbone A melalui ether4 dan ke
Backbone B melalui ether5. R1, R2, dan R3 juga terhubung langsung.

Pemetaan node dan label pada diagram menentukan bahwa IF-106 adalah R2/Yan
dan IF-105 adalah R3/Kazdel. Kedua label itu tertukar pada tabel Assignment IP.
Port router mengikuti tabel Assignment IP, dengan ether1 sebagai port LAN.

2. Pembagian subnet VLSM

Segmen             Host   Network/prefix     Broadcast       Host usable
Ruang Dosen          10   10.83.20.0/28      10.83.20.15     14
IF-106               50   10.83.20.64/26     10.83.20.127    62
IF-105               40   10.83.20.128/26    10.83.20.191    62
Ruang Baca           35   10.83.20.192/26    10.83.20.255    62
Backbone A           ≤6   10.83.20.16/29     10.83.20.23      6
Backbone B           ≤6   10.83.20.24/29     10.83.20.31      6
Link R1–R2            2   10.83.20.32/30     10.83.20.35      2
Link R2–R3            2   10.83.20.36/30     10.83.20.39      2
Link R3–R1            2   10.83.20.40/30     10.83.20.43      2

Ukuran blok dipilih dengan rumus 2^h − 2 ≥ kebutuhan host. Setelah Ruang
Dosen memakai .0–.15, .64 adalah batas /26 pertama yang kosong. Alokasi
/29 dan /30 kemudian mengisi celah kosong terendah mulai dari .16.

3. Penetapan alamat

Router     ether1            ether2           ether3           ether4           ether5
R1         10.83.20.1/28     10.83.20.33/30   10.83.20.41/30   10.83.20.17/29   10.83.20.25/29
R2         10.83.20.65/26    10.83.20.34/30   10.83.20.37/30   10.83.20.18/29   10.83.20.26/29
R3         10.83.20.129/26   10.83.20.38/30   10.83.20.42/30   10.83.20.19/29   10.83.20.27/29
R4         10.83.20.193/26   —                —                10.83.20.20/29   10.83.20.28/29

Host       eth0              Gateway
Lungmen    10.83.20.10/28    10.83.20.1
Laterano   10.83.20.11/28    10.83.20.1
Yan        10.83.20.74/26    10.83.20.65
Kazdel     10.83.20.138/26   10.83.20.129
Higashi    10.83.20.202/26   10.83.20.193

Konfigurasi baru eth0 ditambahkan di akhir file /etc/network/interfaces
setiap host. File hasil tulis diverifikasi byte per byte terhadap isi awal
yang diikuti konfigurasi tambahan. Seluruh komentar bawaan dipertahankan.

4. Rute sebelum dynamic routing

Keempat routing table diperiksa dengan /ip route print. R1, R2, dan R3
masing-masing menampilkan 5 rute DAc, sedangkan R4 menampilkan 3 rute DAc.
Seluruh rute tersebut mempunyai distance 0.

5. RIP

Setiap router menjalankan RIP pada ether4 dan ether5 dengan perintah berikut.

/routing rip instance add name=rip1 redistribute=connected,rip
/routing rip interface-template add instance=rip1 interfaces=ether4,ether5

RouterOS 7.24.6 menolak parameter comment pada perintah interface-template,
sehingga perintah dijalankan tanpa parameter itu.

6. Verifikasi RIP

R1 mempelajari 10.83.20.128/26 sebagai rute DAr+ dengan distance 120,
melalui 10.83.20.19%ether4 dan 10.83.20.27%ether5. Tanda + menunjukkan ECMP.
Perintah pemeriksaan adalah /routing rip neighbor print dan /ip route print where rip.

Lungmen berhasil ping ke Yan (10.83.20.74), Kazdel (10.83.20.138),
dan Higashi (10.83.20.202). Masing-masing mengembalikan 3 dari 3 paket.

7–9. Uji konvergensi dan konfigurasi OSPF

OSPFv2 menggunakan area 0.0.0.0 dan router ID 10.83.20.17–10.83.20.20.
Adjacency dibentuk pada ether4 dan ether5. Interface LAN dan interface
link langsung antarrouter diiklankan melalui template passive. RIP
tetap berjalan. Hello interval OSPF 10 detik dan dead interval 40 detik.

Untuk setiap pengujian, Lungmen mengirim ping ke Kazdel tiap 0,25 detik.
Setelah jalur melalui kedua backbone aktif, link R3–Backbone A disuspensi
dari GNS3 dan tabel rute R1 diperiksa berkala. Waktu konvergensi diukur
sampai gateway 10.83.20.19%ether4 hilang dari jalur aktif menuju IF-105.
Estimasi downtime dihitung dari rentetan paket ping yang hilang dikalikan
interval ping. Link diaktifkan kembali setelah setiap pengukuran.

Protokol   Gateway A hilang   Downtime ICMP    Paket hilang     Jeda antarbalasan
RIP              175,73 dtk        5,25 dtk            21              5,620 dtk
OSPF              37,26 dtk        5,00 dtk            20              5,373 dtk

Penghapusan jalur aktif lewat Backbone A terukur sekitar 4,7 kali lebih
cepat pada OSPF. Saat link disuspensi, antarmuka virtual tetap aktif.
RIP, sebagai protokol distance-vector, menunggu informasi jalur lama
kedaluwarsa ketika pembaruan dari tetangga berhenti. OSPF mendeteksi
hilangnya tetangga melalui dead interval, menyebarkan perubahan link-state,
dan menjalankan SPF kembali. Kedua pengukuran menunjukkan ping pulih
sebelum entri jalur lama hilang dari tabel. Backbone B tetap tersedia
sebagai jalur cadangan selama uji.

10. Pemilihan rute saat kedua protokol aktif

Pada R1, prefix IF-105 10.83.20.128/26 terlihat melalui .19%ether4 dan
.27%ether5 sebagai DAo+ dengan distance 110. RIP untuk prefix yang sama
tetap terlihat sebagai Dr dengan distance 120. Untuk prefix yang sama
pada tabel main, RouterOS memilih rute yang memiliki administrative
distance lebih kecil. Rute connected tetap memiliki distance 0.

Catatan implementasi

GNS3 melaporkan status link aktif setelah suspend dibatalkan, tetapi
ping langsung R3–R1 melalui ether4 tetap gagal. Link R3–Backbone A
disambungkan kembali pada port yang sama untuk memulihkan forwarding.
Opsi QEMU -icount auto dilepas pada instance R1, R3, dan R4 selama
diagnosis boot atau pemulihan link.

Referensi
https://help.mikrotik.com/docs/spaces/ROS/pages/9863229/OSPF
https://help.mikrotik.com/docs/spaces/ROS/pages/331612240/routing%20rip

