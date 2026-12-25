# Validation Report — Munzir 3D Interactive Networking Academy V1.0

**Tarikh:** 25 Disember 2026  
**Status:** Model & static checks PASS; real-browser verification NOT TESTED (release candidate).

## Keputusan yang diperhatikan

| Ujian | Status | Bukti |
|---|---|---|
| Struktur HTML, tag, ID unik, Node syntax | PASS | Validator skill: errors=[]; warning tiada import map kerana vendor dibundel |
| Modul dan data scenario | PASS | 19 modul, 53 senario, 157 langkah, 27 step gagal, link/node index sah |
| Kuiz & pilihan jawapan | PASS (mock) | 57 soalan dirender dan dijawab dalam harness; 19 skor 100% |
| Adaptive level dan rekod best/last | PASS (mock) | Jawapan salah → Asas; 67% → Praktikal; best score kekal; recommendation dan reset |
| IPv4 calculator | PASS | 6 input sah (/0, /24, /26, /30, /31, /32); 6 input tidak sah ditolak |
| Play/Pause/Step/Reset & path | PASS (mock) | 157 state checkpoint dan koordinat finite; peralihan masa, pause dan switching state |
| Canvas fallback logic | PASS (mock) | WebGL context mock mengembalikan null; 2D dipilih; semua langkah dipanggil tanpa error |
| Three.js runtime | PASS (Node) | REVISION=128; 44 orthographic projection checkpoints pada stack OSI/TCP-IP; tidak membuktikan WebGL sebenar |
| localStorage, export | PASS (mock) | Penyimpanan/clear state dan Blob dibina menggunakan mock |
| External assets | PASS (static) | Tiada script/link/img bergantung pada URL luar; vendor inline |
| WebGL 3D dengan browser | NOT TESTED | Chromium launcher wujud tetapi binary di belakangnya tiada; file:// cloud browser disekat |
| Desktop/mobile screenshot, label clipping, keyboard/touch | NOT TESTED | Pelayar sebenar tidak tersedia; CSS breakpoint dan projection test sahaja |
| Browser offline dan context loss sebenar | NOT TESTED | Model fallback diuji dengan mock; tiada jaminan semua pelayar |
| Browser persistent storage/export download | NOT TESTED | Harness menggunakan localStorage/Blob mock |
| GitHub Pages deployment | NOT TESTED | Tidak diminta untuk deploy |

## Reproducibility

```bash
node tests/test-model.cjs
```

Output sebenar (ringkasan):
{
  "status": "PASS",
  "modules": 19,
  "scenarios": 53,
  "steps": 157,
  "questions": 57,
  "failSteps": 27,
  "calculatorValid": 6,
  "calculatorInvalid": 6,
  "localStorageMock": "PASS",
  "quizLogic": "PASS",
  "adaptive": "PASS",
  "playPauseStepReset": "PASS",
  "fallbackDOMCanvasMock": "PASS",
  "threeRevision": "128",
  "projectionChecks": 44,
  "exportBlobMock": "PASS",
  "browser": "NOT TESTED"
}

## Manual acceptance test (jalankan pada Chrome/Edge/Firefox)

1. Buka index.html. Pastikan M01 dan tag Three.js WebGL atau Canvas 2D dipaparkan.
2. Tekan Main, Jeda, Langkah ›, ‹ Langkah, Reset; periksa status dan marker sepadan.
3. Tukar 3D/2D ketika dijeda; langkah kekal. Seret 3D, scroll atau +/- untuk zoom, reset view.
4. Breakpoint: desktop 1440×900 dan telefon 390×844; semak tiada horizontal overflow, label readable, scroll dan touch. Semak tema terang/gelap.
5. Semak M04/M05 stack, M03 empat topologi, M08 ARP request/reply, M13 loss TCP/UDP, M16 DORA, M17 TLS.
6. Pilih Troubleshoot pada setiap modul; pastikan failure step jelas. Cuba kuiz salah dan betul, ulang, reload, export JSON, reset (selepas sahkan).
7. Calculator: 192.168.1.70/26 → 192.168.1.64, broadcast .127, 62 usable. 10.0.0.8/31 → 2 endpoint; 255.255.255.255/32 → single route. Input 256.0.0.1 harus ditolak.
8. Matikan akses Internet dan buka fail semula. Paksa WebGL tidak tersedia melalui browser/test config; pastikan Canvas berfungsi. Uji context loss jika mampu.
9. Semak console browser. Tidak sepatutnya ada error aplikasi. LocalStorage mungkin diblok oleh polisi file:// / private mode.
10. Jika lulus, jadikan repository release V1.0; jika ada kelemahan visual/runtime, baiki dan uji semula.

**Nota:** Skrip browser disertakan *untuk* pelaksanaan pada mesin dengan Chromium; ia tidak dianggap bukti lulus. Tiada screenshot rekaan atau demonstrasi palsu. Jangan gunakan simulator untuk mengukur prestasi rangkaian sebenar.
