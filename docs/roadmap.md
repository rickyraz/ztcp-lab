# Roadmap dan Definition of Done

Checklist ini adalah sumber status proyek. Gunakan `[ ]` belum selesai, `[x]` selesai.
Sebuah fase hanya boleh dicentang jika semua kriteria eksplisitnya terpenuhi.

## Aturan selesai

- [ ] Implementasi dapat dijelaskan tanpa menyalin AI.
- [ ] Ada test untuk happy path dan minimal 5 malformed/boundary case jika relevan.
- [ ] Tidak ada panic atau out-of-bounds pada input rusak yang diuji.
- [ ] Ownership, lifetime, endian, dan error path tertulis di catatan.
- [ ] Prediksi sebelum test dan hasil aktual sudah dibandingkan.

## Jalur utama

### 0. Fondasi proyek

- [x] Proyek memakai minimum Zig `0.16.0`.
- [ ] `zig build` berhasil.
- [ ] `zig build test` berhasil.
- [ ] Struktur `docs/`, `testdata/`, `captures/`, dan `notes/` tersedia saat dibutuhkan.

**Ekspektasi:** build reproducible; belum ada networking dan belum ada allocator wajib.

### 1. ByteCursor allocation-free

- [ ] Implement `readU8`, `readU16Be`, `readU32Be`.
- [ ] Implement `readBytes`, `skip`, `remaining`, `peekU8`.
- [ ] Gunakan `[]const u8` dan borrowed slice.
- [ ] Test kosong, cukup tepat, kurang satu byte, maksimum integer, dan read berurutan.
- [ ] Jelaskan mengapa pengecekan memakai `count > len - pos`.

**Ekspektasi:** parser util tidak mengalokasikan memory dan truncated input menjadi error, bukan panic.

### 2. Parser IPv4

- [ ] Parse version, IHL, DSCP/ECN, total length, ID.
- [ ] Parse flags, fragment offset, TTL, protocol, checksum, source, destination.
- [ ] Expose options dan payload sebagai slice yang meminjam input.
- [ ] Tolak header terpotong, version bukan 4, IHL < 5, header/options terpotong.
- [ ] Tolak total length < header length atau > input.
- [ ] Validasi checksum header.
- [ ] Tulis test packet valid dan minimal 5 packet malformed.

**Ekspektasi:** dapat menunjukkan offset setiap field dan menjelaskan lifetime `options`/`payload`.

### 3. Internet checksum

- [ ] Implement word 16-bit big-endian.
- [ ] Tangani panjang genap dan ganjil.
- [ ] Lipat carry berulang sampai habis.
- [ ] Test buffer kosong, carry, byte ganjil, checksum valid dan satu-bit corruption.

**Ekspektasi:** dapat menghitung satu contoh manual dan menjelaskan aturan verifikasi.

### 4. ICMP simulator

- [ ] Parse IPv4 lalu ICMP Echo Request.
- [ ] Buat Echo Reply tanpa heap allocation.
- [ ] Tukar source/destination.
- [ ] Hitung ulang checksum ICMP dan IPv4.
- [ ] Tolak protocol/type yang tidak sesuai dan output terlalu kecil.

**Ekspektasi:** `handlePacket(input, output)` pure dan diuji tanpa root/network.

### 5. TUN dan ping

- [ ] Adapter Linux membuka `/dev/net/tun`.
- [ ] Konfigurasi `TUNSETIFF`, `IFF_TUN | IFF_NO_PI`.
- [ ] Pisahkan adapter I/O dari protocol core.
- [ ] Uji manual dengan `tcpdump` dan `ping`.
- [ ] Sediakan cleanup command untuk `ztun0`.

**Ekspektasi:** ping ke `10.0.0.2` berhasil; core tetap bisa dites tanpa TUN.

### 6. UDP echo

- [ ] Parse/serialize source port, destination port, length, checksum.
- [ ] Implement bounded table maksimal 16 socket.
- [ ] Uji lookup, slot kosong, tabel penuh, dan echo payload.
- [ ] Uji dengan `nc -u`.

**Ekspektasi:** payload UDP dikembalikan; belum ada klaim reliability/order.

### 7. TCP header dan sequence

- [ ] Parse/serialize data offset, ports, sequence, acknowledgment, window, flags.
- [ ] Parse options dengan bounds check.
- [ ] Implement pseudo-header checksum.
- [ ] Implement sequence comparison dengan wrapping arithmetic.
- [ ] Test boundary `0`, `0x7fffffff`, `0x80000000`, `0xffffffff`.

**Ekspektasi:** dapat menghitung ACK dan wraparound secara manual.

### 8. Pure TCP state machine

- [ ] Model state dengan enum.
- [ ] Model event/action dengan tagged union.
- [ ] `transition` tidak mengetahui FD, TUN, clock, logger, atau global allocator.
- [ ] Implement LISTEN -> SYN-RECEIVED -> ESTABLISHED.
- [ ] Test SYN, SYN-ACK, ACK, duplicate/invalid event.

**Ekspektasi:** test deterministik: state + event menghasilkan state + action.

### 9. Satu segment data dan HTTP hello

- [ ] Terima payload hanya jika `SEQ == RCV.NXT`.
- [ ] Majukan `RCV.NXT` sebesar payload length.
- [ ] Kirim ACK yang benar.
- [ ] Kirim response HTTP tetap `hello`.
- [ ] Uji `curl http://10.0.0.2:8080`.

**Ekspektasi:** satu request sederhana berhasil; out-of-order/retransmission masih batasan tertulis.

### 10. Close dan reliability

- [ ] FIN dan state close dasar.
- [ ] Duplicate segment detection.
- [ ] Retransmission queue dan timer.
- [ ] Invalid ACK, zero window, timeout.
- [ ] Out-of-order buffer dan receive/send window.

**Ekspektasi:** happy path dan failure path tidak membuat state machine korup.

### 11. Fuzzing

- [ ] Fuzz parser IPv4, ICMP, UDP, TCP.
- [ ] Fuzz transition state machine.
- [ ] Pastikan malformed input tidak panic/out-of-bounds.
- [ ] Simpan minimal satu regression case setiap bug ditemukan.

**Ekspektasi:** fuzz menemukan bug yang kemudian menjadi test tetap.

### 12. TAP, Ethernet, dan ARP

- [ ] Parse Ethernet frame.
- [ ] Jawab ARP request dan simpan bounded ARP cache.
- [ ] Bungkus IPv4 ke Ethernet.
- [ ] Reuse IPv4/ICMP/UDP/TCP core tanpa perubahan protokol.

**Ekspektasi:** adapter Layer 2 dapat diganti tanpa menggandakan protocol core.

## Batasan yang sengaja belum dikerjakan

- [ ] Fragment reassembly IPv4.
- [ ] TCP window scaling dan SACK.
- [ ] Full congestion control.
- [ ] Production hardening dan performa benchmark.

Tambahkan item hanya ketika milestone sebelumnya benar-benar stabil.
