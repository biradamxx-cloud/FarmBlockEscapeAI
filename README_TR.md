# Farm Block Escape AI — başlangıç prototipi

Bu proje Android Studio kurmadan GitHub Actions üzerinde APK derlemek üzere hazırlanmıştır.

## Bulut üzerinden APK alma
1. GitHub hesabınla giriş yap ve yeni, **Private** bir repository oluştur.
2. Bu ZIP dosyasını bilgisayarında çıkar.
3. Proje içindeki tüm dosya ve klasörleri (gizli `.github` klasörü dahil) GitHub deposunun ana sayfasına yükle.
4. `Commit changes` ile kaydet.
5. Depoda **Actions** sekmesine gir. `Build Farm Block Escape AI APK` iş akışı çalışır.
6. İşlem tamamlanınca ilgili çalışmayı aç. En alttaki **Artifacts** bölümünden `FarmBlockEscapeAI-debug` dosyasını indir.
7. İndirilen ZIP'i açıp içindeki APK'yı Android telefonuna aktar ve kur.

## Önemli
Bu, yalnızca derlenebilir bir başlangıç uygulamasıdır. Şu anda oyun ekranını tanımaz, Farm Block Escape seviyelerini çözmez ve otomatik hamle yapmaz. Bunlar sonraki geliştirme aşamalarıdır. İlk hedef APK derleme zincirini çalıştırıp telefonda uygulamanın açıldığını doğrulamaktır.

APK, test amaçlı debug sürümüdür. Google Play'e yayınlamak için uygun imzalı release paketi değildir.
