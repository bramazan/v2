# Post-Mortem Standardı ve Süreçleri

**Hazırlayan:** Roo (AI Architect)  
**Tarih:** 4 Ocak 2025  
**Amaç:** Blameless post-mortem kültürü oluşturmak ve sürekli öğrenme sağlamak

---

## 🎯 Post-Mortem Felsefesi

> **"Hatalar öğrenme fırsatlarıdır, suçlamak değil öğrenmek için yapılır"**

### Temel Prensipler

1. **Blameless (Suçlamasız):** Kişilere değil, sistemlere odaklan
2. **Action-Oriented:** Somut aksiyonlar çıkar
3. **Shared Learning:** Tüm ekiple paylaş
4. **Continuous:** Her kritik olaydan sonra yap
5. **Psychological Safety:** Hata paylaşımını teşvik et

---

## 📋 Post-Mortem Tetikleyicileri

### ✅ Mutlaka Post-Mortem Yapılması Gereken Durumlar

```
SEVERITY 1 (Critical):
├── Production downtime (>5 dakika)
├── Data loss veya corruption
├── Security breach
├── Payment processing failure (>%1 error rate)
├── Financial impact (>10K TL zarar)
└── Regulatory compliance ihlali

SEVERITY 2 (High):
├── Performance degradation (>%50 düşüş)
├── Feature deployment rollback
├── Customer-facing bug (>100 kullanıcı etkilendi)
├── Integration failure (3. parti servisler)
└── Scheduled maintenance overrun (>2 saat)

SEVERITY 3 (Medium - Opsiyonel):
├── Minor bugs (production'da)
├── Near misses (potansiyel felaket)
├── Process failures
└── Monitoring gaps keşfedildi
```

---

## 🕐 Post-Mortem Timeline

### İdeal Süreç

```
INCIDENT SONRASI:
├── 0-2 saat: Incident resolution (önce çöz!)
├── 2-24 saat: İlk notlar (timeline oluştur)
├── 24-48 saat: Draft post-mortem (facilitator yazar)
├── 48-72 saat: Post-mortem meeting (ekiple review)
├── 72 saat-1 hafta: Final document + action items
└── 2 hafta-1 ay: Action items tracking

ÖNEMLİ: 72 saat içinde toplantı yap (hafıza tazeyken)
```

---

## 📝 Post-Mortem Doküman Template

### 1. Özet Bilgiler

```markdown
# Post-Mortem: [INCIDENT BAŞLIĞI]

**Tarih:** [Incident tarihi]
**Süre:** [Başlangıç - Bitiş]
**Severity:** [1/2/3]
**Etkilenen Sistem:** [Servis/Component adı]
**Etki:** [Kullanıcı/İşlem sayısı, finansal etki]
**Facilitator:** [Post-mortem meeting lideri]
**Katılımcılar:** [İsimlerin listesi]
**Doküman Tarihi:** [Post-mortem yazıldığı tarih]
**Status:** [Draft / Final / Action Items Complete]
```

### 2. Executive Summary (2-3 paragraf)

```markdown
## Özet

[Teknik olmayan kısa açıklama]
[Ne oldu, ne kadar sürdü, etkisi neydi]
[Root cause (kök neden) neydi]
[Alınan ana aksiyonlar]
```

**Örnek:**
```
4 Ocak 2025 tarihinde saat 14:30'da Payment servisi 23 dakika 
boyunca kullanılamaz hale geldi. Bu süre zarfında 1,247 ödeme 
işlemi başarısız oldu, tahmini 450K TL işlem hacmi etkilendi.

Root cause, PostgreSQL connection pool'un max limit'e ulaşması 
ve yeni connection'ların timeout olmasıydı. Monitoring alertleri 
connection pool metriğini izlemediği için erken tespit edilemedi.

Immediate fix: Connection pool limit artırıldı ve servis yeniden 
başlatıldı. Permanent fix: Connection pool monitoring + auto-scaling 
kuralları eklendi.
```

### 3. Timeline (Detaylı Zaman Çizelgesi)

