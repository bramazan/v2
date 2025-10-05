# Teknoloji ve Mimari Standartları

**Güncelleyen:** Roo (AI Architect)  
**Güncelleme Tarihi:** 5 Ekim 2025  
**Amaç:** Ödeal V2 için mimari ilkeler, teknoloji tercihleri ve çapraz kesit standartlarını tek kaynakta tanımlamak

---

## 1. Mimari Vizyon

1. **DDD Odaklı Tasarım:** Her bounded context kendi alan modeli, dil ve veri saklama stratejisiyle bağımsızdır. Context sınırları [`common`](common/), [`payment`](payment/), [`invoice`](invoice/), [`service-banking`](service-banking/) kod tabanları referans alınarak belirlenmiştir.
2. **API-First Yaklaşımı:** Servisler OpenAPI/AsyncAPI ile tasarlanır, istemci kütüphaneleri otomatik üretilir, dökümantasyon CI pipeline’ının bir çıktısıdır.
3. **Asenkron Öncelik:** Senkron çağrılar kritik olmayan durumlarda kaçınılır; Kafka tabanlı olay akışı, Temporal ile koordine edilen saga/koreografi desenleri temel iletişim modelidir.
4. **You Build It, You Run It:** Geliştiriciler prodüksiyon sorumluluğunu paylaşır; runbook, alarm, dashboard üretimi geliştirme sürecinin parçasıdır.
5. **Automation & GitOps:** Altyapı IaC ile yönetilir; ArgoCD tabanlı GitOps süreçleri tek dağıtım mekanizmasıdır.
6. **Security by Design:** Güvenlik gereksinimleri (PCI-DSS, KVKK) kod, konfigürasyon ve süreçlere entegre edilir; “later harden” yaklaşımı kabul edilmez.

---

## 2. Bileşen Haritası

| Katman | Alt Bileşen | Açıklama | Temel Teknolojiler |
| ------ | ------------ | -------- | ------------------- |
| **Platform** | K8s platformu, GitOps (ArgoCD), Observability (Prometheus, Grafana, Tempo), Registry (Harbor), Secrets (Vault) | Tüm servislerin üzerinde koştuğu çekirdek | Kubernetes, Kustomize, ArgoCD, Vault, OpenSearch, Seq |
| **Uygulama** | Domain servisleri (Payment, Settlement, E-Invoice, Customer vb.), API Gateway, Workflow motoru | İş kurallarını ve süreçleri yöneten servis katmanı | .NET 9, Go 1.23, Spring Boot 3, Temporal, MediatR |
| **Veri** | PostgreSQL/CloudNativePG, Redis, MongoDB, ClickHouse (analitik), Kafka, Schema Registry | Transactional ve analitik veri altyapısı | PostgreSQL 17, Redis, Kafka (Strimzi), Debezium, Airflow |
| **Deneyim** | Portallar (Back-office, Self-service), BFF katmanı, mobil uygulama | İş, müşteri ve operasyon arayüzleri | React, React Native, Next.js, GraphQL, Tailwind |
| **Çapraz Kesit** | Feature flag, authentication, policy enforcement, audit, notification | Tüm katmanlar tarafından paylaşılan servisler | Unleash, Keycloak, OPA, Audit.NET, Svix, Meilisearch |

---

## 3. Servis Alanları (Domain’ler)

Her domainin ayrıntılı takvimi ve scope’u [`v2/18-ay-uygulama-stratejisi.md`](v2/18-ay-uygulama-stratejisi.md) üzerinden yönetilir. Bu doküman, domain başına mimari odakları özetler.

