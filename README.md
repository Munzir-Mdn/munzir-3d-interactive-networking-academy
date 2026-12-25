# Munzir 3D Interactive Networking Academy V1.0

Makmal pembelajaran Networking Fundamentals, Scope C — Ultimate, untuk pelajar asas Computer Science/CCNA. Bahasa Melayu dengan English technical terms. Tarikh keluaran: 25 Disember 2026.

## Cara mula

1. Extract ZIP. Buka `index.html` menggunakan Chrome, Edge atau Firefox moden; tidak perlu server, npm, login, API atau Internet untuk aplikasi.
2. Pilih modul pada sidebar (atau dropdown pada telefon). Pilih senario.
3. Gunakan **Main**, **Jeda**, Langkah, Reset dan slider kelajuan. Pilih **3D** untuk orbit (seret) / zoom (scroll), atau **2D** untuk diagram. Jika WebGL tidak tersedia, Canvas 2D dipilih automatik.
4. Tekan **Troubleshoot** untuk kes kegagalan khusus modul. Baca status dan sebab pada Packet journey.
5. Pilih Asas, Praktikal atau Mendalam. Jawab tiga soalan modul; maklum balas muncul hanya selepas memilih jawapan. Skor 3/3 menandakan modul dikuasai. Ulang kuiz untuk memperbaiki skor.
6. Kemajuan tersimpan pada pelayar yang sama melalui localStorage, jika dibenarkan. Gunakan Export progress untuk mendapatkan JSON; fungsi import tidak disediakan. Reset progress memerlukan pengesahan.

Untuk kalkulator IPv4, buka M09, M10 atau M11, masukkan IPv4 dan prefix 0–32, lalu tekan **Kira subnet**. Network, mask, broadcast, host range dan binary bits dikira secara matematik. /31 dan /32 mempunyai nota khas.

## Kurikulum

| Modul | Fokus latihan |
|---|---|
| M01 Computer Network Fundamentals | Host, switch, router, link down |
| M02 LAN, WAN, MAN, WLAN | Jenis rangkaian, akses Wi-Fi |
| M03 Network Topologies | Star, bus, ring, full mesh |
| M04 OSI Model | Encapsulation dan decapsulation 7 layer |
| M05 TCP/IP Model | 4 layer, perjalanan data |
| M06 Ethernet Fundamentals | MAC fields, EtherType, payload, FCS |
| M07 MAC Address | Learning, flooding, known unicast |
| M08 ARP | Request/reply, cache, gateway |
| M09 IPv4 Addressing | Subnet sama/berbeza, gateway |
| M10 IPv4 Subnetting | /26 dan calculator |
| M11 CIDR | Longest prefix, aggregation |
| M12 IPv6 Fundamentals | Neighbor Discovery, SLAAC, compression |
| M13 TCP vs UDP | Handshake, loss/retransmission |
| M14 ICMP | Echo, TTL dan timeout |
| M15 DNS | Cache miss/hit, NXDOMAIN |
| M16 DHCP | DORA dan tiada offer |
| M17 HTTP/HTTPS | GET, TLS, certificate mismatch |
| M18 SSH | Host key, authentication, channel |
| M19 Common Network Ports | Port perkhidmatan dan connection refused |

Jumlah: 19 modul, 53 senario, 157 langkah, 57 soalan, 27 langkah kegagalan. Bukan kurikulum CCNA rasmi penuh.

## Cadangan rutinnya (30 minit)

- 5 minit: Asas dan istilah.
- 12 minit: satu atau dua senario, main langkah demi langkah.
- 8 minit: senario troubleshooting dan cuba terangkan semula tanpa nota.
- 5 minit: Active Recall; ulang modul yang belum mendapat 3/3.

## Struktur repository

```
index.html                    Aplikasi lengkap, standalone
README.md                     Panduan pengguna/pemasangan
THIRD_PARTY_NOTICES.md         Notis lesen Three.js
docs/TECHNICAL_DESIGN.md       Seni bina/model/andaian
docs/SOURCES.md                Rujukan teknikal
docs/VALIDATION_REPORT.md      Keputusan ujian dan batasan
tests/test-model.cjs           Ujian model + DOM/Canvas mock (Node)
tests/test-browser.cjs         Ujian browser pilihan (Playwright)
.gitignore                     Abaikan output ujian dan dependencies
```

## GitHub Pages (pilihan)

Repository ini sedia dimuat naik: cipta repo kosong, salin kandungan ZIP, commit dan push. Jika mahu deploy sendiri, tetapkan GitHub Pages kepada branch utama dan folder root. Tiada repo dicipta, push atau deployment dilakukan semasa penyerahan ini.

## Ujian

```bash
node tests/test-model.cjs
```

Ujian browser sebenar (pilihan; memerlukan rangkaian semasa pemasangan dependency):

```bash
npm install --no-save playwright
npx playwright install chromium
node tests/test-browser.cjs
```

Atau tetapkan CHROME_PATH kepada executable Chrome/Chromium sedia ada. Lihat `docs/VALIDATION_REPORT.md`. Skrip browser belum berjaya dijalankan dalam persekitaran penyerahan kerana executable Chromium tidak tersedia dan preview file:// di browser cloud disekat.

## Privasi & batasan

Tiada backend, login, API, telemetry, packet capture atau akses rangkaian sebenar. Rujukan yang diklik secara sukarela membuka laman luar. Model merupakan ilustrasi pendidikan; bukan emulator Cisco IOS, simulator packet-level penuh atau instrumen prestasi rangkaian. Masa animasi bukan latency sebenar. Perisian dan kemajuan tidak disegerakkan antara peranti. Three.js r128 dibundel secara inline agar offline; ia versi lama yang dipilih daripada asset tersedia, bukan keluaran terkini. Uji pada pelayar sasaran sebelum penggunaan formal. Lesen bagi kod aplikasi asal belum ditetapkan oleh pemilik; jangan anggap lesen MIT Three.js turut meliputi semua kandungan aplikasi.