```markdown
## Timeline

**Tüm zamanlar Europe/Istanbul (UTC+3)**

| Zaman | Event | Kimin Yaptığı | Kaynak |
|-------|-------|---------------|--------|
| 14:28 | İlk error logları başladı | System | Seq logs |
| 14:30 | Alert: High error rate | Alerting | PagerDuty |
| 14:32 | On-call engineer acknowledge | Ali | PagerDuty |
| 14:35 | Investigation başladı | Ali | Slack #incidents |
| 14:40 | Root cause tespit edildi | Ali | PostgreSQL logs |
| 14:42 | Hotfix planı | Ali + Burak | Slack |
| 14:45 | Connection pool limit artırıldı | Burak | K8s config |
| 14:48 | Servis restart | Burak | ArgoCD |
| 14:51 | Health check OK | System | K8s probes |
| 14:53 | Traffic %100 restored | System | Kong metrics |
| 15:15 | Backlog processing complete | System | Payment logs |
| 15:30 | Monitoring gaps belirlendi | Team | Post-incident call |
```

### 4. Root Cause Analysis (5 Whys)

```markdown
## Root Cause Analysis

### 5 Whys Metodu:

1. **Neden payment servisi çöktü?**
   → PostgreSQL connection pool doldu

2. **Neden connection pool doldu?**
   → Traffic spike oldu (normal'in 3x'i) ama pool scale etmedi

3. **Neden pool scale etmedi?**
   → Statik konfigürasyon vardı, auto-scaling yoktu

4. **Neden auto-scaling yoktu?**
   → Initial setup'ta eklenmemişti, backlog'da düşük priority'ydi

5. **Neden düşük priority'ydi?**
   → Connection pool monitoring olmadığı için risk görünür değildi

### Root Cause:
**Yetersiz capacity planning + monitoring gap**

### Contributing Factors:
- Traffic spike beklenmedik (marketing campaign)
- Connection pool metrics monitör edilmiyordu
- Load testing senaryoları spike'ları kapsamıyordu
- Runbook'ta connection pool troubleshooting yoktu
```

### 5. Impact Assessment (Etki Analizi)

```markdown
## Impact

### Kullanıcı Etkisi:
- **Etkilenen işlem:** 1,247 payment attempt
- **Başarısız işlem:** 1,247 (100%)
- **Etkilenen merchant:** 342 farklı merchant
- **Kullanıcı şikayeti:** 23 support ticket
- **Müşteri kaybı:** 0 (henüz tespit edilmedi)

### İş Etkisi:
- **Gelir kaybı:** ~4,500 TL (commission loss)
- **İşlem hacmi kaybı:** ~450,000 TL
- **SLA ihlali:** Evet (99.9% uptime hedefi)
- **Reputational damage:** Orta (sosyal medyada paylaşım)

### Operasyonel Etki:
- **On-call effort:** 2 kişi x 1.5 saat = 3 saat
- **Support effort:** 4 kişi x 2 saat = 8 saat
- **Engineering effort:** 3 kişi x 4 saat = 12 saat
- **Toplam:** 23 saat

### Teknik Borç:
- Monitoring gap (connection pool)
- Load testing scenarios incomplete
- Runbook eksik
```

### 6. What Went Well

```markdown
## What Went Well ✅

1. **Hızlı Tespit:** Alert 2 dakika içinde geldi
2. **Hızlı Response:** On-call engineer 2 dakikada acknowledge etti
3. **Doğru Diagnosis:** Root cause 10 dakikada bulundu
4. **Etkili İletişim:** Slack #incidents channel kullanıldı
5. **Hızlı Fix:** 18 dakikada servis restore edildi
6. **Zero Data Loss:** Tüm failed transactions retry edildi
7. **Transparent Communication:** Customer'lara proaktif bilgi verildi
```

### 7. What Went Wrong

```markdown
## What Went Wrong ❌

1. **Monitoring Gap:** Connection pool metrics yoktu
2. **Load Testing Gap:** Traffic spike senaryoları test edilmemişti
3. **Capacity Planning:** Auto-scaling configured değildi
4. **Alert Fatigue:** Önceki warning'ler ignore edilmişti
5. **Runbook Gap:** Connection pool troubleshooting dokümante değildi
6. **Communication Delay:** Management 15 dakika sonra bilgilendirildi
7. **Marketing Coordination:** Traffic spike campaign koordine edilmemişti
```

### 8. Action Items

