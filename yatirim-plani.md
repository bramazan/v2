# Yatırım Planı

**Versiyon:** 1.0 **Tarih:** 19.07.2025 **Statü:** Üst Yönetim Onayına Sunulmuştur


---

### **1. Yönetici Özeti**

Bu doküman, Ödeal'ın mevcut teknolojik altyapısını, **18 ay sürecek** ve **67.896.000 TL**'lik bir yatırımla modernize edecek olan **"Ödeal V2"** girişimini detaylandırmaktadır. Mevcut "legacy" sistemimiz, bugünkü başarımızın temelini oluşturmakla birlikte; yavaş geliştirme süreçleri, sistem kararsızlıkları ve ölçeklenme sınırları nedeniyle gelecekteki büyüme hedeflerimizin önünde en büyük engeldir.

**Proje V2**, mikroservis mimarisi üzerine kurulu, güvenli, ölçeklenebilir ve esnek yeni bir fintech platformu inşa etmeyi amaçlamaktadır. Bu yatırımın temel hedefleri şunlardır:

* **Pazara Çıkış Süresini (TTM)** 6 aydan **4 haftaya** indirmek.
* **API Yanıt Süresini** 200ms'den **50ms altına** çekmek.
* **Sistem Çalışma Süresini (Uptime)** %99.95'ten **%99.99+** seviyesine çıkarmak.
* **Operasyonel Verimliliği** manuel süreçlerin otomasyonu ile **%70** oranında artırmak.
* **NPS 'i** 50'den **85+** seviyelerine çıkarmak.

Proje, mevcut operasyonlarda **sıfır kesinti (zero downtime)** garantisiyle, fazlar halinde ilerleyecektir. İlk somut çıktı olan **"Sanal POS MVP" 9. ayın sonunda** canlıya alınacak, tüm ürünlerin geçişi 18. ayda tamamlanacaktır. Bu dönüşüm, Ödeal'ın teknoloji alanındaki rekabet avantajını pekiştirecek ve gelecekteki BaaS (Banking as a Service) gibi yeni iş modellerinin önünü açacaktır. Onayınızı takiben projeye derhal başlanması hedeflenmektedir.a

### **2. Mevcut Durum ve Temel Sorunlar (Business Case)**

Mevcut sistemimiz, işimizin temelini oluştursa da artık teknik borcunu ödeyemez duruma gelmiştir. Büyümemizin önündeki 5 temel engel:


1. **Sistem Kararsızlığı:** Sık yaşanan kesintiler müşteri memnuniyetini düşürüyor ve doğrudan gelir kaybına neden oluyor.
2. **Yavaş Geliştirme:** Rakip firmalar haftalar içinde yeni özellikler sunarken, bizim bir özelliği canlıya almamız aylar sürüyor. Bu durum pazar payı kaybetmemize neden oluyor.
3. **Operasyonel Verimsizlik:** Mutabakat, raporlama gibi birçok süreç manuel yürütülüyor. Bu durum hem yüksek personel maliyeti hem de insan hatası riski doğuruyor.
4. **Regülasyon Riski:** Dinamik regülasyonlara (BDDK, TCMB, GİB) uyum sağlamak mevcut monolitik yapıda giderek zorlaşıyor ve denetimlerde risk yaratıyor.
5. **Ölçeklenme Sınırları:** Mevcut altyapı, günlük 1 milyon işlem hedefini ve yeni ürünleri (BaaS, Kredi vb.) destekleme kapasitesine sahip değil.

### **3. Proje Kapsamı ve Ürün Geçiş Yol Haritası (18 Ay)**

Proje, 5 ana fazdan oluşacak ve her fazın sonunda iş birimlerine somut bir değer sunacaktır.

| **Faz** | **Süre** | **Odak Ürünler** | **Faz Çıktısı (Değer Teslimi)** |
|----|----|----|----|
| **1. Temel Altyapı** | Ay 1-4 | Backoffice & Müşteri Portal (İskelet) | Tüm altyapının (K8s, CI/CD, Güvenlik) kurulması. Portal arayüzlerinin iskelet halinde gösterimi. |
| **2. Sanal POS MVP** | Ay 5-9 | **Sanal POS**, API Entegrasyonları, Web Portallar | **İlk Zafer:** Pilot müşterilerle %100 yeni sistemden canlı işlem geçirilmesi. Performans ve stabilite hedeflerinin kanıtlanması. |
| **3. Uyum & Fatura** | Ay 10-13 | **E-fatura Hizmetleri**, Sanal POS (Tam Sürüm) | E-fatura, GİB entegrasyonları, BDDK/TCMB raporlarının yeni sistemden üretilmesi. Operasyonel mutabakat süreçlerinin otomasyonu. |
| **4. Saha & Mobil** | Ay 14-16 | **Fiziki POS** (tüm türler), **Mobil POS** | Yeni nesil POS cihazlarının yeni platform üzerinden aktive edilmesi. Envanter yönetimi ve saha destek süreçlerinin modernleşmesi. |
| **5. BaaS & Büyüme** | Ay 17-18 | **Kart Hizmetleri**, **Kredi Hizmetleri** | BaaS (Banking as a Service) altyapısının tamamlanması. **Legacy sistemin tamamen kapatılması.** |

