# Block 3 — Mobil Strateji Oyunu (Android)

İki küpün karşı tarafa ulaşmaya çalıştığı, oyuncuların duvar örerek birbirinin yolunu kestiği
sıra tabanlı bir mobil strateji oyunu. Farklı temalı 3D arenalar, karakter özelleştirme,
yapay zekâya karşı oyun ve liderlik tablosu içerir.

> Bu depo oyunun **tanıtım sayfasıdır**. Oyun geliştirme aşamasında olduğu için (sürüm 0.1)
> kaynak kodu şimdilik gizli tutuluyor; mülakatta istenirse kod birlikte incelenebilir.

<p align="center">
  <img src="ekranlar/ana-sayfa.jpg" width="200" alt="Ana sayfa">
  <img src="ekranlar/oyun-orman.jpg" width="200" alt="Orman arenasında oyun">
  <img src="ekranlar/oyun-buz.jpg" width="200" alt="Buz arenasında oyun">
</p>
<p align="center">
  <img src="ekranlar/pc-ye-karsi.jpg" width="200" alt="Yapay zekâya karşı zorluk seçimi">
  <img src="ekranlar/arena-yolu.jpg" width="200" alt="Arena yolu">
  <img src="ekranlar/karakter.jpg" width="200" alt="Karakter özelleştirme">
  <img src="ekranlar/liderlik-tablosu.jpg" width="200" alt="Liderlik tablosu">
</p>

## Özellikler

- **Oyun:** Sıra tabanlı tahta oyunu; piyonu ilerletme ya da duvar (yatay / dikey) yerleştirme
- **Yapay zekâ:** Kolaydan "Master"a 5 zorluk seviyesi
- **3D arenalar:** Her biri farklı temada, animasyonlu arenalar ve kupa ile açılan arena yolu
- **Karakter:** Küp rengi, yüz ifadesi ve aksesuar seçimi
- **Hesap:** Misafir, e-posta/şifre ve Google ile giriş; misafir hesabı sonradan bağlanabiliyor
- **Bulut kaydı ve liderlik tablosu:** İlerleme Firestore'da saklanıyor
- **Dil:** Türkçe / İngilizce; KVKK aydınlatma metni ve kullanım koşulları

## Kullanılan teknolojiler

| Alan | Teknoloji |
|---|---|
| Dil | Kotlin |
| Arayüz | Jetpack Compose, Material 3, ViewModel |
| 3D sahneler | three.js (Compose içinde güvenli WebView) |
| Kimlik doğrulama | Firebase Authentication, Android Credential Manager (Google ile giriş) |
| Veritabanı | Cloud Firestore + alan, tür ve boyut doğrulaması yapan güvenlik kuralları |
| Test | JUnit (oyun kuralları için birim testler) |

## Mimari

- **Oyun çekirdeği** (`Board`, `Ai`): Kurallar ve yapay zekâ Android'den bağımsız yazıldı, birim testlerle doğrulanıyor.
- **Veri katmanı** (`Account`, `CloudSave`, `Profile`, `Store`): Hesap, bulut kaydı ve mağaza.
- **Arayüz** (`ui/`): Compose ekranları; 3D sahneler WebView içinde çalışıyor ve Compose ile haberleşiyor.
- **Güvenlik:** Her oyuncu Firestore'da yalnızca kendi verisini okuyup yazabiliyor; liderlik tablosu
  sadece giriş yapmış oyunculara açık ve satır sayısı sınırlı.

## Durum

Geliştirme devam ediyor. Sıradaki adım: çevrimiçi eşleşme (sıralı oyun, oda kurarak arkadaşla oynama).

Geliştirme sırasında yapay zekâ asistanı Claude'dan (Anthropic) destek alınmıştır.
