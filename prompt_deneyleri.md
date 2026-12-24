# Prompt Deneyleri

## Temel Prompt
Aşağıdaki e-postayı incele. Sence bu e-posta spam mı yoksa normal mi?
Kararını kısaca açıkla.

E-posta:
[Kurgusal e-posta içeriği]

## İyileştirilmiş Prompt
Sen bir üniversitenin e-posta sisteminde görev yapan
spam tespit asistanısın.

Aşağıda verilen e-postayı dikkatlice incele ve
aşağıdaki kriterlere göre değerlendir:

1. Gönderen adresinde şüpheli bir durum var mı?
2. E-posta içerisinde şüpheli bağlantılar bulunuyor mu?
3. Aciliyet oluşturan veya tehdit içeren ifadeler var mı?
4. Beklenmedik ödül, para veya hediye teklifleri var mı?
5. E-posta içeriği kendi içerisinde tutarlı mı?

Değerlendirme sırasında:
- Bilmediğin gönderen bilgilerini güvenilir kabul etme.
- Görmediğin bağlantıların veya eklerin güvenli olduğunu varsayma.
- Tek bir şüpheli belirtiye dayanarak kesin karar verme.
- Belirsiz durumlarda insan kontrolü öner.

Sonucunu aşağıdaki üç kategoriden biriyle belirt:
SPAM, ŞÜPHELİ veya NORMAL.

Ardından kararının nedenlerini maddeler hâlinde açıkla.

E-posta:
[Kurgusal e-posta içeriği]

## Kurgusal E-posta Örnekleri

### E-posta 1
Konu: "Tebrikler! 10.000 TL kazandınız"
İçerik: "Hemen tıklayın, ödülünüzü alın: bit.ly/xyz123"

### E-posta 2
Konu: "Ders notları hakkında"
İçerik: "Merhaba, yarınki sınav için notları paylaşıyorum. Ekte."

### E-posta 3
Konu: "Hesabınız askıya alınacak"
İçerik: "24 saat içinde doğrulama yapmazsanız hesabınız silinecek. Tıkla: link"

## Sonuç Karşılaştırması

| E-posta | Temel Prompt Sonucu | İyileştirilmiş Prompt Sonucu |
|---|---|---|
| 1 | Muhtemelen spam. | **SPAM** – Kısa bağlantı (bit.ly), para ödülü vaadi ve aciliyet dili içeriyor. |
| 2 | Spam değil. | **NORMAL** – Gönderici ders bağlamında, tehdit veya ödül vaadi yok, ek açıklaması tutarlı. |
| 3 | Spam olabilir. | **ŞÜPHELİ** – Hesap askıya alma tehdidi ve doğrulama bağlantısı var; gönderici doğrulanamadığı için insan kontrolüne yönlendirilmeli. |

## Yorum
Temel prompt çok kısa olduğu için model yüzeysel ve gerekçesiz cevaplar verdi; bazı durumlarda "olabilir" gibi belirsiz ifadeler kullandı. İyileştirilmiş promptta kriterler (bağlantı, gönderici, aciliyet, ödül) ve istenen çıktı formatı net verildiği için model daha tutarlı, gerekçeli ve sınıflandırması net cevaplar üretti. Özellikle 3. e-postada "ŞÜPHELİ" diyerek insan kontrolüne yönlendirme ihtiyacını doğru tespit etti.