### **4. Gerekli Yatırım ve Bütçe Analizi (18 Ay)**

### **4.1. Personel Yatırımı (V2 Çekirdek Ekibi)**

Projeyi inşa etmek üzere, mevcut operasyonların yükünden izole, sadece bu projeye odaklanacak 9 kişilik yeni bir ekip kurulacaktır.

| **Rol** | **Sayı** | **Toplam Aylık Brüt** | **Toplam Maliyet (18 Ay)** |
|----|----|----|----|
| Technical Lead | 1 | 450.000 TL | 8.100.000 TL |
| Senior Backend Developer | 2 | 540.000 TL | 9.720.000 TL |
| Mid-Level Backend Developer | 4 | 800.000 TL | 14.400.000 TL |
| DevOps Engineer | 1 | 300.000 TL | 5.400.000 TL |
| QA Automation Engineer | 1 | 250.000 TL | 4.500.000 TL |
| Frontend Developer | 1 | 250.000 TL | 4.500.000 TL |
| **PERSONEL TOPLAMI** | 10 | **2.590.000 TL** | **46.620.000 TL** |

### **4.2. Teknoloji Hızlandırma ve Dış Kaynak Fonu ("Yap veya Satın Al" Stratejisi)**

Bu fon, projeyi hızlandıracak, riski azaltacak ve ekibimizin odaklanmasını sağlayacak stratejik yazılım ve hizmet alımları için ayrılmıştır. Bu, harcanması zorunlu bir maliyet listesi değil, proje yönetimine "Yap veya Satın Al" kararlarını en etkin şekilde verme esnekliği tanıyan bir **opsiyon ve esneklik yetkisidir.**

| **Potansiyel Alım Kategorisi** | **Açıklama ve Stratejik Değer** | **Öngörülen Bütçe (18 Ay)** |
|----|----|----|
| **Geliştirme ve İş Gücü Dış Kaynağı** | Çekirdek ekibimizin uzmanlığı dışında kalan veya projeyi hızlandırmak için ek kaynak gerektiren alanlarda uzman ajans veya ekiplerle çalışma. | 4.320.000 TL |
| **Hazır Platform ve API Entegrasyonları (PaaS/SaaS)** | **Banka entegrasyonu, sahtekârlık tespiti (fraud detection), müşteri kimlik doğrulama (KYC)** gibi standartlaşmış ancak geliştirilmesi ve bakımı karmaşık olan alanlarda, hazır platformları sisteme entegre etme seçeneği. | 7.200.000 TL |
| **Uzmanlık ve Danışmanlık Hizmetleri** | Projenin kritik teknik dönüm noktalarında (örneğin; sızma testleri, altyapı güvenliği) ihtiyaç duyulabilecek nokta atışı danışmanlık hizmetleri. | 900.000 TL |
| **TOPLAM TEKNOLOJİ HIZLANDIRMA FONU** |    | **12.420.000 TL** |

### **4.3. Toplam Bütçe Talebi**

| **Kalem** | **Toplam Maliyet** |
|----|----|
| 1. Çekirdek Ekip Personel Yatırımı | 46.620.000 TL |
| 2. Teknoloji Hızlandırma Fonu | 12.420.000 TL |
| **Toplam Proje Maliyeti** | **59.040.000 TL** |
| Beklenmedik Durumlar Fonu (%15) | 8.856.000 TL |
| **TALEP EDİLEN TOPLAM YATIRIM** | **67.896.000 TL** |

### **5. Organizasyonel Yapı ve Risk Yönetimi**

### **5.1. Ekip Modeli ve Sorumluluklar**

Proje, tek bir mühendislik organizasyonu içinde, sorumlulukları net ayrılmış bir modelle yürütülecektir:

* **V2 Çekirdek Ekibi (10 Kişi):** Bu ekip, 18 ay boyunca **yalnızca ve yalnızca** yeni platformu inşa etmekle sorumludur. Bu izolasyon, projenin belirtilen takvimde bitirilmesinin en önemli garantisidir.
* **Mevcut Platform Ekibi (Legacy):** Mevcut mühendislik ekibi, yeni platform tamamen devreye alınıp tüm ürünler taşınana kadar mevcut sistemin sürekliliğini ve bakımını sağlamaya devam edecektir.

