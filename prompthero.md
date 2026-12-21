Edit @index.html saja (jangan baca file lain):
1. Ubah `header.hero` menjadi layout 2 kolom (`7fr` teks di kiri, `5fr` foto di kanan; stack di mobile).
2. Tampilkan `assets/zaidane-hero.png` di sisi kanan dengan `object-fit: cover` dan fade halus di tepi bawah agar menyatu dengan latar `#002941`[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span).
3. Sertakan fallback `.slot-guide` jika gambar gagal dimuat.
4. Pertahankan palet `#002941` (bg), `#b6dfed` (teks), `#fd6e6e` (aksen), dan jangan pernah menaruh teks `#fd6e6e` di atas latar biru muda[span_3](start_span)[span_3](end_span).
5. Tampilkan ringkasan diff singkat.