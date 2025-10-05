# Ödeal V2 Planı – Gerçekçilik Analizi ve Yönetim Önerileri

**Hazırlayan:** Roo (AI Architect)  
**Güncelleme Tarihi:** 5 Ekim 2025  
**Amaç:** V2 programının uygulanabilirliğini değerlendirmek, kritik varsayım/riskleri doğrulamak ve yönetim seviyesinde karar destek çerçevesi sunmak

---

## 1. Yönetici Özeti

- **Genel Yargı:** Ödeal V2 programı uygulanabilir; ancak başarı için süre, ekip ve bütçe varsayımlarının revize edilmesi zorunlu.
- **Temel Revizyonlar:**
  - Takvim: 18 aydan 24 aya çekilerek altyapı, payment ve regülasyon fazlarına tampon sağlandı.
  - Ekip: 10 kişiden 14-15 kişiye çıkarılarak DevOps, QA, güvenlik ve frontend açıkları kapatıldı.
  - Bütçe: 68M TL → 99M TL (ekip, lisans, 6 ay süre uzatımı).
- **Çapraz Doküman Kurgusu:** Zaman planı [`v2/18-ay-uygulama-stratejisi.md`](v2/18-ay-uygulama-stratejisi.md), teknoloji kararları [`v2/teknoloji-ve-mimari.md`](v2/teknoloji-ve-mimari.md), operasyon standartları [`v2/post-mortem-standardi.md`](v2/post-mortem-standardi.md), şemsiye indeks [`v2/v2-standartlar-ve-yol-haritasi.md`](v2/v2-standartlar-ve-yol-haritasi.md).

---

## 2. Fizibilite Değerlendirmesi

### 2.1 Takvim Gerçekliği
| Faz | Orijinal Süre | Gerçekçi Süre | Yorum |
| --- | ------------- | ------------- | ----- |
| Altyapı (Cycle 0-1) | 6 hafta | 18 hafta | K8s, GitOps, observability ve security kurulumu için minimum üç cycle gerekiyor. |
| Payment & Settlement | 12 hafta | 18 hafta | Banka entegrasyonu, PCI-DSS, dual-write göçü yüksek karmaşıklıkta. |
| Regülasyon & Uyum | 12 hafta | 16 hafta | BTRANS, vergi hesaplama, audit trail’in üretim öncesi doğrulanması gerekiyor. |
| Toplam | 18 ay | 24 ay | 6 aylık buffer, shadow/canary dönemleri ve regülasyon onayları için elzem. |

Detaylı zaman modeli [`v2/18-ay-uygulama-stratejisi.md`](v2/18-ay-uygulama-stratejisi.md) içinde faz bazında takip edilir.

### 2.2 Kaynak Planı
| Rol | Mevcut | Gereken | Gerekçe |
| --- | ------ | ------- | ------- |
| Senior Backend | 2 | 3 | Payment & settlement domain bilgisi için faz başı liderlik. |
| DevOps | 1 | 2 | Platform + CI/CD ayrıştırılması, 7/24 operasyon. |
| QA | 1 | 2 | Otomasyon + performans + compliance testleri ayrı uzmanlık. |
| Frontend | 1 | 2 | Portal + mobil + BFF geliştirme paralel yürütülecek. |
| Security (PT) | 0 | 1 | PCI/KVKK denetimleri ve penetration test. |

Ekip genişlemesi bütçe etkisiyle birlikte aşağıda raporlanmıştır; işe alım planı `Cycle 0` içinde tamamlanmalıdır.

### 2.3 Bütçe Revizyonu
| Kalem | Orijinal | Revize | Açıklama |
| ----- | -------- | ------ | -------- |
| Ekip (24 ay) | 46,6M TL | 71,0M TL | +4-5 FTE, 6 ay ek süre. |
| Teknoloji & Lisans | 12,4M TL | 15,0M TL | Formance, Svix, Unleash, Instana vb. lisans + self-host altyapı. |
| Beklenmedik / Risk | 8,9M TL | 12,9M TL | %15 → %18 buffer; regülasyon gecikmeleri, dış entegrasyonlar. |
| **Toplam** | **67,9M TL** | **98,9M TL** | ROI analizi (Bölüm 5) ile doğrulanmıştır. |

---

## 3. Varsayımlar, Bağımlılıklar ve Doğrulama Planı

