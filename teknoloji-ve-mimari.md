# Teknoloji ve Mimari

**Doküman Amacı:** Bu doküman, "Ödeal V2"nin teknik vizyonunu, mimari prensiplerini, geliştirme metodolojilerini ve fazlara ayrılmış uygulama planını detaylandırmaktadır. Proje ekibi için birincil referans kaynağıdır.

## **🎯 Proje Hedefi ve Genel Zaman Çizelgesi**

> Ödeal v1'in Emekliliği: 2027-03-01

### **1. Architectural Principles**

Alacağımız her teknik karar aşağıdaki prensiplere dayanacaktır:


1. **Domain-Driven Design (DDD) Esasları:** Sistem, iş alanlarına (domain) göre tasarlanacaktır. Her servis, net sınırları olan bir Bounded Context içinde yer alacak ve ortak bir "Herkesin Anladığı Dil" (Ubiquitous Language) kullanılacaktır.
2. **API-First Yaklaşımı:** Her servis, işlevselliğini önce iyi tasarlanmış, versiyonlanmış ve OpenAPI standardında belgelenmiş API'ler aracılığıyla sunacaktır. Servisin kendisi, kendi API'sinin ilk tüketicisi olmalıdır.
3. **Asenkron İletişim Önceliği:** Servisler arası iletişimde, sistemin esnekliğini ve dayanıklılığını artırmak için asenkron iletişim (Apache Kafka üzerinden event'ler) tercih edilecektir. Sadece anında cevap gerektiren (request/response) senaryolarda senkron (gRPC/REST) iletişim kullanılacaktır.
4. **"You Build It, You Run It, You Own It":** Her geliştirici, geliştirdiği servisin testinden, dağıtımından, operasyonundan ve izlenmesinden sonuna kadar sorumludur. Bu, sahiplenmeyi ve kaliteyi artırır.
5. **Automation Obsession:** Test, derleme, güvenlik taraması, altyapı kurulumu ve dağıtım dahil olmak üzere tekrarlanabilecek her süreç tamamen otomatize edilecektir. Manuel müdahale bir istisnadır, kural değil.
6. **Security by Design:** Güvenlik, sonradan eklenen bir katman değil, geliştirme sürecinin her aşamasına entegre edilmiş bir parçasıdır (DevSecOps).

### **2. Fazlandırılmış Uygulama Planı ve Servis Geliştirme**

Bu plan, **"MVP bir ürün değil, uçtan uca eksiksiz bir ticari döngüdür"** prensibine dayanmaktadır. Bir servis, onsuz bir ürünün satılamayacağı, faturalandırılamayacağı veya raporlanamayacağı bir durumdaysa, o ürünün MVP fazında yer almak zorundadır.

### **🏗️ Cycle 1 - Altyapı (Q4 2025)**

**📅 Tarih:** 2025-10-01 → 2025-11-14

### **Altyapı Servisleri**

| **Servis** | **Grup** | **Sıra** | **Açıklama** |
|----|----|----|----|
| **Configuration Management Service** | Operasyonel Yönetim | 1 | Tüm mikroservislerin konfigürasyonlarını merkezi olarak yöneten ve uygulamaların yeniden başlatılmasına gerek kalmadan dinamik olarak güncellenmesini sağlayan servis |
| **Logging & Monitoring Service** | Operasyonel Yönetim | 2 | Merkezi loglama, monitoring, alarm mekanizmaları |
| **Scheduler Service** | Operasyonel Yönetim | 3 | Periyodik ve zamanlanmış görevlerin merkezi olarak yönetilmesini sağlayan cron job yönetim servisi |
| **Event & Messaging Service** | Bildirim, İletişim ve Event | 4 | Asenkron mesaj iletişimi, RabbitMQ/Kafka üzerinden event bazlı entegrasyon yönetimi |
| **Audit & Traceability Service** | Operasyonel Yönetim | 5 | İşlem hareketleri audit trail yönetimi |
| **API Gateway** | Açık Bankacılık ve İş Ortakları | 6 | API servisleri, açık bankacılık ve üçüncü parti uygulama entegrasyon yönetimi |
| **Notification Dispatcher Service** | Bildirim, İletişim ve Event | 7 | Tüm bildirimlerin yönetilmesi (SMS, Email, Push) |

**🎯 Milestone:** Altyapının Kurulması - 2025-11-15


---

### **👤 Cycle 2 - Müşteri (Q4 2025)**

**📅 Tarih:** 2025-11-17 → 2025-12-26

### **Müşteri Yönetimi Servisleri**

| **Servis** | **Grup** | **Sıra** | **Açıklama** |
|----|----|----|----|
| **Fraud Detection & Prevention Service** | Finansal Yönetim | 1 | Şüpheli işlem analizi ve dolandırıcılık önleme mekanizması |
| **KYC & Identity Verification Service** | Onboarding ve Aktivasyon | 2 | Kimlik doğrulama, belge ve AML kontrolleri |
| **Authentication & Authorization Service** | Kimlik Doğrulama ve Güvenlik | 3 | SSO, login servisleri, rol ve yetki yönetimi |
| **Document Management Service** | Operasyonel Yönetim | 4 | Dokümanların merkezi olarak saklanması ve yönetimi |
| **Activation Workflow & Approval Service** | Onboarding ve Aktivasyon | 5 | Aktivasyon süreci ve onay workflow yönetimi |

**🎯 Milestone:** Güvenli Müşteri Kabulü - 2025-12-27


---

### **💼 Cycle 3 - Satış (Q1 2026)**

**📅 Tarih:** 2025-12-29 → 2026-02-06

### **Satış ve CRM Servisleri**

| **Servis** | **Grup** | **Sıra** | **Açıklama** |
|----|----|----|----|
| **Lead Management Service** | Satış ve CRM Yönetimi | 1 | Lead yaratılması, takibi ve analiz edilmesi |
| **Sales Management Service** | Satış ve CRM Yönetimi | 2 | Satış fırsatlarının yönetimi, tekliflendirme, kampanya ve satış statüleri |
| **Onboarding & Setup Service** | Onboarding ve Aktivasyon | 3 | Müşteri onboarding süreçleri, başvuru ve kurulum operasyonları yönetimi |
| **Customer Management Service** | Satış ve CRM Yönetimi | 4 | Müşteri bilgilerinin merkezi yönetimi (source of truth) |

**🎯 Milestone:** İlk Satışa Hazır Müşteri Profilinin Yaratılması - 2026-02-07


---

### **🛍️ Cycle 4 - Ürün (Q1 2026)**

**📅 Tarih:** 2026-02-09 → 2026-03-20

### **Ürün Yönetimi Servisleri**

| **Servis** | **Grup** | **Sıra** | **Açıklama** |
|----|----|----|----|
| **Product Catalog Service** | Ürün Yönetimi | 1 | Ürünlerin merkezi olarak oluşturulup yönetilmesi |
| **Product Rules & Validation Service** | Ürün Yönetimi | 2 | Ürünlere ait satış, kurulum ve kullanım validasyon ve kurallarının merkezi yönetimi |
| **Product Feature-Flag Management Service** | Ürün Yönetimi | 3 | Ürün özelliklerinin dinamik açılıp kapatılması |
| **Product Pricing & Subscription Service** | Ürün Yönetimi | 4 | Ürün fiyatlama, promosyon, indirim, abonelik paketleri ve tarife yönetimi |

**🎯 Milestone:** Dinamik Ürün ve Gelir Modülünün Devreye Alınması - 2026-03-21


---

### **🖥️ Cycle 5 - Client (Q2 2026)**

**📅 Tarih:** 2026-03-23 → 2026-05-01

### **Portal ve Arayüz Servisleri**

| **Servis** | **Grup** | **Sıra** | **Açıklama** |
|----|----|----|----|
| **Back-Office Management Portal** | Müşteri ve Yönetici Portalları | 1 | İç operasyonların yönetim portalı (müşteri hizmetleri, operasyon ekipleri vs.) |
| **Back-Office BFF Service** | Müşteri ve Yönetici Portalları | 2 | İç operasyon ve yönetim portalının ihtiyaç duyduğu verileri toplayan, birleştiren ve arayüze özel olarak sunan aracı servis |
| **Customer Self-Service Portal** | Müşteri ve Yönetici Portalları | 3 | Müşteri self-servis arayüzü (dashboard, ödeme takibi, raporlar vs.) |
| **Customer Portal BFF Service** | Müşteri ve Yönetici Portalları | 4 | Müşteri self-servis portalının ihtiyaç duyduğu verileri toplayan, arayüze özel olarak formatlayan ve sunan aracı servis |
| **Ödeal App BFF Service** | Müşteri ve Yönetici Portalları | 5 | Müşteri self-servis uygulaması (dashboard, ödeme takibi, raporlar ve ödeme hizmetleri vs.) |
| **Ödeal App** | Milestone | 6 | Mobil uygulama |

**🎯 Milestone:** Müşteri ve Operasyon Evreninin Oluşturulması - 2026-05-02


---

### **💳 Cycle 6 - Sanal Pos (Q2 2026)**

**📅 Tarih:** 2026-05-04 → 2026-06-12

### **Sanal POS Servisleri**

| **Servis** | **Grup** | **Sıra** | **Açıklama** |
|----|----|----|----|
| **Payment Router Service** | Ödeme Altyapısı | 1 | Tek giriş noktasından ödeme isteklerinin ilgili mikroservislere yönlendirilmesi |
| **Virtual POS Payment Service** | Ödeme Altyapısı | 2 | Sanal POS (API tabanlı) ödeme alma servisleri |
| **Installment & Limit Management Service** | Ödeme Altyapısı | 3 | Taksit ve Limitlerin Yönetimini ürün bazında yapılmasını sağlar |

**🎯 Milestone:** İlk Sanal Pos Satışının Yapılması - 2026-06-13


---

### **💰 Cycle 7 - Finans (Q2 2026)**

**📅 Tarih:** 2026-06-15 → 2026-07-24

### **Finansal Yönetim Servisleri**

| **Servis** | **Grup** | **Sıra** | **Açıklama** |
|----|----|----|----|
| **Settlement & Commission Management Service** | Finansal Yönetim | 1 | İş ortakları hakediş, komisyon ve geri ödeme proseslerinin yönetimi |
| **Bank Integration Service** | Ödeme Altyapısı | 2 | Banka entegrasyonu ve bağlantı yönetimi (Banka API entegrasyonları) |
| **Ledger (Accounting & Transaction) Service** | Finansal Yönetim | 3 | Finansal hesap hareketleri, bakiye yönetimi, işlem kayıtları |
| **HSM & Tokenization Management Service** | Kimlik Doğrulama ve Güvenlik | 4 | HSM cihaz yönetimi aracılığıyla kart bilgisini tokenize etme, PCI DSS uyumlu merkezi güvenlik servisi |
| **Regulatory Reporting & Compliance Service** | Fatura & Regülasyon | 5 | Yasal raporlama, BDDK, TCMB ve VUK süreçleri, regülasyon uyumu |

**🎯 Milestone:** Güvenilir Bir Fintech'in İnşa Edilmesi - 2026-07-25


---

### **⚖️ Cycle 8 - Uyum (Q3 2026)**

**📅 Tarih:** 2026-07-27 → 2026-09-04

### **Uyumluluk Servisleri**

| **Servis** | **Grup** | **Sıra** | **Açıklama** |
|----|----|----|----|
| **BTRANS Integration Service** | Finansal Yönetim | 5 | GİB'in BTRANS platformuyla günlük işlem bilgilerinin düzenli gönderimi |
| **Financial Reconciliation Service** | Finansal Yönetim | 2 | Banka ve müşteri hesaplarıyla finansal mutabakat yönetimi |
| **Tax and Profitability Calculation Service** | Finansal Yönetim | 2 | BSMV, KDV gibi vergilerin hesaplanması, karlılık analizleri |

**🎯 Milestone:** Tam Regüle Ödeal'in Hayata Geçirilmesi - 2026-09-05


---

### **🧾 Cycle 9 - E-Fatura (Q3 2026)**

**📅 Tarih:** 2026-09-07 → 2026-10-16

### **E-Fatura Servisleri**

| **Servis** | **Grup** | **Sıra** | **Açıklama** |
|----|----|----|----|
| **E-Invoice Management Service** | Fatura & Regülasyon | 1 | E-Fatura, E-Arşiv süreçleri - VUK uyumu |
| **Basket Management Service** | - | 2 | Sepet Yönetimi ve Ürün Validasyonu |

**🎯 Milestone:** Sanal Pos & Cepte Pos 507 Hizmetinin Açılması - 2026-10-17


---

### **🏪 Cycle 10 - Fiziki Pos (Q4 2026)**

**📅 Tarih:** 2026-10-19 → 2026-11-27

### **Fiziki POS Servisleri**

| **Servis** | **Grup** | **Sıra** | **Açıklama** |
|----|----|----|----|
| **Inventory Management Service** | Envanter & Terminal Yönetimi | 1 | Ürün ve cihaz stok/depo hareketleri ve yönetimi |
| **Terminal Device Management Service** | Envanter & Terminal Yönetimi | 2 | Terminal (POS vb.) cihazlarının yönetimi, takibi, uzaktan güncellemesi |
| **Physical POS Payment Service** | Ödeme Altyapısı | 3 | Fiziki POS cihazları üzerinden ödeme işlemleri yönetimi |
| **Partner Integration Management Service** | Açık Bankacılık ve İş Ortakları | 4 | İş ortakları ve entegrasyonlar yönetimi |

**🎯 Milestone:** İlk Fiziki Pos Satışının Yapılması - 2026-11-28


---

### **🎯 Cycle 11 - Müşteri Deneyimi (Q4 2026)**

**📅 Tarih:** 2026-11-30 → 2027-01-08

### **Müşteri Deneyimi Servisleri**

| **Servis** | **Grup** | **Sıra** | **Açıklama** |
|----|----|----|----|
| **Ticket & Support Management Service** | Destek Yönetimi | 1 | Müşteri destek talepleri, şikayet ve sorunların yönetimi sistemi |
| **Knowledge Base & FAQ Service** | Destek Yönetimi | 2 | Müşteri ve iç kullanıma yönelik bilgi bankası, sık sorulan soruların yönetimi |
| **Reporting & Business Intelligence Service** | Raporlama ve Analitik | 3 | Merkezi veri ambarı, iş zekası ve raporlama araçları |
| **Real-Time Analytics & Streaming Data Service** | Raporlama ve Analitik | 4 | Gerçek zamanlı veri analitiği, akış verileri, dashboard'lar |

**🎯 Milestone:** Müşteri Deneyiminin Tam Otonom Hale Getirilmesi - 2027-01-09


---

### **🏦 Cycle 12 - BaaS (Q1 2027)**

**📅 Tarih:** 2027-01-11 → 2027-02-19

### **Banking as a Service Servisleri**

| **Servis** | **Grup** | **Sıra** | **Açıklama** |
|----|----|----|----|
| **Card Management Service** | Ödeme Altyapısı | 1 | Bankalar ile entegre kart basımı, aktivasyon, statü takibi, kart durum yönetimi |
| **Loan Service** | - | 2 | Kredi servisleri |
| **Open Banking Management Service** | - | 3 | Açık bankacılık yönetimi |
| **Loyalty & Rewards Management Service** | Satış ve CRM Yönetimi | 4 | Müşteri sadakat programları, puan kazanma/harcama kuralları, ödül ve kampanya yönetimi |

**🎯 Milestone:** Banking as a Service Hizmetlerinin Sunulması - 2027-02-20


---

### **3. Detaylı Teknik Stratejiler ve Desenler**

### **a. Strangler Fig & Shadow Writing Uygulama Adımları**


1. **Facade Oluşturma:** `**Kong API Gateway**`, legacy sisteme gelen tüm trafiğin önünde bir cephe görevi görür. Başlangıçta tüm trafiği olduğu gibi legacy sisteme yönlendirir.
2. **Yeni Servisi Geliştirme:** Yeni yapı kapsamında geliştirilecek olan servis (örneğin `**Virtual POS Payment Service**`**)** ve bağımlı servisler geliştirilir.
3. **Gölge Trafiği Yönlendirme:** Kong Gateway, gelen her isteği hem legacy sisteme hem de (Kafka üzerinden asenkron olarak) yeni V2 platformuna gönderecek şekilde yapılandırılır. Müşteriye cevap legacy sistemden döner.
4. **Reconciliation:** Ayrı bir `**Reconciliation Service**`, legacy veritabanından ve V2'nin `**Ledger Service**`'inden gelen sonuçları karşılaştırır. Farklılıklar bir anomali dashboard'unda (Grafana) anlık olarak gösterilir.
5. **Canary Release:** Tutarlılık sağlandığında, Feature Flag (veya Istio) kullanılarak önce trafiğin %1'i, sonra %10'u... %100'ü V2'ye yönlendirilir.
6. **Strangle:** Trafiğin %100'ü V2'ye aktarıldığında, Kong'daki legacy yönlendirmesi kaldırılır ve legacy servis "boğulmuş" olur.

### **b. Veri Yönetimi ve Migrasyon Stratejisi**

* **Veritabanı Seçim Mantığı:**
  * **PostgreSQL:** Finansal işlemler, müşteri verileri, ürün katalogları gibi yüksek tutarlılık (ACID) gerektiren tüm ilişkisel veriler için ana veritabanı. Güçlü, güvenilir ve JSONB gibi esnek yetenekleri var.
  * **MongoDB:** KYC süreçlerinde yüklenen belgeler, fatura PDF'leri gibi yapısal olmayan veya yarı yapısal dökümanların metadatası için kullanılacak. Asıl dosyalar MinIO'da saklanacak.
  * **ClickHouse:** Gerçek zamanlı analitik, iş zekası ve mutabakat raporlaması için kullanılacak. Yüksek hacimli veride inanılmaz hızlı sorgu performansı sunar.
  * **Redis:** API response cache'leme, kullanıcı session bilgileri ve anlık rate-limiting gibi geçici ve hızlı erişim gerektiren veriler için kullanılacak.
* **Veri Migrasyonu Akışı (CDC - Change Data Capture):**

  
  1. Legacy veritabanına **Debezium** bağlanır. Debezium, veritabanındaki her değişikliği (INSERT, UPDATE, DELETE) yakalayıp bir event olarak Kafka'ya atar.
  2. **Go ile yazılmış özel ETL (Extract, Transform, Load) servisleri**, Kafka'daki bu ham event'leri dinler.
  3. ETL servisleri, eski veri modelini yeni mikroservis veri modellerine dönüştürür (Transform) ve ilgili yeni servisin PostgreSQL/MongoDB veritabanına yazar (Load).
  4. Bu süreç, kesinti olmadan (zero-downtime) sürekli olarak çalışır ve yeni sistemin her zaman güncel kalmasını sağlar.

### **c. Dağıtık İşlem Yönetimi (Saga Pattern & Temporal)**

Finansal işlemlerde atomicity kritiktir. Multiple servisleri kapsayan bir işlem (örn: Ödeme Al -> Komisyon Hesapla -> Fatura Yarat) için **Saga Pattern** kullanılacaktır.

* **Uygulama:** Bu karmaşık iş akışlarını yönetmek ve hata durumunda telafi (compensation) işlemlerini güvenilir bir şekilde çalıştırmak için **[Temporal.io](http://Temporal.io)** orkestrasyon motoru kullanılacaktır.
* **Örnek Akış (Temporal Workflow):**

  
  1. `**CreatePaymentWorkflow**` başlar.
  2. `**activity = paymentService.chargeCard()**` çağrılır.
  3. `**activity = subscriptionService.calculateCommission()**` çağrılır.
  4. `**activity = invoiceService.generateInvoice()**` çağrılır.
  * Eğer 3. adımda hata olursa, Temporal otomatik olarak `**paymentService.refundCharge()**` telafi aktivitesini tetikleyerek sistemin tutarlı kalmasını sağlar. Bu mantık kodun içinde değil, yönetilen bir workflow'da olduğu için sistem çok daha dayanıklı olur.

### **d. Geliştirici Deneyimi ve CI/CD Akışı**


1. **Lokal Geliştirme:** Her geliştirici, `**Docker**` ve `**TestContainers**` kullanarak projenin ihtiyaç duyduğu tüm altyapıyı (Postgres, Kafka vb.) kendi makinesinde kolayca ayağa kaldırabilir.
2. **Kod Geliştirme:** Geliştirici, kendi branch'inde çalışır. `**git push**` komutu verildiğinde **GitLab CI pipeline'ı** tetiklenir:
   * **Linting & Statik Analiz:** Kod standartlarına uygunluk kontrol edilir.
   * **Unit & Integration Testler:** `**xUnit**` ve `**TestContainers**` ile tüm testler çalıştırılır.
   * **Güvenlik Taraması (SAST):** Güvenlik açıkları taranır.
   * **Docker Image Oluşturma:** Testleri geçen kodun Docker imajı oluşturulur.
   * **Registry'e Yükleme:** İmaj, GitLab Container Registry'e yüklenir.
3. **Dağıtım (Deployment):** Geliştirici, merge request (MR) açar. Kod onaylandıktan ve ana branch'e (main/develop) merge edildikten sonra:
   * **ArgoCD** bu değişikliği fark eder.
   * ArgoCD, K8s manifestlerinin tutulduğu Git reposundaki konfigürasyon ile Kubernetes cluster'ındaki canlı durumu karşılaştırır.
   * Farklılığı gidererek yeni versiyonu **Blue-Green** veya **Canary** deployment stratejisiyle canlıya alır. Bu süreç tamamen otomatiktir.

### **4. Teknik Karar Alma ve Dokümantasyon Kültürü**

Bu projenin başarısı, sadece doğru teknolojileri seçmekle değil, aynı zamanda bu seçimlerin **neden yapıldığını** şeffaf bir şekilde belgelemekle mümkündür. Amacımız, projenin "kurumsal hafızasını" oluşturmak ve gelecekteki ekiplerin kararlarımızın arkasındaki mantığı anlamasını sağlamaktır.

### **4.1. Mimari Karar Kayıtları (Architecture Decision Records - ADR)**

Projenin teknik yönünü etkileyen her önemli karar, bir ADR ile belgelenecektir. ADR, basit bir markdown dosyasıdır ve aşağıdaki temel başlıkları içerir:

* **Başlık:** Kararın ne hakkında olduğu. (Örn: "Servisler Arası İletişim İçin gRPC Kullanımı")
* **Statü:** Önerildi / Kabul Edildi / Reddedildi / Ertelendi.
* **Context:** Kararın alınmasını gerektiren problem veya durum nedir? Teknik ve iş gereksinimleri nelerdir?
* **Değerlendirilen Seçenekler (Options Considered):**
  * Seçenek 1: (Örn: REST/JSON kullanmak)
  * Seçenek 2: (Örn: gRPC/Protobuf kullanmak)
  * Seçenek 3: (Örn: Kafka üzerinden asenkron iletişim)
* **Karar:** Hangi seçeneğin neden seçildiği. Seçimin arkasındaki ana argümanlar nelerdir?
* **Sonuçlar:** Bu kararın pozitif ve negatif sonuçları nelerdir? Hangi yeni problemler veya ödünler (trade-offs) ortaya çıkmıştır?

**ADR Süreci:**


1. **Teklif:** Teknik bir karar alınması gerektiğinde, ekipten herhangi bir üye bir ADR taslağı oluşturur.
2. **Tartışma:** Bu taslak, bir "Merge Request" (MR) olarak proje reposuna açılır. Tüm ekip, MR üzerindeki yorumlar aracılığıyla kararı tartışır, seçenekleri değerlendirir ve argümanlarını sunar.
3. **Onay:** Teknik Lider ve ilgili domain uzmanlarının onayıyla, en uygun seçenek "Karar" olarak belirlenir ve MR, ana branch'e merge edilir.
4. **Kayıt:** Artık bu karar, projenin bir parçasıdır ve versiyon kontrolü altındadır.

ADR'ler, projenin `**/docs/adr**` klasöründe tutulacak ve herkesin erişimine açık olacaktır.

### **4.2. Diğer Kritik Dokümanlar**

ADR'lere ek olarak, projenin sağlığı için aşağıdaki dokümanlar da sürekli güncel tutulacaktır:

* **API Dokümantasyonu (OpenAPI/Swagger):** Her mikroservis, API'larını OpenAPI 3.0 standardında, kodun içinden otomatik olarak üretecektir (`**Swashbuckle**`/.NET, `**go-swagger**`/Go). Bu dokümanlar, hem insanlar hem de makineler tarafından okunabilir olacak ve servisler arası entegrasyonun temelini oluşturacaktır.
* **C4 Modeli ile Mimari Diyagramlar:** Projenin genel mimarisini görselleştirmek için C4 Modeli (Context, Containers, Components, Code) kullanılacaktır. Bu, farklı seviyelerdeki paydaşların (yönetici, geliştirici, operasyon) sistemi kendi bakış açılarından anlamalarını sağlar. Diyagramlar, `**Structurizr**` veya `**PlantUML**` gibi "diagrams as code" araçlarıyla oluşturulup, versiyon kontrolü altında tutulacaktır.
* **Operasyon Rehberleri (Runbooks):** Her servis için, "Bu servis çökerse ne yapılır?", "Hangi metrikler izlenmeli?", "Yaygın hatalar ve çözümleri nelerdir?" gibi soruları cevaplayan basit operasyonel rehberler hazırlanacaktır. Bu, "You Build It, You Run It" prensibinin temel bir parçasıdır.

Bu dokümantasyon kültürü, bir yük olarak değil, **kaliteli yazılım üretmenin ve uzun vadeli proje sürdürülebilirliğinin bir parçası** olarak görülecektir.