```markdown
## Action Items

### Immediate (0-24 saat) - Hotfixes

| # | Action | Owner | Deadline | Status |
|---|--------|-------|----------|--------|
| 1 | Connection pool limit 2x artır | Burak | 4 Ocak 18:00 | ✅ Done |
| 2 | Connection pool metrics ekle | Ali | 4 Ocak 20:00 | ✅ Done |
| 3 | Alert rule oluştur (>80% pool) | Ahmet | 5 Ocak 10:00 | ✅ Done |
| 4 | Incident communication ekibe ilet | Tech Lead | 5 Ocak 09:00 | ✅ Done |

### Short-term (1-2 hafta) - Permanent Fixes

| # | Action | Owner | Deadline | Status |
|---|--------|-------|----------|--------|
| 5 | Connection pool auto-scaling impl | Burak | 15 Ocak | 🟡 In Progress |
| 6 | Load test scenarios update (spike) | QA Team | 18 Ocak | ⬜ Not Started |
| 7 | Runbook: Connection troubleshooting | Ali | 12 Ocak | ⬜ Not Started |
| 8 | PostgreSQL capacity planning doc | DevOps | 20 Ocak | ⬜ Not Started |

### Long-term (1-3 ay) - Process Improvements

| # | Action | Owner | Deadline | Status |
|---|--------|-------|----------|--------|
| 9 | Marketing-Engineering coordination | Product | 1 Şubat | ⬜ Not Started |
| 10 | Comprehensive monitoring review | SRE | 15 Şubat | ⬜ Not Started |
| 11 | Capacity planning automation | Platform | 1 Mart | ⬜ Not Started |
| 12 | Chaos engineering tests (spike) | QA | 15 Mart | ⬜ Not Started |
```

### 9. Lessons Learned

```markdown
## Lessons Learned

### Technical Lessons:
1. **Monitoring is not optional:** Her critical resource monitör edilmeli
2. **Static config is risky:** Dynamic scaling şart
3. **Load testing reality gap:** Real-world scenarios test edilmeli
4. **Alerts need context:** Warning'leri ignore etme

### Process Lessons:
1. **Cross-team communication:** Marketing ile koordinasyon kritik
2. **Runbooks are lifesavers:** Incident sırasında dokümantasyon hayat kurtarır
3. **Post-incident review works:** Bu post-mortem sürecin değeri kanıtlandı
4. **Blameless culture:** Ali blame edilmedi, sistem iyileştirildi

### Team Lessons:
1. **On-call preparedness:** Ali incident'ı harika handle etti
2. **Collaboration:** Team Slack'te hızlı koordine oldu
3. **Psychological safety:** Herkes açıkça konuştu (meeting'de)
```

### 10. Appendix (Ekler)

```markdown
## Appendix

### A. Logs ve Screenshots
- [Link: PostgreSQL error logs](...)
- [Link: Grafana dashboard screenshot](...)
- [Link: PagerDuty alert](...)

### B. Related Incidents
- [Post-mortem #42: Redis connection pool (2024-11-15)](...)
- [Post-mortem #38: Database deadlock (2024-10-20)](...)

### C. Metrics
- [Grafana Dashboard: Payment Service Health](...)
- [Datadog APM: Transaction traces](...)

### D. Communication
- [Slack #incidents thread](...)
- [Customer communication email template](...)
- [Status page update](...)

### E. Technical Details
```sql
-- PostgreSQL connection pool config
max_connections = 100  -- Before
max_connections = 200  -- After

-- Application config
spring:
  datasource:
    hikari:
      maximum-pool-size: 50  -- Before
      maximum-pool-size: 100 -- After
```

### F. References
- [PostgreSQL Connection Pooling Best Practices](...)
- [Incident Response Runbook](...)
- [On-call Playbook](...)
```

---

## 🎪 Post-Mortem Meeting Formatı

### Toplantı Öncesi (Facilitator)

```
1-2 gün önce:
☐ Draft doküman hazırla (timeline, impact, 5 whys)
☐ Katılımcıları belirle ve davet et
☐ Pre-read dokümanı paylaş (en az 24 saat önce)
☐ Meeting room/Zoom link ayarla
☐ Whiteboard/Miro board hazırla

Katılımcılar:
├── Incident'a müdahale edenler (required)
├── On-call engineer (required)
├── Technical lead (required)
├── İlgili team members (optional)
├── Product/Management (optional, severity'e göre)
└── Customer support (etkilendiyse)

Süre: 60-90 dakika
```

### Meeting Ajandası (90 dakika)

