## Giriş
Herkese selamlar. Bu yazımda adını sıkça duyduğumuz **Siber Tehdit İstihbaratı (STİ veya CTI)** ile ilgili temel kavramları siz saygıdeğer okurlara dilim döndüğünce açıklamaya çalışacağım. Bu esnada STİ’nı araştırırken karşılaşabileceğiniz birkaç yanlış bilgiden de söz edeceğim. Zira bu sektörde iş yapan kişi ve firmaların STİ terimlerini maalesef pazarlamaya alet edip hor kullanmalarından ötürü çoğu zaman bilgi zehirlenmesine maruz kalabiliyorsunuz. Kendi adıma, kavramların kafamda netliğe kavuşması ancak teknik kalıplardan kurtularak istihbarat kuramını araştırmam neticesinde gerçekleşti. Bu yüzden amacım bu alanda ilerlemek isteyen okurlarımızı olabildiğince doğru şekilde yönlendirmektir. Velhasıl, konuya giriş yapmadan önce birkaç terim ve konseptlerden bahsetmek istiyorum. Öncelikle **varlık**, **zafiyet**, **tehdit** ve **risk** kavramları neleri ifade eder onlardan başlayalım.

### Varlık
Bir organizasyon için değer teşkil eden kişi, mülk ve bilgilerin tamamı siber güvenlik jargonunda varlık (asset) olarak adlandırılır. **Kişi**lerden kastedilen şey personel veya müşterilerdir. **Mülk**, ‘maddi’ ve ‘maddi olmayan’ olarak iki sınıfa ayrılır. Maddi olmayan mülklere bir firmanın marka itibarı örnek olarak verilebilir. Bir firmanın ticari sırları, mülki bir yazılıma ait kaynak kodları, veri tabanı gibi şeyler ise **bilgi**ye örnek olarak verilebilir.
> “Varlıklar bir organizasyonun korumakla yükümlü olduğu kişi, mülk ve bilgilerdir.”

### Zafiyet
İstismar edilmesi varlıklardan bir veya birkaçına yetkisiz erişim ile sonuçlanacak olan güvenlik zayıflıklarıdır.

### Tehdit
Kazara veya kasıtlı olarak bir zafiyeti istismar edip bunun sonucunda varlıkların ele geçirilmesine, zarar görmesine veya tümden yok olmasına sebebiyet verecek _her şey_.

### Risk
Bir tehdidin bir zafiyeti istismar etmesi sonucu oluşacak potansiyel kayıp, hasar.


## Bilgi Piramidi
İstihbaratın tanımına girmeden önce göz atmamız gereken diğer bir konsept bilgi piramididir.

