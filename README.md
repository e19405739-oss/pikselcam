# pikselcam
# PikselKamera — Canlı Kamera Filtresi & ASCII Sanat Stüdyosu

Web kamerası görüntüsünü, yüklenen fotoğrafları veya canlı animasyon sahnelerini hiçbir sunucuya veri göndermeden doğrudan tarayıcı içinde **Matrix ASCII**, **8-Bit Piksel Sanat**, **Termal Görüş** ve **Kenar Algılama** efektlerine dönüştüren tek dosyalık web uygulaması.

## Özellikler
- **%100 İstemci Taraflı Görüntü İşleme:** Tüm piksel hesaplamaları HTML5 `<canvas>` ve saf JavaScript ile cihazınızda gerçekleşir; gizlilik dostudur.
- **6 Canlı Görsel Efekt:** Matrix ASCII, Renkli ASCII, 8-Bit Piksel Sanat, Termal Kamera, Çizgi Roman (Sobel Kenar Algılama) ve Ayna modları.
- **Çoklu Giriş Desteği:** Canlı web kamerası (`WebRTC`), cihazdan fotoğraf yükleme veya kamerasız testler için dahili canlı animasyon demosu.
- **Anlık Çözünürlük Kontrolü & PNG Kayıt:** Karakter/piksel boyutunu canlı olarak değiştirebilir ve ekran görüntüsünü tek tuşla `.png` formatında indirebilirsiniz.

## GitHub Pages Üzerinde Yayınlama
1. GitHub hesabınızda yeni bir **Public** repository (depo) oluşturun.
2. İndirdiğiniz `piksel-kamera-studyo.html` dosyasını bu depoya yükleyin (ana sayfada doğrudan açılması için `index.html` olarak yeniden adlandırabilirsiniz).
3. Depo ayarlarından **Settings > Pages** sekmesine gidin.
4. **Source** kısmından `Deploy from a branch`, dal olarak `main` seçip **Save** butonuna tıklayın.
5. Oluşturulan **HTTPS** bağlantısı üzerinden kamera izni vererek uygulamayı canlı kullanabilirsiniz.
