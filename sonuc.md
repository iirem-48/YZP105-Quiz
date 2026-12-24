# Sonuç ve Değerlendirme

## 1. Yapay Zekâ Neden Her Zaman Doğru Sonuç Vermez?
Çünkü YZ modelleri eğitildikleri verilerdeki örüntülere dayanır. Eğitim verisi eksik, taraflı veya güncel değilse model hata yapar. Ayrıca spam gönderenler modelin öğrendiği kalıpları taklit etmeyerek (yeni kelimeler, farklı yapılar) sistemi yanıltabilir. Model olasılıkla çalışır, kesinlikle değil.

## 2. Yüksek Güven Skoru Kesin Doğru mu?
Hayır. %95 skor "bu mail büyük ihtimalle spam" demektir, "%95 kesin spam" değil. Model yanlış öğrenmiş olabilir, e-posta alışılmadık bir yapıda olabilir. Yüksek skor yüksek olasılık demek, kesinlik değil.

## 3. Yanlış Kararları Azaltmak İçin Ne Yapılabilir?
- Daha fazla ve çeşitli veriyle modeli eğitmek
- Eşik değerlerini veriye göre ayarlamak
- Belirsiz durumlarda insan kontrolüne yönlendirmek
- Modeli düzenli olarak yeni spam örnekleriyle güncellemek
- Kullanıcı geri bildirimlerini (spam bildirimi) sisteme dahil etmek
- Farklı modelleri birleştirmek (ensemble)

## 4. İnsan Kontrolü Neden Önemli?
Çünkü sistem hiçbir zaman %100 doğru değil. Yanlış spam işaretlenen önemli bir mail (iş teklifi, resmi yazı) ciddi kayıplara yol açabilir. İnsan kontrolü, modelin belirsiz kaldığı durumlarda son kararı vererek hata maliyetini düşürür. Ayrıca insan geri bildirimi modelin gelişmesine katkı sağlar.
