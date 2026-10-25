# Ders Çınarı: Akıllı Çalışma Planlayıcı

**Canlı:** [derscinari.com](https://www.derscinari.com) · **Rol:** Uçtan uca geliştirme (arayüz, veritabanı, sunucu fonksiyonları, dağıtım) · **Kaynak kod:** gizli

![Ders Çınarı ana sayfa](../assets/ders-cinari-landing.png)

## Problem

Öğrenciler derslerini ve sınavlarını takip ederken dağınık çalışıyor: toplam iş yükü ile boş vakit karşılaştırılmıyor, sınav yakınlığı ve ders zorluğu plana yansımıyor.

## Çözüm

Kullanıcı derslerini, konularını, çalışma günlerini ve sınav tarihlerini girer. Uygulama bir **genetik algoritma** ile haftalık planı otomatik üretir: 100 adaylık bir popülasyon 50 nesil boyunca evrilir ve her aday **14 ceza kuralıyla** puanlanır. Kurallar sınav yakınlığını, ders zorluğunu, konu sırasını, günlük yük dengesini ve odak dağılmasını değerlendirir; en az cezayı alan plan seçilir.

**Öne çıkan özellikler**

- Üç plan stili: Dengeli, Sınav Odaklı, Rahat Tempo
- "Bugün" kartı, geride kalan konular şeridi, ilerleme grafikleri, rozetler, odak modu
- PDF çıktısı ve takvim dosyası (`.ics`) ile Google, Apple, Outlook takvimine aktarma
- Yapay zekâ destekli konu önerisi (günlük kotalı)
- Ücretsiz (Tohum) ve ücretli (Çınar) abonelik planı, PayTR ile canlı ödeme
- Rol tabanlı yönetim paneli, koyu/açık tema, mobil uyumlu arayüz
- Gizlilik, kullanım koşulları, iade ve mesafeli satış sayfaları

## Mimari

```mermaid
flowchart LR
    U["Kullanıcı tarayıcısı"] --> F["React + Vite arayüzü<br/>Vercel"]
    F --> W["Web Worker<br/>genetik algoritma"]
    F --> A["Supabase Auth"]
    F --> D[("Supabase PostgreSQL<br/>satır düzeyi güvenlik")]
    F --> E["Edge Functions"]
    E --> P["PayTR ödeme"]
    E --> G["Yapay zekâ servisi"]
    E --> R["Resend e-posta"]
    A --> R
```

## Teknik kararlar

- **Algoritma tarayıcıda, Web Worker içinde çalışır.** Planlama yoğun hesap gerektirdiği için hesaplama sırasında arayüz donmuyor.
- **Limitler sunucuda tutulur.** Ders sınırı ve yapay zekâ kotası veritabanı ile Edge Function tarafında zorlanır; tarayıcıdan aşılamaz. Haftalık plan hakkı da sunucuda sayılır, ancak algoritma tarayıcıda çalıştığı için teknik bir kullanıcı bu sayımı atlayabilir. Bu bilinen ve kabul edilmiş bir sınır; tam çözümü algoritmayı sunucuya taşımak.
- **"İnsani downgrade".** Abonelik bitince kullanıcının dersleri silinmez. Limit içindeki dersler düzenlenebilir kalır, fazlası salt okunur olur.
- **Plan günleri gerçek tarihlere bağlı.** Hafta ortasında oluşturulan plan geçmiş günlere değil, önümüzdeki günlere yayılır.
- **Hata mesajları kullanıcı diliyle.** Limite takılan kullanıcı ham hata yerine yükseltme ekranı görür.
- **Ödeme akışı tekrar ve hatalara dayanıklı.** Ödeme sağlayıcısı aynı bildirimi birden fazla gönderebilir; sipariş koşullu bir güncellemeyle tek isteğe "sahiplendirildiği" için abonelik süresi yalnızca bir kez eklenir. Bildirim imzası sabit sürede karşılaştırılır, ödenen tutar siparişin kendi kaydıyla doğrulanır. Mesafeli satış sözleşmesi onayı sunucuda zorunludur ve onay zamanı siparişe yazılır. Ödeme sonrası özet maili gönderilemese bile ödeme tamamlanır; sonuç siparişe kaydedilir.

## Bir hata ayıklama örneği

Ödeme sayfasına sözleşme onayı eklenirken ilk tasarım onayı yalnızca "verildi / verilmedi" olarak tutuyordu. Kullanıcı başka bir paketin bağlantısıyla gelip paketi değiştirdiğinde, ödeme sağlayıcısından fazladan bir ödeme oturumu açıldığı fark edildi. Nedeni: React Router adresi öncelikli olmayan bir güncelleme (`startTransition`) olarak işliyor, uygulama durumu ise hemen değişiyordu. Arada bir an onay "verildi" derken adres hâlâ eski paketi gösteriyordu.

Sayfayı tarayıcı olmadan, jsdom ile çalıştıran bir test düzeneği kuruldu ve iki tasarım yan yana ölçüldü: eski tasarım aynı senaryoda iki istek, yenisi tek istek gönderdi. Çözüm, onayı paketle birlikte tutmak oldu; ödeme ekranı yalnızca adresteki paket onaylanan paketle eşleşince açılıyor.

## Ne öğrenildi

- Ödeme gibi geri alınması zor akışlarda değişikliği canlıya almadan önce davranışı bir test düzeneğinde ölçmek, tahmin yürütmekten daha güvenilir.
- Bilinen sınırları gizlemek yerine açıkça yazmak, hem sonraki kararları hem de güvenlik değerlendirmesini kolaylaştırıyor.
- Ön bilgilendirme ve mesafeli satış gibi yasal yükümlülükler, sonradan eklenen metinler değil, ürün akışının bir parçası.

## Güvenlik yaklaşımı

Satır düzeyi güvenlik (RLS), sunucu taraflı kota kontrolü, girdi temizleme, istek sınırlama, güvenlik başlıkları ve bağımlılık denetimi uygulanıyor. Ayrıntılar güvenlik gereği paylaşılmıyor.

## Teknoloji

React 19 · Vite · Tailwind CSS · React Router · Recharts · jsPDF · Supabase (PostgreSQL, Auth, Edge Functions) · PayTR · Resend · Vercel
