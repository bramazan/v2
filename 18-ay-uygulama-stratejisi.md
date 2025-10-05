# 18 Aylık V2 Uygulama Stratejisi

**Güncelleyen:** Roo (AI Architect)  
**Güncelleme Tarihi:** 5 Ekim 2025  
**Amaç:** Ödeal V2 programının fazlara ayrılmış yol haritasını ve operasyon ritmini tek kaynakta tutmak

---

## 1. Stratejik Çerçeve

- **Hedef Tarih:** 2027-03-01 itibarıyla v1 emekliye ayrılmış, v2 üretimde %100 yük taşıyor.
- **Yönetim İlkesi:** Faz bazlı teslimat, görünür kilometre taşları, her faz için net “done” tanımı.
- **Bağımlılıklar:** Teknik borç ve risk yönetimi ayrı dokümanlarda izlenir; teknoloji kararları [`v2/teknoloji-ve-mimari.md`](v2/teknoloji-ve-mimari.md), fizibilite ve kaynak değerlendirmesi [`v2/odeal-v2-gercekcilik-analizi.md`](v2/odeal-v2-gercekcilik-analizi.md) üzerinden takip edilir.

---

## 2. Faz Planı ve Kilometre Taşları

| Faz | Dönem (Ay) | Odak | Faz Çıkışı | Yönetim Mesajı |
| --- | ---------- | ---- | ---------- | -------------- |
| **Faz 0 – Hazırlık** | 0-1 | Altyapı ön hazırlığı, veri envanteri, başarı metrikleri | Çalışma anlaşması, kapsam doğrulama, kritik bağımlılıklar | “V2 launch için temel prensipler ve KPI’lar net” |
| **Faz 1 – Çekirdek Ürün & Altyapı** | 1-6 | MVP müşteri akışları, faturalama & ödeme altyapısı, güvenlik | Pilot müşteri yayını, teknik borç listesi, ilk geri bildirim raporu | “İlk canlı müşteri hikayesi ve platform temeli hazır” |
| **Faz 2 – Büyüme & Otomasyon** | 6-12 | Ölçeklenebilirlik, otomasyon, gelir modeli deneyleri, satış-pazarlama hizası | Otomatik onboarding, gelir KPI raporu, segmentasyon araçları | “Ölçeklenebilir büyüme mekanikleri aktif” |
| **Faz 3 – Kurumsal Yayılım & Stabilizasyon** | 12-18 | Kurumsal özellik seti, iş ortaklıkları, operasyonel dayanıklılık | Kurumsal satış sözleşmeleri, SLA uyum raporu, sürdürülebilir büyüme planı | “Kurumsal müşteriyle production launch’a hazırız” |

```mermaid
timeline
    title Ödeal V2 18 Aylık Yol Haritası
    0-1    : Faz 0 – Hazırlık
    1-6    : Faz 1 – Çekirdek Ürün & Altyapı
    6-12   : Faz 2 – Büyüme ve Otomasyon
    12-18  : Faz 3 – Kurumsal Yayılım & Stabilizasyon
```

---

## 3. Çeyreklik Kilometre Taşları

| Çeyrek | Yönetim Mesajı | Demo / Görsel Vaka | Ölçülebilir Sonuç |
| ------ | -------------- | ------------------ | ----------------- |
| **Q1 (Ay 1-3)** | “Altyapı hazır” | Grafana dashboard + 1 servis POC | Platform temel bileşenleri devrede, pilot servis canlı |
| **Q2 (Ay 4-6)** | “İlk pilot başarıyla ilerliyor” | 2 kritik + 3 kolay servis canlı | %20 servis port, ilk pilot müşteri memnuniyeti |
| **Q3 (Ay 7-9)** | “Ödeme çekirdeği shadow-canary modunda” | Sanal POS trafik %10 V2’de | Payment akışı canary’da, shadow veri %95+ uyumlu |
| **Q4 (Ay 10-12)** | “Hedefin ötesinde servis portu” | 30 servis V2’de | Teknoloji borcu listelenmiş, gelir artış sinyalleri |
| **Q5 (Ay 13-15)** | “%80 migration tamamlandı” | Settlement & e-fatura V2’de | Kurumsal müşteri pilotları kapalı beta |
| **Q6 (Ay 16-18)** | “Production launch” | End-to-end demo | Onaylı SLA, legacy kapatma protokolü hazır |

---

## 4. Döngü (Cycle) Yapısı

Her cycle 6 haftadır; Faz içindeki cycle içerikleri ilgili domain dokümanlarında detaylandırılır. Aşağıda fazlara göre cycle özetleri verilmiştir.

