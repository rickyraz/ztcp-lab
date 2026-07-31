# Testing, catatan belajar, dan AI

## Piramida test

```text
interoperability: ping/curl/nc
TUN integration
TCP transition
protocol packet/golden
byte utility
```

Round-trip `parse(serialize(x)) == x` berguna, tetapi tidak cukup: parser dan serializer bisa salah dengan cara yang sama. Tambahkan packet capture Linux dan vector independen.

## Minimum setiap milestone

- happy path;
- input kosong/terpotong;
- boundary integer dan kapasitas;
- checksum/endian yang salah;
- test state transition jika ada state;
- satu catatan prediksi sebelum menjalankan test.

Target fuzz: tidak panic, tidak out-of-bounds, malformed menjadi error, valid tetap diterima. Tambahkan regression test untuk setiap bug fuzz.

## Alur belajar

1. Gambar wire format dan offset.
2. Tulis invariant dan test matrix.
3. Prediksi hasil test.
4. Implementasikan bagian kecil sendiri.
5. Jalankan `zig build test`.
6. Bandingkan prediksi dengan hasil.
7. Catat kesalahan di `notes/`.
8. Baru minta AI mengkritik, bukan menulis ulang.

## Prompt review yang aman

```text
Review kode ini tanpa rewrite.
Cari hanya out-of-bounds, overflow, lifetime, ownership,
endianness, error handling, invariant RFC, dan test yang hilang.
Untuk tiap temuan jelaskan sebab sebelum patch.
Pisahkan requirement RFC, simplifikasi, asumsi, dan ketidakpastian.
```

## Format catatan milestone

```markdown
# Nama milestone
## Tujuan
## Model mental
## Format wire
## Invariant
## Ownership dan lifetime
## Error
## Implementasi
## Test dan prediksi
## Hasil packet capture
## Kesalahan saya
## Yang belum dipahami
## Referensi RFC
```

AI adalah reviewer dan penguji lisan; sumber kebenaran tetap RFC, packet capture, test vector, interoperability, dan perilaku Linux.
