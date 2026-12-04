---
title: Asistan Gizlilik Politikası
---

# Asistan Uygulaması Gizlilik Politikası

*Son güncelleme: 4 Aralık 2026*

Bu gizlilik politikası, kişisel kullanım için geliştirilen **Asistan** masaüstü uygulamasının
(Google Cloud'da “Asistanim” projesi) Google hesabı verilerini nasıl kullandığını açıklar.

## Uygulama nedir?
Asistan, yalnızca geliştiricisinin kendi Windows bilgisayarında çalışan kişisel bir yapay zekâ asistanıdır.
Herkese açık bir hizmet değildir; başka kullanıcılara sunulmaz.

## Erişilen Google verileri
Uygulama, kullanıcı açıkça izin verdiğinde aşağıdaki Google hizmetlerine erişir:

- **Google Takvim** (`calendar.events`): Takvim etkinliklerini görüntülemek, eklemek, değiştirmek ve silmek için.
- **YouTube** (`youtube.upload`, `youtube.readonly`): Kullanıcının kendi ürettiği videoları, kullanıcının her yüklemeyi ayrıca onaylamasıyla
  kendi YouTube kanalına yüklemek; kanal adını ve video durumunu okumak için.

## Verilerin kullanımı
- Google verileri yalnızca kullanıcının istediği işlemleri yapmak için kullanılır (ör. “yarın 14:00'e toplantı ekle”, “bu videoyu kanalıma yükle”).
- Veriler reklam, profil çıkarma, satış ya da başka bir amaçla kullanılmaz.
- Yetkilendirme anahtarları ve uygulama verileri yalnızca kullanıcının kendi bilgisayarında saklanır; uygulamanın bir sunucusu yoktur.
- Kullanıcının yazılı ya da sesli komutunu işlemek için gerekli metin parçaları (ör. bir etkinliğin başlığı ve saati), yapay zekâ hizmeti sağlayıcısı
  Anthropic'e (Claude API) yalnızca o isteği yanıtlamak amacıyla gönderilebilir. Google verileri bunun dışında hiçbir üçüncü tarafla paylaşılmaz.

## Google API Hizmetleri Kullanıcı Verileri Politikası
Asistan'ın Google API'lerinden aldığı bilgileri kullanımı ve başka bir uygulamaya aktarımı,
Sınırlı Kullanım (Limited Use) gereklilikleri dahil olmak üzere
[Google API Hizmetleri Kullanıcı Verileri Politikası](https://developers.google.com/terms/api-services-user-data-policy)'na uygundur.

## Erişimi kaldırma
Kullanıcı istediği zaman:
- Uygulamada Ayarlar → Google Takvim / YouTube bölümünden **Bağlantıyı kes** diyebilir,
- ya da [Google Hesabı → Üçüncü taraf erişimi](https://myaccount.google.com/connections) sayfasından uygulamanın erişimini kaldırabilir.
Bağlantı kesildiğinde bilgisayardaki yetkilendirme anahtarları silinir.

## İletişim
Bu politika hakkında sorular için: [github.com/atakanarslan94/asistan/issues](https://github.com/atakanarslan94/asistan/issues)
