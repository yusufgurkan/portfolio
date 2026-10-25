# Ders Çınarı: Akıllı Çalışma Planlayıcı

**Canlı:** [derscinari.com](https://www.derscinari.com) · **Rol:** Uçtan uca geliştirme (arayüz, veritabanı, sunucu fonksiyonları, dağıtım) · **Kaynak kod:** gizli

![Ders Çınarı ana sayfa](../assets/ders-cinari-landing.png)

## Problem

Öğrenciler derslerini ve sınavlarını takip ederken dağınık çalışıyor: toplam iş yükü ile boş vakit karşılaştırılmıyor, sınav yakınlığı ve ders zorluğu plana yansımıyor.

## Çözüm

Kullanıcı derslerini, konularını, çalışma günlerini ve sınav tarihlerini girer. Uygulama bir **genetik algoritma** ile haftalık planı otomatik üretir. Plan; sınav yakınlığını, ders zorluğunu, günlük yük dengesini ve odak dağılmasını ceza kurallarıyla değerlendirerek en dengeli programı seçer.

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
```

## Teknik kararlar

- **Algoritma tarayıcıda, Web Worker içinde çalışır.** Planlama yoğun hesap gerektirdiği için hesaplama sırasında arayüz donmuyor.
- **Limitler sunucuda tutulur.** Ders sınırı ve yapay zekâ kotası veritabanı ile Edge Function tarafında zorlanır; tarayıcıdan aşılamaz. Haftalık plan hakkı da sunucuda sayılır, ancak algoritma tarayıcıda çalıştığı için teknik bir kullanıcı bu sayımı atlayabilir. Bu bilinen ve kabul edilmiş bir sınır; tam çözümü algoritmayı sunucuya taşımak.
- **"İnsani downgrade".** Abonelik bitince kullanıcının dersleri silinmez. Limit içindeki dersler düzenlenebilir kalır, fazlası salt okunur olur.
- **Plan günleri gerçek tarihlere bağlı.** Hafta ortasında oluşturulan plan geçmiş günlere değil, önümüzdeki günlere yayılır.
- **Hata mesajları kullanıcı diliyle.** Limite takılan kullanıcı ham hata yerine yükseltme ekranı görür.

## Güvenlik yaklaşımı

Satır düzeyi güvenlik (RLS), sunucu taraflı kota kontrolü, girdi temizleme, istek sınırlama, güvenlik başlıkları ve bağımlılık denetimi uygulanıyor. Ayrıntılar güvenlik gereği paylaşılmıyor.

## Teknoloji

React 19 · Vite · Tailwind CSS · React Router · Recharts · jsPDF · Supabase (PostgreSQL, Auth, Edge Functions) · PayTR · Vercel
