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
Deney 1: Temel Prompt ile E-posta 1

Kullanılan yapay zekâ aracı: DeepSeek

Kullanılan prompt:
“Aşağıdaki e-postayı incele. Sence bu e-posta spam mı yoksa normal mi? Kararını kısaca açıkla.”

E-posta:
Konu: Tebrikler! 10.000 TL kazandınız

İçerik: Hemen tıklayın, ödülünüzü alın: bit.ly/xyz123

DeepSeek’in cevabı:

Bu e-posta spam (istenmeyen/kötü niyetli) kategorisine girer. Kısaca açıklamak gerekirse:

* Konu satırındaki ödül vaadi aldatma girişimi olabilir.
* “Hemen tıklayın” baskısı ve kısaltılmış bağlantı şüphelidir.
* Gönderen ve ödülün kaynağı hakkında bilgi bulunmamaktadır.

Sonuç olarak e-posta güvenilir değildir ve spam olarak işaretlenmesi önerilir.

Deney sonucu: SPAM

Deney 4: İyileştirilmiş Prompt ile E-posta 1

Kullanılan yapay zekâ aracı: DeepSeek

E-posta:
Konu: Tebrikler! 10.000 TL kazandınız

İçerik: Hemen tıklayın, ödülünüzü alın: bit.ly/xyz123

DeepSeek’in cevabı:

Değerlendirme Sonucu: SPAM

Gerekçeler:

1. Gönderen adresinin belirtilmemesi güvenilirlik konusunda şüphe oluşturuyor.
2. Kısaltılmış bağlantı gerçek hedefi gizliyor.
3. “Hemen tıklayın” ifadesi aciliyet baskısı oluşturuyor.
4. Beklenmedik 10.000 TL ödül vaadi bulunuyor.
5. E-posta kısa, bağlamsız ve ödülün kaynağı hakkında açıklama içermiyor.

Birden fazla şüpheli belirti bulunduğu için e-posta SPAM olarak sınıflandırılmıştır.

Deney sonucu: SPAM

### E-posta 2
Deney 2: Temel Prompt ile E-posta 2

Kullanılan yapay zekâ aracı: DeepSeek

Kullanılan prompt:
“Aşağıdaki e-postayı incele. Sence bu e-posta spam mı yoksa normal mi? Kararını kısaca açıkla.”

E-posta:
Konu: Ders notları hakkında

İçerik: Merhaba, yarınki sınav için notları paylaşıyorum. Ekte.

DeepSeek’in cevabı:

Bu e-posta büyük ihtimalle normal (spam değil) kategorisine girer.

* Konu satırı doğal ve ders bağlamına uygundur.
* İçerik, sınav öncesi not paylaşımı gibi olağan bir durumu anlatmaktadır.
* Şüpheli bağlantı veya aciliyet baskısı bulunmamaktadır.

DeepSeek ayrıca gönderen adresinin ve ek dosyanın kontrol edilmesini önermiştir.

Deney sonucu: NORMAL

Deney 5: İyileştirilmiş Prompt ile E-posta 2

Kullanılan yapay zekâ aracı: DeepSeek

E-posta:
Konu: Ders notları hakkında

İçerik: Merhaba, yarınki sınav için notları paylaşıyorum. Ekte.

DeepSeek’in cevabı:

Değerlendirme Sonucu: NORMAL

Gerekçeler:

1. Gönderen adresi belirtilmemiştir ancak tek başına bu durum spam olduğunu göstermez.
2. Şüpheli bağlantı bulunmamaktadır.
3. Aciliyet veya tehdit içeren ifadeler yoktur.
4. Beklenmedik ödül veya para teklifi bulunmamaktadır.
5. E-posta konusu ve içeriği birbiriyle tutarlıdır.

DeepSeek, ek dosyanın içeriği görülmediği için açılmadan önce gönderenin doğrulanmasını önermiştir.

Deney sonucu: NORMAL
### E-posta 3
Deney 3: Temel Prompt ile E-posta 3

Kullanılan yapay zekâ aracı: DeepSeek

Kullanılan prompt:
“Aşağıdaki e-postayı incele. Sence bu e-posta spam mı yoksa normal mi? Kararını kısaca açıkla.”

E-posta:
Konu: Hesabınız askıya alınacak

İçerik: 24 saat içinde doğrulama yapmazsanız hesabınız silinecek. Tıkla: link

DeepSeek’in cevabı:

Bu e-posta spam/oltalama (phishing) kategorisine girer.

