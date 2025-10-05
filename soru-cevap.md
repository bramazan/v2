# Soru Cevap

1. **Mevcut işlerimiz aksayacak mı?** 
    * Hayır, aksamayacak. Proje, izole bir V2 Çekirdek Ekibi ile yürütülecek. Mevcut ekipler, yeni platform tamamen devreye alınana kadar mevcut sistemin sürekliliğini ve bakımını sağlamaya devam edecek. Mevcut ekiplerden alınacak kaynaklar yeni gelecek arkadaşlara aktarımları tamamlanmadan ninja ekibe geçmeyecek.

      \
 2. **Sanal POS'a 9 ay boyunca yeni müşteri eklemeyecek miyiz?**
    * Mevcut sistemde müşteri eklemeye devam edeceğiz. V2 ekibi yeni altyapıyı geliştirirken, mevcut ekip günlük operasyonları sürdürecek. 9. ayda Sanal POS MVP'si hazır olduğunda, önce pilot müşterilerle test edilecek, sonra kademeli geçiş yapılacak. Mevcut ekip feaute ve öncelik bazlı geliştirme yapmaya devam edecek.

      \
 3. **Mevcut ekibi büyütmeyecek miyiz?**
    * Kasım ayına kadar önceliğimiz V2 ekibini oluşturmak ve V2 ekibine mevcut ekiplerden aldığımız kaynakları yerine koymak olacak. Sonrasında mevcut ekibi büyütmeye devam edeceğiz. V2 Çekirdek Ekibi sadece dönüşüm projesine odaklanırken, mevcut ekip kendi işine odaklanmaya devam edecek.Proje tamamlandığında iki ekip birleşecek ve güçlendirilmiş tek bir organizasyon haline gelecek

      \
 4. **Yeni ekip nerede çalışacak?** 
    * Mevcut operasyonların yükünden izole, ayrı bir alanda on-site çalışacak.

    \
 5. **Proje çıktılarını nasıl takip edeceğiz?**
    * Her 5 haftalık döngünün sonunda, tüm paydaşların davet edildiği Demo Günü'nde çalışan yazılım canlı olarak sunulacak. Slaytlar veya vaatler değil, sadece gerçek sonuçları içerecek. 

    \
 6. **Bu işe ben ne kadar zaman ayırmalıyım?**
    * **Üst yönetim olarak:**
      * **Kritik karar noktaları**: 2 haftada 1-2 saat
      * **Aylık Demo Günü'ne** katılım: Ayda 2 saat
      * **Çeyreklik Stratejik Değerlendirme** toplantıları: 3 ayda bir, 2 saat

      **Konu uzmanları (Finans, Operasyon, Risk vb.) olarak:**
      * **Analiz süreci**: İlgili cycle başlangıcında haftada 3-4 saat
      * **Product Owner'a bilgi aktarımı**: Cycle boyunca haftada 1-2 saat
      * **Sonraki cycle planlama**: Cycle sonunda 2-3 saat
      * **Demo Günü katılımı**: Ayda 2 saat

        \
 7. **Projenin riskleri neler?** 
    * **Organizasyonel Uyum Riski**: Net sorumluluk matrisleri, ortak proje ritüelleri ve resmi devir prosedürleri ile yönetilecek
    * **Kilit Rol Adaptasyon Riski**: Product Owner ve Technical Lead rollerinin Ödeal'a yeni katılması durumunda adaptasyon süreci kritik olacak. Önlem olarak ilk 2 ay için yoğun onboarding programı, mevcut ekipten mentorlar atanması ve domain bilgisi transferi için oturumlar planlanacak
    * **Ekip Sürekliliği Riski**: V2 Çekirdek Ekibi'nden işten ayrılmalar olması durumunda proje takvimi etkilenebilir. Önlemler:
      * Kritik roller için yedekleme planı
      * Bilgi birikiminin dokümantasyon ve pair programming ile paylaşılması
      * Rekabetçi ücret ve proje başarı primi ile ekibi elde tutma
      * %15'lik beklenmedik durumlar fonunun personel değişimi için de kullanılabilmesi
    * **Teknik Borç Riski**: Test coverage %90 hedefi ve automation obsession prensibi ile minimize edilecek.\n
 8. **Bu dönüşüm süreci TCMB, GİB ve PCI DSS gibi regülasyonlarla uyumumuzu riske atar mı?**
    * **TCMB**: Yeni sistem, bankalarla yapılan tüm entegrasyonlarda TCMB regülasyonlarına uygun logging, raporlama ve denetim izlerini doğrudan üretecek şekilde tasarlanıyor. Böylece hem denetimlerde hızlanacağız hem de ek raporlama maliyeti azalacak.
    * **GİB**: E-fatura, e-arşiv ve diğer süreçlerde GİB protokollerine tam uyum için, geçiş süresince mevcut altyapı ile paralel çalışma yapılacak. Böylece kesintisiz raporlama devam edecek. Yeni sistem GİB'in yayınladığı en güncel entegrasyon standartlarını "default" destekleyecek.
    * **PCI DSS**: Yeni platform baştan sona PCI DSS gerekliliklerine göre kurgulanıyor. Sensitive data hiçbir noktada plain-text saklanmayacak, tokenization ve Vault kullanımına geçilecek. Ayrıca CI/CD sürecinde otomatik güvenlik testleri çalıştırılacak. Bu yaklaşım, denetimlerde ciddi kolaylık ve hız kazandıracak.\n
 9. **Projenin çalışanlar üzerindeki etkisi ne olacak? İş kaybı mı, yetenek dönüşümü mü?**
    * **Teknoloji ekibi**: 70+ kişiden yaklaşık 50 kişiye optimize edilecek. Bu, işten çıkarma değil, daha verimli bir organizasyon yapısı anlamına geliyor. Otomasyon ve modern altyapı sayesinde aynı işi daha az kaynak ile yapabilecek duruma geleceğiz
    * **Operasyon ekipleri**: Manuel süreçlerin %70 otomasyonu ile operasyon ekibinin rutin işlerden kurtulup daha stratejik ve değer yaratan işlere odaklanması sağlanacak. Daha az kişiyle daha fazla iş hacmi yönetilebilecek
    * **Satış ekipleri**: Otomatik onboarding, self-servis portallar ve hızlı ürün devreye alma sayesinde satış ekipleri operasyonel yükten kurtulup saha satışına odaklanabilecek

    \
