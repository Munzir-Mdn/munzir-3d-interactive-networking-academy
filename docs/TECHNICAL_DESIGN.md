# Technical design — V1.0

## Scope dan design

Tujuan: mengurangkan beban kognitif pelajar baharu dalam memahami networking. Model skematik; bukan emulasi packet-level penuh. Penghantaran data sebenar melibatkan keadaan, concurrency, timing, protokol dan hardware yang tidak dilaksanakan di sini.

### Data / state / render

- `modules`: 19 objek modul. Setiap modul mengandungi measurable objective, tiga kedalaman penerangan, istilah, rujukan, scenario, serta tiga soalan dengan penjelasan.
- `scenario`: nodes (role dan koordinat konseptual), links (pasangan indeks), langkah berurutan (from, to, label, desc, status).
- Model state: moduleIndex, scenarioIndex, stepIndex, fraction [0,1], playing, speed [0.5,2], rendererMode.
- `pathFor` menggunakan BFS pada graf tanpa arah untuk memilih laluan visual antara asal dan destinasi. Jika tiada link, langkah gagal menunjukkan cubaan/halangan. Ini bukan routing algorithm sebenar; langkah authored menerangkan keputusan protokol.
- `packetWorld` menghasilkan satu marker bergerak di antara node pada laluan; langkah gagal berhenti lebih awal (78%). Animasi bukan masa sebenar. Beberapa proses berbilang paket (flood, handshake) dipersembahkan secara bersiri, bukan serentak.
- Renderer 3D: Three.js r128 inline, orthographic camera, mesh peranti, node/link graph, grid, lights dan marker; label Canvas diproyeksikan daripada koordinat 3D.
- Renderer 2D: Canvas 2D mengguna state dan node/link yang sama. Fallback apabila WebGL tidak dapat dimulakan atau WebGL context lost; tiada kebergantungan CDN. 3D tidak dipulihkan automatik selepas context loss; reload untuk cuba kembali.
- Orbit/zoom dan keyboard arrows pada canvas 3D; +/- untuk zoom. State simulasi kekal semasa pertukaran renderer. Hanya satu requestAnimationFrame; draw ketika dirty. Geometry/material dibuang semasa scene rebuild.
- OSI dan TCP/IP menggunakan stack abstrak. Ethernet field block tidak menurut skala byte.

## Adaptive Learning

Peraturan, bukan AI generatif:
- Asas (analogi, konsep), Praktikal (contoh/perjalanan data), Mendalam (batasan/teori).
- Jawapan salah mencadangkan Asas; >=2 betul mencadangkan Mendalam sementara sesi.
- Selepas kuiz, 100% → Mendalam; 67% → Praktikal; 0–33% → Asas.
- Skor terbaik 100% menandakan modul dikuasai. Cadangan sidebar mula dengan modul lemah yang pernah dicuba, kemudian modul belum dikuasai.
- localStorage menyimpan best, last, attempts, active module dan tema; tiada user identity atau network upload. Export JSON sahaja, tanpa import.

## IPv4 calculator

Octet 0–255, prefix integer 0–32; unsigned integer menggunakan operasi number yang tepat sehingga 2^32.
- Jumlah alamat = 2^(32−prefix)
- Network = floor(address/size)×size
- Mask = 2^32−size
- Ordinary /0–/30: broadcast=network+size−1; usable=total−2.
- /31: dua endpoint point-to-point (RFC 3021).
- /32: host route, satu alamat; tiada broadcast subnet.
- Kiraan mathematical range tidak menyatakan semua alamat boleh diberikan secara operasi (reserved, special use, routing policy).

## Rujukan

Lihat SOURCES.md dan link yang dipaparkan setiap modul. Nilai 192.168.x.x, 10.x.x.x dan 2001:db8::/32 adalah contoh pembelajaran. Tiada keputusan eksperimen live direka.

## Keserasian

Single HTML: CSS, data, JS dan pinned Three.js r128 semuanya inline; vendor MIT. CDN tidak digunakan, berbeza dengan template import map, untuk memastikan aset rendering tersedia tanpa Internet. Pelayar memerlukan JS, Canvas dan jika 3D diperlukan, WebGL. Pelayar/file URL boleh mengenakan polisi localStorage berbeza. Pelayar sebenar belum disahkan dalam penyerahan; gunakan ujian di VALIDATION_REPORT.md.
