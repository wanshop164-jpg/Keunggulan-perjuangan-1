# Pengembaraan Khulafa Ar-Rasyidin 🕌

Kuiz web interaktif untuk **Pelajaran 26: Keunggulan Perjuangan Khulafa Ar-Rasyidin** (Pendidikan Islam, Buku Teks MS 155–160).

Pelajar menyusuri 4 zaman khalifah — Abu Bakar, Umar, Uthman dan Ali — sambil menjawab 15 soalan. Setiap jawapan betul menerangi satu bintang pada laluan pengembaraan, dan markah akhir menentukan anugerah.

## ✨ Ciri-ciri
- 15 soalan aneka pilihan merentasi 4 zaman khalifah
- Maklum balas ringkas selepas setiap soalan (rujukan terus daripada nota)
- Bar kemajuan + jejak bintang Islami
- Reka bentuk responsif (telefon, tablet, komputer)
- Satu fail sahaja, tiada pemasangan — buka terus dalam pelayar

## 🚀 Cara hos percuma di GitHub Pages
1. Cipta repositori baharu di GitHub (contoh: `khulafa-ar-rasyidin`).
2. Muat naik fail `index.html` (dan `README.md`) ke repositori itu.
3. Pergi ke **Settings → Pages**.
4. Pada **Source**, pilih branch `main` dan folder `/ (root)`, kemudian **Save**.
5. Tunggu seminit — laman akan terbit di:
   `https://NAMA-PENGGUNA.github.io/khulafa-ar-rasyidin/`

## 💻 Jalankan secara setempat
Klik dua kali `index.html`, atau buka dengan mana-mana pelayar web.

## 🛠️ Mengubah soalan
Semua soalan berada di dalam pemboleh ubah `QUESTIONS` di bahagian `<script>` fail `index.html`:

```js
{ era:0, q:"Soalan...", o:["A","B","C","D"], a:1, why:"Penerangan jawapan." }
```
- `era` : zaman khalifah (0 = Abu Bakar, 1 = Umar, 2 = Uthman, 3 = Ali)
- `o`   : senarai pilihan jawapan
- `a`   : indeks jawapan betul (bermula 0)
- `why` : maklum balas yang dipaparkan selepas menjawab

## 📚 Sumber
Buku Teks Pendidikan Islam, MS 155–160 · Pelajaran 26.
