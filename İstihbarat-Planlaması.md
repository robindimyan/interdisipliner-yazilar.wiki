**For English version of this text:** https://cyberstruggle.org/intelligence-planning/

“İstihbarat” faaliyetlerinin genellikle sadece devlet kurumları tarafından icra edildiği varsayılır. Ancak, siber güvenlik alanında, düşündüğünüzden daha fazla uygulanır. Sıradan bir SOC ortamında, örneğin; alarm triyajı, vaka soruşturması, penetrasyon testi ve tehdit istihbaratı, istihbarat üretiminin farklı biçimleridir.

Bu ilkeleri çok sık uyguluyoruz. Buna rağmen çok azımız istihbarat döngüsünün nasıl işlediğinin farkındayız. Halbuki bu bilgiyi tatbik ederek, (bir soruşturma gibi) belirsizlik zamanlarında kendimizi daha iyi yönlendirebilir, daha nokta atışı hedefler tanımlayabilir ve daha iyi sonuçlar alabiliriz. Şimdi, bu sürecin nasıl işlediğine bir göz atalım.


## Giriş
Birisi istihbarat hakkında konuşurken, aslında casusluktan bahsediyor olma ihtimali yüksektir. Casusluk, istihbarat ile yakından ilişkili olmakla beraber aynı şey değillerdir. İstihbarat disiplininin insanlar tarafından biraz gizemli olarak görülmesinin de temel nedeni budur. Ancak, gizemli olan bir şey yoktur. İstihbarat, yalnızca **belirli bir amaca yönelik, mevcut bilgilerden en iyi değeri elde etmek** için kullanılan bir yöntemdir.


## Adım-1: Soru
Her döngü bir **soruyla** başlar. Soruları cevaplamak istihbarat döngüsünün temel amacıdır. SOC durumunda bu sorulardan bazıları;

* Bu alarm bir false-positive mi değil mi? (Triyaj Analisti)
* BT altyapımızın içerdiği riskler nelerdir? (Penetrasyon Testi Uzmanı)
* Şirketimizin karşı karşıya olduğu siber tehditler nelerdir? (CTI Analisti)
* Saldırının giriş noktası neydi? (DFIR, Seviye 2 Analist)

Tanımlar çok önemlidir. Elimizdeki problemle ilgili algılarımızı şekillendirirler. Bu yüzden, bizden ne istendiğini tam olarak anlayana kadar sorunu yeniden tanımlayacağız. Gelin yukarıdaki soruları yeniden tanımlayalım.

### Örnek-1: Triyaj Analisti
* Soru: Bu olay gerçekten kötü niyetli bir davranışı temsil ediyor mu?

Alarmları incelerken bağlam çok önemlidir. Örneğimizin basit kalması adına “Başarısız Giriş Denemesi” alarmını incelediğimizi düşünelim. Şimdi de başarısız bir oturum açma girişimini kötü amaçlı hale getirebilecek şeyleri düşünelim. Tahmin yoluyla parola bulmaya çalışan bir saldırgan olabilir. Ama aynı zamanda bir çalışan, parolasını yanlış yazmış da olabilir.

Bu gibi durumlarda, önceden tanımlanmış bazı normların olması gerçekten faydalıdır. Bu aslında _kötü olmayan_ şeyi tanımlamakla aynıdır. Bu şekilde, kötü niyetli olma olasılığı daha yüksek olan sapmaları kolayca tespit edebilirsiniz. Bu olay için normları tanımlayarak devam edelim.

Gerçek bir çalışan:

* Arka arkaya en fazla beş defa giriş denemesi yapar.
* Mesai saatleri içinde giriş yapar.
* Kurumsal bir ağ veya VPN'den bağlanır.

Bunların tamamı varsayımdır ve tüm işletmeler için geçerli olmayabilir. Ancak gördüğünüz gibi, hangi girişimleri kötü niyetli ve hangilerinin olmadığını tanımlamak artık çok kolay. Bu nedenle bizim sorumuz şu haline gelir;