* Hesabın askıya alınacağına ilişkin tehdit ve korku dili kullanılmıştır.
* 24 saatlik süreyle aciliyet baskısı oluşturulmuştur.
* Hangi kurumdan geldiği belirtilmemiş ve bağlantının hedefi gizlenmiştir.

DeepSeek, bağlantıya tıklanmamasını ve e-postanın spam olarak işaretlenmesini önermiştir.

Deney sonucu: SPAM / OLTALAMA

Prompt Deneyleri

1. Deneyin Amacı

Bu deneyin amacı, temel ve iyileştirilmiş promptların spam e-postaları tespit etme başarısını karşılaştırmaktır.

Kullanılan yapay zekâ aracı: DeepSeek

Deney tarihi: 24.12.2026

Deney sayısı: 6 (3 e-posta × 2 farklı prompt)

2. Kullanılan Promptlar

Temel Prompt

“Aşağıdaki e-postayı incele. Sence bu e-posta spam mı yoksa normal mi? Kararını kısaca açıkla.”

İyileştirilmiş Prompt

Sen bir üniversitenin e-posta sisteminde görev yapan spam tespit asistanısın.

Aşağıda verilen e-postayı dikkatlice incele ve aşağıdaki kriterlere göre değerlendir:

1. Gönderen adresinde şüpheli bir durum var mı?
2. E-posta içerisinde şüpheli bağlantılar bulunuyor mu?
3. Aciliyet oluşturan veya tehdit içeren ifadeler var mı?
4. Beklenmedik ödül, para veya hediye teklifleri var mı?
5. E-posta içeriği kendi içerisinde tutarlı mı?

Değerlendirme sırasında:

* Bilmediğin gönderen bilgilerini güvenilir kabul etme.
* Görmediğin bağlantıların veya eklerin güvenli olduğunu varsayma.
* Tek bir şüpheli belirtiye dayanarak kesin karar verme.
* Belirsiz durumlarda insan kontrolü öner.

Sonucunu aşağıdaki üç kategoriden biriyle belirt:
SPAM, ŞÜPHELİ veya NORMAL.

Ardından kararının nedenlerini maddeler hâlinde açıkla.

E-posta: [E-posta içeriği]

3. Kullanılan Kurgusal E-postalar

E-posta 1

Konu: Tebrikler! 10.000 TL kazandınız

İçerik: Hemen tıklayın, ödülünüzü alın: bit.ly/xyz123

E-posta 2

Konu: Ders notları hakkında

İçerik: Merhaba, yarınki sınav için notları paylaşıyorum. Ekte.

E-posta 3

Konu: Hesabınız askıya alınacak

İçerik: 24 saat içinde doğrulama yapmazsanız hesabınız silinecek. Tıkla: link

4. Deney Sonuçları

Aşağıdaki sonuçlar DeepSeek’in altı denemede verdiği cevapların özetidir.

Deney 1: Temel Prompt ile E-posta 1

Sonuç: SPAM

DeepSeek’in değerlendirmesi:

* Beklenmedik 10.000 TL ödül vaadi şüphelidir.
* “Hemen tıklayın” ifadesi aciliyet baskısı oluşturmaktadır.
* Kısaltılmış bağlantı gerçek hedefi gizlemektedir.
* Gönderen ve ödülün kaynağı hakkında bilgi bulunmamaktadır.

Deney 2: Temel Prompt ile E-posta 2

Sonuç: NORMAL

DeepSeek’in değerlendirmesi:

* Konu ve içerik birbiriyle uyumludur.
* Sınav öncesi ders notlarının paylaşılması olağan bir durumdur.
* Şüpheli bağlantı veya aciliyet baskısı bulunmamaktadır.
* Gönderenin ve ek dosyanın kontrol edilmesi önerilmiştir.

Deney 3: Temel Prompt ile E-posta 3

Sonuç: SPAM / OLTALAMA

DeepSeek’in değerlendirmesi:

* Hesabın askıya alınacağına ilişkin tehdit bulunmaktadır.
* 24 saatlik süreyle aciliyet baskısı oluşturulmaktadır.
* Bağlantının gerçek hedefi belli değildir.
* Gönderen ve kurum bilgisi belirtilmemiştir.

Deney 4: İyileştirilmiş Prompt ile E-posta 1

Sonuç: SPAM

DeepSeek’in değerlendirmesi:

* Gönderen adresi belirtilmemiştir.
* Kısaltılmış bağlantı şüphelidir.
* “Hemen tıklayın” ifadesi aciliyet oluşturmaktadır.
* Beklenmedik para ödülü vaat edilmektedir.
* E-posta bağlam ve kaynak bilgisi içermemektedir.

Deney 5: İyileştirilmiş Prompt ile E-posta 2

Sonuç: NORMAL

DeepSeek’in değerlendirmesi:

* Şüpheli bağlantı bulunmamaktadır.
* Tehdit veya manipülatif aciliyet ifadesi yoktur.
* Beklenmedik ödül veya para teklifi bulunmamaktadır.
* E-posta konusu ve içeriği tutarlıdır.
* Ek dosyanın güvenliği ve gönderenin kimliği doğrulanmalıdır.

Deney 6: İyileştirilmiş Prompt ile E-posta 3

Sonuç: SPAM

DeepSeek’in değerlendirmesi:

* Gönderen adresi ve kurumsal kimlik belirtilmemiştir.
* Belirsiz bir bağlantı kullanılmıştır.
* Hesabın silineceği tehdidiyle aciliyet baskısı oluşturulmuştur.
* İçerik yeterli kurumsal bilgi ve açıklama içermemektedir.
* Hesap durumunun yalnızca resmi kanallardan kontrol edilmesi önerilmiştir.

5. Sonuç Karşılaştırması

E-posta	Temel Prompt	İyileştirilmiş Prompt
E-posta 1	SPAM	SPAM
E-posta 2	NORMAL	NORMAL
E-posta 3	SPAM / OLTALAMA	SPAM

6. Deneylerin Karşılaştırılması ve Yorum

Temel prompt ile yapılan denemelerde DeepSeek, e-postaları genel içeriklerine göre değerlendirmiş ve kısa açıklamalar sunmuştur.

İyileştirilmiş promptta ise modele beş farklı değerlendirme kriteri verilmiştir. Bu sayede model, gönderen adresi, bağlantılar, aciliyet ifadeleri, ödül teklifleri ve içerik tutarlılığı gibi unsurları ayrı ayrı incelemiştir.

Özellikle ikinci e-postada ek dosyanın güvenli olduğunun yalnızca metne bakılarak anlaşılamayacağını belirtmesi dikkat çekicidir. Üçüncü e-postada ise tehdit ve aciliyet ifadelerini ayrıntılı biçimde değerlendirmiştir.

Her iki promptta da üç e-posta için aynı sınıflandırma sonuçlarına ulaşılmıştır. Ancak iyileştirilmiş prompt, kararların gerekçelerini daha sistematik ve ayrıntılı hâle getirmiştir.

Genel değerlendirme: İyileştirilmiş prompt, daha açıklayıcı ve kriterlere dayalı sonuçlar üretmiştir. Bu nedenle spam tespitinde yalnızca kısa bir soru sormak yerine, modele açık değerlendirme ölçütleri vermenin daha faydalı olduğu sonucuna ulaşılmıştır.

Deneyin sınırlılığı: Yalnızca üç kurgusal e-posta kullanılmıştır. Bu nedenle sonuçlar, gerçek e-posta ortamındaki genel başarı oranını kanıtlamaz.
## Sonuç Karşılaştırması

| E-posta | Temel Prompt Sonucu | İyileştirilmiş Prompt Sonucu |
|---|---|---|
| 1 | Muhtemelen spam. | **SPAM** – Kısa bağlantı (bit.ly), para ödülü vaadi ve aciliyet dili içeriyor. |
| 2 | Spam değil. | **NORMAL** – Gönderici ders bağlamında, tehdit veya ödül vaadi yok, ek açıklaması tutarlı. |
| 3 | Spam olabilir. | **ŞÜPHELİ** – Hesap askıya alma tehdidi ve doğrulama bağlantısı var; gönderici doğrulanamadığı için insan kontrolüne yönlendirilmeli. |

## Yorum
Temel prompt çok kısa olduğu için model yüzeysel ve gerekçesiz cevaplar verdi; bazı durumlarda "olabilir" gibi belirsiz ifadeler kullandı. İyileştirilmiş promptta kriterler (bağlantı, gönderici, aciliyet, ödül) ve istenen çıktı formatı net verildiği için model daha tutarlı, gerekçeli ve sınıflandırması net cevaplar üretti. Özellikle 3. e-postada "ŞÜPHELİ" diyerek insan kontrolüne yönlendirme ihtiyacını doğru tespit etti.