- **Altyapı & Platform:** Konfigürasyon yönetimi, logging/monitoring, scheduler, messaging, API gateway. Amacı, diğer domainlerin bağımlılıksız geliştirilebilmesi.
- **Müşteri & Onboarding:** KYC, fraud, kimlik doğrulama, döküman yönetimi, aktivasyon workflow’ları. Güvenlik ve regülasyon uyumu öncelikli.
- **Satış & CRM:** Lead, teklif, kampanya yönetimi; raporlama için analitik pipeline’ları besler.
- **Ürün & Fiyatlama:** Ürün katalogları, kural yönetimi, abonelik, feature flag orkestrasyonu.
- **Ödeme & POS:** Payment router, sanal/fiziki POS servisleri, taksit-limit yönetimi, HSM/tokenization.
- **Finans & Settlement:** Ledger, komisyon, banka entegrasyonu, regülasyon raporlaması.
- **Uyum & Vergi:** BTRANS, mutabakat, vergi hesaplama servisleri.
- **E-Fatura & Doküman:** E-fatura süreçleri, sepet yönetimi, üPonte entegrasyonu.
- **Müşteri Deneyimi:** Ticketing, knowledge base, raporlama ve real-time analitik servisleri.
- **BaaS & Ürün Genişletme:** Kart yönetimi, kredi servisleri, açık bankacılık, loyalty.

---

## 4. Teknoloji Yığını ve Karar Matrisi

