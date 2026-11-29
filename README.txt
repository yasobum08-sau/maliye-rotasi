MALİYE ROTASI - MOBİL PWA DEMO

İÇERİK
- index.html: oyun
- manifest.webmanifest: ana ekran uygulama tanımı
- sw.js: çevrimdışı önbellek
- icon-192.png / icon-512.png: uygulama simgeleri

IPHONE KURULUMU
1. Bu klasörün içeriğini HTTPS destekleyen bir statik web barındırma hizmetine yükleyin. ZIP'i açıp dosyaları birlikte yükleyin; klasörün kendisini değil içeriğini yayınlayın.
2. Verilen HTTPS adresini iPhone Safari'de açın.
3. Paylaş > Ana Ekrana Ekle > Ekle.
4. Ana ekrandaki Maliye Rotası simgesine dokunun.

ÖNEMLİ
- ZIP dosyası doğrudan iPhone ana ekranına uygulama olarak kurulamaz.
- PWA/service worker kurulumu için HTTPS gereklidir (localhost istisnası).
- Bu bir web uygulaması demosudur; App Store/Google Play native uygulaması değildir.
- Oyun kayıtları ve profil aynı tarayıcı/cihazdaki localStorage içinde tutulur.
- Ekonomik katsayılar eğitim amaçlı temsili değerlerdir.
