# Müdayene Gizlilik Politikası

Son güncelleme: 16 Aralık 2026

Müdayene, ibadet kayıtlarını (kaza namazı ve orucu, nafile ibadetler,
takvim notları) kullanıcının kendi cihazında tutan bir uygulamadır.

## Toplanan veriler

Uygulama geliştiriciye hiçbir veri göndermez. Geliştiriciye ait bir sunucu,
analiz, reklam ya da izleme aracı yoktur. Hesap açılmaz, parola istenmez.

## Verilerin saklanması

Kayıtlar cihazda şifreli bir veritabanında tutulur. Şifre anahtarı
işletim sisteminin güvenli deposunda (Android Keystore, Windows DPAPI)
saklanır.

## Google Drive

Kullanıcı senkronizasyonu açarsa uygulama, kullanıcının kendi Google Drive
hesabında yalnızca bu uygulamaya ait gizli bir klasöre erişir
(drive.appdata izni). Kullanıcının Drive'daki diğer dosyalarını göremez.
Bu klasöre gönderilen kayıtlar şifrelenmiş olarak gönderilir.
Şifre anahtarı da aynı klasörde tutulur. Bu nedenle bu şifreleme,
kullanıcının Google hesabına erişebilen birine karşı tam koruma sağlamaz.
Amacı, dosyaların uygulama dışında okunabilir halde durmamasıdır.

Kullanıcı bağlantıyı istediği zaman uygulamanın ayarlarından ya da Google
hesabının "Üçüncü taraf uygulamalar" sayfasından kaldırabilir.

## Güncelleme denetimi

Windows sürümü, yeni sürüm olup olmadığını öğrenmek için bu depodaki sürüm
bilgisini GitHub üzerinden indirir. Bu sırada GitHub'ın kendi gizlilik
politikası geçerlidir.

## İletişim

Sorular için: sato.mircu@gmail.com
