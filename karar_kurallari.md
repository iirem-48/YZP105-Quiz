# Spam Filtresi Karar Kuralları

## 1. Belirlediğim Spam Skoru Eşikleri

Sistemin bir e-postaya verdiği spam skoruna göre üç farklı karar aralığı belirlenmiştir:

* **%80 - %100:** Doğrudan spam klasörüne gönder.
* **%50 - %79:** İnsan kontrolüne yönlendir.
* **%0 - %49:** Gelen kutusunda bırak.

### Karar Aralıklarının Açıklaması

* **%80 ≤ Skor ≤ %100: Doğrudan Spam**
  E-postanın spam olma ihtimalini gösteren skor yüksek olduğunda sistem e-postayı spam klasörüne gönderir. Böylece açıkça şüpheli görünen iletilerin gelen kutusuna ulaşması önlenmeye çalışılır.

* **%50 ≤ Skor < %80: İnsan Kontrolü**
  Bu aralıkta sistemin kararı yeterince net değildir. Önemli bir e-postanın yanlışlıkla spam olarak işaretlenmesini önlemek için insan kontrolü gerekir.

* **%0 ≤ Skor < %50: Gelen Kutusu**
  Spam skoru düşük olan e-postalar gelen kutusunda bırakılır. Ancak kullanıcıların şüpheli görünen iletilere karşı dikkatli olması gerekir.

### Eşik Seçim Gerekçesi

* Yüksek eşik kullanılması, normal e-postaların yanlışlıkla spam klasörüne gönderilmesi riskini azaltmayı amaçlar.
* Orta aralıkta insan kontrolü kullanılması, belirsiz durumlarda hatalı kararların önüne geçmeye yardımcı olur.
* Düşük skorlu e-postaların gelen kutusunda bırakılması, normal iletişimin kesintiye uğramasını önlemeyi amaçlar.

> **Not:** Spam skoru, modelin değerlendirme sonucudur. Her zaman gerçek bir olasılık veya kesin doğruluk yüzdesi anlamına gelmez.

---

## 2. Beş E-postaya Uygulama

Belirlenen karar kuralları aşağıdaki beş e-posta üzerinde uygulanmıştır:

| E-posta | Spam Skoru | Karar |
| :---: | :---: | :--- |
| **A** | %95 | Doğrudan spam klasörüne gönder |
| **B** | %72 | İnsan kontrolüne yönlendir |
| **C** | %42 | Gelen kutusunda bırak |
| **D** | %15 | Gelen kutusunda bırak |
| **E** | %83 | Doğrudan spam klasörüne gönder |

---

## 3. Genel Değerlendirme

Belirlenen eşik değerleri sayesinde sistem yalnızca spam veya normal kararı vermekle kalmaz, kararsız kaldığı durumlarda insan kontrolünden de yararlanır.

Bu yaklaşım, özellikle üniversite ortamında önemli olan sınav duyuruları, burs bildirimleri ve resmi yazışmaların yanlışlıkla spam klasörüne gönderilmesi riskini azaltmayı amaçlamaktadır.
