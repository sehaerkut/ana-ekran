# Ana Ekran

Android TV / Google TV için reklamsız, sade bir ana ekran. Arka planda dünyanın dört bir yanından manzara fotoğrafları döner; kutular o anki fotoğrafın rengini alır.

![Ana ekran](screenshots/ana-ekran.png)

## Özellikler

**Görünüm**
- **Dönen arka plan fotoğrafları**: Bing'in 2016'dan bu yana her gün yayınladığı fotoğraflar (binlerce manzara); yer adı ve fotoğrafçı sol üstte
- **Fotoğrafa uyan renkler**: kutular arka planın renginde, uygulama logoları tek renk
- **Altta iki satırlık şerit**: üstteki satırlar yukarı doğru silinerek kaybolur, fotoğraf görünür kalır
- **Üst çubuk**: saat ve tarih, hava durumu (81 ilden seçilir), Wi‑Fi, TV ayarları, uyku zamanlayıcı
- Yumuşak gezinme sesi

**Satırlar** (her biri ayarlardan gizlenebilir)
- **Favoriler**: OK'u basılı tutup ekle, sırala, gizle, klasöre koy
- **USB videoları**: USB takılınca videolar bulunur, dosya adından film / dizi tanınır, afişi internetten gelir
- **Canlı TV**: [Canlı TV](https://github.com/sehaerkut/canli-tv) uygulamasındaki favori kanallar
- **İzlemeye devam et** ve **platform içerikleri** (Netflix, Disney+, Prime Video, Apple TV, HBO Max…): her platform tek satır
- **Şimdi çalıyor**: çalan müzik / videonun kontrolleri
- **Son kullanılanlar**, **Girişler (HDMI)**, **Klasörler**, **Uygulamalar**

**Video oynatıcı** (USB videoları için)
- Aynı adlı `.srt` altyazı otomatik yüklenir (Türkçe karakter kodlaması düzeltilir)
- Altyazı aç / kapa, altyazı seçimi, yazı tipi, boyut, arka plan
- Ses dili seçimi (videoda birden çok varsa)
- ◀ ▶ ile sarma (basılı tutunca hızlanır), sararken küçük önizleme karesi
- Kaldığın yerden devam

**Diğer**
- **Ana ekran tuşu**: kumandada Home'a basınca Google TV yerine Ana Ekran açılır
- **Ebeveyn kilidi**: seçilen uygulamalar için PIN, isteğe bağlı saat aralığı
- **Ekran koruyucu**: manzaralar üzerinde kayan saat
- **Uyku zamanlayıcı**: 15–120 dakika sonra TV'yi kapatır
- **Düzen yedeği**: favoriler, klasörler ve ayarlar dosyaya yedeklenip geri yüklenir
- **Hızlı açılış**: uygulama listesi, logolar ve afişler önbellekte; değişenler arka planda yenilenir
- **Kendiliğinden güncelleme**: yeni sürümler Ayarlar › Güncelleme'den tek tuşla kurulur

## Ekran görüntüleri

| | |
|---|---|
| ![Ayarlar](screenshots/ayarlar.png) | ![Ayarlar](screenshots/ayarlar-2.png) |
| Ana ekran tuşu ve izinler | İzinler ve ana ekran satırları |

## Kumanda

| Tuş | Ana ekranda | Video oynatıcıda |
|---|---|---|
| OK | Uygulamayı / içeriği aç | Durdur / oynat |
| OK (basılı tut) | Favori, sırala, klasör, gizle menüsü | |
| ▲ ▼ | Satırlar arasında | Ayar paneli (▼) |
| ◀ ▶ | Satır içinde | 10 sn sar (basılı tut: hızlanır) |
| GERİ | | Paneli kapat / çık |
| Kırmızı (basılı tut) | Sonraki fotoğraf | |
| Yeşil | Ana Ekran ayarları | |

## Kurulum

1. TV'de *Downloader* uygulamasını aç ve şu adresi yaz:
   `https://github.com/sehaerkut/ana-ekran/releases/download/stable/ana-ekran.apk`
2. İstenirse Downloader'a „bilinmeyen uygulamaları yükleme" izni ver; Play Protect sorarsa „Taramadan yükle".
3. Ana Ekran'ı aç, **Ayarlar › Ana ekran tuşu › Erişilebilirlik izni**'nden „Ana Ekran tuşu"nu etkinleştir.
4. **Ayarlar › İzinler**'den istediğin özelliklerin izinlerini ver (her satır izin penceresini ya da TV'nin ilgili ayarını açar).

Gereksinim: Android TV / Google TV, Android 7.0 veya üstü.

Ana Ekran'ı kaldırmak ya da Ayarlar'da „Google TV yerine bu ekranı aç"ı kapatmak TV'nin eski ana ekranını geri getirir.
