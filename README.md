# Munzir 3D Interactive Networking Academy

**Interactive Networking Fundamentals · Version 1.0 · Scope C — Ultimate**

Makmal pembelajaran rangkaian komputer secara interaktif yang membantu pelajar memahami perjalanan data, protokol dan pengalamatan IP melalui visualisasi 3D, simulasi langkah demi langkah dan latihan troubleshooting.

Dibina untuk pelajar Computer Science, Networking & Cybersecurity serta mereka yang sedang mempelajari asas CCNA. Penerangan menggunakan Bahasa Melayu dengan English technical terms.

[**🚀 Launch Live Demo**](https://munzir-mdn.github.io/munzir-3d-interactive-networking-academy/) · [Repository](https://github.com/Munzir-Mdn/munzir-3d-interactive-networking-academy) · [Validation Report](docs/VALIDATION_REPORT.md)

![Version](https://img.shields.io/badge/Version-1.0-2563eb)
![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Offline-0d9488)
![Three.js](https://img.shields.io/badge/Three.js-r128-20232a)
![Status](https://img.shields.io/badge/Status-Release%20Candidate-eab308)

---

## Project Overview

Konsep networking seperti encapsulation, ARP, DHCP dan TCP sering sukar difahami hanya melalui nota atau rajah statik. Aplikasi ini memvisualisasikan bagaimana data bergerak antara peranti dan bagaimana sesuatu kegagalan boleh berlaku.

| Kandungan | Jumlah |
|---|---:|
| Modul pembelajaran | 19 |
| Senario simulasi | 53 |
| Langkah interaktif | 157 |
| Langkah kegagalan (failure steps) | 27 |
| Soalan Active Recall | 57 |

Semua modul tersedia dalam satu fail HTML. Tiada backend, akaun, API key atau pemasangan dependency diperlukan untuk penggunaan biasa.

## Key Features

| Fungsi | Kegunaan pembelajaran |
|---|---|
| **3D Interactive Visualization** | Terokai peranti dan hubungan rangkaian dengan Three.js, orbit dan zoom. |
| **Hybrid Rendering** | Tukar antara WebGL 3D dengan Canvas 2D; fallback 2D jika WebGL tidak tersedia. |
| **Packet Journey** | Ikuti perjalanan data menggunakan Play, Pause, Step, Reset dan kawalan kelajuan. |
| **Troubleshooting Mode** | Periksa senario kegagalan, baca sebab dan fahami kesan. |
| **IPv4 / CIDR Calculator** | Kira network, subnet mask, broadcast, host range dan representasi binary. |
| **Adaptive Learning** | Pilih tahap Asas, Praktikal atau Mendalam; cadangan bergantung pada prestasi kuiz. |
| **Active Recall** | Tiga soalan bagi setiap modul dengan maklum balas selepas percubaan. |
| **Progress Tracker** | Simpan rekod kemajuan menggunakan localStorage dan eksport sebagai JSON. |
| **Standalone & Responsive** | Gunakan secara online atau melalui fail HTML tempatan, dengan pilihan tema gelap/cerah. |

## Learning Modules

| ID | Modul | Fokus latihan |
|:---|---|---|
| M01 | Computer Network Fundamentals | Host, switch, router dan link down |
| M02 | LAN, WAN, MAN & WLAN | Jenis rangkaian dan akses Wi-Fi |
| M03 | Network Topologies | Star, bus, ring dan full mesh |
| M04 | OSI Model | Tujuh layer, encapsulation dan decapsulation |
| M05 | TCP/IP Model | Empat layer dan perjalanan data |
| M06 | Ethernet Fundamentals | Ethernet frame, MAC, EtherType dan FCS |
| M07 | MAC Address | MAC learning, flooding dan known unicast |
| M08 | ARP | Request, reply, ARP cache dan gateway |
| M09 | IPv4 Addressing | Pengalamatan, subnet dan default gateway |
| M10 | IPv4 Subnetting | Pembahagian subnet dan kalkulator IPv4 |
| M11 | CIDR | Prefix, route aggregation dan longest-prefix match |
| M12 | IPv6 Fundamentals | Neighbor Discovery, SLAAC dan address compression |
| M13 | TCP vs UDP | TCP handshake, packet loss dan retransmission |
| M14 | ICMP | Echo Request, Echo Reply, TTL dan timeout |
| M15 | DNS | DNS resolution, cache dan NXDOMAIN |
| M16 | DHCP | DORA process dan kegagalan memperoleh offer |
| M17 | HTTP / HTTPS | HTTP GET, TLS dan certificate mismatch |
| M18 | SSH | Host key, authentication dan secure channel |
| M19 | Common Network Ports | Service ports dan connection refused |

## Getting Started

### Pilihan A — Online (disyorkan)

Buka [Munzir Networking Academy di GitHub Pages](https://munzir-mdn.github.io/munzir-3d-interactive-networking-academy/) menggunakan Chrome, Edge atau Firefox moden.

### Pilihan B — Offline / Local

1. Tekan **Code → Download ZIP** pada halaman repository, kemudian extract ZIP.
2. Buka fail `index.html` dalam pelayar moden.
3. Tiada XAMPP, Node.js, npm atau internet diperlukan untuk menjalankan aplikasi tempatan.

Jika menggunakan Git:

```bash
git clone https://github.com/Munzir-Mdn/munzir-3d-interactive-networking-academy.git
cd munzir-3d-interactive-networking-academy
```

Buka `index.html`. Three.js r128 telah dibundel secara inline dan tidak bergantung pada CDN.

## How to Learn

1. Pilih modul M01–M19 daripada sidebar atau dropdown pada skrin kecil.
2. Pilih senario dan baca objektif pembelajaran.
3. Tekan **Main** atau gunakan kawalan **Langkah** satu demi satu.
4. Tukar rendering 3D/2D jika perlu dan kawal zoom.
5. Cuba **Troubleshoot** untuk melihat proses yang gagal.
6. Baca penerangan pada tahap Asas, Praktikal atau Mendalam.
7. Jawab soalan Active Recall. Skor 3/3 menandakan modul dikuasai mengikut kriteria aplikasi.
8. Eksport kemajuan melalui **Export progress** jika mahu menyimpan rekod JSON.

### Cadangan rutin 30 minit

| Masa | Aktiviti |
|---|---|
| 5 minit | Fahami konsep dan istilah |
| 12 minit | Jalankan simulasi langkah demi langkah |
| 8 minit | Troubleshoot dan terangkan semula menggunakan kaedah Feynman |
| 5 minit | Active Recall dan ulang kaji |

Untuk kalkulator IPv4/CIDR, gunakan M09–M11. Masukkan IPv4 address dan prefix /0–/32. Kalkulator turut menyediakan penjelasan kes khas /31 dan /32.

## Technology Stack & Architecture

- **HTML5, CSS3, Vanilla JavaScript** — antaramuka, data modul dan logik aplikasi.
- **Three.js r128 / WebGL** — visualisasi 3D.
- **Canvas 2D API** — renderer alternatif dengan state pembelajaran yang sama.
- **localStorage** — kemajuan pengguna di pelayar, jika dibenarkan.
- **Node.js** — ujian model dan mock, bukan dependency runtime.
- **Playwright** — skrip ujian browser pilihan.
- **GitHub Pages** — hosting aplikasi statik.

```mermaid
flowchart TD
    A[Learning Module & Scenario] --> B[Simulation State]
    B --> C[Three.js WebGL Renderer]
    B --> D[Canvas 2D Renderer]
    B --> E[Packet Journey & Troubleshooting]
    A --> F[Concepts & Active Recall]
    F --> G[Adaptive Learning & Progress]
    G --> H[localStorage]
    G --> I[JSON Export]
```

Lihat [Technical Design](docs/TECHNICAL_DESIGN.md) untuk model keadaan dan andaian simulasi.

## Repository Structure

```text
munzir-3d-interactive-networking-academy/
├── index.html                  # Single-file learning application
├── README.md                   # Project overview & user guide
├── THIRD_PARTY_NOTICES.md       # Three.js license notice
├── .gitignore
├── docs/
│   ├── SOURCES.md              # Technical references
│   ├── TECHNICAL_DESIGN.md      # Architecture & simulation model
│   └── VALIDATION_REPORT.md     # Test evidence & limitations
└── tests/
    ├── test-model.cjs          # Model, calculation & DOM/Canvas mock tests
    └── test-browser.cjs        # Optional Playwright browser test
```

## Testing & Validation

Jalankan ujian model selepas memasang Node.js:

```bash
node tests/test-model.cjs
```

Ujian browser pilihan (memerlukan sambungan internet ketika pemasangan):

```bash
npm install --no-save playwright
npx playwright install chromium
node tests/test-browser.cjs
```

| Pemeriksaan V1.0 | Status |
|---|---|
| HTML, JavaScript dan data 19 modul | PASS |
| 53 senario, 157 langkah dan 57 soalan | PASS |
| IPv4/CIDR — 6 input sah dan 6 input tidak sah | PASS |
| Kuiz, adaptive learning dan progress | PASS (mock) |
| Canvas fallback dan unjuran 3D | PASS (mock / model) |
| WebGL serta interaksi, eksport dan layout desktop/mobile sebenar | NOT FULLY TESTED |

Laman GitHub Pages tersedia, tetapi kebolehgunaan WebGL, desktop/mobile dan offline pada pelayar sebenar masih memerlukan ujian penerimaan. Rujuk [Validation Report](docs/VALIDATION_REPORT.md).

## Privacy, Scope & Limitations

- Aplikasi ini ialah simulator pendidikan berasaskan senario, bukan emulator Cisco IOS, packet capture tool atau simulator trafik sebenar.
- Animasi dan masa dalam visualisasi tidak mengukur latency atau prestasi rangkaian sebenar.
- Kemajuan disimpan secara lokal dalam pelayar jika localStorage dibenarkan. Tiada akaun, sync antara peranti, analytics atau backend. Eksport JSON tidak termasuk fungsi import.
- Three.js r128 ialah versi yang dibundel untuk kegunaan offline; bukan keluaran terkini Three.js.
- Kandungan adalah untuk pembelajaran asas networking dan tidak mewakili kurikulum CCNA rasmi yang lengkap.

## Technical References

Rujukan teknikal mengikut modul tersedia di [docs/SOURCES.md](docs/SOURCES.md), termasuk Cisco, IETF RFC, IEEE dan IANA. Gunakan standard dan dokumentasi rasmi apabila memerlukan butiran protokol sebenar.

## Project Status

**V1.0 — Release Candidate**, dibangunkan untuk pembelajaran kendiri dan portfolio Computer Science, Networking & Cybersecurity. Ujian model telah lulus; pengesahan menyeluruh pada pelayar sebenar belum selesai.

Cadangan pembangunan seterusnya (belum diimplementasikan): ujian browser cross-platform, penambahbaikan accessibility dan latihan konfigurasi rangkaian yang lebih mendalam.

## Author

**Munzir-Mdn**  
Computer Science · Networking & Cybersecurity

[GitHub Profile](https://github.com/Munzir-Mdn) · [Live Demo](https://munzir-mdn.github.io/munzir-3d-interactive-networking-academy/)

## License & Attribution

Three.js dibundel dengan notis MIT asal. Lihat [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Lesen untuk kod dan kandungan aplikasi asal belum ditetapkan oleh pemilik repository; lesen Three.js tidak secara automatik meliputi keseluruhan projek.

---

Learning networking by understanding how data moves.
