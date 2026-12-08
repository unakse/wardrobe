# Dolabım V16 — GitHub Pages sürümü

Dolabım; 31 gardırop parçasını, 62 benzersiz Business/Casual kombini, favorileri, giyim geçmişini, dolap analizini ve Bahçeşehir hava durumunu tek bir tarayıcı uygulamasında gösterir.

## En kolay yayınlama (tek dosya)

Yazılım veya klasör yükleme bilgisi gerektirmeyen paket: **`dolabim-github-tek-dosya.zip`**.

1. ZIP'i bilgisayarınızda açın.
2. GitHub'da **New repository** seçin; adını örneğin `dolabim` yapın.
3. Repository ekranında **Add file → Upload files** seçin.
4. Paketteki **`index.html`** dosyasını yükleyip **Commit changes** düğmesine basın.
5. **Settings → Pages** bölümüne gidin.
6. **Source: Deploy from a branch**, **Branch: main**, klasör **/(root)** seçip **Save** deyin.
7. Birkaç dakika sonra uygulama `https://KULLANICI-ADINIZ.github.io/dolabim/` adresinde açılır.

## Kaynak kodlu yayınlama

Bu repository paketinin kökünde `index.html`, `styles.css`, `app.js` ve `assets/` bulunur. Tüm içeriği aynı yapıyla repository'nin `main` dalının köküne yükleyin ve yukarıdaki GitHub Pages ayarlarını uygulayın.

## Teknik bilgiler

- Tamamen statiktir; sunucu veya kurulum gerektirmez.
- Canlı hava durumu Open-Meteo üzerinden Bahçeşehir koordinatları için çekilir.
- Favoriler, giyim geçmişi, puanlar ve düzenlemeler yalnızca ilgili tarayıcının `localStorage` alanında saklanır.
- Kıyafetler ve hazır kombinler repository içindeki görsellerden gelir.
- “Yapay zekâ” ekranındaki öneri/sıralama bu sürümde tarayıcı içindeki kurallarla çalışır; harici bir üretken yapay zekâ servisine bağlı değildir.
- Excel veritabanı uygulama içinden yeniden üretilebilir; ilk V16 kopyası ayrıca `dolabim-gardrop-veritabani-v16.xlsx` olarak bulunur.

## Gizlilik uyarısı

GitHub Pages'ta yayınlanan repository içeriği internetten erişilebilir olur. Paket kişisel gardırop fotoğrafları içerdiği için repository ve Pages görünürlüğünü seçerken bunu dikkate alın. Sayfada arama motorlarına `noindex` talimatı bulunur; bu, erişimi engellemez veya parola koruması sağlamaz.

## Sürüm kapsamı

- Business: 6 kombin
- Casual: 56 kombin
- Sportif: 0 kombin (tişört/şort bulunmadığı için)
- Toplam: 62 benzersiz kombin
- Ayakkabı, kemer, saat ve diğer aksesuarlar kombin hesabına dahil değildir; Gardırobum, Excel ve Dolap Analizi içinde korunur.

Bu paket için açık kaynak lisansı verilmemiştir. Kişisel kullanım için hazırlanmıştır.
