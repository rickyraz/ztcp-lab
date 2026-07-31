# Pemetaan Zig ke TCP/IP

| Konsep Zig | Eksperimen |
|---|---|
| `[N]u8` | packet buffer tetap |
| `[]const u8` | view input yang dipinjam |
| `[]u8` | serialisasi output |
| `u4`, `u13` | version/IHL/flags/fragment offset setelah validasi |
| error union | malformed packet |
| optional | socket/connection yang mungkin kosong |
| enum | protocol number dan TCP state |
| `union(enum)` | event/action TCP |
| `defer`, `errdefer` | cleanup FD dan inisialisasi |
| allocator | ownership TCB, queue, payload |
| `std.testing` | unit dan golden packet test |
| `std.Io` | adapter I/O setelah core stabil |
| `@cImport` | Linux TUN ioctl |

## Dua jalur belajar

**Zig:** nilai/tipes → array/slice → pointer/lifetime → error union → optional → struct/tagged union → endian/bit operation → allocator → testing → I/O → Linux interop → fuzzing.

**TCP/IP:** raw bytes → network byte order → IPv4 → checksum → ICMP → UDP → TCP header → sequence number → state machine → retransmission → flow control → congestion control.

Pelajari vertikal: slice + IPv4 parser, tagged union + TCP transition, bounds check + malformed packet.

## Pertanyaan wajib

Untuk setiap parser:

1. Siapa pemilik buffer?
2. Berapa lama setiap slice valid?
3. Apa error untuk input terpotong?
4. Di mana integer bisa overflow?
5. Bagaimana endian dibuktikan?
6. Apa invariant yang divalidasi?

Untuk TCP:

- Mengapa SYN/FIN mengonsumsi satu sequence number?
- Apa perbedaan `SND.UNA`, `SND.NXT`, dan `RCV.NXT`?
- Apa yang sebenarnya diakui ACK?
- Apa yang dilakukan saat SYN-ACK atau ACK hilang?
- Bagaimana perbandingan sequence bekerja saat wraparound?
