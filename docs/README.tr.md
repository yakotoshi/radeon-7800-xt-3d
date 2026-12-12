<p align="center">
  <a href="README.es.md">Español</a> · <a href="../README.md">English</a> · <a href="README.zh.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.ru.md">Русский</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <strong>Türkçe</strong> · <a href="README.pt.md">Português</a>
</p>

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=tr"><img src="cover.tr.png" width="100%" alt="AMD Radeon RX 7800 XT · Etkileşimli 3B söküm"></a>

<p align="center">
  <strong><a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=tr">3B modeli aç</a></strong> · <a href="https://github.com/yakotoshi/radeon-7800-xt-3d/raw/refs/heads/main/index.html">HTML indir</a> · <a href="#controls">Kontroller</a> · <a href="#sources">Kaynaklar</a>
</p>

## Fanların altında ne var?

Muhafazayı ve soğutucuyu kaldırarak sekiz bellek yongasıyla çevrili Navi 32 GPU'yu görün. Kartı ters çevirip GPU'nun hemen arkasındaki küçük kondansatörlere yaklaşın.

**2.133 parçadan** herhangi birini seçebilir, sökebilir ve döndürebilirsiniz. Her parçanın kısa bir açıklaması vardır. “Nasıl çalışır?” bölümünde ayrıntıları bulabilirsiniz.

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=tr&amp;view=exploded"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../explore.png"><img src="../teardown.webp" width="100%" alt="Ayrık görünüm, GPU ve PCB'nin arka yüzündeki bileşenler"></picture></a>

### Bir dakikada deneyin

1. **Turu başlat** seçeneğine basın. Sessiz tur 2 dakika 17 saniye sürer.
2. Soğutucu kalkarken, [**0:42**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=tr&t=42) civarında duraklatın.
3. **Parçalar** menüsünde [**0408**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=tr&t=42&part=0408) araması yapın. Yaklaşmak için seramik kondansatörü seçin.
4. **Sök** seçeneğine basın. Kesikli çizgi parçanın yerini gösterir. Kontakları yakından incelemek için **Tek göster** seçeneğini kullanın.
5. **Devam et** seçeneğine basın. Kondansatör yerine döner ve soğutucu kaldığı noktadan hareket etmeye devam eder.

<a id="controls"></a>
## Kontroller

| İşlem | Telefon | Bilgisayar |
| --- | --- | --- |
| Döndürme | Tek parmakla sürükleyin | Sol tuşla sürükleyin veya ok tuşlarını kullanın |
| Yakınlaştırma | İki parmağı açın veya kapatın | İlgili alanın üzerinde fare tekerleğini çevirin |
| Kaydırma | İki parmakla sürükleyin | Sağ veya orta tuşla sürükleyin |
| Bakış ekseninde döndürme | İki parmağı çevirin | Shift + sürükleme veya Q / E |
| Parçaya odaklanma | Çift dokunun | Çift tıklayın veya F |
| Kartı ters çevirme | Ters çevir düğmesi | B |
| Ekrana sığdırma | Çerçeve düğmesi | Home |

### Başlarken

Modeli telefonunuzda veya bilgisayarınızda WebGL destekli bir tarayıcıyla açın. Dili değiştirmek için küre simgesini kullanın. Bilgisayarda `index.html` dosyasını indirip çevrimdışı da açabilirsiniz.

Sahne, geometri, açıklamalar, 11 dilin tamamı, [Three.js](https://threejs.org/) ve [Manrope](https://github.com/sharanda/manrope) ile kütüphane ve yazı tipi lisansları tek bir HTML dosyasındadır. Derleme veya sunucu gerekmez.

<a id="sources"></a>
## Modelin doğruluğu

Model **Radeon RX 7800 XT Made by AMD** referans tasarımına dayanır. Kartın iki yüzü, soğutucusu ve bağlantı elemanları fotoğraflardan modellendi. Boyutlar, gizli yüzeyler, iletken yollar ve bazı küçük bileşenler yaklaşık olarak gösterildi. Doğrulanmamış değerler ve devre işlevleri parça notlarında belirtilir.

Lehimli parçalar bile sanal olarak sökülebilir. Bu eğitim modeli kartın nasıl çalıştığını gösterir. Onarım için kendi kart modelinizin belgelerine başvurun.

- Referans kart özellikleri — [AMD](https://www.amd.com/en/products/graphics/desktops/radeon/7000-series/amd-radeon-rx-7800-xt.html)
- PCB ve güç devresi — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/4/)
- Soğutma sistemi — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/5/)
- Söküm fotoğrafları — [TechPowerUp](https://www.techpowerup.com/review/amd-radeon-rx-7800-xt/3.html) · [Hardware Busters](https://hwbusters.com/gpu/amd-radeon-rx-7800-xt-rx-7700-xt-performance-power-analysis-noise-output/5/)
- Dış görünüm, bağlantılar ve ölçüler — [LanOC](https://lanoc.org/review/video-cards/amd-radeon-rx-7800-xt?start=2)