### **5.2. Devir ve Entegrasyon Stratejisi**

Proje tamamlandığında V2 ekibi ile mevcut ekibin birleşmesi ve tek bir organizasyon haline gelmesi hedeflenmektedir. Bu geçiş, proje boyunca "V2 Elçileri" programı, canlı dokümantasyon ve planlı "Yeniden Yeteneklendirme" eğitimleriyle sancısız hale getirilecektir.

### **5.3. Kritik Riskler ve Önlemler**

* **Kalite Güvencesi Riski:** Finansal bir sistemde hataların maliyeti yüksektir. Bu risk, bütçeye dahil edilen tam zamanlı **"QA Automation Engineer"** rolü ile yönetilecektir. Bu mühendis, uçtan uca test otomasyonunu sağlayarak platformun güvenilirliğini garanti altına alacaktır.
* **Organizasyonel Uyum Riski:** Yeni ve eski yapı arasındaki bilgi akışını sağlamak kritiktir. Bu risk, net sorumluluk matrisleri, ortak proje ritüelleri (demolar, planlamalar) ve resmi devir prosedürleri ile yönetilecektir.

### **6. Proje Yönetimi ve Metodoloji**

* **Çalışma Döngüsü:** Proje, Basecamp'in **Shape Up** metodolojisinden ilhamla, 5 **haftalık geliştirme (bet) ve 1 haftalık planlama/dinlenme (cool-down)** döngüleriyle ilerleyecektir. Bu, ekibin odaklanmasını sağlar ve her ay somut ilerleme kaydedilmesine olanak tanır.
* **Geçiş Stratejisi:** Mevcut sistemden yeni sisteme geçiş, sıfır kesinti sağlamak için **Strangler Fig Pattern** ile yapılacaktır. Yeni sistem, önce eski sistemin verilerini **Shadow Writing** yöntemiyle gölge olarak yazacak, doğruluk %99.9'a ulaştığında trafik kademeli olarak yeni sisteme aktarılacaktır.
* **Mimari Yaklaşım:** Sistem, **Domain-Driven Design (DDD)** prensipleriyle tasarlanacak, iş alanları (Ödeme, Müşteri, Finans vb.) net sınırları çizilmiş **Bounded Context**'lere ayrılacaktır.
* **Kontrollü Canlıya Alma:** Tüm yeni özellikler, **Feature Flags** arkasında geliştirilecek ve canlıya alınacaktır. Bu, özellikleri önce belirli bir müşteri grubuna veya işlem tutarına göre aktive etme ve bir sorun anında anında kapatma esnekliği sağlar.

### **7. Teknik Mimari ve Teknoloji Seçimleri**

