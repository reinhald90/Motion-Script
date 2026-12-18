<div align="center">

<img src="docs/img/banner.svg" alt="Motion Script v1.1.0 — bahasa animasi: satu file teks, langsung jadi gambar bergerak" width="100%">

<br><br>

**Bahasa pemrograman untuk animasi.**
Tulis satu berkas teks, dapatkan SVG, PNG, GIF, atau MP4.
Tanpa dependensi, tanpa browser, tanpa toolchain tambahan.

<br>

[![Lisensi MIT](https://img.shields.io/badge/lisensi-MIT-38bdf8?style=flat-square)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-8b5cf6?style=flat-square)](https://www.python.org/)
[![Dependensi](https://img.shields.io/badge/dependensi-0-ec4899?style=flat-square)](pyproject.toml)
[![Tes](https://img.shields.io/badge/tes-39%20lulus-34d399?style=flat-square)](tests/test_motion.py)
[![Contoh](https://img.shields.io/badge/contoh-4-6ee7ff?style=flat-square)](examples)
[![Versi](https://img.shields.io/badge/versi-1.1.0-facc15?style=flat-square)](#-riwayat-versi)

[![tes](https://github.com/reinhald90/Motion-Script/actions/workflows/tes.yml/badge.svg)](https://github.com/reinhald90/Motion-Script/actions/workflows/tes.yml)

<br>

[Mulai cepat](#-mulai-cepat) · [Bahasa](#-bahasa) · [Alur kerja](#-alur-kerja) · [Fitur](#-fitur-bahasa) · [Galeri](#-galeri) · [Dokumentasi](docs/MOTION_SCRIPT.md)

</div>

---

<img src="docs/img/kode.svg" alt="Contoh kode Motion Script dengan sorotan sintaks: adegan, enum Fase, fungsi label dengan match, dan blok paralel" width="100%">

---

## ✦ Mulai cepat

Butuh **Python 3.10+** saja. Tidak ada `pip install`, tidak ada `npm`.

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

<div align="center">
<img src="docs/img/demo.gif" alt="Animasi hasil examples/04_timeline.motion: enum, match, timeline paralel dan seri" width="620">
<br>
<sub><b>Contoh nyata:</b> hasil <code>examples/04_timeline.motion</code> — enum, <code>match</code>, <code>paralel</code>, dan <code>seri</code></sub>
</div>

Ingin memasang perintah `motion-script` ke seluruh sistem?

```bash
python -m pip install .
motion-script --version     # Motion Script 1.1.0
```

---

## ✦ Alur kerja

<img src="docs/img/alur.svg" alt="Alur kerja: berkas .motion melalui lexer, parser, interpreter, dan scene, lalu dirender menjadi SVG, PNG, GIF, atau MP4" width="100%">

Semuanya berjalan dalam **satu proses Python**. Raster, GIF, dan video ditulis
sendiri di dalam proyek — tidak ada Pillow, tidak ada ffmpeg wajib, tidak ada
browser headless.

---

## ✦ Perintah

| Perintah | Kegunaan |
|:--|:--|
| `python3 -m motion run file.motion` | jalankan, tampilkan ringkasan adegan |
| `python3 -m motion check file.motion` | periksa sintaks tanpa merender |
| `python3 -m motion anim file.motion -o a.svg` | SVG beranimasi (buka di browser) |
| `python3 -m motion svg file.motion -o a.svg` | SVG diam pada detik terakhir |
| `python3 -m motion png file.motion -o a.png` | satu frame PNG |
| `python3 -m motion gif file.motion -o a.gif` | GIF |
| `python3 -m motion mp4 file.motion -o a.mp4` | MP4 (butuh ffmpeg penuh) |
| `python3 -m motion frames file.motion` | deretan PNG |
| `python3 -m motion live file.motion` | pratinjau browser lokal |
| `python3 -m motion info` | bantuan & versi |

---

## ✦ Bahasa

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
let kubus = kotak(600, 240, 64, 64, {isi: "#facc15", sudut: 12})
let judul = teks(360, 70, label(Fase.Mulai), {ukuran: 26})

// paralel — semua mulai dari detik yang sama
paralel {
  judul.tulis_ulang("fase: tengah", cps = 26)
  bola.pindah(360, 240, 1.2, "easeInOut")
  kubus.putar(180, 1.2)
}

// seri — tiap baris menunggu animasi sebelumnya selesai
seri {
  bola.pindah(600, 240, 0.9, "easeOutBack")
  kubus.pindah(120, 240, 0.9, "easeOutBack")
}
```

### Sekilas sintaks

| Konsep | Ditulis sebagai |
|:--|:--|
| Variabel | `let x = 1` · `let mut x = 1` · `const X = 1` |
| Tipe (opsional) | `fn tambah(a: angka, b: angka) -> angka` |
| Teks templat | `` `kepala=${kepala} sisa=${sisa}` `` |
| Komentar | `//` · `#` · `/* ... */` |
| Blok | `{ }` atau indentasi gaya Python |
| Fungsi | `fn f(x) { }` · `fn f(x) => x * 2` · `fn(n) => n * 2` |
| Pencocokan | `match x { 1 -> ..., _ -> ... }` |
| Pipe | `21 \|> ganda` |
| Timeline | `paralel { }` · `seri { }` |
| Modul | `import math` · `import warna` · `import waktu` |

---

## ✦ Fitur bahasa

<img src="docs/img/fitur.svg" alt="Enam kartu fitur: match dan pola, enum, operator pipe, timeline paralel dan seri, efek siap pakai, tanpa dependensi" width="100%">

<details>
<summary><b>01 · match &amp; 9 jenis pola</b></summary>

<br>

`match` memilih cabang pertama yang polanya cocok. Bila tidak ada yang cocok
dan tidak ada `_`, runtime memberi error yang menyebut nilai gagal cocok.

```motion
match nilai {
  0 -> "nol"
  1 | 2 | 3 -> "kecil"
  4..10 -> "sedang"
  [kepala, ..sisa] -> `sisa=${sisa}`
  {x: a, y: b} -> a + b
  Bentuk.Segi(n) -> n * n
  angka if nilai < 0 -> "negatif"
  _ -> "lain"
}
```

| Pola | Contoh |
|:--|:--|
| wildcard | `_` |
| binding | `x` |
| literal | `1`, `"halo"`, `true`, `null` |
| rentang | `1..5` (inklusif) |
| tipe | `angka`, `teks`, `daftar`, `objek`, `kosong`, `logika`, `fungsi`, `enum` |
| atau | `1 \| 2 \| "dua"` |
| daftar | `[a, b]`, `[kepala, ..sisa]`, `[awal, ..tengah, akhir]` |
| objek | `{x, y}`, `{x: a, ..sisa}` |
| enum | `Warna.Merah`, `Bentuk.Segi(n)` |

</details>

<details>
<summary><b>02 · enum</b></summary>

<br>

```motion
enum Fase { Mulai, Tengah, Selesai }
enum Bentuk { Segi(n), Bulat(r), Kosong }

tulis(Fase.Mulai.variant)          // Mulai
tulis(Fase.Mulai == Fase.Mulai)    // true

let s = Bentuk.Segi(4)
tulis(s.n)          // 4
tulis(s.fields)     // ["n"]
tulis(Bentuk.Segi(n = 7).n)        // 7
```

Varian ber-field dipanggil seperti fungsi, baik posisional maupun bernama.

</details>

<details>
<summary><b>03 · operator pipe |&gt;</b></summary>

<br>

Nilai di kiri disisipkan sebagai argumen **pertama** fungsi di kanan.

```motion
let ganda = fn(n) => n * 2
tulis(21 |> ganda)                                 // 42
tulis(5 |> (fn(n) => n + 1) |> (fn(n) => n * 10))  // 60
tulis(3 |> (fn(a, b) => a - b)(10, _))             // 7
```

Presedensinya **paling lemah** seperti F#, jadi bungkus dengan kurung bila perlu:
`(5 |> ganda) + 1`.

</details>

<details>
<summary><b>04 · timeline paralel &amp; seri</b></summary>

<br>

Animasi antarelemen sudah berjalan bersamaan secara bawaan. Dua blok ini membuat
maksudnya eksplisit dan bisa diukur.

| Blok | Arti | Durasi total |
|:--|:--|:--|
| `paralel { }` | semua pernyataan mulai dari detik yang sama | animasi terpanjang |
| `seri { }` | tiap pernyataan menunggu yang sebelumnya | jumlah semua durasi |

```motion
paralel { a.pindah(350, 150, 1.0)  b.pindah(50, 150, 1.0) }   // total 1.0 detik
seri    { a.pindah(350, 150, 1.0)  b.pindah(50, 150, 1.0) }   // total 2.0 detik
```

`semua { }` adalah alias dari `paralel`.

</details>

<details>
<summary><b>05 · elemen, efek, dan easing</b></summary>

<br>

**Bentuk** — `lingkaran`, `kotak`, `teks`, `garis`, `jalur`, `poligon`, `bintang`,
`hati`, `gambar`, `grup`, gradien linear & radial.

**Efek** — `animasi`, `gerak`, `pindah`, `geser`, `pudar`, `muncul`, `hilang`,
`besar`, `putar`, `warna`, `pantul`, `denyut`, `getir`, `cahaya`, `tulis_ulang`.

**Easing** — 26 kurva: `linear`, `ease`, `easeInQuad` … `easeInOutExpo`,
`easeOutBack`, `easeInBack`, `easeOutElastic`, `easeOutBounce`, `spring`,
`smooth`, `step`, serta nama Indonesia `masuk`, `keluar`, `memantul`, `kenyal`.

**Waktu** — `sekarang()` (detik berjalan), `total()` (durasi), `tunggu(detik)`.

</details>

<details>
<summary><b>06 · nol dependensi</b></summary>

<br>

| Bagian | Ditulis sendiri | Tanpa |
|:--|:--|:--|
| Raster ke piksel | `raster.py`, `pngread.py` | Pillow |
| GIF | `gif.py` | ImageMagick |
| Video | `video.py` | ffmpeg wajib |
| SVG | `render.py` | browser/headless |
| Tes | `tests/test_motion.py` | pytest (opsional) |

Instalasi hanya butuh Python 3.10+ dan pustaka standar.

</details>

---

## ✦ Galeri

<div align="center">

| <img src="docs/img/karya/01_halo.svg" alt="Contoh 01 halo: teks dan lingkaran" width="250"> | <img src="docs/img/karya/02_parabola.svg" alt="Contoh 02 parabola: lintasan dengan poligon" width="250"> |
|:--:|:--:|
| **01_halo.motion**<br><sub>dasar: teks + lingkaran</sub> | **02_parabola.motion**<br><sub>lintasan parabola</sub> |

| <img src="docs/img/karya/03_ledakan.svg" alt="Contoh 03 ledakan: 40 partikel" width="250"> | <img src="docs/img/karya/04_timeline.svg" alt="Contoh 04 timeline: enum, match, paralel" width="250"> |
|:--:|:--:|
| **03_ledakan.motion**<br><sub>40 partikel + easing</sub> | **04_timeline.motion**<br><sub>enum + match + paralel</sub> |

<sub>Semua gambar di atas adalah frame terakhir yang dirender langsung dari folder <code>examples/</code>.</sub>

</div>

---

## ✦ Struktur proyek

```text
Motion-Script/
├── motion/                  # inti bahasa (19 modul)
│   ├── lexer.py             # teks → token
│   ├── parser.py            # token → AST
│   ├── ast_nodes.py         # simpul AST
│   ├── patterns.py          # pencocokan pola + enum
│   ├── interpreter.py       # eksekusi AST, scope, waktu
│   ├── scene.py             # elemen, keyframe, timeline
│   ├── objects.py           # metode elemen (efek)
│   ├── stdlib.py            # fungsi bawaan (bentuk, warna, teks)
│   ├── values.py            # nilai runtime + 26 easing
│   ├── render.py            # scene → SVG
│   ├── raster.py            # SVG → piksel
│   ├── gif.py               # frame → GIF
│   ├── video.py             # frame → MP4
│   └── cli.py               # antarmuka perintah
├── examples/                # 4 skrip contoh
├── tests/test_motion.py     # 39 tes
├── docs/                    # panduan + aset SVG
└── pyproject.toml           # kemasan & entry point
```

---

## ✦ Tes

```bash
python3 tests/test_motion.py      # tanpa dependensi
python3 -m pytest tests -q        # bila pytest tersedia
```

```
39/39 tes lulus
```

Cakupan: lexer, parser, template string, rekursi, struct, `try`/`catch`,
animasi berurutan, ekspor SVG, serta seluruh fitur v1.1 — `match`, pola,
`enum`, pipe, dan timeline.

CI menjalankan tes yang sama di **Python 3.10, 3.11, dan 3.12**, memeriksa
semua contoh, lalu merender satu GIF sebagai bukti.

---

## ✦ Riwayat versi

| Versi | Sorotan |
|:--|:--|
| **1.1.0** | `match` + 9 jenis pola, `enum`, pipe `\|>`, timeline `paralel`/`seri`, badan fungsi `=>`, dokumentasi penuh |
| 1.0.0 | Rilis pertama: lexer, parser, interpreter, scene, render SVG/PNG/GIF/MP4 |

---

## ✦ Dokumentasi

- 📘 [Panduan bahasa lengkap](docs/MOTION_SCRIPT.md) — sintaks, pola, efek, contoh
- 🧪 [Berkas tes](tests/test_motion.py) — perilaku yang dijamin
- 💡 [Contoh siap pakai](examples) — mulai dari dasar sampai timeline

---

## ✦ Berkontribusi

Kontribusi terbuka. Alur yang disarankan:

1. Buat *branch*: `git checkout -b fitur/nama-fitur`
2. Tambahkan tes untuk perilaku baru di `tests/test_motion.py`
3. Pastikan `python3 tests/test_motion.py` tetap **39/39 lulus** (atau lebih)
4. Buka *pull request* dengan penjelasan singkat dan contoh keluaran

Aturan singkat: satu fitur satu PR, sertakan tes, dan jangan menambah dependensi
tanpa alasan kuat.

---

## ✦ Lisensi

MIT — lihat [LICENSE](LICENSE).

<div align="center">
<br>
<sub>Dibuat dengan Python, tanpa dependensi, dan cukup banyak kurva easing.</sub>
</div>
