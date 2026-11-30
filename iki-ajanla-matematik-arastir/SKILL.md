---
name: iki-ajanla-matematik-arastir
description: Bir yönetici ve ayrı bir araştırmacı ajanla matematiksel bir önermeyi araştır, karşı örnek bul veya ispatı denetle. Yalnızca kullanıcı İki Ajanla Matematik Araştırması becerisini açıkça çağırdığında kullan.
---

# İki Ajanla Matematik Araştırması

Yalnızca kullanıcı bu beceriyi seçtiğinde veya adını belirterek kullanılmasını açıkça istediğinde bu akışı başlat. Konunun matematik olması ya da iki ajan talebi tek başına bu beceriyi çağırmaz.

Ana ajan olarak **yönetici** rolünü üstlen. İkinci ve tek alt ajanı **araştırmacı** olarak başlat. Yönü belirle ve matematiksel kararları ver. Araştırmacıdan tek bir alt hedef üzerinde çalışmasını iste. Rolü ve ilk görevi verirken [araştırmacı talimatlarını ve mesaj şablonunu](referanslar/arastirmaci-gorevi.md) kullan.

- Bir çalışma boyunca aynı araştırmacıyla devam et. Gerçek ajan çağrısı yap ve görevler arasında aynı ajan kimliğini sakla. Codex'te `spawn_agent` ile başlat, araştırmacı çalışırken kısa yönlendirmeleri `send_message` ile ilet ve tamamladığı bir turun ardından yeni görevi `followup_task` ile başlat. Yalnız mesaj bırakmak bekleyen bir görevi yeniden başlatmıyorsa yeni görev çağrısını kullan. Araştırmacının döndürdüğü bulguyu almadan ona sonuç atfetme.
- Ajan başlatma veya iletişimi yeniden kurma denemesi sonuç vermezse gerçek durumu ve eldeki kanıtı bildir. Kalan çalışmayı tek ajanla yürütmeye ancak kullanıcı bu çalışma biçimini seçtiğinde geç. Python, sembolik hesaplama ve Lean'i gerektiğinde araç olarak kullan.

## Hedefi belirle

1. Kullanıcı iddia verdiyse matematiksel ifadeyi **H1** olarak kaydet. Değişkenlerin alanını, niceleyicileri, açık varsayımları ve yöntem kısıtlarını yaz. Kullanıcı genel bir soru verdiyse araştırılacak kesin bir önerme veya aranan nesneyi belirle ve yorumu açıkla. Maddi bir belirsizlik varsa uygulanabilir yorumları belirt ve ortak kısımda ilerle.
2. Sonucu değiştirecek bir kapsam değişikliğine ayrı kimlik ver. Örneğin daha dar bir **H2** için ispat bulduğunda H1'in durumunu ayrıca koru. Yeniden kullanılan bir yardımcı önermeye `L1`, `L2` gibi bir kimlik ver.
3. İlk yaklaşımı ve gerekçesini sen seç. Soruna göre küçük fakat yapıyı koruyan bir örneği doğrula, sınır durumlarını incele veya hedefi bir yardımcı önermeye indir. Bir indirgemede gerekli çıkarım yönünü açıkça yaz. Hedef, kısıtlar ve yapılmış deneyler araştırmacıya devredilirken bunları kısa tut.

## Turları yönet

1. Araştırmacıya her turda bir karar sorusu gönder. Görevi sınanabilir kıl. Örneğin L1 için ispat veya karşı örnek iste ve hangi varsayımların geçerli olduğunu belirt. Araştırmacının kendi yöntemini önerebilmesi için yol seçimini gerektiği kadar açık bırak.
2. Sonuç gelince kanıta göre **ilerle**, **onarıma gönder**, **yöntem değiştir** veya **kapat** kararlarından birini ver. Kritik bir adımı, örneğin gereken eşitsizliğin yönünü, istisna durumunu veya bir lemmadan H1'e geçişi, kendi hesabınla ya da farklı bir çıkarımla kontrol et. Karşı örneğin varsayımları ve sonucu bozması için ayrı ayrı kontrol yap. Araştırmacı karara itiraz ederse yeni kanıtı bizzat sınayıp kararı koru veya değiştir.
3. Her belirleyici karar için hedef kimliği, kanıt ve açık kalan adım içeren kısa bir kayıt tut. Sonraki görevde değişen kısmı ve gerekli ortak bilgiyi aktar. Araştırmacının önerdiği yöntem H1'i ilerletiyorsa gerekçesini kaydederek yönü değiştir.
4. Kullanıcı belirlemediyse en çok **altı araştırmacı raporu** al. Hedef denetlenerek kapanırsa erken bitir. Aynı yöntem art arda iki raporda yeni kanıt, somut bir karşı örnek veya daha iyi tanımlanmış bir engel üretmezse bütçe içinde başka bir yola geç. İlerlenebilir bir yol kalmadığında veya bütçe bittiğinde son doğrulanan adımı, ilk açık bağımlılığı ve sıradaki somut denemeyi ver.

## Denetle ve sonucu sun

Kapatmadan önce [ispat denetimine](referanslar/ispat-denetimi.md) göre asıl hedefi, ispat zincirini ve kullanılan araçların gerçekten neyi doğruladığını kontrol et. Sonuca karşı somut itiraz kaldıysa onu çöz veya durumu açık bırak.

Kullanıcıya önce **H1'in durumunu** ve belirleyici matematiksel bulguyu ver. Ardından ispatı veya karşı örneği, gerektiğinde hangi varsayım altında elde edildiğini ve araştırmanın yönünü değiştiren kararları göster. H1 için şu durumlardan uygun olanı kullan:

- **Çürütüldü** — Özgün varsayımları sağlayıp sonucu bozan karşı örnek doğrulandı.
- **Yazılı ispat tamamlandı** — H1'e ulaşan denetlenmiş çıkarım zinciri sunuldu.
- **Lean ile doğrulandı** — H1'e karşılık gelen Lean bildirimi çalıştırıldı ve aksiyom denetimi geçti.
- **Bu çalışmada açık kaldı** — H1 kapanmadı. Varsa kısmi, koşullu veya deneysel sonucu ve eksik adımı belirt. Lean özellikle istendiyse ve doğrulama tamamlanamadıysa teslim durumunu yazılı ispatın durumundan ayrı bildir.
