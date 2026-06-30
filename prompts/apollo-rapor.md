# Apollo Outreach Raporu

## Bağlantı
`plugin:apollo:apollo` MCP (OAuth). "unknown client" hatasında authenticate'i tazele,
TAZE link ver. Araç şemalarını ToolSearch ile yükle.

## Kendi hesabımız raporu
- Altın araç: `apollo_analytics_sync_report` (e-posta/arama/toplantı/lead 55+ boyut).
- `date_range.modality=last_12_months` vb.

### Veri tuzakları (rapor yazarken DİKKAT)
- `num_net_new_*` tüm Apollo DB'sini sayar (244M saçma) → `num_contacts`/`num_accounts` kullan.
- `revenue_amount` hedef şirket cirosu, GERÇEK gelir değil → 0 deal varken yok say.
- `num_meetings_held` ÇOK eksik → gerçek toplantıyı Chrome ile takvimden çek (app.apollo.io/#/meetings).
- A/B `ab_test_step_ids` boş döner → `group_by=emailer_template_id`.
- "SAAS Corner2" sekansı (`69f05b0902e9af001d2e6eba`) API'de görünmez → A/B'yi Chrome editöründen "Collapse steps" ile çek.

## Müşteri tenant dashboard raporu
- Supabase `apollo_tracker` şeması, RPC `apollo_dashboard(p_token)`.
- Pilot token + Admin token: **repo'ya yazılmadı** → Supabase `apollo_tracker.dashboard_tokens` tablosundan al
- Haftalık PDF şablonu: `~/Downloads/apollo-weekly-report.html` (Cmd+P → Yatay → PDF)
- "CC" = COLD CALL (Apollo'da yok, admin RPC ile elle girilir).

## Çıktı
python-pptx/openpyxl/reportlab ile (Node yok). Tema: Midnight+Emerald / koyu indigo.
`~/Desktop/Apollo-Rapor/` altına kaydet.
