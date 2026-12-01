# Website Portofolio Muhamad Hardiyansyah

Website statis (HTML, CSS, JavaScript murni, tanpa framework). Cukup unggah satu folder ini ke hosting mana pun.

## Isi folder

```
index.html            halaman utama (semua tampilan & logika ada di sini)
img/foto-potong.webp  foto profil (latar belakang sudah dihapus)
materi/               file yang bisa diunduh pengunjung
materi/pratinjau/     gambar pratinjau halaman pertama (opsional)
```

## Online-kan gratis

**Cara tercepat — Netlify Drop**
1. Buka https://app.netlify.com/drop
2. Seret folder ini ke halaman tersebut. Selesai, Anda langsung dapat alamat website.

**GitHub Pages**
1. Buat repository baru, unggah semua file di folder ini.
2. Settings → Pages → Source: `main` / root → Save.
3. Website aktif di `https://<username>.github.io/<nama-repo>/`.

## Menambah materi unduhan

1. Taruh file di folder `materi/` (PDF, XLSX, DOCX, PPTX, ZIP, dan lainnya). Gunakan nama file tanpa spasi, misalnya `dasar-html-css.pdf`.
2. Buka `index.html`, cari `const MATERI = [`, lalu tambahkan satu objek baru:

```js
{id:'html', judul:'Cheat Sheet HTML & CSS Dasar', kategori:'Web', format:'PDF', ukuran:'120 KB', halaman:'3 halaman', tanggal:'2027-01-15',
 file:'materi/dasar-html-css.pdf', pratinjau:'materi/pratinjau/dasar-html-css.jpg',
 ringkas:'Kalimat singkat tentang isi materi.',
 isi:['Poin isi 1','Poin isi 2','Poin isi 3']},
```

- `id` harus unik. `kategori` baru otomatis muncul sebagai tombol filter.
- `pratinjau` boleh dihapus jika tidak ada gambar.
- Jumlah materi di beranda dan pencarian cepat (Ctrl K) ikut bertambah otomatis.

## Mengubah isi lain

Semua data ada di bagian atas `<script>` dalam `index.html`:

- `XP` – pengalaman kerja, kepemiluan, organisasi, pendidikan (grafik linimasa dibuat otomatis)
- `SKILL` – kartu keahlian
- `PROYEK` – kartu proyek (isi `tautan` untuk menautkan ke Figma, GitHub, Google Drive, dsb.)
- `SECTIONS` – nama menu dan rumus yang tampil di bilah rumus

## Tema & foto

- Tombol bulan/matahari di kanan atas mengganti tema terang dan gelap; pilihan pengunjung diingat di browser mereka.
- Warna diatur di bagian atas `<style>` (variabel `--pri` emerald, `--gold2` emas, `--bg` latar).
- Untuk mengganti foto, timpa `img/foto-potong.webp` dengan foto setengah badan berlatar transparan (PNG/WebP, sekitar 700 × 700 px). Hapus latar dengan remove.bg atau Canva.
