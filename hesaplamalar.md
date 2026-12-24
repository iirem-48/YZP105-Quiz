# Olasılık Hesaplamaları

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