### Faz 0 – Hazırlık Cycle’ları
- **Cycle 0.1:** Platform prensipleri, veri ve metrik envanteri, başarı kriterlerinin onayı
- **Cycle 0.2:** Risk & bağımlılık kabul, “done” tanımlarının finalize edilmesi

### Faz 1 – Çekirdek Ürün & Altyapı Cycle’ları
- **Cycle 1.1:** Konfigürasyon, logging, messaging, API gateway altyapıları
- **Cycle 1.2:** Güvenlik temel servisi, audit & traceability, ilk POC servis
- **Cycle 1.3:** MVP müşteri akışı, faturalama temel entegrasyonu, pilot müşteri yayını

### Faz 2 – Büyüme & Otomasyon Cycle’ları
- **Cycle 2.1:** Otomasyon akışları (onboarding, gelir takibi)
- **Cycle 2.2:** Gelir modeli deneyleri, segmentasyon, satış-pazarlama senkronizasyonu
- **Cycle 2.3:** Ölçeklenebilirlik optimizasyonu, shadow → canary geçişleri

### Faz 3 – Kurumsal Yayılım & Stabilizasyon Cycle’ları
- **Cycle 3.1:** Kurumsal müşteri özellik seti, iş ortaklığı entegrasyonları
- **Cycle 3.2:** Operasyonel dayanıklılık testleri, SLA uyum çalışmaları
- **Cycle 3.3:** Stabilizasyon, legacy kapatma hazırlıkları, launch checklist

> **Not:** Cycle içerikleri yalnızca takvimsel harita sağlar; teknoloji kararları ve ekip yükümlülükleri [`v2/teknoloji-ve-mimari.md`](v2/teknoloji-ve-mimari.md) ile bağlanır.

---

## 5. Operasyon Ritmi

### Haftalık Ritüeller
- **Pazartesi:** Sprint/iteration planlama, yönetim durumu, risk gözden geçirme
- **Salı-Perşembe:** Geliştirme, eş zamanlı “N+1 cycle” hazırlığı (%30 → %50 gizli hazırlık), günlük standup
- **Cuma:** Kod inceleme, demo hazırlığı, iki haftada bir retro, ayda bir innovation day

### Çevrim Sonu Checklist
1. Cycle hedefleri tamamlandı mı? (OKR’ler)
2. Shadow/Canary sonuçları kayıt altına alındı mı?
3. Risk, bağımlılık, assumption güncellemeleri paylaşıldı mı? (Kaynak: [`v2/odeal-v2-gercekcilik-analizi.md`](v2/odeal-v2-gercekcilik-analizi.md))
4. Teknoloji kararları ADR olarak yazıldı mı? (Kaynak: [`v2/teknoloji-ve-mimari.md`](v2/teknoloji-ve-mimari.md))
5. Post-mortem tetikleyicisi oluştuysa süreç başlatıldı mı? (Kaynak: [`v2/post-mortem-standardi.md`](v2/post-mortem-standardi.md))

---

## 6. Yönetim Göstergeleri

- **Servis Port İlerlemesi:** Faz planına göre tamamlanan/planlanan servis oranı
- **Shadow & Canary Skorları:** Veri uyum yüzdeleri, hata oranı
- **OKR Takibi:** Faz başına belirlenen 3 ana OKR (ölçülebilir)
- **Buffer Kullanımı:** Gizli sprint hazırlığı ve feature flag takvimi
- **Stakeholder Memnuniyet:** Pilot müşteri geri bildirimi, yönetim onayları

> Performans, risk ve bütçe metrikleri ayrıntılı biçimde [`v2/odeal-v2-gercekcilik-analizi.md`](v2/odeal-v2-gercekcilik-analizi.md) üzerinden raporlanır.

---

## 7. Referans Haritası

- **Teknoloji ve Mimari Standartlar:** [`v2/teknoloji-ve-mimari.md`](v2/teknoloji-ve-mimari.md)
- **Gerçekçilik Analizi, Bütçe ve Kaynaklar:** [`v2/odeal-v2-gercekcilik-analizi.md`](v2/odeal-v2-gercekcilik-analizi.md)
- **Post-Mortem ve Operasyonel Standartlar:** [`v2/post-mortem-standardi.md`](v2/post-mortem-standardi.md)
- **Genel indeks ve çatı standartları:** [`v2/v2-standartlar-ve-yol-haritasi.md`](v2/v2-standartlar-ve-yol-haritasi.md)

Bu doküman yalnızca zaman planı, faz tanımları ve operasyon ritmini içerir. Diğer konular ilgili referanslarda tutulur; yinelenen içerik elimine edilmiştir.