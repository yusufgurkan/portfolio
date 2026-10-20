# Gürkan Mobilya: Web Kataloğu

**Canlı:** [gurkan-mobilya.vercel.app](https://gurkan-mobilya.vercel.app) · **Rol:** Uçtan uca geliştirme (tasarım, arayüz, veritabanı, yönetim paneli, dağıtım) · **Kaynak kod:** gizli

![Gürkan Mobilya katalog sayfası](../assets/gurkan-mobilya-katalog.png)

## Problem

Kocaeli merkezli, özel ölçü mutfak, gardırop ve mobilya yapan bir firmanın tamamladığı işleri sergileyebileceği ve müşteri taleplerini toplayabileceği bir vitrine ihtiyacı vardı.

## Çözüm

Ziyaretçilerin projeleri kategoriye göre inceleyebildiği, iletişim formu veya WhatsApp ile teklif isteyebildiği bir vitrin sitesi. Projeler ve gelen mesajlar yönetim panelinden yönetilir.

**Ziyaretçi tarafı**

- Tam ekran proje carousel'i, kategori kartları, kategori filtreli katalog
- Proje detayında kapak, galeri, ölçü ve malzeme bilgisi
- Sabit WhatsApp butonu ve projeden doğrudan teklif isteme
- SEO: sitemap, robots, sayfa bazlı meta verileri
- Yasal sayfalar ve KVKK formu

**Yönetim paneli**

- Giriş korumalı panel
- Proje ekleme, düzenleme, silme (kapak ve galeri görselleriyle)
- Gelen mesajları "yeni, okundu, cevaplandı" durumlarıyla yönetme, WhatsApp ile yanıtlama

## Teknik kararlar

- **Next.js App Router** ile sayfa bazlı SEO ve meta verileri.
- **Görseller bulut depolamada**, yönetim panelinden yüklenir. Firma yeni proje eklediğinde kod değişikliği gerekmez.
- **Tek kaynaklı site yapılandırması.** İletişim bilgileri, kategoriler ve WhatsApp bağlantısı tek dosyadan yönetilir.
- **Erişim kuralları veritabanı seviyesinde.** Ziyaretçiler projeleri okuyabilir, ekleme, düzenleme ve silme yetkisi yalnızca yöneticidedir.

## Teknoloji

Next.js · React 19 · Tailwind CSS 4 · Supabase (PostgreSQL, Auth, Storage) · Vercel
