# Zirve Sanayi: Oto Servis Takip Uygulaması

**Canlı:** [zirvesanayi.vercel.app](https://zirvesanayi.vercel.app) · **Durum:** Geliştirme aşamasında · **Rol:** Uçtan uca geliştirme (tasarım, arayüz, veritabanı, dağıtım) · **Kaynak kod:** gizli

![Zirve Sanayi tanıtım sayfası](../assets/zirve-sanayi-landing.png)

## Problem

Küçük oto servislerinde ve lastikçilerde araç geçmişi çoğunlukla defterde, hafızada ya da WhatsApp yazışmalarında duruyor. Bir araç yeniden geldiğinde "geçen sefer ne yapmıştık, sıradaki bakım ne zaman?" sorusunun cevabını bulmak zaman alıyor. Müşteri de aracının durumunu ancak usta anlatırsa öğreniyor.

İkinci bir sorun da araca iki ustanın dokunması: aynı aracın kaydını farklı kişiler tutunca bilgi dağılıyor.

## Çözüm

Usta, aracı **plakayla** bulur ve yapılan işi telefonundan, birkaç dokunuşla kaydeder. Uygulama aracın geçmişini ve **sıradaki bakımı** tutar. Müşteriye bir **bağlantı ya da QR kod** gönderilir; müşteri kendi aracının durumunu giriş yapmadan görür.

**Usta tarafı**

- Plaka arama: yazarken eşleşen araçlar listelenir, bulunamazsa tek adımda yeni araç eklenir (zorunlu alan yalnızca plaka)
- Servis girişi: iş kutucukları ("Mekanik" ve "Lastik" grupları), arabanın üstten görünümünde dört köşe ve Ön / Arka / Hepsi seçimiyle **lastik konumu**, tarih, kilometre, sıradaki bakım ve not
- Sıradaki bakım kartı: hedef kilometre ya da tarih ("hangisi önce gelirse"), geciken bakım kırmızı görünür
- Araç geçmişi, kayıt düzenleme ve iptal: iptal edilen kayıtlar listelenir ve geri alınabilir
- Aynı kaydı iki kişi düzenlerse **eşzamanlı değişiklik uyarısı**
- Çok ustalı dükkân: sahip, **davet koduyla** ikinci ustayı ekler; kayıtta işi yapan ustanın adı görünür
- Uygulama içi tanıtım turu ve telefona kurulabilen **PWA**

**Müşteri tarafı**

- Girişsiz, kendi adresi olan araç sayfası: durum kartı, sıradaki bakım ve geçmiş
- Bağlantı WhatsApp'tan gönderilir, QR kod ve PNG olarak indirilir, istenirse **yenilenir** (eski bağlantı geçersiz olur)
- Müşterinin telefon numarası ve adı bu sayfada **görünmez**
- "Dükkâna WhatsApp'tan yaz" butonu

**Çok dükkânlı yapı**

- Her oto servis kendi hesabını başvuruyla açar: işletme bilgileri, e-posta onayı, platform yöneticisi onayı, ardından 7 günlük deneme
- Platform yöneticisi paneli: başvurular (bekleyen, onaylı, reddedilen), onay ve ret
- Dükkân ayarları: işletme bilgileri, ustalar ve davet kodu, üyelik durumu, şifre değiştirme

**Tanıtım sayfası**

- Mobil öncelikli, tam genişlik bantlardan oluşan sayfa; ortada tarayıcıda çalışan, sürükleyerek döndürülebilen **3D araç modeli** (Three.js)
- Sayfadaki ekranlar ve kartlar **uygulamanın gerçek bileşenleriyle** çiziliyor; uygulamada olmayan bir özelliği gösteren uydurma görsel kullanılmıyor

## Mimari

```mermaid
flowchart LR
    U["Usta / müşteri tarayıcısı"] --> L["Tanıtım ve yasal sayfalar<br/>ana paket"]
    U --> C["Müşteri sayfası<br/>ayrı küçük paket"]
    U --> A["Usta uygulaması<br/>tembel yüklenen paket"]
    C --> R["Genel okuma fonksiyonu<br/>tek istek"]
    A --> S["Supabase Auth"]
    A --> D[("Supabase PostgreSQL<br/>satır düzeyi güvenlik")]
    R --> D
```

## Teknik kararlar

- **Üç ayrı paket.** Tanıtım sayfası, müşteri sayfası ve usta uygulaması ayrı yüklenir. Müşteri sayfası, QR kodu telefondan açan biri için yazıldığından **Supabase istemcisini hiç yüklemez**: tek bir istekle araç durumunu alır. Böylece sayfa yavaş mobil bağlantıda da hızlı açılır.
- **Veri ayrımı veritabanı seviyesinde.** Her tabloda dükkân kimliği var ve satır düzeyi güvenlik kuralları bir kullanıcının yalnızca kendi dükkânının verisini görmesini sağlıyor. Başvurusu henüz onaylanmamış bir hesap hiçbir veriyi göremiyor ve yazamıyor.
- **Müşteri bağlantısı tahmin edilemez ve yenilenebilir.** Sayfa arama motorlarına kapalı, yönlendirme bilgisi göndermiyor, müşteri "ana ekrana ekle" dese bile uygulama yerine kendi sayfası açılıyor.
- **Servis kaydı tek işlemde.** Kayıt ve ona bağlı işler veritabanında tek bir işlemle yazılıyor; yarım kayıt oluşmuyor.
- **Plaka dükkân içinde tekil.** Aynı plaka aynı dükkânda iki araç olarak açılamıyor.
- **Veritabanı değişiklikleri sürümlü SQL dosyalarında.** 18 adet sıralı geçişle şema adım adım kuruldu; ayrıca veritabanı kurallarını sınayan SQL duman testleri var.
- **Marka ve iletişim bilgisi tek dosyada.** Uygulama adı, adres ve iletişim bilgileri tek yerden okunuyor; sayfa başlıkları, alt bilgi, yasal sayfalar ve PWA manifestosu bu kaynağı kullanıyor.
- **Telefonda kullanım için ayrıntılar.** Klavye açılınca alt butonlar klavyenin üstüne çıkıyor, tarayıcının `confirm` penceresi yerine büyük butonlu kendi onay ekranı var, hata mesajları "internet yok", "oturum bitti" ve "diğer" olarak ayrılıyor.
- **Mantık testlerle korunuyor.** Bakım hesabı, lastik konumu seçimi ve tanıtım turu gibi kritik kısımlar için otomatik testler yazıldı.
- **Platformdan bağımsız kod.** Yayın Vercel'de olsa da Vercel'e özel bir özellik kullanılmıyor; uygulama başka bir yere taşınabilir.

## Bilinen sınırlar ve sıradakiler

- Servis formunda telefonun geri tuşuna basılırsa girilenler uyarısız kaybolur. Çözüm için yönlendirme yapısını değiştirmek gerekiyor; ustalar şikâyet ederse yapılacak.
- Müşterinin birden fazla aracını tek bağlantıda toplamak ("Araçlarım"), randevu talebi ve otomatik hatırlatma mesajı planlanıyor.
- Dükkâna özel iş listesi şimdilik veritabanı betiğiyle düzenleniyor; uygulama içi bir düzenleme ekranı yok.

## Güvenlik yaklaşımı

Satır düzeyi güvenlik, onaylı dükkân kontrolü, müşteri bilgilerinin herkese açık sayfada gizlenmesi ve arama motoru kapatma uygulanıyor. Ayrıntılar güvenlik gereği paylaşılmıyor.

## Teknoloji

React 19 · Vite · React Router · Three.js · vite-plugin-pwa · Supabase (PostgreSQL, Auth) · Vercel
