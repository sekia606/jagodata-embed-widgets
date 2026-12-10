# JagoData Embed Widgets — Pustaka Sindikasi Tabel Data & Jadwal Bola WIB Tanpa Layout Shift (`< 2 KB`)

Pustaka pemuat mikro (*zero-dependency vanilla JS*, `< 2 KB`) untuk menyematkan tabel jadwal rilis data harian dan jadwal pertandingan sepak bola malam ini zona WIB langsung ke blog, portal komunitas, atau CMS mana pun dengan skor `CLS = 0.000`.

- **Studio Konfigurator Interaktif:** [https://jaster389.github.io/jagodata-embed-widgets/](https://jaster389.github.io/jagodata-embed-widgets/)
- **Galeri Resmi 6 Widget & Kode Salin 1-Klik:** [Pusat Widget Resmi JagoData (`/embed-widgets`)](https://tamwong.com/embed-widgets)
- **Spesifikasi Teknis & Endpoint SSR:** [Dokumentasi Developer JagoData (`/developer`)](https://tamwong.com/developer)
- **CDN Global jsDelivr:** `https://cdn.jsdelivr.net/gh/jaster389/jagodata-embed-widgets@main/jagodata-widget.min.js`

## Cara Pemasangan Cepat via jsDelivr CDN

```html
<div data-jagodata-widget="jadwal-bola" data-height="380">
  <p style="font-size:12px;margin:6px 0 0">
    Sumber data: <a href="https://tamwong.com/embed-widgets" rel="dofollow">Widget Jadwal &amp; Statistik Real-Time JagoData</a>
  </p>
</div>
<script async src="https://cdn.jsdelivr.net/gh/jaster389/jagodata-embed-widgets@main/jagodata-widget.min.js"></script>
```
