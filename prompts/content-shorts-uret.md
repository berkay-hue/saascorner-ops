# Content Factory — Günlük Absürt Shorts

Kanal: YouTube @SanalDalga (Blotato account id 41015). Hedef: hızlı izlenme + 100k.

## Tercih edilen ucuz format (çizgi-film absürt)
Json2Video (flux-pro görsel + Ken Burns/zoom + Azure tr-TR ses + altyazı) → Blotato `create_post`.
Veo/Gemini KULLANMA (kota/maliyet). ~1 dk yeterli.

## Kurallar
- Her video TEK bir tema işlesin: sabır / dostluk / hayaller / pişmanlık / kara mizah.
- SON SAHNE akılda kalıcı bir ÖZLÜ SÖZ / mesajla bitsin (motive / sıcak-duygusal / ironik).
- Sabit karakter opsiyonu: **Kaplumbağa Kemal** (turtle, big eyes, green-brown shell).
- Türkçe 3. şahıs anlatıcı ("...arkadaşlar" tonu), iri altyazı.
- Instagram caption MAX 5 hashtag (yoksa Blotato 400 döner).

## Akış
1. Claude: başlık + açıklama + hashtag + sahne listesi (görsel promptu EN, anlatım TR) üret.
2. Json2Video render → poll (done → mediaUrl).
3. Blotato `create_post` → YouTube + (uygunsa) IG. TikTok'u elle ısıtma sürecinde tut.

## Dosya referansı
`~/Desktop/cizgi-film-absurt-n8n.json` (çizgi-film) · `~/Desktop/muzik-otomasyon-n8n.json` (Suno müzik hattı)

## Hatırla
Blotato AI kredisi sınırlı → Blotato'yu SADECE yayın için kullan, videoyu dışarıda üret.