```
00:00-00:05 | Açılış (Facilitator)
            ├── Blameless culture reminder
            ├── Meeting hedefi: Öğrenmek ve iyileştirmek
            └── Psychological safety vurgusu

00:05-00:15 | Timeline Review (On-call engineer)
            ├── Olayı adım adım anlat
            ├── Katılımcılar timeline'ı tamamlar/düzeltir
            └── Soru-cevap

00:15-00:30 | Root Cause Analysis (Tüm ekip)
            ├── 5 Whys exercise (whiteboard'da)
            ├── Contributing factors tartışması
            └── Consensus on root cause

00:30-00:45 | What Went Well / What Went Wrong (Tüm ekip)
            ├── Post-it notes (herkes katkıda bulunur)
            ├── Grupla ve tema belirle
            └── Prioritize

00:45-01:10 | Action Items (Tüm ekip)
            ├── Brainstorm: Ne yapılabilir?
            ├── Immediate, short-term, long-term ayır
            ├── Owner atama
            ├── Deadline belirleme
            └── Priority sıralaması

01:10-01:25 | Lessons Learned (Tüm ekip)
            ├── Bu incident'tan ne öğrendik?
            ├── Diğer takımlara ne öğretebiliriz?
            └── Benzer incident'ları nasıl önleriz?

01:25-01:30 | Kapanış (Facilitator)
            ├── Action items summary
            ├── Next steps
            ├── Teşekkür (ekibe)
            └── Final doküman timeline
```

### Facilitator Rolü

```
YAPILACAKLAR:
✅ Neutral kalın (blame yok!)
✅ Herkesin konuşmasını sağlayın
✅ Time-box'lara uyun
✅ Productive tartışma yönlendirin
✅ Action items'lara odaklanın
✅ Not alın (veya dedicated not tutucu)

YAPILMAYACAKLAR:
❌ Suçlamayın
❌ Defensive olmayın
❌ Teknik detaylara çok dalınayın (doküman için saklayın)
❌ Offtopic tartışmalara izin vermeyin
❌ "Bu senin hatan" demeyin
❌ "Daha önce uyarmıştım" demeyin
```

---

## 📊 Post-Mortem Metrikleri ve KPI'lar

### Tracking Edilmesi Gerekenler

```
Post-Mortem Sağlığı:
├── Completion rate: %100 (tüm Sev1/2'ler için)
├── Timeliness: <72 saat (incident'tan meeting'e)
├── Action item completion: >%80
├── Follow-up rate: 2 hafta sonra status check

Incident Trend'leri:
├── MTTR (Mean Time To Resolve): ↓ azalmalı
├── MTBF (Mean Time Between Failures): ↑ artmalı
├── Repeat incidents: ↓ azalmalı (aynı root cause)
├── Incident severity distribution: Sev1 ↓, Sev3 →

Öğrenme Göstergeleri:
├── Shared learnings: Her post-mortem paylaşılıyor mu?
├── Process improvements: Çıkan aksiyonlar implement ediliyor mu?
├── Cross-team awareness: Diğer ekipler okuyor mu?
├── Knowledge base update: Wiki'ye ekleniyor mu?
```

### Quarterly Review

```
Her 3 ayda:
1. Tüm post-mortem'leri review et
2. Recurring tema'ları belirle
3. Systemic issue'ları tespit et
4. Organization-wide improvement'lar çıkar
5. Executive summary hazırla (yönetime)
```

---

## 🎓 Post-Mortem Kültürü Oluşturma

### İlk 3 Ay (Kültür İnşası)

```
Ay 1: Foundation
☐ Post-mortem template oluştur
☐ Facilitator training (2 kişi)
☐ İlk post-mortem yap (küçük bir incident'la)
☐ Blameless culture workshop (tüm ekip)
☐ Post-mortem repository oluştur (Confluence/Notion)

Ay 2: Practice
☐ Her incident için post-mortem yap (consistent)
☐ Facilitator rotation başlat
☐ Post-mortem reading time (Cuma öğleden sonra 30 dk)
☐ "Best post-mortem" ödülü

Ay 3: Scale
☐ Diğer ekiplerle paylaş
☐ Monthly post-mortem digest newsletter
☐ Post-mortem database/searchable archive
☐ Metrics tracking başlat
```

### Psikolojik Güvenlik

```
Teşvik Edilmesi Gerekenler:
✅ "I made a mistake" demek
✅ "I don't know" demek
✅ Soru sormak
✅ Early warning vermek (küçük sorunları rapor et)
✅ Deneme ve hata

Cezalandırılmaması Gerekenler:
❌ Hatalar (kasıt yoksa)
❌ Erken uyarılar
❌ Soru sormak
❌ "Bilmiyorum" demek

Ödüllendirilmesi Gerekenler:
🏆 Post-mortem yazanlar
🏆 Action item'ları tamamlayanlar
🏆 Hataları paylaşanlar
🏆 Process improvement'lar önerenler
```

