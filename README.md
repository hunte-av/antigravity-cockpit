# Antigravity Cockpit

Google Antigravity için kişisel küresel mühendislik kuralları (`GEMINI.md`), **56 küratörlü küresel skill** ve **18 yerel eklenti (plugin)** paketi.

## İçindekiler

- **`GEMINI.md`**: 9 maddelik küresel mühendislik kuralları (Token Optimizasyonu, Graphify, Anti-Slop Tasarım, Clean Code, PDF Kütüphanesi, NVIDIA SkillSpector Güvenlik Kapısı, **Sıfır Tahmin & Anti-Halüsinasyon Protokolü**, **İşe Göre Eklenti Profil Haritası**).
- **`config/skills/`**: 56 küratörlü küresel skill (Clean Code, Taste Skill, Graphify, Trail of Bits `insecure-defaults` & `differential-review`, `vibesec`, `bug-hunter`, `skill-inspector`, Playwright, BigQuery/GCP veri mühendisliği vb.).
- **`config/plugins/`**: 18 eklenti:
  - **Sürekli Açık (Çekirdek):** `context7`, `antigravity-clipboard-bridge`, `context-mode`, `cloak-env-secrets`
  - **Web / Kod & Deploy:** `vercel-plugin`, `cloudflare`, `supabase`, `gemini-api`, `conductor`
  - **Tasarım / UI:** `figma`
  - **Test / Denetim / QA & Araştırma:** `chrome-devtools-plugin`, `sre`, `antigravity-research-kit`
  - **Ofis / Takip / Otomasyon:** `notion`, `gdrive`, `gcalendar`, `gmail`, `n8n-skills`

---

## Hızlı Kurulum (Tek Komutla)

Önce repoyu klonla (veya ZIP olarak indir):

```bash
git clone https://github.com/hunte-av/antigravity-cockpit.git
cd antigravity-cockpit
```

### Linux / macOS / WSL
```bash
bash ./scripts/adopt.sh
```

### Windows (PowerShell)
```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\adopt.ps1
```

> **Not:** Mevcut bir `~/.gemini/GEMINI.md` dosyan varsa script üzerine yazmadan önce otomatik `.bak.<tarih>` yedeğini alır.

---

## Token Tasarrufu İçin Önerilen Kullanım

Kurulumdan sonra Antigravity içinde **Customizations → Plugins** ekranına girip günlük çalışmada yalnızca **Çekirdek** grubu açık bırakman önerilir:
- **Açık Kalsın:** `context7`, `antigravity-clipboard-bridge`, `context-mode`, `cloak-env-secrets`, `swarm`
- **İş Gelince Aç (Kapalı Tut):** `vercel-plugin`, `cloudflare`, `figma`, `notion`, `sre`, `conductor`, `antigravity-research-kit`, `n8n-skills` vb.

## Marketplace'ten Tek Tıkla Eklenmesi Önerilen 4 Eklenti

Bu repo dışındaki resmi/partner Marketplace eklentilerini Antigravity **Customizations → Marketplace** üzerinden ekleyebilirsin:
1. **Superpowers** (`antigravity-plugins-partners/plugin/superpowers`)
2. **Parallel** (`antigravity-plugins-partners/plugin/parallel`)
3. **Modern Web Guidance** (`antigravity-plugins-official/plugin/modern-web-guidance-plugin`)
4. **Elephant-Goldfish Model (`egm`)** (`antigravity-plugins-official/plugin/egm`)
