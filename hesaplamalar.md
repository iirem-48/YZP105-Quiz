# Olasılık Hesaplamaları
## Sistemin Amacı
Üniversite e-posta sistemine gelen iletiler arasından istenmeyen (spam) e-postaları otomatik olarak tespit edip ayıklamak; kullanıcıları dolandırıcılık, reklam ve zararlı içeriklerden korumaktır.

## Sistemin Girdi ve Çıktıları
- **Girdi:** E-postanın konusu, içerik metni, gönderici adresi, ekler ve bağlantılar gibi özellikler.
- **Çıktı:** E-postaya ait bir spam skoru ve buna bağlı olarak "Spam" ya da "Normal" sınıflandırma kararı (spam klasörüne gönderme / gelen kutusunda bırakma).

## Sistemin Hatalı Karar Verdiği Durumlar
- **Yanlış Negatif (Kaçırılan Spam):** Gerçekte spam olan 40 e-postadan 10'u spam olarak işaretlenmemiştir (%25 hata).
- **Yanlış Pozitif (Yanlış Alarm):** Normal olan 160 e-postadan 16'sı yanlışlıkla spam olarak işaretlenmiştir (%10 hata).
## Veri Tablosu
| E-posta Türü | Spam İşaretlenen | İşaretlenmeyen | Toplam |
|---|---|---|---|
| Gerçek Spam | 30 | 10 | 40 |
| Normal | 16 | 144 | 160 |
| **Toplam** | **46** | **154** | **200** |

## 1. Rastgele Seçilen E-postanın Spam Olma Olasılığı
P(Spam) = Gerçek spam sayısı / Toplam e-posta
P(Spam) = 40 / 200 = **0,20 = %20**

## 2. Gerçek Bir Spam'in Spam Olarak İşaretlenme Olasılığı (Duyarlılık)
P(İşaretlendi | Spam) = Doğru işaretlenen spam / Toplam gerçek spam
P = 30 / 40 = **0,75 = %75**

## 3. Normal Bir E-postanın Yanlışlıkla Spam İşaretlenme Olasılığı
P(İşaretlendi | Normal) = Yanlış işaretlenen normal / Toplam normal
P = 16 / 160 = **0,10 = %10**

## 4. Spam İşaretlenen Bir E-postanın Gerçekten Spam Olma Olasılığı (Kesinlik)
P(Spam | İşaretlendi) = Doğru işaretlenen spam / Toplam işaretlenen
P = 30 / 46 ≈ **0,652 ≈ %65,2**