---

## 📚 Post-Mortem Örnekleri

### Örnek 1: Database Migration Failure

```markdown
# Post-Mortem: Settlement Database Migration Failure

**Tarih:** 15 Kasım 2024
**Süre:** 22:00 - 23:45 (1 saat 45 dakika)
**Severity:** 1
**Etki:** 2,341 settlement işlemi gecikti (0 data loss)

## Root Cause
Migration script'te timezone conversion hatası. UTC ile 
Europe/Istanbul arasında 3 saatlik fark, settlement 
calculation'larını bozdu.

## Key Actions
1. ✅ Immediate: Rollback to previous version
2. ✅ Fix: Timezone-aware migration script
3. ✅ Prevention: Migration review checklist oluşturuldu
4. ✅ Testing: Timezone test cases eklendi

## Lesson
"Always test migrations with timezone-sensitive data"
```

### Örnek 2: Third-Party API Rate Limit

```markdown
# Post-Mortem: Banka API Rate Limit Exceeded

**Tarih:** 3 Aralık 2024
**Süre:** 14:15 - 14:35 (20 dakika)
**Severity:** 2
**Etki:** 156 payment işlemi başarısız

## Root Cause
Banka API rate limit (100 req/min) bilinmiyordu. Traffic 
spike sırasında limit aşıldı, API 429 döndü, retry logic 
exponential backoff yapmadı → cascade failure.

## Key Actions
1. ✅ Immediate: Rate limiter (client-side) eklendi
2. ✅ Short-term: Retry with exponential backoff
3. ✅ Long-term: All 3rd party API limits dokümante edildi
4. ✅ Monitoring: Rate limit metriği eklendi

## Lesson
"Know your dependencies' limits before you need them"
```

---

## 🛠️ Tooling ve Automation

### Önerilen Araçlar

```yaml
Post-Mortem Dokümantasyon:
  Primary: Confluence / Notion
  Alternative: Google Docs, GitHub Wiki
  
Template Management:
  Tool: Confluence template / Cookiecutter
  
Timeline Oluşturma:
  Tool: Timeline.js, Miro, Lucidchart
  
Action Item Tracking:
  Tool: Jira, Linear, GitHub Issues
  Integration: Slack reminders
  
Post-Mortem Database:
  Tool: Searchable wiki / Elasticsearch
  Tags: Service, root cause, severity
  
Metrics Dashboard:
  Tool: Grafana
  Metrics: MTTR, MTBF, post-mortem completion rate
```

### Automation Fırsatları

```python
# Post-mortem reminder bot (Slack)
@app.event("incident_resolved")
def remind_post_mortem(event):
    severity = event["severity"]
    if severity in ["1", "2"]:
        # 24 saat sonra reminder
        schedule_message(
            channel="#incidents",
            delay=86400,
            text=f"⏰ Post-mortem zamanı! Incident #{event['id']} "
                 f"için 48 saat içinde meeting planlayın."
        )

# Action item reminder
@app.command("/check_action_items")
def check_actions():
    overdue = get_overdue_action_items()
    for item in overdue:
        notify_owner(
            owner=item.owner,
            message=f"🚨 Action item gecikti: {item.title}"
        )
```

---

## 📋 Checklist'ler

### Post-Mortem Facilitator Checklist

```
PRE-MEETING:
☐ Draft doküman hazırlandı (timeline, impact, 5 whys)
☐ Katılımcılar belirlendi ve davet edildi
☐ Pre-read material 24 saat önce paylaşıldı
☐ Meeting room/Zoom reserved
☐ Whiteboard/collaborative tool hazır
☐ Blameless culture reminder hazır

DURING MEETING:
☐ Blameless culture vurgusu yapıldı (açılış)
☐ Herkes konuşma fırsatı buldu
☐ Timeline doğrulandı (consensus)
☐ Root cause belirlendi (5 whys)
☐ What went well/wrong listelendi
☐ Action items oluşturuldu (owner + deadline)
☐ Lessons learned dokümante edildi
☐ Meeting notları alındı

POST-MEETING:
☐ Final doküman 48 saat içinde yayınlandı
☐ Action items Jira/Linear'a eklendi
☐ Ekiple paylaşıldı (#incidents, #engineering)
☐ Related team'lere bildirildi
☐ Knowledge base update edildi
☐ 2 hafta sonra action item review planlandı
```

