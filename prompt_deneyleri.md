# Prompt Deneyleri

## Temel Prompt
"Bu e-posta spam mi?"

## İyileştirilmiş Prompt
"Bir üniversitenin e-posta sisteminde spam tespiti yapıyorsun. Aşağıdaki e-postayı şu kriterlere göre değerlendir: (1) şüpheli bağlantı var mı, (2) gönderici güvenilir mi, (3) aciliyet/tehdit dili var mı, (4) beklenmedik ek/ödül teklifi var mı. Sonucu 'SPAM / ŞÜPHELİ / NORMAL' olarak ve gerekçesiyle birlikte ver."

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
İyileştirilmiş prompt daha yapılandırılmış ve gerekçeli cevap verdi. Temel prompt kısa ama yüzeysel kaldı. Kriterler verilince model daha tutarlı sonuç üretti.