| **Kategori** | **Seçilen Teknoloji** |
|----|----|
| Backend Dili & Framework | ⚙️ .NET 9 |
| Primary Database | 🐘 PostgreSQL 17 |
| NoSQL & Analytics | 🍃 MongoDB 7.0, ⚡ ClickHouse |
| Cache & Message Queue | ⚡ Redis Cluster 7, 🚀 Apache Kafka |
| API Gateway & Identity | 🦁 Kong Gateway, 🔑 Keycloak |
| Frontend Framework | ⚛️ React 18 + Next.js 14 |
| Orchestration & CI/CD | ☸️ Kubernetes 1.33, 🚀 GitLab CI/CD + 🐙 ArgoCD |
| Monitoring & Gözlemlenebilirlik | 📊 Instana APM, Prometheus + Grafana |
| Service Mesh & Güvenlik | 🕸️ Istio, 🔐 HashiCorp Vault |
| Dağıtık İşlem Yönetimi | ⏳ [Temporal.io](http://Temporal.io) |
| Test Otomasyonu | 🧪 xUnit, TestContainers, k6 |

### **8. Başarı Kriterleri ve KPI'lar**

| **Metrik** | **Mevcut Durum** | **Hedef** |
|----|----|----|
| **API Yanıt Süresi** | 200ms | **< 50ms** |
| **Sistem Çalışma Süresi** | %99.95 | **%99.99** |
| **Yeni Özellik Geliştirme Süresi** | 6 ay | **4 hafta** |
| **Müşteri Onboarding Süresi** | 3 gün | **< 1 gün** |
| **Business Error Rate** | %2 | **< %0.01** |
| **Code Coverage** | - | **> %90** |
| **NPS** | 50 | **> 85** |

### **9. Karar ve Sonraki Adımlar**

Bu projenin başarısı için en kritik faktör, üst yönetimin tam desteği ve hızlı karar alma mekanizmasıdır.

**Talep Edilen Kararlar:**


1. Proje V2'nin bu dokümanda belirtilen kapsam, yol haritası ve hedeflerle resmi olarak başlatılmasının onaylanması.
2. Proje için **67.896.000 TL**'lik toplam bütçenin onaylanması.

**Onayınızı Müteakip Atılacak İlk Adımlar (İlk 2 Hafta):**


1. V2 Çekirdek Ekibi'nde yer alacak 9 kilit ismin resmi olarak atanması/işe alım sürecinin başlatılması.
2. Varsa dış kaynak için sözleşme sürecinin başlatılması.
3. Proje V2 Yönlendirme Komitesi'nin kurulması ve ilk kickoff toplantısının planlanması.


---

### **10. Proje Otonomisi ve Stratejik Uyum Modeli**

Bu proje, geleneksel takip ve mikro yönetim mekanizmalarından uzak, **sonuç odaklı bir otonomi modeliyle** yönetilecektir. Temel felsefemiz, yetenekli bir ekibe net bir hedef vermek ve bu hedefe ulaşmaları için onlara tam yetki ve alan tanımaktır. Başarının ölçütü, görev listeleri değil, döngü sonlarında sunulan **çalışan yazılımdır.**

### **10.1. Hedef Belirleme ve Döngüler (Shape Up Felsefesi)**

Proje, **5 haftalık geliştirme ("Bet")** ve **1 haftalık değerlendirme/planlama ("Cool-down")** döngülerinden oluşur.

* **Hedef Belirleme Toplantısı ("Betting Table"):** Her döngüden önce Proje Sahibi, Teknik Lider ve kilit paydaşlar, bir sonraki 5 hafta içinde iş değeri en yüksek ve başarılabilir olan **tek bir anlamlı hedefe** karar verir.
  * *Örnek Hedef: "Sanal POS üzerinden ilk canlı test işlemini, yeni altyapıda baştan sona başarıyla geçirmek."*
* **Tam Otonomi:** Hedef belirlendikten sonra, 5 hafta boyunca V2 ekibi bu hedefe nasıl ulaşacağına dair tüm teknik ve operasyonel kararları kendisi alır. Döngü başladıktan sonra dışarıdan müdahale ve yeni görev eklemesi yapılmaz. Ekip, bir görev listesini bitirmeye değil, **bir hedefi başarmaya** odaklanır.

### **10.2. Şeffaflık ve Hesap Verebilirlik: "Demo Günü"**

Hesap verebilirlik, raporlar veya ilerleme çubukları üzerinden değil, **somut ve çalışan çıktılarla** sağlanacaktır.

* **Aylık Demo Günü:** Her 5 haftalık döngünün sonunda, tüm şirket paydaşlarının davet edildiği bir "Demo Günü" düzenlenir.
  * Bu etkinliğin tek gündemi, V2 ekibinin 5 hafta boyunca üzerinde çalıştığı hedefi **çalışan yazılım üzerinden canlı olarak sunmasıdır.**
  * Slaytlar, vaatler veya tamamlanma yüzdeleri yoktur; sadece **gerçek sonuçlar ve kanıtlar** vardır.
  * Bu sunum, projenin en önemli ve tek ilerleme raporudur. Projenin gidişatı, her ay herkes tarafından gözle görülür ve sorgulanabilir hale gelir.

### **10.3. Stratejik Yönlendirme**

Projenin uzun vadeli hedeflerle uyumlu kalması, bürokratik kontrol mekanizmaları yerine stratejik diyaloglarla sağlanacaktır.

* **Stratejik Değerlendirme:** Her çeyrekte bir, Proje Sahibi ve Üst Yönetim, tamamlanan Demo'lar ve projenin genel gidişatını gözden geçirir. Bu toplantının amacı, projenin iş hedefleriyle hizalı kalıp kalmadığını teyit etmek ve önümüzdeki çeyreğin ana stratejik yönünü belirlemektir.
* **Kapsam Yönetimi:** Projenin kapsamı, "Hedef Belirleme Toplantıları"nda organik olarak yönetilir. Bir özellik veya fikir yeterince önemliyse, bir sonraki döngünün ana hedefi olarak seçilir. Değilse, önem kazanana kadar bekler. Bu yöntem, "scope creep" sorununu doğal olarak engeller.

Bu model, bürokrasiyi en aza indirerek, ekibin motivasyonunu ve sahiplenme duygusunu maksimize eder. Başarı, tamamlanan görev sayılarıyla değil, **her ay düzenli olarak teslim edilen ve kanıtlanan iş değeriyle** ölçülür.