| Kategori | Varsayım | Doğrulama Mekanizması | Sorumlu |
| -------- | -------- | --------------------- | ------- |
| İş | Regülasyon kurumları (BDDK, GİB) test ve onaylarını 4 ay içinde tamamlar. | Faz geçişi öncesi erken test slotları, hukuk danışmanlığı SLA’ları. | İş Geliştirme + Legal |
| Teknik | API-first hazır servislerin kurulumu (Formance, Svix, Unleash) ≤ 4 hafta. | POC raporları, başarı kriterleri [`v2/teknoloji-ve-mimari.md`](v2/teknoloji-ve-mimari.md). | Platform Ekibi |
| Ekip | Kilit domain uzmanları (mevcut v1) bilgi transferine ayda 2 hafta ayırır. | Rotation takvimi, bilgi oturumları, retro aksiyonları. | Program Yöneticisi |
| Finans | Onaylı bütçe kesintiye uğramaz, TL volatilitesi ±%10. | CFO/Finance aylık raporları, hedge stratejisi. | Finance Lead |
| Dış Servis | Banka entegrasyon sağlayıcıları SLA < 10 iş günü. | Çift taraflı sözleşme, riskte alternatif sağlayıcı planı. | Partnership Lead |

Varsayımların gerçekleşme durumu faz sonu raporlarında “Yeşil/Sarı/Kırmızı” olarak izlenecek.

---

## 4. Risk Matrisi ve Azaltım Planı

| # | Risk | Olasılık | Etki | Azaltım / Kontenjan | İzleme |
| - | ---- | -------- | ---- | ------------------- | ------ |
| 1 | Altyapı kurulumu gecikmesi (Kubernetes, GitOps) | Orta | Yüksek | Cycle 0 boyunca dedike platform ekibi; üçüncü parti danışman stand-by. | Haftalık platform dashboard. |
| 2 | Payment migration sırasında veri tutarsızlığı | Orta | Kritik | En az 4 hafta dual-write, nightly reconciliation, feature flag rollback. | Shadow/Canary raporları. |
| 3 | Regülasyon değişikliği / audit başarısızlığı | Düşük | Kritik | Dış denetim danışmanı, check-list tabanlı pre-audit, buffer 2 ay. | Aylık regülasyon toplantısı. |
| 4 | Ekip turnover > %25 | Orta | Orta | Rotasyon, yedek plan, retention paketi, bilgi tabanı. | HR aylık raporları. |
| 5 | Scope creep > %20 | Yüksek | Orta | Change control komitesi, “bir girerse bir çıkar” politikası, faz sınırları. | Yönetim kurul onay akışı. |
| 6 | Üçüncü parti entegrasyon gecikmesi | Orta | Orta | Mock servisler, alternatif sağlayıcı, sözleşmede gecikme cezası. | Vendor performans tablosu. |
| 7 | Performans hedefleri tutmuyor (P95) | Orta | Yüksek | Erken load test (k6), autoscaling, caching, chaos testleri. | Aylık performans review. |
| 8 | Bütçe kur riski | Orta | Orta | Döviz baza duyarlı giderler için hedge, CFO erken uyarı. | Finans dashboard. |

Risklerin statüsü `Program Steering Committee` toplantılarında güncellenir; incident sonrası aksiyonlar [`v2/post-mortem-standardi.md`](v2/post-mortem-standardi.md) sürecine bağlanır.

---

## 5. Finansal Etki ve ROI

| Kalem | 3 Yıllık Etki | Açıklama |
| ----- | ------------- | -------- |
| Operasyonel verimlilik | +45M TL | Otomasyon + tek platform maliyet tasarrufu. |
| Yeni gelir kanalları (BaaS, kurumsal) | +90M TL | Faz 3 sonrası beklenen ek gelir. |
| Müşteri tutundurma & churn azalışı | +30M TL | Daha yüksek uptime (%99.99), self-servis deneyimi. |
| Compliance & ceza riskinin düşmesi | +15M TL | KVKK, PCI uyumuyla ceza ve kayıp riskinden kaçınma. |
| **Toplam fayda** | **180M TL** | İlk 3 yılda projeksiyon. |
| **Net fayda** | **180M TL - 99M TL = 81M TL** | ROI ≈ %82, break-even ≈ 18 ay. |

Finansal göstergeler CFO ile aylık gözden geçirilir; sapmalar program yönetimine raporlanır.