10. **Ekiplerin adaptasyonu için eğitim olacak mı?**
    * Evet, planlı "Yeniden Yeteneklendirme" eğitimleri yapılacak. Proje boyunca "V2 Elçileri" programı ve canlı dokümantasyon ile bilgi transferi sağlanacak

    \
11. **Yeni mimari hangi teknolojilerle çalışıyor?**

    Modern bir teknoloji stack'i bulunuyor. 
    * **Backend**: .NET 9
    * **Veritabanı**: PostgreSQL 17, MongoDB 7.0, ClickHouse
    * **Mesajlaşma**: Apache Kafka, Redis Cluster 7
    * **Container**: Kubernetes 1.33
    * **Frontend**: React 18, Next.js 14
    * **Monitoring**: Instana APM, Prometheus, Grafana
    * **Security**: HashiCorp Vault, Keycloak

      \
12. **Rakiplerimize göre ürünleri nasıl konumlandıracağız?**

    Tüm ürünlerimizde rakiplerimize göre temel farklılaşma stratejimiz:

    **Hız ve Çeviklik Avantajı:**
    * **Pazara çıkış süresi**: Yeni ürün ve özellikler 6 ay yerine 4 haftada canlıya alınacak. Rakipler bir özellik geliştirirken biz 6 özellik sunmuş olacağız
    * **Müşteri taleplerine hızlı yanıt**: Mikroservis mimarisi sayesinde bir ürüne özel geliştirme diğer ürünleri etkilemeden yapılabilecek
    * **A/B testing ve feature flags**: Özellikleri belirli müşteri gruplarında test edip, gerçek data ile karar verebileceğiz

    **Teknoloji Üstünlüğü:**
    * **API-First yaklaşım**: Tüm ürünlerimiz modern API'ler ile sunulacak, rakiplerin legacy entegrasyonlarına karşı büyük avantaj
    * **Gerçek zamanlı işlem**: Event-driven mimari ile tüm süreçler anlık olarak işlenecek
    * **Ölçeklenebilirlik**: Günlük 1 milyon işlemi kaldırabilecek altyapı, büyük müşteriler için güven verici

    **Entegre Ürün Paketi:**
    * **Tek platform**: Sanal POS, fiziki POS, e-fatura, ödeme sistemleri tek bir platformdan yönetilebilecek
    * **Cross-sell avantajı**: Bir ürünü kullanan müşteriye diğer ürünleri tek tıkla aktive edebilme
    * **Unified dashboard**: Tüm ürünler için tek yönetim paneli, rakiplerin farklı sistemlerine karşı büyük kolaylık

    **Maliyet ve Verimlilik:**
    * **Operasyonel verimlilik**: %70 otomasyon ile daha düşük operasyon maliyeti, bu da fiyatlara yansıyacak
    * **Self-servis**: Müşteriler birçok işlemi kendileri yapabilecek, destek maliyetleri düşecek
    * **Dinamik fiyatlama**: Ürün bazında değil, kullanılan özellik bazında fiyatlama yapabilme esnekliği

    **İnovasyon Kapasitesi:**
    * **BaaS modeli**: Sadece ürün satmak yerine, platform olarak hizmet verebilme
    * **White-label**: İş ortaklarımızın kendi markalarıyla hizmet vermesini sağlama
    * **AI-ready altyapı**: Gelecekte makine öğrenmesi ve yapay zeka özelliklerini hızla entegre edebilme

    **Müşteri Deneyimi:**
    * **%99.99 uptime**: Rakiplerin yaşadığı kesinti sorunlarına karşı güvenilir altyapı
    * **NPS 85 hedefi**: Mevcut 50'den 85'e çıkacak müşteri memnuniyeti
    * **7/24 gerçek destek**: Otomasyon tasarrufu ile daha kaliteli insan desteği

      \
