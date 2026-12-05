# Video Sorter

Video Sorter membantu tim membagi daftar klip, memutar pratinjau, dan memberi kategori pada tiap klip. Progres ditampilkan per anggota, dan kategori bisa dikelola dari antarmuka.

[Coba demo dengan klip contoh](https://reyno-project-demos.vercel.app/video-sorter/).

## Menjalankan dengan data sendiri

Gunakan Node.js 22 atau 24. Siapkan workflow n8n milikmu untuk membaca video dan kategori, menyimpan pilihan kategori, serta mengubah atau menghapus kategori.

1. Ganti URL webhook pada `src/api.ts` dengan URL workflow milikmu.
2. Sesuaikan daftar anggota dalam `src/App.tsx`.
3. Instal dependensi lalu jalankan server pengembangan.

```bash
npm ci
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000). Untuk build statis, jalankan `npm run build`.

Daftar video menggunakan kolom `Nama File`, `ID File`, dan `Link Preview`. Daftar kategori memakai `id`, `name`, dan `detail` (opsional). Variabel Gemini tidak diperlukan untuk alur sortir saat ini.

## Lisensi

[MIT](LICENSE).
