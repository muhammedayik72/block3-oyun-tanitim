# Block 3 — Mobil Strateji Oyunu (Android)

İki küpün karşı tarafa ulaşmaya çalıştığı, oyuncuların duvar örerek birbirinin yolunu kestiği
sıra tabanlı bir mobil strateji oyunu. Boyalı 3D arenalar, yapay zekâya karşı oyun, karakter
özelleştirme, mağaza ve Cadılar Bayramı etkinliği içerir.

> Bu depo oyunun **tanıtım sayfasıdır**; ekran görüntüleri oyunun güncel sürümünden alınmıştır.
> Oyun geliştirme aşamasında olduğu için kaynak kodu şimdilik gizli tutuluyor; mülakatta istenirse
> kod birlikte incelenebilir.

<p align="center">
  <img src="ekranlar/ana-sayfa.jpg" width="230" alt="Ana sayfa (Cadılar Bayramı etkinliği)">
  <img src="ekranlar/mac-tas-kale.jpg" width="230" alt="Taş Kale arenasında maç">
  <img src="ekranlar/arenalar.jpg" width="230" alt="Arenalar">
</p>
<p align="center">
  <img src="ekranlar/magaza.jpg" width="230" alt="Mağaza">
  <img src="ekranlar/ayarlar.jpg" width="230" alt="Ayarlar">
  <img src="ekranlar/profil.jpg" width="230" alt="Profil">
</p>

## Arenalar

Her arenanın kendi boyalı arka planı, animasyonları ve duvar tasarımı var; yan yana konan
duvarlar birleşip tek bir uzun duvar gibi görünüyor.

<p align="center">
  <img src="ekranlar/oyun-orman.jpg" width="160" alt="Orman">
  <img src="ekranlar/oyun-buz.jpg" width="160" alt="Buz Adası">
  <img src="ekranlar/oyun-volkan.jpg" width="160" alt="Volkan">
  <img src="ekranlar/oyun-seker.jpg" width="160" alt="Şeker Diyarı">
  <img src="ekranlar/oyun-cadi.jpg" width="160" alt="Cadı Kasabası">
</p>

## İngilizce

Lobideki **TR | EN** düğmesiyle oyunun tamamı anında İngilizceye geçiyor.

<p align="center">
  <img src="ekranlar/ana-sayfa-ingilizce.jpg" width="230" alt="İngilizce ana sayfa">
</p>

## Nasıl oynanır?

Her sırada ya **piyonunu bir kare ilerletirsin** ya da **bir duvarı tutup tahtaya sürüklersin**
(yatay veya dikey). Amaç küpünü karşı kenara ilk ulaştırmak. Duvarlar rakibi yavaşlatır ama
hiçbir oyuncunun yolunu tamamen kapatamaz.

## Özellikler

- **Oyun modları:** Hızlı Oyun (bilgisayara karşı, kupa kazandırır), Antrenman (kupasız pratik)
- **Yapay zekâ:** Kolay, Orta, Zor, Çok Zor ve Master olmak üzere 5 seviye
- **6 arena:** Taş Kale, Orman, Buz Adası, Volkan, Şeker Diyarı, Cadı Kasabası. Her biri elle
  boyanmış arka plan ve canlı katmanla çiziliyor; kupa toplandıkça arena yolunda açılıyor
- **Etkinlik:** Cadılar Bayramı temalı lobi ve süslemeler
- **Mağaza:** Günün fırsatı, indirimli bloklar ve aksesuarlar (oyun içi altın ve elmasla)
- **Karakter:** Küp rengi, yüz ifadesi ve aksesuar seçimi
- **Hesap:** Misafir, e-posta / şifre ve Google ile giriş; misafir hesabı sonradan bağlanabiliyor
- **Bulut kaydı ve liderlik tablosu:** İlerleme Firestore'da saklanıyor
- **Ayarlar:** Türkçe / İngilizce, ses efektleri, müzik, titreşim, grafik kalitesi (Yüksek / Dengeli / Pil dostu)
- **Yasal metinler:** KVKK aydınlatma metni, kullanım ve satın alma koşulları (iki dilde)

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
  Yapay zekâ, zorluğa göre artan arama derinliği ve süre sınırıyla hamle seçiyor.
- **Veri katmanı** (`Account`, `CloudSave`, `Profile`, `Store`, `Lang`): Hesap, bulut kaydı, mağaza ve iki dil desteği.
- **Arayüz** (`ui/`): Compose ekranları; 3D sahneler WebView içinde çalışıyor ve Compose ile haberleşiyor.
- **Güvenlik:** Her oyuncu Firestore'da yalnızca kendi verisini okuyup yazabiliyor; liderlik tablosu
  sadece giriş yapmış oyunculara açık ve satır sayısı sınırlı.

## Durum

Sürüm 0.1 — geliştirme devam ediyor. Arkadaşla oynama (oda kur / kodla katıl) ve sıralı maç ekranları
hazır; çevrimiçi bağlantı ve mağazada gerçek ödeme sıradaki adımlar.

Geliştirme sırasında yapay zekâ asistanı Claude'dan (Anthropic) destek alınmıştır.
