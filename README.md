Mlcs açılımı MAO license control system
Mao lisans kontrol sistemi
Bir oyunda kullanın

import maokit

maokit.license("is")
maokit.keys.maokit("12345")
maokit.set.mao_kit()

# This line is reached only when the license is valid.
print("Oyun başlatılıyor!")

maokit.set.mao_kit()Kullanıcı bir lisansı doğrulayana kadar bloklar. Başarılı bir çek normal şekilde geri döner. Yanlış / eksik bir lisans, yanlış şifre, geçersiz arşiv, iptal edilen dosya toplayıcı veya kapalı doğrulama penceresi zamları maokit.LicenseVerificationError(veya daha spesifik bir alt sınıf). Bu istisnayı yakalamayın ve oyunu başlatmaya devam edin.

Özel arayüzler ve otomatik testler için doğrudan bir yoldan geçin:

maokit.set.mao_kit(r"C:\Licenses\MAO_Test.maokit")

Bir yaratın .maokitLisans arşivi

    Adı verilen bir UTF-8 metin dosyası oluşturun lisans.txt. .
    Lisans kodunu tek bir satıra koyun, örneğin is. . Etiketli form Lisans Kodu: isAyrıca kabul edilir.
    7-Zip'de, ekleyin lisans.txtBir 7z arşivine.
    Şifreyi aktarılan aynı değere ayarlayın maokit.keys.maokit(...). .
    AES-256 şifrelemesini seçin ve Encrypt dosya adlarını / başlık şifrelemesini etkinleştirin.
    Ortaya çıkanı yeniden adlandırın .7zDosyaya dosya .maokit(Arşiv içeriği değiştirilmez).
MAO Kit - Miraç Alp Oyunda

MAO Kit, oyunlar ve masaüstü uygulamaları için açık kaynaklı bir Python lisans doğrulama SDK'sıdır. İlk sürüm, küçük bir entegrasyon API'sine, şifre korumalı 7z arşivlerine, engelleyici bir Tekinter doğrulama penceresine ve kapalı olmayan davranışlara odaklanmaktadır.

    Sürüm: 0.1.0 · Python: 3.10+ · İlk hedef: Windows 10/11
🚀 MAO-KIT v0.1.0 Kurulum Rehberi

Bu sürümü bilgisayarınıza kurmak için aşağıdaki adımları sırasıyla takip edebilirsiniz:

1. Dosyayı İndirin
https://github.com/miracalpoyunda/Mlcs/releases/download/Mlcs_setup/MAO-KIT-v0.1.0-pypi-source.zip

Aşağıdaki Assets (Varlıklar) bölümünden MAO-KIT-v0.1.0-pypi-source.zip dosyasını bilgisayarınıza indirin.

2. Arşivden Çıkarın

İndirdiğiniz .zip dosyasına sağ tıklayın.

Açılan menüden "Tümünü Ayıkla..." (Extract All) seçeneğine tıklayın ve dosyaları bir klasöre çıkartın.

3. Klasör İçerisinde PowerShell'i Açın

Ayıkladığınız klasörün içine girin.

Klasör penceresinin üst kısmında yer alan adres çubuğuna (dosya yolunun yazdığı alana) tıklayın.

Oraya powershell yazıp Enter tuşuna basın.
<img width="1228" height="667" alt="image" src="https://github.com/user-attachments/assets/4ae4d59b-5479-4df2-bc95-8361f9fac1a7" />
4. Kütüphaneyi Kurun

Açılan mavi PowerShell ekranına aşağıdaki komutları sırasıyla yazıp her birinden sonra Enter tuşuna basın:

cd MAO-KIT
py -m pip install .


(Not: Eğer cd MAO-KIT komutunu yazdığınızda "
Bu proje için test değerleri: lisans kodu is, şifre 12345, dosya adı MAO_Test.maokit. .

The (İngilizce) .maokitEk olarak geçerlilik kanıtı olarak kabul edilmez. MAO Kit, 7z dosya imzasını kontrol eder, şifrelenmemiş arşivleri reddeder ve arşivi yapılandırılmış şifre ile açmaya çalışır. Paket kullanıyor py7zr, yani ayrı bir 7z.exeKurulum süresi boyunca gerekli değildir.
V0.1.0 ne kontrol eder

    .maokituzatma ve gerçek 7z imza
    arşiv şifre / şifre çözme hataları
    Tam olarak bir lisans.txtÜye
    UTF-8 ve UTF-8-BOM metin
    çiğ ve Lisans Kodu:Lisans kodu formatları
    dosya/üye sayısı ve boyut limitleri
    Özel bir geçici klasöre çıkarma, temizlik ile
    yol geçiş korumaları ve sürekli lisans kodu karşılaştırması
    doğrulama penceresi iptali ve kapanış eylemleri

Gereksinimler ve sınırlamalar

    Python 3.10 veya sonraki
    Dahili GUI için Tkinter ile Windows masaüstü oturumu
    py7zrPaket bağımlılığı olarak otomatik olarak kurulur
    Başvurunun seçilenlere erişimi gerekir .maokitdosya

GUI kasıtlı olarak senkronizedir: doğrulama başarılı olana kadar başlangıç kodunuz devam etmez. maokit.set.mao_kit(path)Bir uygulama kendi UI'si olduğunda kullanılabilir.
Testler



Güvenlik notu

Bu sürüm, güçlü ticari korsanlık önleme değil, arşiv şifreleme ve yerel kod eşleştirme sağlar. Dağıtılmış bir Python uygulamasına gömülü bir şifre veya beklenen kod, belirlenen bir kullanıcı tarafından çıkarılabilir ve istemci tarafı kontrolleri yamalanabilir. v0.1.0 kriptografik olarak güçlü bir lisans kimlik sistemi sağladığını iddia etmez. Docs/SECURITY.md adresine bakın.
Proje düzeni

MAO-KIT/
├── maokit/             # Runtime SDK
├── tests/              # Automated tests
├── examples/           # Minimal integration example
├── docs/               # Installation, usage and security notes
├── pyproject.toml
├── requirements.txt
├── README.md
├── LICENSE
└── CHANGELOG.md

Lisans

MAO Kit, MIT Lisansı altında dağıtılır. LISANS'A BÖYLE.
