# Arsitektur

## Aliran data

```text
Linux TUN/TAP adapter
        ↓ []const u8
protocol core (pure parser/processor/state machine)
        ↓ []u8 atau Action
Linux TUN/TAP adapter
```

Core tidak boleh bergantung pada file descriptor, clock, thread, logger, atau global allocator.

## Modul yang direncanakan

```text
src/core/       cursor, endian, checksum, packet_buffer
src/ipv4/       header, parser, serializer
src/icmp/       header, echo
src/udp/        header, socket
src/tcp/        header, flags, sequence, state, event, action, tcb, transition
src/platform/linux/tun.zig
```

Jangan membuat file sebelum eksperimennya diperlukan. Struktur di atas adalah arah, bukan kewajiban scaffold.

## Aturan representasi

- Wire format dibaca/ditulis byte demi byte dalam network byte order.
- `packed struct` bukan shortcut untuk packet mentah.
- `[]const u8` berarti view pinjaman; input harus tetap hidup.
- `[]u8` hanya untuk buffer output yang boleh dimutasi.
- Field internal boleh memakai tipe seperti `u4`, `u13`, atau enum setelah parsing tervalidasi.
- Parser selalu memeriksa panjang sebelum slicing.

## Ownership dan kapasitas

Mulai dengan fixed-size storage:

```zig
const MaxPacketSize = 2048;
const MaxConnections = 64;
const MaxActions = 16;
```

Setiap allocation (jika akhirnya diperlukan) harus menjawab: siapa owner, siapa free, lifetime, dan perilaku saat penuh. Gunakan allocator sebagai parameter; jangan menyembunyikan allocator global.

## TCP model

```text
Current State + Event → New State + Actions
```

`Action` dieksekusi adapter/application layer. Dengan begitu transition test tidak memerlukan network.

## Batas tahap awal

Tahap awal hanya menangani IPv4 tanpa fragment reassembly, satu segment TCP, tanpa out-of-order, retransmission, window scaling, SACK, dan congestion control. Setiap batasan harus menjadi test atau catatan, bukan asumsi diam-diam.