![](https://raw.githubusercontent.com/robindimyan/interdisipliner-yazilar/master/statics/bilgipiramidi.png)

Bilgi piramidi; veri, malumat, bilgi ve irfan arasındaki ilişkiyi hiyerarşi biçiminde tanımlayan bir modeldir. Bu modele göre;

**Veri:** Henüz anlamlandırılmamış her türlü sembol, işaret, sinyal ve uyartıdır. Örneğin Latin alfabesini okuyamayan birisi için ‘A’ şekli hiçbir anlam ifade etmediği için bir veridir.

**Malumat:** Verinin işlendikten sonra aldığı haldir. Bu aşamada ‘ne’ sorusu yöneltilerek veri anlamlandırılır. Örneğin telefonun ne olduğunu bilmeyen birisi ‘Telefon nedir?’ sorusunun yanıtını (telefon bir haberleşme aracıdır) öğrendiği vakit telefon hakkında malumata sahip olmuş olur.

**Bilgi:** Malumatın ‘nasıl’ sorusu yöneltilerek işlenmesiyle bilgi elde edilir. Telefonun bir haberleşme aracı olduğunu öğrenen kişi ‘Telefon haberleşmeyi nasıl sağlar?’ sorusunun yanıtını aldığında (sesi bakır kablolar aracılığıyla iletir) telefona dair bilgiye -İngilizce know-how- sahip olmuş olur.

**İrfan:** Bilginin ‘neden’ sorusu yöneltilerek işlenmesiyle irfan elde edilir. Verinin en rafine halidir. Telefonun nasıl çalıştığını bilen birisi ‘Telefonlarda sesi iletmek için neden bakır kablo kullanılır?’ sorusunun yanıtını aldığında (bakırın ucuz bir maden olması) artık telefona dair irfana sahiptir.
Bilgi ile irfan arasındaki farkı en güzel açıklayan cümle kanımca şudur; “Bilgi, bir şeyi doğru yapmamızı, irfan ise doğru olanı yapmamızı sağlar”. Bu cümleden de anlaşılacağı üzere bilgi operasyonel, irfan ise stratejik öneme sahiptir. Bu bağlamda malumatın da taktik öneme sahip olduğunu söylemek mümkündür.

![](https://raw.githubusercontent.com/robindimyan/interdisipliner-yazilar/master/statics/dataincontext.png)


## İstihbarat Nedir
İstihbarat, belli bir konu hakkında doğru politika üretilebilmesi amacıyla, açık veya gizli kaynaklardan toplanan, ardından analiz edildikten sonra karar alıcı mercilere servis edilen bilgidir.

İstihbaratın üretilmesi “İstihbarat çarkı” olarak adlandırılan bir süreç sonucunda gerçekleşmektedir. Daha farklı çeşitleri olmasına karşın süreç genel itibariyle aşağıdaki şekildedir.

![](https://raw.githubusercontent.com/robindimyan/interdisipliner-yazilar/master/statics/istihbaratcarki.png)

### İstihbarat Hedefinin Belirlenmesi
Her istihbarat çalışması bir soru ile başlar. Bu soru bazen tüketiciden bir talep olarak gelebilir veya istihbarat üretme sürecinde analistin araştırılması gereken bir problemi öngörmesi sonucu oluşabilir. Siber tehdit istihbaratının hedefini şu şekilde özetleyebiliriz; “Bir kurumun varlıklarına, bilişim sistemleri aracılığıyla zarar verebilecek her türlü tehdit unsuru hakkında istihbarat üretmek”.

Diğer aşamalara geçilmeden önce yapılması gereken istihbarat çalışması için gerekli ihtiyaç ve hedeflerin belirlenmesidir. İstihbarat ihtiyaçları, bize sorulan sorunun yanıtına ulaşabilmek için yanıtlamamız gereken diğer sorulardır. STİ kapsamında bizden siber alanda faaliyet gösteren tehdit unsurları hakkında istihbarat üretilmesi beklenmektedir. Bir unsurun tehdit oluşturabilmesi içinse amaç (motive) ve kabiliyet (capability) uyumu gerekmektedir. Yani STİ ihtiyaçları; 

1. bu alanda faaliyet gösteren unsurların (aktörler) tanımlanması. 
2. tanımlanan aktörlerin niyetleri ortaya çıkarılarak kurumu hedef alma potansiyeli olanların tespit edilmesi. 
3.  tespit edilen aktörlerin kabiliyetlerinin araştırılması. 

Bu sorular yanıtlandığında bize ilk sorulan sorunun da yanıtına ulaşmış oluruz.

İstihbarat hedefleri ise, yukarıda sıraladığımız soruların yanıtlanması için ihtiyaç duyulan şeylerdir. Örneğin 1. sorunun cevabına aktörlerin birbirleriyle iletişim kurduğu sosyal mecraların izlenmesi yoluyla ulaşmak mümkündür. Bu durumda istihbaratın hedeflerinden bir tanesi bu mecraları bir şekilde izlemek olacaktır. 


## Haber Alma Faaliyetleri
İstihbarat hedefleri belirlendikten sonra bu hedeflere yönelik bir veya birkaç haber alma kanalı oluşturulur. İstihbaratta haber alma yöntemlerini birkaç alt-alan altında toplamak mümkündür. OSINT (Açık kaynak istihbaratı), CYBINT (Siber istihbarat), HUMINT (İnsana dayalı istihbarat), SIGINT (Sinyal istihbaratı) bunlardan sadece birkaçıdır. Bu alt-disiplinlerin her biri kendi içerisinde birçok farklı yöntemi barındırmaktadır.

![](https://raw.githubusercontent.com/robindimyan/interdisipliner-yazilar/master/statics/ctidisiplinler.png)

Bu bağlamda STİ, istihbarat süreci sırasında birçok farklı alt-alandan yararlanabilir.

(**İstihbarat ihtiyaçları**, İstihbarat hedefi, _Yöntem_)
1.	**Siber alanda faaliyet gösteren aktörlerin tanımlanması (Soru: Kim, ne?)**
* a)	Aktörlerin birbirleriyle iletişim kurdukları açık veya kapalı platformların takibi.
* * i)	_Açık platformların tespiti ve içeriklerinin derlenmesi (OSINT)_
* * ii)	_Kapalı platformlara hacking yöntemleri kullanılarak sızılması (CYBINT)_
* * iii)	_Kapalı platformlara üye olduğu tespit edilen bir aktöre angaje olunarak referans elde etmek suretiyle o platforma üye olunması (HUMINT)_
2.	**Tanımlanan aktörlerin niyetleri ortaya çıkarılarak kurumu hedef alma potansiyeli olan aktörlerin tespit edilmesi (Soru: Neden?)**
* a)	Aktörlerin geçmişte gerçekleştirdiği eylemlerin öğrenilmesi.
* * i)	_STİ paylaşım platformlarından bilgi toplanması (OSINT)_
* * ii)	_Aynı grup içerisinde yer alan birisinin devşirilmesiyle ilgili aktör hakkında bilgi toplanması (HUMINT)_
3.	**Tespit edilen aktörlerin kabiliyetlerinin araştırılması (Soru: Nasıl?)**
* a)	Aktörlerce kullanılan araçların eldesi ve teknik, taktik ve prosedürlerin (TTP) öğrenilmesi.
* * i)	_Çeşitli lokasyonlara konumlandırılan honeypot sistemler ile araçların eldesi (CYBINT)_
* * ii)	_Aynı aktöre dair diğer firmalarca yazılan raporların derlenmesi (OSINT)_

