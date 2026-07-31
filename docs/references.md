# Referensi

Pin toolchain ke Zig `0.16.0`, bukan `master`. Versi ini masih sebelum 1.0, jadi catat regression atau perilaku toolchain yang ditemukan.

## RFC berdasarkan milestone

| Topik | Referensi |
|---|---|
| Host/layer requirements | [RFC 1122](https://www.rfc-editor.org/rfc/rfc1122) |
| IPv4 | [RFC 791](https://www.rfc-editor.org/rfc/rfc791) |
| ICMPv4 | [RFC 792](https://www.rfc-editor.org/rfc/rfc792) |
| UDP | [RFC 768](https://www.rfc-editor.org/rfc/rfc768) |
| ARP | [RFC 826](https://www.rfc-editor.org/rfc/rfc826) |
| TCP | [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) |

## Dokumentasi teknis

- [Zig 0.16.0 language reference](https://ziglang.org/documentation/0.16.0/)
- [Zig 0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html)
- [Zig getting started](https://ziglang.org/learn/getting-started/)
- [Linux TUN/TAP](https://docs.kernel.org/networking/tuntap.html)

## Cara membaca

Jangan baca semua RFC linear. Buka bagian header/operation untuk IPv4, Echo untuk ICMP, format header untuk UDP, lalu header/variables/state/sequence processing untuk TCP. Tandai mana requirement standar dan mana simplifikasi ztcp-lab.
