# İspat denetimi

## Matematiksel anlam ve kanıt

- İspatlanan ifadeyi özgün hedefle karşılaştır. Tanım kümesini, niceleyicilerin sırasını, uç değerleri, istisnaları ve yöntem kısıtını yeniden oku. Bir eşdeğerlik gerekiyorsa iki yönü de denetle. Boş tanım kümesi, fazladan hipotez veya değişen niceleyiciyle kazanılan sonuçları kendi kapsamlarında raporla.
- Kritik bağımlılıkları gerekçelendir. Hedefe geri dayanan döngüleri, kaynak hipotezleri sağlanmayan dış teoremleri, yalnız örnekler üzerinden yapılan genellemeleri ve benzetmeden doğrudan aktarılan adımları ara. Bir dış teorem kullanılmışsa ifadesini ve uygulandığı koşulları kontrol et. Yeni veya literatürde açık bir sonuç olduğu söylenecekse bu iddiayı birincil kaynaklardan ayrıca doğrula.
- Bir karşı örneği özgün varsayımlara doğrudan yerleştir ve başarısız olan sonucu açıkça hesapla. Yaklaşık değer kullanıldıysa aynı örneği kesin hesap veya hata sınırıyla doğrula. İddia sonlu ve bütün durumlar gerçekten kapsanıyorsa kapsamı ve denetim yöntemini göster.
- En riskli çıkarımı yönetici olarak yeniden türet, farklı bir yöntemle sınamayı dene veya açık bir karşı örnekle çürüt. Hangi matematiksel adımı yeniden kontrol ettiğini sonuçta belirt. İki ajanın uzlaşması, bir araçtan alınan sayısal örnekler veya biçimsel ispat kodunun yalnızca yazılmış olması tek başına kabul ölçütü oluşturmaz.

## Lean kullanıldığında

1. H1'i ifade eden kesin imzayı incele. Kullanıcı güvenilir bir hedef bildirimi sağladıysa onu koru. Teoremdeki tipleri, niceleyicileri, koşulları ve ilgili tanımları matematiksel ifadeyle karşılaştır. Gerekirse hedefi yalnızca güvenilir tanımları içeren ayrı bir dosyada ifade edip eldeki ispatı o hedefe uygula. Kullanıcının hedefini veren imzanın yerine daha zayıf bir bildirim kabul etme.
2. Erişilebilir ve uygun Lean ortamında doğrulanacak modülü gerçekten çalıştır. Örneğin Lake projesinde `lake build +ModulAdi` kullan. Sürümü, çalıştırılan dosya veya modülü, teorem adını ve komut sonucunu kaydet. Güvenilmeyen Lean kaynakları için resmi kılavuzdaki bağımsız karşılaştırıcı yaklaşımını kullan.
3. Tam hedef teoremi için `#print axioms TeoremAdi` çıktısını denetle. `sorryAx`, izin verilmeyen özel aksiyom veya izin verilmeyen yerel hesaplama güveniyle kapanan bir adımı doğrulanmış sayma. Kullanıcının daha dar aksiyom kısıtı yoksa klasik Lean için olağan izinli aksiyomlar `propext`, `Classical.choice` ve `Quot.sound` adlarıdır. Aksiyom denetimine izinli olmayan bir bağımlılık takılırsa gider veya hangi ek güvene dayandığını bildir.
4. Derleme, ifade eşleşmesi ve aksiyom denetimi birlikte geçerse “Lean ile doğrulandı” de. Kontrolü çalıştıramadıysan veya başarısız olduysa durumu açıkça yaz. Varsa kendi başına geçerli yazılı ispatı ayrı ver.

[Lean'in resmî ispat doğrulama kılavuzu](https://lean-lang.org/doc/reference/latest/ValidatingProofs/)