### Toplanan Bilginin İşlenmesi
Bilginin olduğu gibi aktarılması istihbarat değildir. İstihbarat sürecinde toplanan bilgiler doğrulama, kaynak güvenilirliğini sorgulama, konuya göre sınıflandırma, ilişkilendirme, entegrasyon ve değerlendirme gibi birçok aşamadan geçer. Bütün bu işlemlerden geçen bilgi ancak bu şekilde istihbarat halini alabilir.

STİ alanından örnek verecek olursak, birkaç farklı fidye ve bankacılık zararlısının teknik analiz sonucunda Kuzey Kore devleti tarafından finanse edilen bir tehdit grubu ile ilişkilendirilmesi; ardından Kuzey Kore’nin kendisine karşı uygulanan ekonomik yaptırımlarla mücadelede siber saldırıları kullandığı hipotezinin kurulması analiz çalışmasına güzel bir örnek olacaktır. Böyle bir tehdidin varlığını haber alan karar alıcılar artık bu aktörün niyeti (dolayısıyla hangi varlıkları hedefleyebileceği) ve kullandığı araç ile taktikler hakkında bilgi sahibi olduğundan ötürü etkili bir savunma planı oluşturabileceklerdir. 

Bu analiz neticesinde üç farklı seviyede istihbarat üretmek mümkündür;
1.	_Stratejik İstihbarat:_ Hedefi karar alıcı merciiler, amacı uzun vadede öngörü sağlayarak doğru politika üretilmesine yardımcı olmak olan istihbarat türü.
2.	_Operasyonel İstihbarat:_ Amacı, gerçekleşmekte veya gerçekleşecek olan operasyonları doğru istikamete yönlendirmek olan istihbarat türü.
3.	_Taktik İstihbarat:_ Amacı, o an gerçekleşmekte olan operasyonu desteklemek olan istihbarat türü

### İstihbaratın Yayımı ve Kullanımı
Üretilen istihbarat uygun formata getirilerek dağıtılır. Bu çoğu zaman rapor formatında gerçekleşirken, bazen (özellikle taktik istihbaratın dağıtımında) doğrudan bilişim sistemlerine entegre olabilir.


## Siber Tehdit İstihbaratı
İstihbarat sürecini anlatırken aralarda ufak ufak örnekler verdiğimiz siber tehdit istihbaratının misyonu; Bir kurumun varlıklarına bilişim sistemleri aracılığıyla zarar verebilecek her türlü tehdit unsuru hakkında bilgi toplamak, ardından bu bilgileri işleme süreçlerinden geçirdikten sonra stratejik, operasyonel ve taktik olmak üzere üç farklı seviyede istihbarat üreterek güvenlik operasyonlarına destek olmaktır. STİ güvenlik operasyonlarına üç farklı şekilde destek olur.

*	**Stratejik İstihbarat:** Stratejik istihbarat siber suç trendleri, tehdit aktörünün tanımı, kabiliyetleri, faaliyet gösterdiği sektörler, kullandığı taktik ve stratejilerin zaman içinde değişimi, geçmişte gerçekleştirdiği eylemler gibi bilgiler içerebilir. Bu bilgiler karar merciiye karşı karşıya olunan tehditler hakkında gerçekçi bir profil çizer ve akabinde doğru güvenlik stratejisinin üretilmesi, kaynakların doğru tahsisine de yardımcı olur.
*	**Operasyonel İstihbarat:** Bu istihbarat çoğunlukla Güvenlik Operasyonları Merkezi’ne (SOC) servis edilir. Operasyonel istihbarat saldırganlarca kullanılan teknik, taktik ve prosedürler, saldırı trendleri gibi bilgiler içerebilir. Bu bilgilerle SOC, zafiyet yönetiminde önceliklendirme yapabilir, gerektiği durumlarda ek tespit ve önleme mekanizmaları tatbik edebilir. Bu sayede karşılaşılması daha muhtemel olan saldırı ve tekniklere karşı erkenden faaliyet yürütebilir.
*	**Taktik İstihbarat:** Bu istihbarat türü doğrudan blacklist güvenlik çözümlerine entegre edilebilir. Tehdit avcıları taktik istihbaratta yer alan IoC bilgilerini kullanarak kurum ağında arama gerçekleştirebilir. Tespit ve önleme mekanizmalarının etkinliğini ölçmekte kullanılabilir.


## Sonuç
Bu yazımızda istihbarat bilimine ait birkaç kavramdan ve istihbarat üretim sürecinden çok genel itibariyle bahsettik. Amacım bu bilgileri izah etmenin yanı sıra istihbaratın günümüzde siber güvenlikteki kullanım şekillerine de yer vermekti.