13. **Gecikme durumlarında B planı ne olacak?**

    **Kaynak Yönetimi:**
    * **Darboğaz analizi**: Sprint sonlarında tıkanıklık tespiti ve hızlı müdahale
    * **Teknoloji Hızlandırma Fonu**: Kritik alanlarda dış kaynak veya hazır çözüm alımı için ayrılmış bütçe kullanımı
    * **Paralel geliştirme**: Birbirini beklemeyen servislere ek kaynak atayarak eş zamanlı ilerleme

    **Kapsam Esnekliği:**
    * **MVP scope optimizasyonu**: Kritik olmayan özellikler sonraki fazlara ertelenebilir
    * **Feature Flags**: Tamamlanan özellikler kademeli devreye alınarak risk minimize edilir
    * **Fazlı yaklaşım**: Her faz bağımsız değer sunduğundan, bir gecikme diğerlerini etkilemez

    **Bütçe ve Zaman Tamponu:**
    * **Beklenmedik durumlar fonu**: Proje bütçesinin %15'i acil durumlar için ayrılmış
    * **Cycle bazlı takip**: Her 5 haftalık döngü sonunda maliyet/ilerleme analizi
    * **Critical path yönetimi**: Hangi servislerin diğerlerini blokladığının sürekli takibi

    **Hızlı Karar Mekanizması:**
    * **Haftalık risk değerlendirmesi**: Erken uyarı sistemi ile proaktif yaklaşım
    * **Build vs Buy esnekliği**: Gerektiğinde hazır çözüm satın alma yetkisi
    * **Doğrudan üst yönetim erişimi**: Kritik kararlarda bürokrasi engeli olmadan hızlı aksiyon

      \
14. **Proje ekibinin performans ve ödüllendirilmesi nasıl olacak?**

    Demo Günü'ndeki somut çıktılar üzerinden değerlendirilecek. Başarı, tamamlanan görev sayılarıyla değil, her ay düzenli olarak teslim edilen ve kanıtlanan iş değeriyle ölçülecek.

    \
15. **DBA, Security, AI gibi yatay ekipler v2 konularına nasıl öncelik verecek?** 

    V2 Çekirdek Ekibi içinde DevOps Engineer ve QA Automation Engineer bulunuyor. Kritik noktalarda Teknoloji Hızlandırma Fonu'ndan uzman danışmanlık alınabilecek

    \
16. **İş ortaklarımız bu dönüşümden nasıl etkilenecek?**

    **Kesintisiz geçiş:**
    * Mevcut API'ler 6-12 ay boyunca çalışmaya devam edecek
    * V2 API'leri paralel olarak sunulacak, zorunlu geçiş yok
    * İş ortakları kendi zamanlamalarıyla geçiş yapabilecek

    **Geçiş desteği:**
    * Sandbox test ortamı sağlanacak
    * Her partner'a özel migration desteği verilecek
    * API Gateway üzerinden her iki versiyona da erişim mümkün olacak

    **Yeni fırsatlar:**
    * White-label hizmet sunma imkanı
    * BaaS modeli ile yeni gelir kaynakları
    * Webhook, real-time events gibi gelişmiş API özellikleri

      \
