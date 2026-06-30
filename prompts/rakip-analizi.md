# Rakip Analizi Pro

n8n workflow (smcorner.app.n8n.cloud): webhook → ScrapingBee → 3 Gemini (Vertex) → Google Slides → Gmail.

## Çalıştırma
1. Rakip URL'sini hazırla (manuel girilen rakip URL'leri).
2. Workflow'un webhook'unu tetikle (rakip URL + kendi site).
3. Çıktı: Google Slides premium deck (32 slayt) + Gmail.

## Bilinen kısıtlar / kurallar
- n8n MCP push EDEMEZ → workflow düzeltmesi import edilebilir JSON ile gelir.
- En güncel düzeltilmiş sürüm: `~/Downloads/🚀 Rakip Analizi Pro v7 - Token Fix + Premium Sunum.json` — n8n'e yeni workflow olarak import edilmeli.
- Gemini grounding (googleSearch) JSON zorlayamaz → parser prose-tolerant olmalı (v7'de düzeltildi).
- HTML scrape promptu şişiriyor → temizleme + 300k char guard (v7'de var).
- Node 15 sadece İLK rakip için deck kuruyor.

## JS doğrulama
Code-node JS'ini bu Mac'te `jsc` (JavaScriptCore) ile doğrula — Node yok.
