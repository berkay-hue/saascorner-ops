# SAAS Corner — Playbook

> Tüm aktif süreçlerin tek sayfalık durum tablosu. Telefondan ilk bakılacak yer.
> Son güncelleme: 2026-07-01

## Ortak altyapı / sabitler
- **n8n cloud:** `https://smcorner.app.n8n.cloud` (Personal)
- **Supabase projesi:** `rbwpixcqlntzdcvcnmpn` (saascorner-copilot) — Sales Copilot + Apollo tracker burada
- **Bu Mac'te Node YOK** — JS doğrulaması `jsc` (JavaScriptCore) ile yapılır
- **n8n MCP push EDEMEZ** — workflow düzeltmeleri Code-node snippet'i ya da import edilebilir JSON olarak verilir
- **Anahtarlar repo'ya YAZILMAZ** (API key'ler n8n/Supabase içinde tutulur)

---

## 1) LinkedIn Outreach Otomasyonu
**Durum:** Çalışıyor (v1.5.0 eklenti). 3 kişiye çoğaltıldı. Klonlarda açık bug var.
- Chrome MV3 eklentisi n8n kuyruğunu yoklar → LinkedIn'de connect/mesaj → sonucu geri yazar.
- **3 workflow:** "nazan linkedin" `XWnVmJ24Z4quOrnR` · "Burçak linkedin" `PONQHWlGrtw5i1fY` · "Yasin linkedin" `0XRfjKwWTxLE49VF`
- Kaynak: Google Sheet `leads` tab'ı (her kişinin kendi sheet'i)
- En güncel eklenti: `~/Desktop/saas-corner-linkedin-FIXED-v1.5.0.zip`
- Framer dashboard: "Lead Manager API" workflow (stats/add/delete webhook'ları)

**Açık görevler:**
- [ ] Klon bug'ı: Burçak/Yasin'de Stats/AddLeads/DeleteLeads node'ları hâlâ NAZAN'ın sheet'ine yazıyor — düzelt
- [ ] Webhook auth'ı gerçekten doğrulanmıyor (X-API-Key gönderiliyor ama n8n kontrol etmiyor)
- [ ] Framer "Lead Manager API" workflow'u n8n'de smoke-test edilmedi
- [ ] manifest `host_permissions: <all_urls>` çok geniş — daralt

---

## 2) Google Ads
**Durum:** İzleniyor. Dönüşüm takibi HÂLÂ bozuk (asıl iş bekliyor).
- Hesap: **215-596-5347** (berkay@saascorner.co, authuser=3)
- Aktif: Lead Gen 1 (₺120/gün, Max Conv), Lead Gen. Satış Danışmanlığı (₺50/gün, tCPA)
- Duraklatılmış (korunmalı): Campaign #1 (PMax), Web site ziyareti, B2B Lead Gen v2
- Supermetrics süresi doldu → veri çekimi **Claude in Chrome** ile

**Tekrarlayan kontrol noktaları (her hafta):**
- [ ] **Auto-apply'ı teyit et** — Google sürekli geri açıyor; 0/7 + 0/14 olmalı
- [ ] İngilizce jenerik sorgu sızıntısı — negatif liste "İngilizce Jenerik – Engelle" güncel mi
- [ ] Duraklatılan kampanyalar açılmış mı

**Asıl açık iş:**
- [ ] Gerçek dönüşüm eventi (Calendly randevu / form submit) site tarafında kurulup BİRİNCİL yapılmalı
- [ ] Sonra "Sayfa görüntüleme" ikincile çekilmeli; 30-50 gerçek dönüşümden sonra tCPA
- **Not:** "Weekly google ads check" routine'i Mac uyuyunca skip oluyor → Pzt 09:00 Chrome+eklenti bağlı olmalı

---

## 3) Meet Sunum Overlay
**Durum:** Yerel sürüm çalışıyor (kanıtlandı). Bulut ürünleşmesi sırada.
- Webcam yanında canlı slayt; **OBS'siz** Chrome eklentisi (getUserMedia hijack + canvas)
- Yerel sunucu+editör: `~/meet-overlay/` (`python3 serve.py`, port 8088)
- Eklenti: `~/meet-overlay-extension/`
- Marka: amber/altın #e3a12e

**Açık görevler (bulut ürünleşme):**
- [ ] `bridge.js` BASE sabitini bulut API'ye çevir (Supabase mevcut)
- [ ] Hesap sistemi + çok-kullanıcılı web editör (her kullanıcı kendi deck'i)
- [ ] Kart tasarımını SVG/foreignObject ile zenginleştir
- [ ] `baslat.command` (çift-tık sunucu başlatıcı) yapılmadı

---

## 4) Content Factory — Faceless Shorts
**Durum:** Pipeline çalışıyor. Format kanıtlandı. Sabit karakter seçildi.
- Kanal: YouTube **@SanalDalga** (Blotato account id 41015), hedef hızlı 100k
- **Fikir Motoru** (Aşama 1): her sabah Claude 5 fikir → Telegram `instayutupberkay_bot` — ÇALIŞIYOR
- **Yayın:** Blotato `create_post` (SADECE publish; AI kredisi sınırlı)
- **Kanıtlı format:** photorealistic absürt Veo görüntü + Türkçe 3. şahıs anlatıcı + iri altyazı
- **Ucuz format (tercih edilen):** çizgi-film absürt — Json2Video (flux-pro + Azure tr-TR + altyazı) → Blotato
- **Sabit karakter:** Kaplumbağa Kemal (turtle, big eyes, green-brown shell)
- **Müzik hattı (Suno):** @SanalDalga müzik kanalı; sunoapi.org ile günlük şarkı → kesit Shorts + full video
- KURAL: her video bir TEMA işlesin, son sahne akılda kalıcı ÖZLÜ SÖZ ile bitsin

**Önemli dosyalar (Desktop):** `cizgi-film-absurt-n8n.json`, `video-final-veo-narrator-n8n.json`, `seri-sef-pati-veo-n8n.json`, `muzik-otomasyon-n8n.json`

**Açık görevler:**
- [ ] Aşama 4: platform analytics geri beslemesi + fikir bankasıyla auto-pick
- [ ] TikTok soğuk hesap — elle ısıt + native/trend ses
- [ ] Sohbette ifşa edilen API key'leri ROTATE et (Anthropic/Json2Video/Blotato/Suno/Gemini)

---

## 5) Rakip Analizi Pro
**Durum:** v7 ile düzeltildi (token taşması + premium deck). Import bekliyor.
- n8n: webhook → ScrapingBee scrape → 3 Gemini (Vertex) → Google Slides → Gmail (~31 node)
- v7 dosyası: `~/Downloads/🚀 Rakip Analizi Pro v7 - Token Fix + Premium Sunum.json`
- Düzeltmeler: HTML temizleme + 300k char prompt guard + 32-slayt premium deck + prose-tolerant JSON parser

**Açık görevler:**
- [ ] v7 JSON'u n8n'e yeni workflow olarak import et (MCP push edemez)
- [ ] Node 15 sadece İLK rakip için deck kuruyor — çoklu rakip isteniyorsa genişlet

---

## 6) Apollo Outreach (kendi hesabımız)
**Durum:** Aktif (Mart 2026'dan beri). Pipeline takibi YOK.
- Hesap "SAAS Corner" (bilgi@saascorner.co), 11 gönderim kutusu, 3 sekans
- Bağlantı: `plugin:apollo:apollo` MCP (OAuth) — "unknown client" gelirse authenticate'i tazele
- Raporlama: `apollo_analytics_sync_report`
- **Veri tuzakları:** net_new tüm DB'yi sayar (num_contacts kullan); revenue_amount gerçek gelir değil; num_meetings_held eksik (gerçeği Chrome ile takvimden)

**Açık görevler:**
- [ ] Pipeline/deal takibi yok → dönüşüm-gelir ölçülemiyor; deal stage kurulmalı
- [ ] Interested/dönüşüm sentiment eşlemesi bozuk görünüyor — denetle

---

## 7) Apollo Tenant Dashboard (müşteri ürünü)
**Durum:** Şema + RPC + Framer component kuruldu, gerçek ingestion bekliyor.
- Çok-kiracılı: müşteriler kendi Apollo'sunu canlı izler. **Düz API key analytics VERMEZ → OAuth/webhook şart.**
- Supabase `apollo_tracker` şeması (connections/email_events/daily_stats/breakdowns/manual_channels/meeting_companies)
- Public RPC: `apollo_dashboard(p_token)` + `apollo_dashboard_people(...)`
- Framer: `~/Downloads/ApolloDashboard.tsx` · Haftalık PDF: `~/Downloads/apollo-weekly-report.html`
- Pilot token / Admin token: **repo'ya yazılmadı** (Supabase `apollo_tracker.dashboard_tokens` tablosundan al)

**Açık görevler:**
- [ ] Adım 2: n8n ingestion + upsert (gerçek event verisi — şu an örnek seed)
- [ ] Adım 3: Next.js dashboard (Supabase Auth + RLS)
- [ ] Adım 4: Apollo OAuth app + müşteri onboarding
- [ ] Gerçek LLM cevap-içerik sınıflama (YÖNLENDİRME/OLUMLU/TAKİP) — şu an sayıdan oto-türetiliyor

---

## 8) Sales Copilot (Satış Analizi + Live Coach SaaS)
**Durum:** Canlı Supabase prototip.
- Satış Analizi v6.1 + Live Coach v8'in çok-kiracılı SaaS'a dönüşümü
- Supabase proje `rbwpixcqlntzdcvcnmpn`, coach edge function, repo `~/saascorner-copilot`
- De-hardcode = playbook tablosu (kuralları koda gömme, tabloya al)
- Ses→metin: mlx-whisper + n8n "Satis Analizi v6.1"; Drive binary yüklenemez (Slides manuel)

**Açık görevler:**
- [ ] Hardcoded kuralları playbook tablosuna taşımayı tamamla

---

## 9) GCP GenAI Kredisi + Site Copilot
**Durum:** Kurulum aşamasında.
- ₺42K kredi **SADECE Vertex AI Search/Agent Builder** kapsar (Gemini/Veo/Imagen DEĞİL)
- Krediyi yakmak için saascorner.co üstüne web sitesi lead-qualify botu (n8n + widget)
- Dosyalar: Downloads

**Açık görevler:**
- [ ] Site lead-qualify botunu canlıya al

---

## Diğer / kişisel
- **Çelik Yapılar (INS 306):** ders notları PDF kanonik kaynak; TÇY2016+AISC, YDKT+GKT, cevaplar PNG
- **Unicorn trading model:** ICT FVG-in-breaker futures day-trade çalışması (öğrenme)
- **Aksoy satış görüşme analizi:** mlx-whisper + n8n "Satis Analizi v6.1"
