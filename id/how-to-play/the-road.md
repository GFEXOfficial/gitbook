# Jalan dan balapan

## Gap

Setiap pasar membandingkan dua koin. **Gap** adalah harga koin pertama dikurangi harga koin kedua, dalam dolar AS. Untuk BTC - ETH, gap-nya adalah harga BTC dikurangi harga ETH.

Jalan di layar menampilkan gap ini. Jalan yang lebih lebar berarti gap lebih besar, dan jalan yang lebih sempit berarti gap lebih kecil.

## Pilihanmu

* **WIDEN (Gap ↑):** kamu kira gap akan lebih besar saat balapan berakhir.
* **NARROW (Gap ↓):** kamu kira gap akan lebih kecil saat balapan berakhir.

## Balapan

Balapan berlangsung sesuai Waktu Sprint yang kamu pilih, dari 1 hingga 10 detik. Selama balapan, layar menunjukkan apakah kamu sedang **WINNING**, **EVEN**, atau **LOSING** saat itu, dan motormu melaju ke depan atau tertinggal sesuai kondisi tersebut.

<figure><img src="../.gitbook/assets/race-winning.jpg" alt="Balapan sedang berlangsung" width="300"><figcaption><p>Selama balapan: kamu sedang WINNING dan melaju di depan</p></figcaption></figure>

Saat timer habis, hasilnya ditentukan dengan membandingkan gap di awal dan gap di akhir.

| Hasil | Yang terjadi (mode 2x) |
| --- | --- |
| Gap bergerak sesuai tebakanmu | **Menang.** Kamu mendapat kembali 2x GP yang kamu pakai |
| Gap bergerak ke arah sebaliknya | **Kalah.** GP yang kamu pakai habis |
| Gap tidak berubah | **Seri.** Semua GP dikembalikan |

<figure><img src="../.gitbook/assets/race-win.jpg" alt="Hasil menang" width="300"><figcaption><p>Menang: kartu hasil menampilkan GP dan bonus yang kamu dapat</p></figcaption></figure>

{% hint style="info" %}
Hasil menggunakan harga langsung dari Binance. Motormu, kecepatannya, dan animasinya hanya untuk tampilan dan tidak pernah mengubah hasil.
{% endhint %}

## Tampilan Balap dan Grafik

Beralih antara **Balap** dan **Grafik** di bagian atas tab Main. Tampilan Grafik menampilkan gap langsung yang sama dalam bentuk grafik garis.

## Jika harga terjeda

Jika harga langsung sudah lebih dari 5 detik tidak diperbarui, balapan terjeda dan mulai lagi otomatis saat harga baru masuk.