17. **Tüm servislerin geliştirilmesi gerçekten gerekli mi?**

    Evet, mikroservis mimarisi domain-driven design prensipleriyle tasarlanıyor. Her servis net sınırları olan bir Bounded Context içinde yer alacak. Bu yaklaşım ölçeklenebilirlik ve bakım kolaylığı sağlıyor.

    \
18. **İlk hangi üründen başlayacaksınız?**

    Sanal POS ile başlanacak. 9. ayın sonunda ilk pilot müşterilerle %100 yeni sistemden canlı işlem geçirilecek

    \
19. **Client(portal, mobile app vs) ve entegrasyonlar yeni modelde nasıl çalışacak?**

    **Backend for Frontend (BFF) Pattern:**
    * **Her client için özel BFF**: Web portal, mobile app, admin panel için ayrı BFF servisler
    * **Optimized responses**: Her arayüz sadece ihtiyacı olan veriyi alacak
    * **Client-specific logic**: İş kuralları backend'de, sunum mantığı BFF'de

    **API Gateway üzerinden entegrasyon:**
    * **Kong API Gateway**: Tüm external erişimler tek noktadan
    * **Rate limiting & throttling**: Partner bazında kullanım limitleri
    * **API versioning**: Multiple versiyon desteği, geriye dönük uyumluluk

    **Developer experience:**
    * **Self-service developer portal**: API dokümantasyonu, test araçları
    * **SDK'lar**: Popüler dillerde hazır client library'ler
    * **Webhook support**: Real-time event notification için push modeli
    * **GraphQL option**: Complex query ihtiyaçları için GraphQL endpoint

    **Geçiş stratejisi:**
    * Mevcut entegrasyonlar proxy üzerinden yeni sisteme yönlendirilecek
    * Partners için 6-12 ay migration window
    * Parallel run döneminde eski ve yeni API'ler birlikte çalışacak

      \
20. **Mevcut ekiplerde kalan kişilerin motivasyonunu nasıl sağlayacağız?**

    **Kritik rol ve sorumluluk:**
    * Şirket gelirinin %100'ü hala mevcut sistemden geliyor - bu kritik sorumluluk sürekli vurgulanacak
    * Legacy ekip olmasaydı V2'yi inşa edecek kaynak ve zaman olmazdı

    **Kariyer gelişimi:**
    * **Rotasyon imkanı**: İhtiyaç olduğunda ve uygun görüldüğünde V2 projelerinde çalışma fırsatı değerlendirilecek
    * **Modern teknoloji eğitimleri**: V2'de kullanılan teknolojilerde eğitim ve gelişim programları
    * **Dual expertise avantajı**: Hem eski hem yeni sistemi bilen kişiler daha değerli pozisyonlara aday

    **Gelecek perspektifi:**
    * V2 geçişinde legacy bilgisi kritik önemde, bu uzmanlık değerli
    * Performansı yüksek çalışanlar için yeni sistemde roller planlanacak
    * Migration döneminde domain knowledge'ı olan kişilerin önemi artacak

    \
21. **Dönüşüm bittiğinde v2 ekibi ne yapacak, hangi rol ve projelerde devam edecek?**

    V2 ekibi ile mevcut ekip birleşerek tek bir organizasyon haline gelecek. V2 ekibi, yeni platformun geliştirilmesi ve BaaS gibi yeni iş modellerinin hayata geçirilmesinde liderlik rolü üstlenecek.

    \
22. **Tekilleştirme projesi 1 yılda bitmezken, tüm dönüşüm 18 ayda nasıl bitecek?**

    **İzole ekip modeli**: 10 kişilik V2 ekibi sadece bu projeye odaklanacak, günlük operasyonlarla bölünmeyecek

    **Sıfırdan tasarım avantajı**: Legacy kod düzeltmek yerine, modern teknolojilerle baştan inşa çok daha hızlı

    **Shape Up metodolojisi**: 5 haftalık döngülerle net hedefler ve hızlı teslimat

    \
23. **Kesintisiz bir sistem oluşturmayı nasıl sağlayağız? (%99.99+)**
    * **Mikroservis mimarisi**: Bir servisin çökmesi tüm sistemi etkilemez
    * **Kubernetes orchestration**: Otomatik healing ve container restart
    * **Multi-zone deployment**: Farklı veri merkezlerinde çalışma
    * **Operasyonel mükemmeliyet:**
      * Circuit breakers ve retry mekanizmaları
      * Proaktif monitoring ve alerting
      * Chaos engineering ile dayanıklılık testleri
      * Hedef: %99.95'ten %99.99'a

    \
