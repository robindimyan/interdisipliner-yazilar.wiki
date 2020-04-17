## Giriş
ABD İstihbarat Müdürlüğü Ofisi’nin (ODNI) yayınladığı “Siber İsnat Kılavuzuna” göre ABD İstihbarat teşkilatları bir siber saldırıyı belli bir devlete atfederken beş temel göstergeden (indikatör) yararlanmaktadır.

### (Tradecraft) Yöntemsel Karakteristik
Tehdit aktörünün gerçekleştirdiği faaliyetler sırasında gösterdiği davranış örüntüleri. Bunlar çoğunlukla grubun operasyonel nedenlerle kullanmayı tercih ettiği spesifik tekniklerdir. Örneğin bir saldırganın sızdığı sistemde kalıcılık sağlamak adına kullanabileceği birkaç farklı yöntem vardır. Saldırgan, muhtemelen tespit edilme ihtimalinin daha az olduğunu düşünerek, saldırılarında bu yöntemlerden birine veya birkaçına ağırlık verebilmektedir. Sonuç itibariyle bu durum saldırgana ait bir karakteristik yaratmaktadır ve bu karakteristik başka bir siber saldırının aynı aktöre atfedilmesinde kullanılabilmektedir.
Spesifik bir aktörün yöntemsel karakteristik özellikleri başka bir aktör tarafından bilindiği takdirde kolaylıkla taklit edilebilir. Bu bilgi ilgili aktörün saldırılarında kullandığı araç, teknik, taktik ve prosedürlerin (TTP) incelenmesi yoluyla elde edilebilmektedir. Saldırgan açısından bu karakteristik türünü değiştirmesi kolay ve maliyetsizdir.

**Taklit Edilmesi: Kolay - Değiştirilmesi: Kolay, Maliyetsiz**

### (Infrastructure) Altyapı Unsurları
Tehdit aktörünün saldırıyı gerçekleştirmek için kullandığı sunucu, alan adı, hizmetler vb. altyapı unsurları yine bir vakayı isnat ederken kullanılabilmektedir. Altyapının başka bir aktör tarafından taklit edilmesi zordur. Ancak farklı saldırgan grupların kimi zaman aynı altyapıyı kullandıkları görülmüştür. Bunun sebebi bazı saldırılarda kullanılan sunucuların yeraltı forumlarından kiralanması veya ele geçirilmiş sunucular olmasındandır. Saldırgan açısından altyapının değiştirilmesi görece kolaydır ve maliyeti düşüktür. Kimi aktörler her saldırı için farklı bir altyapı kullanabilmektedir.

**Taklit Edilmesi: Zor - Değiştirilmesi: Kolay, Az Maliyetli**

### (Malware) Zararlı Yazılım
Tehdit aktörünün ele geçirdiği bir cihazı uzaktan kontrol etmesine imkân sağlayacak olan araçlar bir vakayı doğrudan isnat etmekte kullanılabilir. Saldırganlar çoğu zaman tespit edilmeden faaliyetlerini sürdürmek adına karmaşıklaştırılmış, şifrelenmiş ve örtülü haberleşme kanalları kullanmaktadır. Eğer kullanılan zararlı yazılım ilgili aktör tarafından özel olarak geliştirilmiş ise bunun başka bir aktör tarafından taklit edilmesi zordur. Ayrıca saldırgan açısından bakıldığında kullanılan araçları değiştirmek yeni bir zararlı yazılım geliştirilmesini gerektirdiğinden maliyeti yüksektir ve çoğunlukla tercih edilmez. Ancak devletlerin siber casusluk faaliyetlerinde dahi herkesçe bilinen açık kaynak kodlu zararlı yazılımların zaman zaman kullanıldığı görülmüştür.

**Taklit Edilmesi: Zor - Değiştirilmesi: Zor, Çok Maliyetli**

### (Intent) Amaç/Motivasyon
Saldırganın hedef aldığı kurum/coğrafya, ilk erişim sonrası yürütülen faaliyetler ve kurum içerisinde hedeflenen varlıklar vb. bağlamsal bilgiler ışığında vaka değerlendirilerek aktörün niyeti hakkında çıkarımlarda bulunmak mümkündür. Tehdit aktörünün eylemleri ağırlıklı olarak benzer motivasyonlar taşıyorsa bu durum yine diğer vakaları isnat etmekte kullanılabilir. Çin'e isnat edilmiş tehdit gruplarının fikri mülkiyet hırsızlığına yönelik endüstriyel casusluk faaliyetleri gerçekleştirmesi, Kuzey Kore'ye isnat edilmiş tehdit gruplarınınsa doğrudan finansal getiri sağlama niyetiyle banka, kriptopara borsası gibi yerlere saldırması buna örnektir.