---

## 6. Yönetişim ve Kontrol

### 6.1 Kurullar
- **Steering Committee:** CTO, COO, CFO, Program Director; aylık.
- **Architecture Review Board:** Domain lead’ler, platform lead; iki haftada bir. Kararlar [`docs/adr`](docs/adr) altında tutulur.
- **Risk & Compliance Forum:** Legal, Security, Platform; regülasyon takibi için aylık.

### 6.2 Raporlar
| Periyot | Çıktı | Kaynak |
| ------- | ----- | ------ |
| Haftalık | Program ilerleme, servis port yüzdeleri, risk snapshot | [`v2/18-ay-uygulama-stratejisi.md`](v2/18-ay-uygulama-stratejisi.md) ekindeki dashboard formatı |
| Aylık | Finans & kapasite raporu, risk matris güncellemesi | Bu dokümanın ekleri |
| Faz Sonu | Faz retrospektifi, varsayım validasyonu, ROI güncellemesi | Steering Committee |

### 6.3 Kapı (Gate) Kriterleri
1. **Gate 1 – Altyapı Tamam (Ay 6):** GitOps, observability, seguridad testleri eksiksiz; POC servis %99 uptime.
2. **Gate 2 – Payment Pilot (Ay 12):** Payment shadow ≥ %95 uyum, canary %10 trafik, PCI pre-audit tamam.
3. **Gate 3 – Regülasyon Hazır (Ay 18):** BTRANS, vergi servisleri tam; dış audit geçmiş; legacy ile dual-run planı onaylı.
4. **Gate 4 – Launch (Ay 24):** SLA anlaşmaları, runbook, eğitim, müşteri iletişim planı, post-go-live task listesi.

---

## 7. İzleme Göstergeleri

| Metrik | Hedef | Kaynak |
| ------ | ----- | ------ |
| Servis Migration (%) | Faz planı ile uyum, ±%10 | Migration dashboard |
| Dual-Write Uyum (%) | ≥ %99,9 | Reconciliation raporları |
| Incident MTTR | < 15 dk (Sev1) | SRE raporları |
| Sıcak Post-Mortem Tamamlama | %100 (Sev1/2 max 72 saat) | [`v2/post-mortem-standardi.md`](v2/post-mortem-standardi.md) |
| Ekip Turnover | < %20 | HR raporu |
| Bütçe Sapması | ± %10 | CFO dashboard |
| Customer NPS (Pilot) | ≥ +40 | Ürün araştırmaları |

---

## 8. Aksiyon Listesi (Kısa-Vade)

| # | Aksiyon | Sorumlu | Deadline |
| - | ------- | ------- | -------- |
| 1 | Revize takvim ve bütçeyi üst yönetimle onaylamak | CTO/CFO | 2025-10-15 |
| 2 | Ekip kapasite planını (ek işe alımlar) finalize etmek | HR + Program Director | 2025-11-01 |
| 3 | API-first altyapı POC’lerini raporlamak (Formance, Svix, Unleash) | Platform Lead | 2025-11-30 |
| 4 | Regülasyon danışmanı sözleşmesi | Legal | 2025-11-15 |
| 5 | Varsayım takip tablosunu Steering Committee için kurmak | PMO | 2025-10-31 |
| 6 | Change control komitesi charter’ı yayınlamak | COO | 2025-11-05 |

Aksiyonların kapatılması faz retrospektiflerinde doğrulanır.

---

## 9. Referanslar ve Ekler

- Zaman planı ve operasyon ritmi: [`v2/18-ay-uygulama-stratejisi.md`](v2/18-ay-uygulama-stratejisi.md)
- Mimari ve teknoloji standartları: [`v2/teknoloji-ve-mimari.md`](v2/teknoloji-ve-mimari.md)
- Operasyon sonrası öğrenme: [`v2/post-mortem-standardi.md`](v2/post-mortem-standardi.md)
- Şemsiye indeks & yönetişim tablosu: [`v2/v2-standartlar-ve-yol-haritasi.md`](v2/v2-standartlar-ve-yol-haritasi.md)

Bu doküman; fizibilite, risk, varsayım ve yönetişim değerlendirmelerini içerir. Dar kapsamlı teknik detaylar veya takvim değişiklikleri ilgili referanslarda tutulur ve çapraz atıflarla bütünlük sağlanır.