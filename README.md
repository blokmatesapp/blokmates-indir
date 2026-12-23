# Blokmates'i indir

Arkadaşlarının da şu an çalıştığını ekranının köşesinde gör. Kamera yok, ses yok, sohbet yok. (Test sürümü)

| Bilgisayarın | İndir |
|---|---|
| Windows | [Blokmates-Windows-Kurulum.exe](https://github.com/blokmatesapp/blokmates-indir/releases/latest/download/Blokmates-Windows-Kurulum.exe) |
| Mac (M1 ve sonrası) | [Blokmates-Mac-AppleSilicon.zip](https://github.com/blokmatesapp/blokmates-indir/releases/latest/download/Blokmates-Mac-AppleSilicon.zip) |
| Mac (Intel) | [Blokmates-Mac-Intel.zip](https://github.com/blokmatesapp/blokmates-indir/releases/latest/download/Blokmates-Mac-Intel.zip) |

Mac'inin hangisi olduğunu bilmiyorsan: Apple menüsü → **Bu Mac Hakkında**. "Çip: Apple M…" yazıyorsa ilk Mac dosyası, "İşlemci: Intel" yazıyorsa ikincisi.

## Windows

1. Eski `Blokmates-Windows.exe` açıksa kapat ve sil. Adın, karakterin ve masan kaybolmaz.
2. İndirdiğin dosyaya çift tıkla, kendisi kurulup açılır.
3. "Windows bilgisayarınızı korudu" çıkarsa **Ek bilgi** → **Yine de çalıştır** de.

Sonraki sürümler arka planda kendisi iner. Ana menüde **Yeniden başlat** düğmesi çıkar, basmazsan uygulamayı kapatınca kurulur.

## Mac

1. Zip'e çift tıkla, çıkan **Blokmates**'i **Uygulamalar** klasörüne sürükle. Eskisi varsa önce kapat, sonra **Değiştir** de.
2. Aç. "Apple doğrulayamadı" çıkarsa **Bitti** de, sonra **Sistem Ayarları** → **Gizlilik ve Güvenlik** → en aşağıda **Yine de Aç**.
3. "Hasarlı" derse Terminal'e şunu yapıştır, sonra tekrar aç:
   ```
   xattr -cr /Applications/Blokmates.app
   ```

0.17.0'dan sonraki sürümlerde ana menüde **Güncelle** düğmesi çıkar: basınca iner, eskisinin yerine geçer ve kendini yeniden açar. Bunun için uygulama **Uygulamalar** klasöründe olmalı. Olmazsa eski sürümün kalır, aynı adımlarla elle kurarsın.

Bu uyarılar, uygulama henüz Apple ve Microsoft'a kayıtlı (imzalı) olmadığı için çıkıyor.