| Kategori | Seçim | Gerekçe | Not |
| -------- | ----- | ------- | --- |
| **Backend** | .NET 9 (C#) ağırlıklı, Java/Spring Boot (mevcut değeri yüksek servisler), Go (stream/ETL) | Performans, güçlü ekosistem, mevcut uzmanlık | Yeni kritik servisler .NET 9, mevcut değerli Java kodları port edilir. |
| **Veri Tabanı** | PostgreSQL 17 (CloudNativePG), Redis, MongoDB, ClickHouse (analitik) | ACID, esneklik, analitik performansı | Analitik geçişi Timescale → ClickHouse, transaction data PostgreSQL. |
| **Mesajlaşma** | Kafka (Strimzi operatörü), RabbitMQ (geçiş süreci) | Streaming ve kompanzasyon gereksinimleri | RabbitMQ mevcut entegrasyonlar için transitional. |
| **Workflow** | Temporal.io | Saga yönetimi, retry/tazminat mekanizmaları | Formance ledger ile entegre çalışır. |
| **API Gateway** | Kong | Layer 7 routing, mTLS, rate limiting | Istio/servis mesh yalnızca ihtiyaç doğduğunda. |
| **Kimlik & Güvenlik** | Keycloak, Vault, OPA, HSM | Self-host, PCI uyumu, policy enforcement | Keycloak realm standardı, OPA ile yetkilendirme politikaları. |
| **Feature Flag** | Unleash | Progressive rollout, canary, kill-switch | Feature freeze/flag stratejisi timeline’da kritik. |
| **Infrastructure Services** | Formance (ledger), Svix (webhook), Meilisearch (search), Metabase (BI), Airflow (pipeline), Retool (internal tools) | Build vs buy analizi sonucu zaman tasarrufu | Kurulum sırası `18-ay` stratejisindeki fazlara göre planlanır. |
| **Gözlemlenebilirlik** | Prometheus, Grafana, Tempo/Jaeger, OpenSearch, Seq, Instana | Metric/log/trace üçlüsü + APM | Runbook ve SLO/SLA hedefleri post-mortem standartları destekler. |
| **CI/CD** | GitLab/GitHub Actions, ArgoCD, Harbor, Trivy, SonarQube | Otomatik test, güvenlik taraması, imaj imzalama | GitOps zorunlu; manuel dağıtım yasak. |

**Kararların kaydı:** Tüm önemli seçimler ADR formatında (`docs/adr/`) tutulur ve Merge Request incelemesi ile onaylanır.

---

## 5. Çapraz Kesit Standartları

### 5.1 Güvenlik
- Veri sınıflandırma ve maskeleme politikaları [`v2/odeal-v2-gercekcilik-analizi.md`](v2/odeal-v2-gercekcilik-analizi.md) “Uyum” bölümüne bağlıdır.
- Secrets hiçbir ortamda düz metin tutulamaz; Vault ve sealed secrets zorunludur.
- PCI-DSS gereksinimleri: HSM kullanımı, tokenization, audit log (Audit.NET) entegrasyonu, ağ segmentasyonu.

### 5.2 Gözlemlenebilirlik
- Her servis `/health` endpoint ve liveness/readiness probe’larına sahip olmalıdır.
- SLO hedefleri (P50 <50ms, P95 <100ms) izlenir; ihlal durumları post-mortem tetikler.
- Log korelasyonu için her çağrı Correlation-ID taşır (gateway’de zorunlu injection).

### 5.3 DevOps & Dağıtım
- Git branching modeli: Trunk-based, küçük feature branch + kısa ömür.
- Pipeline aşamaları: lint → unit → contract → integration → security → performance snapshot → image → deploy.
- Dağıtım stratejileri: Canary + blue/green; rollback 60 saniyeyi geçemez.

### 5.4 Kalite
- Test kapsamı hedefi: core servislerde %85+, kritik akışlarda contract test zorunlu.
- TestContainers kullanımı ile dış bağımlılıklar izolasyonlu test edilir.
- Gerektiğinde Feature flag + shadow traffic ile gerçek dünyada test.

---

## 6. Veri ve Migration Stratejileri

1. **Strangler Fig Pattern:** Kong üzerinden routing, shadow write, reconcile, canary → full cutover. Detaylı zamanlamalar [`v2/18-ay-uygulama-stratejisi.md`](v2/18-ay-uygulama-stratejisi.md) cycle planına göre yapılır.
2. **CDC ve Veri Senkronizasyonu:** Debezium + Kafka ile legacy’den V2’ye sürekli veri akışı; ETL servisleri Go ile modülerdir.
3. **Dual-Write Süreci:** Minimum 4 hafta; nightly reconciliation job’ları, sapma %0.1 eşiğini aşamaz.
4. **Veri Yönetimi:** PostgreSQL partitioning, Redis TTL yönetimi, ClickHouse rollup tabloları. KVKK retention script’leri otomatik çalışır.
5. **Backup & Restore:** Point-in-time recovery, test restore tatbikatı 6 ayda bir.

---

## 7. Geliştirme Metodolojisi

- **DDD & Event Storming:** Her domain için cycle başlangıcında event storming workshop’u. Ubiquitous Language wiki’de versiyonlanır.
- **ADR Süreci:** Mimari kararlar MR üzerinden tartışılır; onaylı ADR olmadan büyük değişiklik merge edilmez.
- **Kod İncelemesi:** En az iki onay, checklist: performans, güvenlik, logging, feature flag, observability.
- **Teknik Borç Ritmi:** Her 3 sprintte bir “tech-debt sprint”; backlog etiketi ve sonuç raporu zorunlu.
- **Dokümantasyon:** OpenAPI/AsyncAPI, README, runbook ve post-mortem çıktıları güncel tutulur.

---

## 8. Dağıtım ve Operasyon

1. **Çevre Matrisi:** Dev → QA → Shadow → Canary → Production; her ortamın konfigürasyonu Kustomize overlay ile yönetilir.
2. **Runbook & Post-Mortem:** Incident planlaması ve öğrenme süreci [`v2/post-mortem-standardi.md`](v2/post-mortem-standardi.md) ile uyumlu yürütülür.
3. **Release Kapıları:** Feature flag kontrol listesi, güvenlik taraması, performans snapshot ve SLA simülasyonu, release öncesi zorunludur.
4. **Operasyon Raporlaması:** Haftalık dashboard ve yönetim güncellemeleri [`v2/18-ay-uygulama-stratejisi.md`](v2/18-ay-uygulama-stratejisi.md) ritmiyle senkronize.

---

## 9. Referans Dokümanlar

- Zaman planı ve milestone’lar: [`v2/18-ay-uygulama-stratejisi.md`](v2/18-ay-uygulama-stratejisi.md)
- Risk, varsayım, kaynak analizi ve bütçe: [`v2/odeal-v2-gercekcilik-analizi.md`](v2/odeal-v2-gercekcilik-analizi.md)
- Kurumsal standartlar ve süreçler: [`v2/post-mortem-standardi.md`](v2/post-mortem-standardi.md)
- Çatı indeks ve yönetişim: [`v2/v2-standartlar-ve-yol-haritasi.md`](v2/v2-standartlar-ve-yol-haritasi.md)

Bu doküman yalnızca mimari ve teknoloji standartlarını kapsar; takvim, risk ve operasyon detayları ilgili referanslarda yönetilir.