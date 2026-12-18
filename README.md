<div align="center">

<img src="docs/img/banner.svg" alt="Motion Script v1.1.0 — bahasa animasi: satu file teks, langsung jadi gambar bergerak" width="100%">

<br>

[![Lisensi MIT](https://img.shields.io/badge/lisensi-MIT-38bdf8?style=flat-square)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-8b5cf6?style=flat-square)](https://www.python.org/)
[![Tanpa dependensi](https://img.shields.io/badge/dependensi-0-ec4899?style=flat-square)](pyproject.toml)
[![Tes](https://img.shields.io/badge/tes-39%20lulus-34d399?style=flat-square)](tests/test_motion.py)

[![tes](https://github.com/reinhald90/Motion-Script/actions/workflows/tes.yml/badge.svg)](https://github.com/reinhald90/Motion-Script/actions/workflows/tes.yml)

</div>

# Motion Script

Bahasa pemrograman untuk animasi. Satu file teks, langsung jadi gambar bergerak.

Sintaksnya memadukan kenyamanan Python, ketegasan Rust, dan ringkasnya TypeScript:
`let`/`const`, tipe opsional `-> angka`, template string `` `halo ${nama}` ``, `match`
dengan pencocokan pola, `enum`, dan operator pipe `|>`.

```
  __  __       _   _            ____            _
 |  \/  | ___ | |_(_) ___  _ __/ ___|  ___ _ __(_)_ __ | |_
 | |\/| |/ _ \| __| |/ _ \| '_ \___ \ / __| '__| | '_ \| __|
 | |  | | (_) | |_| | (_) | | | |___) | (__| |  | | |_) | |_
 |_|  |_|\___/ \__|_|\___/|_| |_|____/ \___|_|  |_| .__/ \__|
                                                  |_|   v1.1.0
```

## Coba dalam 30 detik

Tidak ada dependensi. Cukup Python 3.10+.

```bash
git clone https://github.com/reinhald90/Motion-Script.git
cd Motion-Script

cat > halo.motion <<'EOF'
adegan(720, 480, latar = "#0b1020")
let bola = lingkaran(120, 240, 34, {isi: "#38bdf8", cahaya: 18})
bola.pindah(600, 240, 1.2, "easeInOutBack").denyut(0.6, 2)
EOF

python3 -m motion gif halo.motion -o halo.gif
```

Hasilnya `halo.gif`. Buka di image viewer mana pun, atau langsung:

```bash
python3 -m motion live halo.motion     # pratinjau di browser
```

<div align="center">
<img src="docs/img/demo.gif" alt="Animasi contoh 04_timeline.motion: enum, match, timeline paralel dan seri" width="640">
<br>
<sub>Dihasilkan oleh <code>examples/04_timeline.motion</code></sub>
</div>

## Instalasi opsional

Kalau ingin perintah `motion-script` tersedia di seluruh sistem:

```bash
python -m pip install .
motion-script --version     # Motion Script 1.1.0
```

Tanpa instalasi pun tetap bisa dipakai lewat `python3 -m motion` dari folder repo.

## Perintah

| Perintah | Kegunaan |
|---|---|
| `python3 -m motion run file.motion` | jalankan, tampilkan ringkasan adegan |
| `python3 -m motion check file.motion` | periksa sintaks tanpa render |
| `python3 -m motion anim file.motion -o a.svg` | SVG beranimasi (buka di browser) |
| `python3 -m motion svg file.motion -o a.svg` | SVG diam pada detik terakhir |
| `python3 -m motion png file.motion -o a.png` | satu frame PNG |
| `python3 -m motion gif file.motion -o a.gif` | GIF |
| `python3 -m motion mp4 file.motion -o a.mp4` | MP4 (butuh ffmpeg) |
| `python3 -m motion frames file.motion` | deretan PNG |
| `python3 -m motion live file.motion` | pratinjau browser lokal |
| `python3 -m motion info` | bantuan & versi |

## Bahasa

```motion
adegan(720, 480, latar = "#0b1020")

enum Fase { Mulai, Tengah, Selesai }

fn label(f) {
  match f {
    Fase.Mulai -> "fase: mulai"
    Fase.Tengah -> "fase: tengah"
    Fase.Selesai -> "fase: selesai"
    _ -> "tak dikenal"
  }
}

let bola = lingkaran(120, 240, 34, {isi: "#38bdf8"})
let kotak_ = kotak(600, 240, 64, 64, {isi: "#facc15", sudut: 12})
let judul = teks(360, 70, label(Fase.Mulai), {ukuran: 26})

// paralel: semua mulai dari detik yang sama
paralel {
  judul.tulis_ulang("fase: tengah", cps = 26)
  bola.pindah(360, 240, 1.2, "easeInOut")
  kotak_.putar(180, 1.2)
}

// seri: tiap baris menunggu animasi sebelumnya selesai
seri {
  bola.pindah(600, 240, 0.9, "easeOutBack")
  kotak_.pindah(120, 240, 0.9, "easeOutBack")
}
```

### Yang sudah didukung

**Dasar** — `let`, `let mut`, `const`, tipe gaya Rust (`fn f(a: angka) -> angka`),
komentar `//` `#` `/* */`, blok `{ }` maupun indentasi, template string.

**Kendali** — `if`/`elif`/`else`, `while`, `for x in ...`, `loop`, `break`,
`continue`, `try`/`catch`/`throw`, `import math`, `import warna`, `import waktu`.

**Fungsi** — `fn nama(a, b = 0) -> tipe`, badan ekspresi `fn kuadrat(x) => x * x`,
lambda `fn(n) => n * 2`, rekursi, closure, `struct` + `new`.

**Match & pola** — wildcard `_`, binding, literal, rentang `1..10`, tipe
(`angka`, `teks`, `daftar`, `objek`, `kosong`, `logika`, `fungsi`, `enum`),
atau `1 | 2`, daftar `[kepala, ..sisa]` dan `[awal, ..tengah, akhir]`,
objek `{x: a, ..sisa}`, varian enum `Bentuk.Segi(n)`, serta guard `if`.

**Enum** — varian polos dan ber-field yang dipanggil seperti fungsi
(`Bentuk.Segi(4)`), dengan properti `.variant`, `.fields`, `.data`.

**Pipe** — `21 |> ganda` → 42, bisa dirantai; `_` menaruh nilai di posisi lain:
`3 |> (fn(a, b) => a - b)(10, _)` → 7.

**Timeline** — `paralel { }` (semua mulai bersama) dan `seri { }` (berurutan).
Dua animasi 1 detik menghasilkan total 1 detik pada `paralel`, 2 detik pada `seri`.

**Elemen** — `lingkaran`, `kotak`, `teks`, `garis`, `jalur`, `poligon`, `bintang`,
`hati`, `gambar`, `grup`, gradien linear/radial.

**Efek** — `animasi`, `gerak`, `pindah`, `geser`, `pudar`, `muncul`, `hilang`,
`besar`, `putar`, `warna`, `pantul`, `denyut`, `getir`, `cahaya`, `tulis_ulang`.

**Easing** — 25+ kurva termasuk `easeInOut`, `easeOutBack`, `easeOutElastic`,
`easeOutBounce`, `spring`.

## Contoh

| File | Isi |
|---|---|
| `examples/01_halo.motion` | dasar: teks dan lingkaran |
| `examples/02_parabola.motion` | lintasan parabola dengan `poligon` |
| `examples/03_ledakan.motion` | 40 partikel ledakan |
| `examples/04_timeline.motion` | **enum + match + paralel + seri** |

```bash
for f in examples/*.motion; do python3 -m motion check "$f"; done
```

## Tes

39 tes mencakup lexer, parser, template string, rekursi, struct, try/catch,
animasi, ekspor SVG, serta seluruh fitur v1.1.

```bash
python3 tests/test_motion.py          # tanpa dependensi
python3 -m pytest tests -q            # bila pytest tersedia
```

## Dokumentasi

Panduan lengkap: [`docs/MOTION_SCRIPT.md`](docs/MOTION_SCRIPT.md)

## Lisensi

MIT — lihat [LICENSE](LICENSE).
