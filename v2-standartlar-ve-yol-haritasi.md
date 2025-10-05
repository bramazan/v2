# Ödeal V2 Standartlar ve Yol Haritası

## 1. Stratejik Plan Özeti
Kaynaklar: [`v2/18-ay-uygulama-stratejisi.md`](v2/18-ay-uygulama-stratejisi.md), [`v2/odeal-v2-gercekcilik-analizi.md`](v2/odeal-v2-gercekcilik-analizi.md)

### 1.1 18 Aylık Faz Planı
- **Faz 0 – Hazırlık (Ay 0-1):** Ürün mimarisi uyumu, veri envanteri, başarı metriklerinin tanımı ve çalışma anlaşmasının doğrulanması.
- **Faz 1 – Çekirdek Ürün & Altyapı (Ay 1-6):** Temel müşteri akışlarının MVP’si, faturalama ve ödeme altyapısının entegrasyonu, güvenlik kontrolleri ve pilot müşteri lansmanı.
- **Faz 2 – Büyüme ve Otomasyon (Ay 6-12):** Ölçeklenebilirlik optimizasyonu, otomasyon akışları, gelir modeli deneyleri ve satış-pazarlama senkronizasyonu.
- **Faz 3 – Kurumsal Yayılım ve Stabilizasyon (Ay 12-18):** Kurumsal müşterilere yönelik özellikler, iş ortaklıkları, operasyonel dayanıklılık ve sürdürülebilir büyüme planı.

### 1.2 Varsayımlar, Riskler ve Bağımlılıklar
- **Varsayımlar:** Tek platform stratejisinin gelir artışı sağlayacağı, paydaş ekiplerin eş zamanlı koordinasyon göstereceği, teknoloji ekibinin MVP takvimine uyacağı.
- **Dış Bağımlılıklar:** Regülasyon danışmanlığı ve entegrasyon sağlayıcıları, üçüncü parti fatura/ödeme servislerinin SLA performansı, kanal ortaklarının satış pipeline katkısı.
- **Riskler:** MVP gecikmeleri, regülasyon değişikliklerine uyum zorlukları, ekip kapasite limitleri, agresif pazar rekabeti ve farklılaşma güçlüğü.
- **Önerilen Aksiyonlar:** Sıkı sprint planlaması ve erken müşteri geri bildirimi, hibrit regülasyon takibi (iç hukuk + dış danışman), kapasiteye göre faz bazlı işe alım ve outsourcing, niş segmentlere odaklanan farklılaştırıcı özellikler.

### 1.3 Güçlü Yönler ve Boşluklar
- **Güçlü Yönler:** Faz bazlı net takvim, müşteri deneyimi ve otomasyona yatırım, operasyonel dayanıklılık ve uyum odağı.
- **Fırsatlar:** Kurumsal iş ortaklığı stratejilerinin detaylandırılmasıyla yeni gelir hatları, otomasyon ve veri odaklı karar mekanizmalarıyla çapraz satış fırsatları, hızlı iterasyon kültürüyle rekabet avantajı.
- **Kritik Boşluklar:** Varsayımları destekleyecek ölçülebilir KPI’ların eksikliği, dış bağımlılıkların sözleşme/SLA planlarının netleşmemiş olması, regülasyon uyum maliyetlerinin bütçeye entegrasyon eksikliği.

## 2. Post-Mortem Standardı Geliştirmeleri
Kaynak: [`v2/post-mortem-standardi.md`](v2/post-mortem-standardi.md)

### 2.1 Korunacak Güçlü Yönler
- Açık amaç ve kapsam tanımı; post-mortemlerin neden ve hangi durumlarda yürütüldüğünü netleştirmesi.
- Kök neden analizi ile aksiyon planını ilişkilendiren yapı; yüzeysel hatalardan ziyade sistemik öğrenmeyi hedeflemesi.
- Aksiyonların teslim tarihi ve sorumlularla takip edilmesi; öğrenilen derslerin hayata geçmesini garantilemesi.
- Multidisipliner katılım sayesinde ortak sahiplik ve kurumsal hafızanın güçlenmesi.

### 2.2 Yeni ve Detaylandırılan Bölümler
- **Özet Sonuç Kartı**
  - *Amaç:* Kilit bulguları hızla paylaşarak liderlik ve paydaş iletişimini kolaylaştırmak.
  - *Kapsam:* Tetikleyici olay tanımı, etki özeti, kök neden mesajı, kritik aksiyon listesi.
  - *Standart Maddeler:* Olay kısa özeti, müşteri/iş etkisi metrikleri, en kritik üç aksiyon ve hedef tarihler, iletişim sahipleri.
- **Olay Etki Analizi**
  - *Amaç:* Etkilenme kapsamını ölçmek ve önceliklendirmeyi veriyle desteklemek.
  - *Kapsam:* Finansal, operasyonel, müşteri deneyimi metrikleri; süre ve SLA ihlalleri.
  - *Standart Maddeler:* Etki gösterge tablosu, SLA/OLA sapmaları, etkilenen müşteri segmentleri, toplam maliyet analizi.
