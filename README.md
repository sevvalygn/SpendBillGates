# # Spend Bill Gates' Money

Bill Gates'in **$100.000.000.000** (100 milyar dolar) sanal parasını hayali ürünlerle harcadığınız basit bir web uygulaması. [neal.fun/spend](https://neal.fun/spend/) sitesinin klonudur.

---

## Özellikler

- **Başlangıç bakiyesi:** $100,000,000,000
- **Ürün listesi:** Big Mac’ten NBA Team’e kadar 45 hayali ürün, fiyat ve görsel ile
- **Buy:** Ürün satın alınır, bakiye azalır
- **Sell:** Satın alınan ürün geri satılır, bakiye artar
- **Buton kuralları:** Bakiye yetersizse Buy, hiç alınmamışsa Sell devre dışı
- **Satın alınanlar:** Sayfa altında ürün adı × adet ve toplam bedel listesi
- **Navbar:** "Discover more" açılır menüsü (Video Games, Gaming, Charity & Philanthropy vb.)

---

## Proje yapısı

```
SpendBillGates/
├── index.html   # Tek sayfa: HTML, CSS ve JavaScript
└── README.md    # Bu dosya
```

Görseller [neal.fun](https://neal.fun/spend/) sunucusundan yüklenir.

---

## Nasıl çalıştırılır?

1. **Doğrudan tarayıcıda:** `index.html` dosyasına çift tıklayın.
2. **Yerel sunucu ile (önerilen):**
   ```bash
   cd SpendBillGates
   npx serve -l 3333 .
   ```
   Tarayıcıda **http://localhost:3333** adresini açın.

---

## Gereksinimler (Ödev)

| Gereksinim | Durum |
|------------|--------|
| Hayali ürünler ve fiyatları listelenmeli | ✅ 45 ürün |
| Başlangıçta $100,000,000,000 bakiye | ✅ |
| Satın alınca bakiye azalmalı | ✅ |
| Satılınca bakiye artmalı | ✅ |
| Hiç alınmamışsa Sell butonu aktif olmamalı | ✅ |
| Fiyat bakiyeden yüksekse Buy butonu aktif olmamalı | ✅ |
| Satın alınan ürünler en altta adet ve toplam bedel ile listelenmeli | ✅ |

---

## Kullanılan teknolojiler

- **HTML5** — Sayfa yapısı
- **CSS3** — Grid, navbar, kartlar, dropdown
- **Vanilla JavaScript** — Bakiye, satın alma/satış, arayüz güncelleme

Kurulum veya build adımı yoktur; sadece tarayıcı yeterlidir.

---

## Lisans

Eğitim / kişisel kullanım amaçlıdır. Ürün görselleri [neal.fun](https://neal.fun/) kaynaklıdır.