### Action Item Owner Checklist

```
☐ Action item'ı anladım (net mi?)
☐ Deadline realistic mi?
☐ Resources var mı? (yardım gerekiyor mu?)
☐ Priority net mi?
☐ Progress Jira'da track ediliyor
☐ Block varsa hemen escalate ettim
☐ Complete olunca dokümanı update ettim
☐ Learning'leri paylaştım
```

---

## 🎯 Başarı Kriterleri

### İyi Bir Post-Mortem'in Özellikleri

```
✅ Blameless: Kişi değil sistem odaklı
✅ Timely: 72 saat içinde meeting yapıldı
✅ Thorough: Detaylı timeline + root cause
✅ Actionable: Somut action items
✅ Educational: Lessons learned net
✅ Shared: Ekiple ve organization'la paylaşıldı
✅ Followed-up: Action items track edildi
✅ Documented: Template kullanılarak dokümante edildi
```

### Kötü Post-Mortem İşaretleri

```
❌ Blaming: "X'in hatası"
❌ Delayed: Incident'tan 2 hafta sonra meeting
❌ Vague: "Daha dikkatli olacağız" gibi generic action'lar
❌ Incomplete: Root cause belirsiz
❌ Ignored: Action items takip edilmedi
❌ Hidden: Sadece involved team'le paylaşıldı
❌ Rushed: 15 dakikalık meeting
```

---

## 💡 Pro Tips

### 1. Blameless ≠ Accountability Yok

```
Blameless culture'da:
✅ İnsanlar hata yapabilir (human error normal)
✅ Sistemler hatalara resilient olmalı
✅ Hatalar öğrenme fırsatıdır

Ancak:
⚠️ Kasıtlı zarar (malicious intent) farklı
⚠️ Repeated carelessness (dikkat eksikliği) coaching gerektirir
⚠️ Process violations ciddi (örn: production'da test)

Balance: "What happened?" değil "Why did system allow it?"
```

### 2. Near Miss'leri De Dokümante Edin

```
Near miss: Potansiyel felaket, ama gerçekleşmedi

Örnek:
"Database backup failed ama restore'a ihtiyaç olmadı"
→ Post-mortem YAP! Yoksa gerçek incident'ta hazırlıksız olursunuz

Near miss post-mortem:
- Daha kısa olabilir (30 dk meeting)
- Severity 3
- Ama action items aynı şekilde takip edilmeli
```

### 3. "Operational Excellence" Metrics

```
Hedef:
├── MTTR (Mean Time To Resolve): <15 dakika (Sev1)
├── Post-mortem completion: %100 (Sev1/2)
├── Action item completion: >%90
├── Repeat incidents: <10% (same root cause)

Track edin, celebrate edin, improve edin
```

### 4. Post-Mortem Library

```
Searchable archive oluşturun:
├── Service bazlı index (payment, settlement, etc.)
├── Root cause bazlı (database, network, config, etc.)
├── Severity bazlı
└── Timeline bazlı

Faydası:
- Yeni team member onboarding
- Benzer incident'larda hızlı reference
- Pattern detection (recurring issues)
```

---

## 📖 Referanslar ve Kaynaklar

### Önerilen Okumalar

1. **"The Field Guide to Understanding Human Error"** - Sidney Dekker
2. **"Site Reliability Engineering"** - Google (Chapter 15: Postmortem Culture)
3. **Atlassian Incident Management Handbook**
4. **PagerDuty Incident Response Guide**

### Template'ler ve Örnekler

- [Google SRE Post-Mortem Template](https://sre.google/sre-book/postmortem-culture/)
- [Atlassian Incident Post-Mortem](https://www.atlassian.com/incident-management/postmortem)
- [GitLab Incident Review Template](https://about.gitlab.com/handbook/engineering/infrastructure/incident-management/)

---

**Son Söz:**

> "Post-mortem'ler zaman kaybı değil, yatırımdır. Bugün öğrendiğiniz her ders, yarın önleyeceğiniz bir incident'tır. Blameless kültür, psychological safety yaratır ve sürekli iyileşmeyi mümkün kılar."

**Hazırlayan:** AI Architect (Roo)  
**Güncelleme:** Sürekli (feedback'e göre)  
**Sahip:** Tüm engineering team