- **Zaman Çizelgesi ve Tespitler**
  - *Amaç:* Olayın tetiklenmesinden çözümüne kadar kritik anları görünür kılmak.
  - *Kapsam:* Tetikleyici sinyaller, ilk tespit, müdahale adımları, iletişim kararları.
  - *Standart Maddeler:* UTC ve yerel saatlerle zaman çizelgesi, tespit kanalı, iletişim karar kayıtları.
- **Öğrenilen Dersler ve Uygulama Planı**
  - *Amaç:* Öğrenilen dersleri kurumsal hafızaya aktarmak ve kalıcı değişiklikleri sağlamak.
  - *Kapsam:* Süreç, teknoloji ve organizasyonel öğrenmeler; eğitim veya dokümantasyon ihtiyaçları.
  - *Standart Maddeler:* Öğrenme maddesi başlığı, etkilenecek süreç/ekip, bilgi tabanı güncelleme gereksinimi, takip ölçüm planı.
- **İyileştirme İzleme ve Denetim**
  - *Amaç:* Aksiyonların tamamlandığını ve etkisini doğrulamak.
  - *Kapsam:* Aksiyon doğrulama, KPI iyileşme ölçümü, kapanış onayı.
  - *Standart Maddeler:* Aksiyon kapatma koşulu, doğrulama sorumlusu, izleme periyodu (30-60-90 gün), kapanış onay formatı.

### 2.3 Post-Mortem Süreci Yaşam Döngüsü
- **Tetikleyiciler:** P0/P1 olaylar, 4 saatten uzun kesintiler, SLA ihlaliyle sonuçlanan kritik hatalar, regülasyon/compliance riski, C-seviye veya kritik müşteri şikayetleri.
- **Zamanlama:** Olay kapanışından 24 saat içinde başlangıç brifingi, üç iş günü içinde taslak rapor, beş iş günü içinde oturum ve aksiyon kararı, 30 gün içinde takip güncellemesi.
- **Sorumluluklar:** Incident Owner (mühendislik) zaman çizelgesi ve kök neden; ürün sorumlusu müşteri etkisi ve önceliklendirme; operasyon/yönetim temsilcisi iletişim ve süreç aksiyonları; post-mortem koordinatörü (SRE/PMO) sürecin yürütülmesi ve dokümantasyon.
- **Çıktılar:** Standart post-mortem raporu ve özet kartı, aksiyon backlog kayıtları, paydaş iletişim notları, 30-60 günlük takip raporları.

### 2.4 Destekleyici Operasyonel Standartlar
- **Incident Response Standardı:** Olay sırasındaki roller, iletişim protokolleri ve on-call sorumluluklarını tanımlar.
- **Root Cause Review Standardı:** Kök neden analiz yöntemlerini ve veri toplama süreçlerini çerçeveler.
- **Release Retrospective Standardı:** Yayın sonrası kalite, regresyon ve müşteri geri bildirimlerinin düzenli incelenmesini sağlar.
- **Problem Management Standardı:** Tekrarlayan sistemik problemleri backlog’da yönetmek ve önleyici aksiyonları izlemek için çatı oluşturur.
- **Knowledge Management Standardı:** Öğrenilen derslerin bilgi tabanına işlenmesini ve eğitim/dokümantasyon akışını güvence altına alır.
- **Communication & Stakeholder Update Standardı:** Kriz ve post-mortem iletişimlerinde sorumluluk, format ve sıklığı tanımlar.

## 3. Teknoloji ve Mimari Yol Haritası
Referans Kod Dizinleri: [`invoice/api-odeal`](invoice/api-odeal), [`invoice/invoice`](invoice/invoice), [`payment/payment-gateway`](payment/payment-gateway), [`service-banking/card-manager`](service-banking/card-manager), [`invoice/hermes`](invoice/hermes), [`devops/kubernetes`](devops/kubernetes)

### 3.1 Mevcut Teknoloji Yığını Özeti
- **Java Ekosistemi:** Spring Boot servisleri ödeme, faturalama ve raporlama akışlarını yönetiyor; Actuator ve Micrometer kullanımı gözlemlendi.
- **.NET Ekosistemi:** Kart yönetimi ve bankacılık servisleri katmanlı mimariyle yapılandırılmış, DDD sınırları Domain/Application/Infrastructure ayrımlarıyla korunuyor.
- **Go Servisleri:** E-Fatura ve dosya işleme senaryolarında modüler yapılar, scheduler benzeri bileşenlerle destekleniyor.
- **Ödeme Altyapısı:** RabbitMQ, REST ve batch süreçleri içeren heterojen entegrasyon katmanı; banka ve sanal POS bağlantıları için şablon ihtiyacı belirgin.
- **DevOps Platformu:** Kubernetes + Kustomize overlay yapısı, DNS yönetimi ve Nerodata gibi güvenlik bileşenleriyle desteklenmiş.
- **Gözlemlenebilirlik:** Logback GELF, merkezi metrik toplama ve çevresel YAML konfigürasyonları mevcut fakat standartlaştırmaya ihtiyaç var.