### (External Sources) Harici Kaynaklar
Bir siber saldırının isnadında özel firmalar, medya kuruluşları, akademi, düşünce kuruluşları vb. yerlerden gelen raporlardan faydalanmak mümkündür.

[[https://raw.githubusercontent.com/robindimyan/interdisipliner-yazilar/master/statics/cyberattribution.png | height=740px]]

Amaç/Motivasyon göstergesi tamamen yoruma dayalı bir bulgudur. Harici Kaynaklardan elde edilen raporlar da temelde ikinci el bilgidir. Bundan dolayı bu iki göstergenin isnat analizindeki tesirinin kalan üçüne kıyasla daha az olduğu söylenebilir.


## Karşı İstihbarat Operasyonu
Kılavuzda bahsi geçen göstergelerin kasıtlı manipülasyonuyla siber isnat analizine etki edilebilir. Bu sayede yapılacak saldırıların kaynağının gizlenmesi ve hatta yanlış kaynağa atfedilmesinin sağlanması mümkün olur. Şimdi göstergelerin her birini operasyonel değeri açısından inceleyelim.

|   | İsnat Analizine Tesiri  | Taklit Edilebilirlik  | Taklit için Gereksinimler  | Saldırgan için Değiştirme Maliyeti  |
|---|---|---|---|---|
| Yöntemsel Karakteristik  | Orta  | Kolay  | Saldırganın TTP bilgisi  | Az  |
| Altyapı Unsurları | Orta  | Zor  | Geçmiş saldırılarda kullanılmış sunucu, domain vs. altyapı unsurlarının kontrolü  | Az  |
| **Zararlı Yazılım**  | **Fazla** (Saldırgana mahsus ise)  | **Zor**  | **Geçmiş saldırılarda kullanılmış araçlar**  | **Fazla**  |
| Amaç/Motivasyon  | Az  | Kolay  | Geçmişte hedef alınmış kurumların ve varlıkların bilgisi  | -  |
| Harici Kaynaklar  | -  | Zor  | Harici kaynaklara bilgi akışının kontrolü  | -  |

Tablodan görüleceği üzere isnat analizine ettiği tesir sebebiyle zararlı yazılımlar karşı istihbarat için uygun adaylardır. Saldırganların hem tespitten kaçınmak hem de arka kapılarının kontrolünü kaybetmemek için şifreli, karmaşıklaştırılmış ve örtülü haberleşme kanalları kullandığından söz etmiştik. Bunun yanında saldırgan kendisine mahsus araçlar kullanıyor ise onlardan kolayca vazgeçemeyecektir. Çünkü araç geliştirmek maliyetli bir iştir ayrıca vakit alır. Bütün bu sebepler "zararlı yazılım" göstergesinin isnat analizindeki tesirini arttırır ve onları karşı istihbarat için uygun bir aday yapar.


## Yöntem
Kullanılacak yöntem zararlı yazılımların “uzaktan kumandasını” geliştirmek suretiyle, herhangi bir tehdit aktörüne ait zararlı yazılımın **birebir aynısını** kullanarak saldırı gerçekleştirebilme kabiliyetini elde etmektir.

Tersine mühendislik yöntemleri kullanılarak bir zararlı yazılımın komuta kontrol sunucusuyla nasıl haberleştiği bilgisi elde edilebilir. Elde edilen bu bilgiyle de aynı zararlı yazılım için bir *uzaktan kumanda* yazılımı geliştirilebilir. Bu sayede ilgili zararlı yazılım artık tarafımızca da kullanılabilir hale gelmiş olur.

Aşağıdaki linkte Çin orijinli APT1 grubuna ait STARSYPOUND zararlı yazılımının yukarıda bahsi geçen yöntemlerle kontrolünün nasıl ele geçirildiği görülebilir.

[https://github.com/robindimyan/apthowto/tree/master/APT1-STARSYPOUND](https://github.com/robindimyan/apthowto/tree/master/APT1-STARSYPOUND)