# 📱 Finans Defteri — Android PWA

Kişisel gelir-gider takip uygulaması. Android'de ana ekrana eklenebilen PWA (Progressive Web App).

---

## 🚀 Kurulum (Android)

### Yöntem 1 — Chrome ile Ana Ekrana Ekle (Önerilen)
1. `index.html` dosyasını bir web sunucusunda veya yerel sunucuda açın
2. Chrome'da sağ üst menüye (⋮) dokunun
3. **"Ana ekrana ekle"** seçeneğini tıklayın
4. Uygulama adını onaylayın → **Ekle**

> Artık uygulama, tıpkı bir native uygulama gibi ana ekrandan açılır — tam ekran, başlık çubuğu yok!

### Yöntem 2 — Dosyayı Doğrudan Aç
1. `index.html` dosyasını Android'e aktarın (USB, WhatsApp, e-posta vb.)
2. Chrome ile açın
3. Tüm özellikler çevrimdışı çalışır

### Yöntem 3 — Yerel Sunucu (Python)
```bash
cd finans-defteri
python3 -m http.server 8080
# Tarayıcıda: http://localhost:8080
```

---

## 📁 Dosya Yapısı

```
finans-defteri/
├── index.html        ← Ana uygulama (tüm kod burада)
├── manifest.json     ← PWA manifest (ikon, tema rengi vb.)
├── sw.js             ← Service Worker (çevrimdışı çalışma)
├── README.md         ← Bu dosya
└── icons/            ← Uygulama ikonları
    ├── icon-72.png
    ├── icon-96.png
    ├── icon-128.png
    ├── icon-144.png
    ├── icon-152.png
    ├── icon-192.png
    ├── icon-384.png
    └── icon-512.png
```

---

## ✨ Özellikler

| Özellik | Açıklama |
|---|---|
| 📊 Gösterge Paneli | Gelir/gider/bakiye özeti, aylık grafik |
| 💳 İşlem Takibi | Kategori, ödeme şekli, notlar, bakiye hesaplama |
| 🏷️ Kategoriler | Özel kategori ekleme/silme (emoji destekli) |
| 👥 Çok Kullanıcı | Sınırsız kullanıcı, renk seçimi |
| 📥 Excel İçe Aktar | .xlsx, .xls, .csv dosya desteği |
| 📊 Excel Çıktısı | Filtrelenmiş verilerle .xlsx indirme |
| 📄 PDF Çıktısı | Renkli, tablo formatında PDF |
| 🌙 Koyu Tema | Tam koyu/açık tema desteği |
| 📴 Çevrimdışı | İnternet olmadan çalışır (Service Worker) |
| 💾 Veri Saklama | Tüm veriler cihazda (localStorage) saklanır |

---

## 📋 Excel İçe Aktarma Formatı

Excel dosyanızın sütun sırası şu şekilde olmalıdır:

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| Tarih | Kategori | Ödeme Şekli | Notlar | Gelir | Gider |
| 2024-01-15 | Maaş | Banka Havalesi | Ocak maaşı | 15000 | |
| 2024-01-16 | Market | Kredi Kartı | | | 450 |

- İlk satır başlık satırı olarak atlanır
- Tarih formatı: YYYY-AA-GG veya GG.AA.YYYY
- Gelir ve Gider sütunlarından sadece biri dolu olmalı

---

## 🔧 Teknik Detaylar

- **Teknoloji:** Vanilla HTML/CSS/JS (framework yok)
- **Veri:** localStorage (cihazda, sunucu yok)
- **Kütüphaneler:** SheetJS (Excel), jsPDF + AutoTable (PDF)
- **Yazı Tipleri:** DM Serif Display + Figtree (Google Fonts)
- **PWA:** manifest.json + Service Worker ile tam PWA desteği
