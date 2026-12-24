# Karar Kuralları

## Belirlediğim Eşikler
- **%80 ve üzeri** → Doğrudan spam klasörüne gönder
- **%50 - %79 arası** → İnsan kontrolüne yönlendir
- **%50'nin altı** → Gelen kutusunda bırak

### Eşik Seçim Gerekçesi
- %80 üzeri: Sistemin yüksek güvenle spam dediği maillerde kullanıcıyı rahatsız etmemek için doğrudan spam'e atıyoruz. Yanlış pozitif riski düşük.
- %50-79 arası: Belirsiz bölge. Hem yanlış spam'e atma hem de spam'i kaçırma riski var. İnsan kontrolü en güvenli yol.
- %50 altı: Büyük ihtimalle normal mail. Gelen kutusunda bırakmak uygun.

## Beş E-postaya Uygulama

| E-posta | Skor | Karar |
|---|---|---|
| A | %95 | Doğrudan spam klasörüne gönder |
| B | %72 | İnsan kontrolüne yönlendir |
| C | %42 | Gelen kutusunda bırak |
| D | %15 | Gelen kutusunda bırak |
| E | %83 | Doğrudan spam klasörüne gönder |