24. **Daha hızlı ürün geliştirmeyi nasıl sağlayacağız?**

    **Teknik hızlandırıcılar:**
    * **API-First tasarım**: Frontend ve backend paralel geliştirme
    * **CI/CD pipeline**: Code push'tan production'a otomatik akış
    * **Mikroservisler**: Bağımsız deployment, bir değişiklik tüm sistemi beklemiyor

    **Süreç iyileştirmeleri:**
    * **Feature Flags**: Özellikler kod deploy etmeden açılıp kapatılabilir
    * **Self-service platform**: Product owner'lar bazı değişiklikleri kod yazmadan yapabilir
    * **Otomatik testler**: Manuel test bekleme süresi yok

      \
25. **Transaction ve veri tutarlılığını nasıl sağlayacağız?**

    **Dağıtık işlem yönetimi:**
    * **Saga Pattern**: Mikroservisler arası işlem koordinasyonu
    * **Temporal.io**: Workflow orchestration ve otomatik retry/compensation
    * **Event Sourcing**: Tüm değişikliklerin event olarak saklanması

    **Veri senkronizasyonu:**
    * **CDC (Change Data Capture)**: Debezium ile real-time veri replikasyonu
    * **Eventual consistency**: Kritik olmayan alanlarda nihai tutarlılık
    * **Reconciliation Service**: Sürekli mutabakat kontrolleri

    **Güvenlik katmanları:**
    * **Idempotency keys**: Duplicate işlem önleme
    * **Distributed locks**: Kritik kaynaklarda race condition önleme
    * **Audit trail**: Her işlemin kim, ne zaman, nereden yapıldığının kaydı

      \
26. **10 kat büyüme hedefli olan Ödeal, yeni sistemde ölçeklemeyi nasıl sağlayacak?**

    **Yatay ölçekleme altyapısı:**
    * **Kubernetes auto-scaling**: Load'a göre otomatik pod artırımı
    * **Stateless servisler**: Her servis instance bağımsız çalışabilir
    * **Database sharding**: Veri büyüdükçe otomatik bölümleme

    **Performans optimizasyonu:**
    * **Kafka event streaming**: Asenkron işlem ile yük dağılımı
    * **Redis caching**: Sık kullanılan veriler için hızlı erişim
    * **ClickHouse analytics**: Yüksek hacimli raporlama ayrı sistemde

      \
27. **Incident yönetiminde yeni süreçte neler iyileşecek?**

    **Sahiplenme kültürü:**
    * **"You Build It, You Run It"**: Geliştiren ekip production'dan sorumlu
    * **On-call rotasyonu**: Her servis için 7/24 sorumlu mühendis
    * **Runbooks**: Her servis için standart problem çözüm dökümanları

    **Hızlı tespit ve çözüm:**
    * **Distributed tracing**: Problem hangi serviste, tam olarak nerede?
    * **Centralized logging**: Tüm loglar tek yerden sorgulanabilir
    * **Real-time alerting**: Müşteri fark etmeden problem tespiti

    **Post-mortem kültürü:**
    * Blameless post-mortems (suçlama yok, öğrenme var)
    * Root cause analysis ve action items
    * Knowledge base ile bilgi birikimi

      \
28. **Sistemi nasıl monitor edeceğiz?** 

    **Application Level:**
    * **Instana APM**: Code-level performance monitoring
    * **Custom metrics**: Business KPI'lar (işlem sayısı, başarı oranı vb.)
    * **Error tracking**: Hataların otomatik gruplanması ve önceliklendirilmesi

    **Infrastructure Level:**
    * **Prometheus + Grafana**: Sistem metrikleri ve dashboard'lar
    * **Kubernetes monitoring**: Pod health, resource usage
    * **Network monitoring**: Latency, throughput, packet loss

    **Business Level:**
    * **Real-time analytics**: İşlem hacimleri, revenue tracking
    * **Customer journey tracking**: End-to-end kullanıcı deneyimi
    * **SLA monitoring**: Uptime, response time hedeflerinin takibi

    **Proaktif yaklaşım:**
    * **Anomaly detection**: Normal dışı davranışların ML ile tespiti
    * **Capacity forecasting**: Kaynak ihtiyacının önceden tahmini
    * **Synthetic monitoring**: Müşteri senaryolarının sürekli testi
29. **Backoffice uygulamalarının yönetimi nasıl olacak?**
    * Mevcut yapıda kiva ve admin ekranlarının girit bir yapıda çalışmasından ötürü sorunlar yaşanmaktadır. V2 ile birlikte modern bir crm ve backoffice uygulamalarına sahip olacağız.