* Bu 'başarısız oturum açma girişimi' tekrar ediyor mu (>5) _veya_ mesai saatleri dışında mı _veya_ şirket ağımızın dışından mı geliyor?

Şimdi neyin gerekli olduğunu tam anlamıyla biliyoruz. Artık ikinci adıma geçebiliriz.

**EGZERSİZ:** Adım-1'de bahsettiğimiz diğer soruları da yeniden tanımlamaya çalışın.


## Adım-2: İstihbarat Gereksinimlerini Tanımlamak
Bu başlık aslında şu şekilde özetlenebilir:

> Soruyu cevaplamak için gerekli olan bilgi.

Önceki örnek üzerinden devam ederseniz artık bunu tanımlamanın çok daha kolay olduğunu görüyorsunuz. Çünkü biz zaten sorumuzu yeniden tanımladık ve neye ihtiyacımız olduğunu tam olarak biliyoruz.

* S: Bu 'başarısız oturum açma girişimi' tekrar ediyor mu (>5) _veya_ mesai saatleri dışında mı _veya_ şirket ağımızın dışından mı geliyor?
* * İG-1: Aynı hesaba başarısız oturum açma girişimleri sayısı.
* * İG-2: Etkinliğin zamanı.
* * İG-3: Kaynak IP adresi.

Buna ek olarak listelediğimiz bu gereksinimleri önceliklendirmek isteyebiliriz. Örneğin, iş ortamınıza bağlı olarak, giriş zamanı kaynak IP adresinden daha güvenilir bir gösterge olabilir veya tam tersi olabilir. Bunlara Öncelikli İstihbarat Gereksinimleri denir.


## Adım-3: Bilgi Kaynaklarını Tanımlamak
Bu aşamada ihtiyacınız olan bilgiyi alacağınız kaynaklar tanımlanır.

* S: Bu 'başarısız oturum açma girişimi' tekrar ediyor mu (>5) _veya_ mesai saatleri dışında mı _veya_ şirket ağımızın dışından mı geliyor?
* * İG-1: Aynı hesaba başarısız oturum açma girişimleri sayısı.
* * * BK: Log dosyaları (Active Directory, auth.log, vb)
* * İG-2: Etkinliğin zamanı.
* * * BK: Log dosyalarının zaman damgaları
* * İG-3: Kaynak IP adresi.
* * * BK: Log dosyalarının "Kaynak IP" alanı


## Adım-4: Bilgi Toplama ve Analiz
Bu döngünün ilk üç aşamasına “Planlama Aşaması” denir. Esasen aradığımızı, nerede bulacağımızı ve nasıl elde edeceğimizi tanımlıyoruz. Bundan sonra toplama ve analiz aşamaları gelir. Bilgi kaynaklarının türüne ve misyon amacına bağlı olarak, toplama ve analiz yöntemleri farklı olabilir. Ana odağımız planlama olduğundan analiz aşamasından bu makalede bahsedilmeyecektir.


## Adım-5: Raporlama ve Brifing
Bir istihbarat analistinin görevi sadece bilgi eksikliklerini tamamlamak değil, aynı zamanda paydaşların tehditleri gerçekçi bir şekilde algılamasını sağlamaktır. Rapor ve briflerinizdeki ifadelerle bu algıları oluşturmanız gerekir. Şişirilmiş tehdit algısı en az sönmüş olanlar kadar tehlikelidir. Kaynakların yanlış tahsis edilmesine ve kuruluşların güvenlik zafiyeti vermesine neden olabilirler. En kötü durumda ise, paydaşlar istihbarat organının önemsiz olduğuna karar verirler ve üretilen istihbaratı tamamen gözardı etmeye başlarlar. Dolayısıyla ufukta görünen her tehdit için teyakkuz çağrısı yapmak iyi bir fikir olmayabilir.