### 3.2 V2 İçin Teknoloji İnisiyatifleri
- **Altyapı ve Platform:** GitOps (ArgoCD) ile Kustomize manifest konsolidasyonu, Harbor tabanlı container registry, imaj imzalama ve Trivy taramaları.
- **Servis Mimari:** Domain bazlı modülerleştirme, Temporal.io ile ödeme/settlement workflow orkestrasyonu, banka connector kütüphanesi standardizasyonu.
- **Veri ve Analitik:** PostgreSQL/Redis operatörleriyle operasyonel veri yönetimi, TimescaleDB → ClickHouse geçişli analitik katman, Kafka + Schema Registry standardizasyonu.
- **Entegrasyon:** OpenAPI sözleşme yönetimi ve SDK üretimi, RabbitMQ queue isimlendirme standartları, Svix tabanlı webhook yönetimi.
- **Güvenlik:** Keycloak realm standardizasyonu, HashiCorp Vault ile gizli yönetimi, PCI-DSS için tokenizasyon katmanı ve pipeline’a gömülü SAST/DAST.
- **Gözlemlenebilirlik:** OpenSearch/Seq ve Grafana-Tempo yığınları, servis başına SLO tanımları, Prometheus alarm katalogları ve runbook’lar.
- **Uyum:** KVKK/PCI audit trail çözümleri, veri yaşam döngüsü yönetimi, Airflow tabanlı regülatif raporlama pipeline’ları.

### 3.3 Faz Bazlı Yol Haritası
| Faz | Dönem | Öncelikli Hedefler | Kritik Teknoloji Kararları |
| --- | --- | --- | --- |
| Faz 0 | Ay 1-3 | Kubernetes/GitOps hazırlığı, merkezi logging | ArgoCD, Harbor, [`devops/kubernetes`](devops/kubernetes) overlay standardizasyonu |
| Faz 1 | Ay 4-6 | API gateway, kimlik yönetimi, feature flag | Kong tekilleştirme, Keycloak, Unleash/LaunchDarkly değerlendirmesi |
| Faz 2 | Ay 7-9 | Domain servis migrasyonu | .NET/Java kod portföyünün şablonlanması, bankacılık connector’leri |
| Faz 3 | Ay 10-12 | Ödeme ve settlement çekirdeği | Temporal kurulumu, Formance ledger, dual-write göç planı |
| Faz 4 | Ay 13-15 | E-Fatura, POS, risk servisleri | Go servis modernizasyonu, Nerodata entegrasyonu |
| Faz 5 | Ay 16-18 | Performans sertifikasyonu, legacy kapatma | Chaos testleri, blue/green rollout, raporlama/doküm kapanışı |

### 3.4 Görselleştirilmiş Zaman Çizelgesi
```mermaid
gantt
    dateFormat  YYYY-MM
    title Ödeal V2 Teknoloji Yol Haritası
    section Platform
    Faz 0: Altyapı Hazırlığı       :2025-10, 2026-01
    Faz 1: Platform Olgunlaştırma  :2026-01, 2026-04
    section Domain Servisleri
    Faz 2: Temel Domain Servisleri :2026-03, 2026-07
    Faz 3: Ödeme Servisleri        :2026-06, 2026-10
    section Tamamlama ve Stabilizasyon
    Faz 4: Genişleme ve Uyum       :2026-09, 2026-12
    Faz 5: Stabilizasyon ve Launch :2026-11, 2027-03
```

## 4. Yönetim ve Operasyon Pratikleri

### 4.1 Teknik Borç Yönetimi
- Her üç sprintte bir teknik borç odaklı sprint planlayarak backlog etiketleriyle görünürlük sağlayın.
- Mimari karar kayıtları (ADR) için [`docs`](docs) altında sürüm kontrollü depo oluşturun ve onay kapıları tanımlayın.

### 4.2 Kalite Kapıları
- CI/CD pipeline’larında birim, contract ve entegrasyon testlerinin zorunlu tutulması; kod kapsamı eşiklerinin kırmızı/yeşil statüyle izlenmesi.
- Güvenlik taramaları (SAST/DAST, dependency, container) başarısız olduğunda üretim dağıtımını bloklayan politika.
- Stage ortamlarında canary ve feature flag kontrolleri tamamlanmadan production dağıtımının engellenmesi.

### 4.3 Veri Yönetişimi
- Kritik veri kümeleri için data steward ataması, veri sözlüğü ve sınıflandırma dökümanlarının yayınlanması.
- KVKK uyumu için veri maskeleme ve retention politikalarının veritabanı seviyesinde enforce edilmesi.
- Analitik erişimlerinde RBAC ve audit log zorunluluğu; Metabase/BI araçlarının kimlik yönetimiyle entegre edilmesi.

### 4.4 Yetenek ve Organizasyon
- Domain uzman rotasyonları ile legacy ekiplerden V2 ekiplerine bilgi transferini çiftli planlarla güvence altına alın.
- Platform ekibini DevOps, güvenlik ve developer enablement uzmanlarıyla güçlendirin; şablon repo ve CLI araçları sağlayın.
- Haftalık yönetim güncellemeleri, aylık innovation day ve kilometre taşlarında retrospektif/ödüllendirme ritüellerini kurumsallaştırın.