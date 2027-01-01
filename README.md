# RUIZU-X18-Firmware

**RUIZU X18 Bluetooth 4.1** MP3 çalar için ekran okunabilirliğini artırmak amacıyla hazırlanmış, büyütülmüş kalın yazı tipi ve büyük şarkı adı destekli özel firmware deposudur.

## Taban Alınan Firmware

Bu özel sürüm, cihazın üzerinde gelen eski fabrika firmware'i yerine **RUIZU X18'in güncel 2019-05-21 (V1.14) firmware dosyası** (`RUIZU X18 Bluetooth 4.1.fw`) taban alınarak hazırlanmıştır. Yapılan tüm yazı tipi ve arayüz düzenlemeleri bu en güncel V1.14 sürümü üzerine uygulanmıştır.

## Yapılan Değişiklikler

- **Büyük ve Kalın Sistem Yazı Tipi:** Orijinal V1.14 firmware içerisindeki ince/küçük sistem fontu (`UNICODE.FON`) büyütülüp kalınlaştırılarak menülerde ve listelerde çok daha rahat okunabilir hale getirildi.
- **Ekolayzer Görselinin Kaldırılması ve Büyük Şarkı Adı:** Müzik çalma ekranındaki (`music.ap` ve `music.sty`) gereksiz ekolayzer (equalizer) görseli kaldırıldı; bu sayede açılan geniş alana çalınan şarkının adı çok daha büyük fontlarla yerleştirildi.

## İndirme

- **Firmware Dosyası:** [RUIZU_X18_Bluetooth_4.1_BuyukSarkiAdi.fw (v1.0.0)](https://github.com/umitatabek/RUIZU-X18-Firmware/releases/download/v1.0.0/RUIZU_X18_Bluetooth_4.1_BuyukSarkiAdi.fw) (29,85 MB)
- **Sürüm Sayfası:** [v1.0.0 Release](https://github.com/umitatabek/RUIZU-X18-Firmware/releases/tag/v1.0.0)
- **SHA-256:** `49F4B4A48C5CCAA2B927BA545DFD962069FE71103D5775F5E1199566318E9D27`

## Kurulum Notları

1. Yükleme işlemine başlamadan önce cihazınızdaki önemli dosyaların (müzik, ses kaydı vb.) yedeğini alın.
2. Cihazın pilinin yeterli düzeyde dolu olduğundan emin olun.
3. RUIZU X18 için uyumlu **Media Product Tool** yazılımını kullanarak `.fw` dosyasını seçin ve cihazı USB üzerinden bağlayarak firmware güncellemesini gerçekleştirin.
4. Güncelleme tamamlanana kadar USB bağlantısını kesmeyin.

> **Uyarı:** Bu firmware yalnızca **RUIZU X18 Bluetooth 4.1** modeli içindir. Farklı donanım veya modellerde kullanılması cihazın açılmamasına yol açabilir; kurulum sorumluluğu kullanıcıya aittir.
