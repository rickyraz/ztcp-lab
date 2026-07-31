# ztcp-lab

Learning lab: Zig 0.16.0 dan TCP/IP melalui eksperimen kecil yang dapat diuji.

## Cara memakai dokumen

1. Ikuti urutan di [roadmap](roadmap.md).
2. Sebelum coding, tulis invariant dan prediksi hasil test.
3. Centang `[x]` hanya jika kriteria selesai terpenuhi, bukan sekadar kode ada.
4. Catat kesalahan dan asumsi di [milestone-notes](milestone-notes.md).

## Dokumen

- [Roadmap dan Definition of Done](roadmap.md)
- [Arsitektur dan batas modul](architecture.md)
- [Pemetaan konsep Zig ke TCP/IP](zig-tcpip.md)
- [Strategi test, fuzzing, dan penggunaan AI](testing-ai.md)
- [Referensi RFC dan dokumentasi](references.md)

## Prinsip proyek

- Core protokol pure: bytes masuk, bytes atau action keluar.
- Parser wire membaca byte eksplisit; jangan `@bitCast` packet mentah.
- Mulai dengan fixed-size storage dan tanpa allocator.
- TUN dahulu untuk Layer 3; TAP + Ethernet + ARP belakangan.
- Implementasi awal boleh terbatas, tetapi batasnya harus tertulis dan diuji.

## Versi dan perintah dasar

```text
Zig: 0.16.0

zig build
zig build test
zig build run
```

Target akhir bukan stack production. Targetnya adalah pemahaman yang dapat dibuktikan lewat test, packet capture, dan penjelasan ulang.
