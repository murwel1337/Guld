# Guld & Potatis – kontext för vidareutveckling (CLAUDE.md)

Den här filen beskriver spelet så som det ser ut i den senaste **`index.html`**:
- leverans **v53** (31 oktober 2026) **plus webbappstödet från 4 december 2026** (manifest, service worker och ikoner, se 2.6),
- sparversion **19**,
- online-protokoll **`PROTO = 19`**.

Läs hela filen innan du ändrar något. **Avsnitt 0 (arbetsreglerna) går före allt annat i filen.** Filen ersätter kontextfilen för v46 (som i sin tur ersatte den för v32).

Det finns två versionsnummer:
- **Leveransnummer** (v32 … v53): hur användaren och Claude räknat leveranserna. Nästa leverans är **v54**.
- **Sparversion** `s.v` = `Engine.VERSION` = **19**. `isValidSave` godtar **bara 19**. Sparningar från före v33 kastas, eftersom användaren då bad Claude ignorera gamla sparningar. Sedan dess fyller `migrate` i nya fält, så höj **inte** `VERSION` i onödan (avsnitt 3.2).

Utvecklingen flyttades i december 2026 från claude.ai-konversationer till **Claude Code**. Spelets kod ligger i ett GitHub-repo och publiceras med **GitHub Pages**. Tidigare laddade användaren upp `index.html` för hand från sin Android-telefon.

---

## 0. Arbetsregler i Claude Code (gäller alltid, går före allt annat)

1. **Svara på svenska, kort och i klartext.** Användaren är inte utvecklare.
2. **Ändra bara i det spel användaren nämner.** Det här repot är Guld & Potatis.
3. **Lägg ändringar direkt på `main` och pusha**, så att spelet uppdateras på webbplatsen (GitHub Pages) utan att användaren behöver gå in på GitHub.
   - **Testa innan du pushar** (avsnitt 2.9).
   - **Vid stora eller osäkra ändringar: fråga först.**
4. **Uppdatera `CLAUDE.md` vid varje uppladdning, i samma commit:** ändringslogg (8), kända buggar (5), påbörjat (6) och idéer (7). Användaren jobbar sporadiskt, ofta en prompt i taget från mobilen, och säger inte till när ett pass är slut. Varje push ska därför lämna filen aktuell.
5. **Användarens tre spel (ett repo per spel):**

| Spel | Repo | Webbplats |
|---|---|---|
| Jaktmarken | `murwel1337/Jaktmarken` | https://murwel1337.github.io/Jaktmarken/ |
| Kinguin's Försvar | `murwel1337/murwel1337.github.io` | https://murwel1337.github.io/ |
| Guld & Potatis | `murwel1337/Guld` | https://murwel1337.github.io/Guld/ |

6. **Kinguins Android-app är kopplad till sajtens rot**, så Kinguin får aldrig flyttas till en undermapp.
7. **Alla spelen delar `localStorage`** (samma domän `murwel1337.github.io`), så varje spel måste ha egna prefix på sina nycklar. Guld & Potatis använder `guld-och-potatis:` på alla nycklar (kontrollerat 6 dec 2026, se 3.1). Nya nycklar ska ha samma prefix. Även service workerns cache (`gp-v1`) och Supabase-projekt ska hållas isär mellan spelen.

---

## 0b. Snabbstart

1. **Dela upp och bygg:** dela upp `index.html` i `src/` med `split.py` (avsnitt 2.2), redigera delarna och bygg med `build.py`. Bygget skriver `dist/guld-och-potatis.html`, som kopieras till `index.html`.
   - **Obs:** `src/`, `split.py`, `build.py`, `P.py`, bildskripten (`art/*.py`), `i18n.py`/`strings.js` och testfilerna har bara funnits i Claudes tillfälliga arbetsmappar och följde inte med. Skripten nedan går att återskapa från den här filen. Lägg gärna in dem i repot.
   - `index.html` har sedan 4 december ett femte `<script>`-block (service workern, 2.6). Använd de uppdaterade `split.py` och `build.py` i 2.2.
2. **Testa:**
   - motortester i Node och webbläsartester med Playwright (avsnitt 2.9),
   - simuleringar (avsnitt 3.11) vid ändringar av bottar, ekonomi eller strid.
3. **Leverera:** kopiera bygget till `index.html`, uppdatera `CLAUDE.md` och committa båda i samma commit direkt på `main`, och pusha (avsnitt 0). (I claude.ai skickades filen bara när användaren bad om det, "Bifoga html"; det gäller inte längre.)
4. **Svara kort på svenska:**
   - vad som ändrats,
   - antaganden märkta **[antagande]**,
   - om gamla sparningar fungerar,
   - om `PROTO` höjts (då måste alla onlinespelare uppdatera samtidigt).

---

## 1. Vad spelet är och hur det spelas

### 1.1 Översikt
- Ett strategi- och krigsspel i HTML5, inspirerat av **Risk** (kartan) och **Travian** (byn), med vikingatema.
- **En enda HTML-fil**, cirka **1,08 MB** (plus fyra små filer för webbappen, 2.6):
  - Bakgrundsmusiken togs bort i v33.
  - Grafiken är SVG och ritas med kod.
  - Spelet fungerar i mobil- och datorwebbläsare och kan installeras som webbapp med guldmyntet som ikon.
- **Språk:** svenska som standard, engelska via en ordlista (avsnitt 3.18). Språket väljs med flaggor på startskärmen. Tal formateras med `sv-SE`.
- **Bara en resurs: guld.** Mat togs bort helt i v32–v33. Namnet "Guld & Potatis" är kvar; användaren har inte bestämt om det ska bytas.

### 1.2 Mål
- Ta och kontrollera rutor på en rund ö. Varje kontrollerad ruta ger vinstpoäng, och **kullen** i mitten ger mest.
- Först till poängmålet vinner: **100 vinstpoäng** i timmesspelet (cirka en timme). Online väljer värden 25–500; i lagspel räknas lagets poäng tillsammans och målet multipliceras (3.14).
- Veckospelet: flest vinstpoäng efter 7 dagar.
- Dagens bana: vinn så snabbt som möjligt (speltid) och hamna på topplistan.

### 1.3 Spellägen (startskärmen)
**Startskärmen** har tre flikar (`#modeSeg`, `data-mode`). Den som inte valt en flik tidigare får **Lär dig spela** (`MODE_KEY`).
1. **Lär dig spela:**
   - **Snabbtutorial**: en genomgång på 22 steg utan uppgifter.
   - **7 tutorialbanor** med uppdrag (avsnitt 3.15).
2. **Spela ensam** (timmesspelet):
   - Överst rutan **Dagens bana** (`#dailyBox`, 3.17): en fast karta per veckodag med olika många bottar, plus knappen **Topplista**.
   - Under den: byns namn, rivaler **Ingen/Lätt/Normal/Svår** (2 bottar, `rivalCount` 2) och **Starta nytt spel**. Fortsätt om ett spel pågår.
   - Först till **100 vinstpoäng** vinner, vilket tar cirka en timme.
3. **Spela online:**
   - **Lobby** för **2–8 spelare** via P2P/WebRTC (avsnitt 3.13). Värden väljer poängmål och hastighet, kan lägga till bottar och kan kryssa i **Två lag** (3.14).
   - **Veckoserver**: 10 platser, 7 dagar. Körs tills vidare lokalt i webbläsaren mot bottar (avsnitt 3.12). Vidareutvecklingen är pausad (avsnitt 6).

### 1.4 Spelflöde
1. Du börjar med en startby (200 guld, guldgruva nivå 1, inga trupper).
2. Bygg barracken, träna soldater, anfall neutrala grannrutor (banditer).
3. En vunnen ruta blir **ockuperad**; bygg en **utpost** (5 guld) så blir den **kontrollerad** och ger guld och vinstpoäng.
4. Bygg ut byn (forskningscenter för nya trupptyper, verkstad för förbättringar, ekonomicentrum, skattkammare, krypta, mur).
5. Samla erfarenhet, gå upp i nivå och lägg poäng i tre talangträd.
6. Ta kullen, försvara gränserna och anfall rivalerna. Plundra deras byar (som aldrig kan tas).
7. Från minut 7 kan **banditläger** dyka upp på gränsen mellan två av dina rutor (3.16); de ger guld och exp om du anfaller dem.

### 1.5 Styrning på mobil (< 960 px)
- **HUD** överst (nivåchip, bynamn, klocka, `−`/hastighet/`+`, paus, meny, tre statistikrutor), vyn i mitten och **flikraden** längst ned: Byn, Karta, Trupper, Rapporter, Färdigheter.
- **Kartan:** dra för att panorera, nyp för att zooma. Tryck på en ruta för att öppna **rutpanelen** (`#sheet`) nedtill. Tryck på ett **tält** för att öppna ett banditläger.
- Anfallsknappen sitter fast nederst på mobil.
- Tutorialkortet svävar ovanpå spelet (3.15.4).
- Spökklick efter att panelen öppnats under fingret skyddas med `ui.guardUntil`.

### 1.6 Styrning på dator (≥ 960 px)
- Sidopanel till vänster (Karta-fliken döljs) och kartan alltid synlig till höger. Rutpanelen `#sheet` flyter nere till höger.
- Mus: dra och scrolla på kartan, klicka på rutor och tält. Hover markerar rutan under musen.

---

## 2. Teknik

### 2.1 Filer och delar
`index.html` byggs av sex källdelar i `src/`:

| Del | Innehåll |
|---|---|
| `style.css` | All CSS (cirka 65 kB). Raden `:root { padding-top: env(safe-area-inset-top…) … }` läggs till av `build.py`. |
| `body.html` | SVG-symboler (ikoner och all illustrerad grafik), HUD, flikrad, vyerna och överläggen (`ov-*`). Cirka 280 kB, varav det mesta är grafiken. |
| `sounds.js` | `window.GP_SOUNDS = {trained: '<base64 MP3>'};` (cirka 14 kB). **Skriv aldrig ut base64-strängen.** Ingen musik finns längre. |
| `engine.js` | Spelmotorn `const Engine = (function(){…})();`. Sista raden exporterar den för Node (`module.exports`). Cirka 180 kB. |
| `en.js` | Engelska: `window.GP_EN`, `window.GP_EN_BODY`, `window.GP_EN_PAT`. |
| `ui.js` | Gränssnittet `(function(){ … })();`, cirka 460 kB. |

Webbappens filer ligger bredvid `index.html` i repot: `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` (2.6).

### 2.2 Dela upp och bygga

```python
# split.py – delar upp index.html (eller guld-och-potatis.html) i src/
# Sedan 4 dec 2026 finns ett femte <script> (service workern) sist i body; det skrivs av build.py och ignoreras här.
import re, sys, pathlib
h = pathlib.Path(sys.argv[1] if len(sys.argv) > 1 else 'index.html').read_text(encoding='utf-8')
src = pathlib.Path('src'); src.mkdir(exist_ok=True)
style = h.split('<style>\n', 1)[1].split('\n</style>', 1)[0]
css = style.split('\n', 1)[1]                      # rad 1 (:root safe-area) läggs till av build.py
body = h.split('<body>\n', 1)[1].split('\n<script>\n', 1)[0]
scripts = re.findall(r'<script>\n(.*?)\n</script>', h, re.S)
sounds, engine, en, ui = scripts[:4]
for name, txt in [('style.css', css), ('body.html', body), ('sounds.js', sounds), ('engine.js', engine), ('en.js', en), ('ui.js', ui)]:
    (src / name).write_text(txt, encoding='utf-8')
```

```python
# build.py – bygger dist/guld-och-potatis.html (kopiera den till index.html när du levererar)
from pathlib import Path
src, dist = Path('src'), Path('dist'); dist.mkdir(exist_ok=True)
r = lambda n: (src / n).read_text(encoding='utf-8')
css, body, sounds, engine, ui, en = r('style.css'), r('body.html'), r('sounds.js'), r('engine.js'), r('ui.js'), r('en.js')
title = 'Guld &amp; Potatis'
fonts = ('<link rel="preconnect" href="https://fonts.googleapis.com">\n'
         '<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>\n'
         '<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Alegreya+Sans:wght@400;500;700;800'
         '&family=Barlow+Condensed:wght@500;600;700&family=Grenze+Gotisch:wght@600;800&display=swap">')
pwa = ('<link rel="manifest" href="manifest.json">\n<meta name="theme-color" content="#121816">\n'
       '<meta name="mobile-web-app-capable" content="yes">\n<meta name="apple-mobile-web-app-capable" content="yes">\n'
       '<meta name="apple-mobile-web-app-title" content="Guld &amp; Potatis">\n'
       '<link rel="icon" type="image/png" href="icon-192.png">\n<link rel="apple-touch-icon" href="icon-192.png">')
sw = ("<script>\n// Webbapp: registrera service workern (bara över https, inte när filen öppnas lokalt).\n"
      "if ('serviceWorker' in navigator && (location.protocol === 'https:' || location.hostname === 'localhost')) "
      "addEventListener('load', () => navigator.serviceWorker.register('sw.js').catch(() => {}));\n</script>")
scripts = f'<script>\n{sounds}\n</script>\n<script>\n{engine}\n</script>\n<script>\n{en}\n</script>\n<script>\n{ui}\n</script>'
full = f"""<!doctype html>
<html lang="sv">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>{title}</title>
{pwa}
{fonts}
<style>
:root {{ padding-top: env(safe-area-inset-top, 0px); padding-bottom: env(safe-area-inset-bottom, 0px); }}
{css}
</style>
</head>
<body>
{body}
{scripts}
{sw}
</body>
</html>
"""
(dist / 'guld-och-potatis.html').write_text(full, encoding='utf-8')
```

Kontrollera efter första bygget att `dist/guld-och-potatis.html` blir identisk med `index.html` (`cmp`). Gör den inte det: jämför och justera `build.py` innan du ändrar något annat. (Utan PWA-delarna var bygget byte för byte identiskt med v46–v53.)

**Regler för koden**
- Lägg inte till fler `<script>`-block än de fyra spelblocken plus service worker-blocket.
- Ändra med exakta textersättningar som kontrollerar att varje bit finns exakt en gång. Hjälpfilen `P.py` (kör från projektmappen):

```python
# P.py – exakta ersättningar i src/
import pathlib
def rd(f): return pathlib.Path('src/' + f).read_text(encoding='utf-8')
def wr(f, t): pathlib.Path('src/' + f).write_text(t, encoding='utf-8')
def rep(f, old, new, n=1):
    t = rd(f); c = t.count(old)
    assert c == n, (f, c, old[:120])
    wr(f, t.replace(old, new))
```

- Kontrollera syntaxen efteråt:
  - `node -e "new Function(require('fs').readFileSync('src/ui.js','utf8'))"`
  - `node -e "require('./src/engine.js')"`
- **Engelska:** `i18n.py` (avsnitt 3.18). Skriptet följde inte med; i v47–v53 lades nya texter in direkt i `GP_EN` före `};\nwindow.GP_EN_BODY` med ett litet Python-skript (JSON-kodade nycklar, hoppa över befintliga).
- **Illustrationer:** `art/art.py` (avsnitt 3.20.3). Följde inte med; befintlig grafik kan ändras direkt i SVG:n.
- **Typsnitt:** Grenze Gotisch för rubriker, Alegreya Sans för brödtext, Barlow Condensed för siffror (`NUMFONT`). I testmiljön kan Google Fonts inte laddas; ignorera de felen.
- **Tema:** mörkt ("granit och gran"). Falurött är spelaren, guld är guld.
  - CSS-variabler: `--ground`, `--slab` (`#1c2522`), `--slab-2`, `--slab-3`, `--seam`, `--ink`, `--ink-dim`, `--ink-faint`, `--gold` (`#e6b443`), `--falu`, `--blue-hi`, `--moss`, `--bad` och `--tut` (tutorialblå `#7ed6ff`).
  - Kartans färger ligger i `PAL` i `ui.js`.

### 2.3 Motorn (`Engine`)
- Ren spellogik: ingen DOM, ingen grafik, inget ljud. Hela tillståndet `S` är vanlig JSON.
- Tillståndet ändras **bara** av:
  - `Engine.apply(state, action)`, som returnerar `{ok:true, …}` eller `{ok:false, error:'svensk text'}`,
  - `Engine.step(state)`: ett steg på `cfg.stepMs` (500 ms, i veckospelet 2 000 ms).
- `Engine.advance(state, ms)` kör många steg.
- **Deterministisk:** all slump kommer från `rand(s)` (seedad mulberry32 i `s.rng`); kartan har en egen ström. Använd aldrig `Math.random`, `Date` eller `performance` i motorn.
- Bottarna använder bara `apply()`, precis som en spelare, men läser tillståndet direkt (avsnitt 3.11).

### 2.4 Gränssnittet (UI)
- Ritar kartan på `<canvas id="map">` och byns scen på en canvas i `#vscene`; resten är DOM.
- **Alla** spelhandlingar går genom `dispatch(action)`:
  - Den anropar `E.apply(S, {player: ME, …})` och sedan `sfxCheck()`, ritar om och sparar.
  - Online skickar gästen handlingen till värden (`guestDispatch`).
  - I tutorialen sätter `dispatch` också `S.tut.moved` när trupper flyttas till en egen ruta.
- **Huvudloopen** `frame()` (`requestAnimationFrame`):
  - `tick()` kör motorsteg utifrån hastigheten,
  - `refresh(false)` körs var 200:e ms och anropar bland annat `updateHUD()` och `tutTick()`,
  - spelet sparas var 5:e s,
  - kartan ritas varje bildruta (pulserande markeringar använder `performance.now()`).
  - `setInterval(tick, 1000)` kör även när fliken är dold.
- **Hastigheter** (`speedSteps`):
  - timmesspelet 0,5× / 1× / 2× / 3× / 5× / 10×, start alltid 1× (inget hastighetsval före start),
  - veckospelet **1× / 5× / 15× / 30× / 100×** (sedan v53; tidigare 1/10/60/600/3600). `beginGame` sänker en sparad hastighet som inte längre finns till närmaste lägre steg,
  - online bestämmer värden.
- `ME` är `'p1'` i singleplayer och hos värden; en gäst är `'p2'`–`'p8'`.

### 2.5 Externa tjänster: Supabase
- Spelet har ett **eget Supabase-projekt**, skilt från användarens andra spel *Kinguin's Försvar*. Inget i Guld & Potatis får påverka Kinguin's Försvar. Blanda aldrig ihop projekten.
- `ONLINE_CFG` i `ui.js`:
  - URL `https://cufpsymebblsaxtwoofs.supabase.co`,
  - publik nyckel `sb_publishable_eyoxyRNFN4f1KOsOhJjdBQ_LGNIQ3DZ` (får synas),
  - ICE: Googles STUN-servrar.
- `supabase-js@2` laddas från jsdelivr (`loadScript`) först när det behövs (Spela online eller topplistan).
- Används till:
  1. **Lobbylistan** (Realtime presence `gp-lobbies`) och **WebRTC-signaleringen** (`gp-sig-<lobbyId>`). Själva spelet går P2P (3.13).
  2. **Topplistan för Dagens bana**: tabellen **`gp_daily`** (3.17). Egen klient `dailySb()` (`ui.dsb`), utan inloggning.
- **Tabellen `gp_daily`** skapades av användaren via **SQL Editor** i Supabase med:

```sql
create table public.gp_daily (
  id bigint generated always as identity primary key,
  day smallint not null check (day between 0 and 6),
  name text not null check (char_length(name) between 1 and 16),
  ms integer not null check (ms between 60000 and 86400000),
  ver text check (char_length(ver) <= 10),
  created_at timestamptz not null default now()
);
create index gp_daily_day_ms on public.gp_daily (day, ms);
alter table public.gp_daily enable row level security;
create policy "Alla kan läsa topplistan" on public.gp_daily for select to anon, authenticated using (true);
create policy "Alla kan spara en tid" on public.gp_daily for insert to anon, authenticated with check (true);
grant select, insert on public.gp_daily to anon, authenticated;
```

- **Gratisnivån** (enligt källor i november 2026): 500 MB databas, 5 GB nedladdning per månad, 2 miljoner Realtime-meddelanden per månad, 200 samtidiga Realtime-anslutningar. Ett gratisprojekt pausas efter en vecka utan anrop och startas igen med ett klick.
- **Uppskattning för en veckoserver** (avsnitt 6): veckospelets tillstånd är cirka 65 KB (160 KB med full logg på 800 poster), komprimerat 10–25 KB. Två spelare skulle använda under 0,5 % av gratisnivån.

### 2.6 Webbapp (PWA, sedan 4 december 2026)
- Filer bredvid `index.html`:
  - `manifest.json`: namn "Guld & Potatis", `start_url` och `scope` `./`, `display: standalone`, `background_color`/`theme_color` `#121816`, ikonerna `icon-192.png` (any) och `icon-512.png` (any och maskable).
  - `sw.js`: cache `gp-v1`. Installerar `./`, `./index.html`, `./manifest.json` och ikonerna. Spelets egna filer hämtas **nätet först** och sparas som reserv (så att en ny `index.html` syns direkt); Google Fonts **cache först**; allt annat från andra domäner (Supabase, jsdelivr) går direkt till nätet. Utan nät visas den sparade `index.html`.
  - `icon-192.png`, `icon-512.png`: spelets **guldmynt med krona** (symbolen `i-gold`) på mörk granitbakgrund med guldglöd, inom maskable-zonen.
- `index.html` har i `<head>`: `rel="manifest"`, `theme-color`, `mobile-web-app-capable`, `apple-mobile-web-app-*`, favicon och `apple-touch-icon`. Sist i `<body>` registreras `sw.js` (bara på https och localhost).
- Testat i Chromium: inga installabilitetsfel, service workern aktiv, spelet startar offline.
- Ändras `sw.js` eller listan med filer: höj `CACHE` (`gp-v2` …).
- På Android: Chrome → **⋮** → **Installera app**.

### 2.7 Publicering
- GitHub Pages från repot `murwel1337/Guld`, gren `main`, adress https://murwel1337.github.io/Guld/. `index.html` och de fyra webbappsfilerna ligger i repots rot.
- **Claude Code pushar direkt till `main`** (avsnitt 0). Sajten uppdateras normalt inom någon minut. Användaren behöver inte ladda upp något själv och ska inte få instruktioner om det.
- Service workern hämtar `index.html` nätet först, så en ny version syns vid nästa laddning (med nät).
- Historik: användaren laddade tidigare upp `index.html` för hand från mobilen (Add file → Upload files). På Android blev en ny nedladdning då `index (2).html` om den gamla låg kvar i Nedladdningar. Det behövs inte längre.

### 2.8 Fallgropar

**Motorn och sparningen**
- `s.cfg` är en kopia: nya regler kräver en ifyllnad i `migrate`. Höj inte `VERSION` (då försvinner alla sparningar).
- **Nya trupptyper:** `UNIT_KEYS`, `U()`, `CONFIG.units`, `UNITS`/`PLUR`, ikon `u-<typ>`, migrering och höjd `PROTO`.
- **Kullen** har `owner` men `post = null`. Kontrollera `t.post` innan du läser `t.post.lvl`.
- **Determinism:** ingen `Math.random` eller `Date` i motorn.
- `fillAttack` och `battleUnits` ska få `def.sup` (Ensam är stark), annars blir prognoser och bottarnas beslut fel.
- `createGame` tar `tutorial` med `!= null`, eftersom 0 är snabbtutorialen. Samma för `daily` (0 = söndag).
- `createGame` läser `seed`, `rival` och `rivalCount` tidigt. Inställningar som ändrar `opts` (som Dagens bana) måste ligga **direkt efter tutorialkontrollen**, annars blir kartan slumpad.
- **Lag:** `t.troops` räknar med lagkamraternas trupper (`t.al`), men `t.u` är bara ägarens. Använd `defendersAt` för alla försvarare och `srcUnitsOf(s, i, pid)` för en spelares egna trupper på rutan.
- `rand(s)` används av banditlägren varannan minut. Det ändrar slumpföljden jämfört med äldre versioner, så simuleringar före och efter v51 går inte att jämföra seed för seed.

**Online**
- Höj `PROTO` när vyn, meddelandena, `UNIT_KEYS` eller reglerna ändras.
- `encodeView` får aldrig läcka dolda truppantal, andras förflyttningar eller andras banditläger.

**Gränssnittet**
- **Omritning** sker via signaturer (`ui.sheetSig`, `ui.homeSig`, `ui.skillsSig`, `ui.tutSig` …). Rör aldrig ett fält som har fokus. Nya tillstånd som påverkar rutpanelen (till exempel `ui.camp` och lägren vid rutan) måste ingå i `ui.sheetSig`.
- **`overflow: hidden` på ett grid-barn** (till exempel `.card` i ett överlägg med `place-items: center`) gör att höga kort hamnar delvis ovanför skärmen och inte går att rulla till. Använd **`overflow: clip`** för att klippa bakgrundsbilder.
- **`.tut-hl` får inte sätta `position`.** Tomterna i byn är absolut placerade, och `position: relative` flyttade dem (felet i v41).
- Element-id `sendu-<typ>`/`fwdu-<typ>`, aldrig `u-<typ>` (krockar med SVG-symbolerna).
- Inga `prompt()` eller `alert()`. `[hidden] { display:none !important }` gäller överallt.
- **TDZ:** `const` som används vid start måste deklareras tidigt i IIFE:n.
- Spökklick på mobil: `ui.guardUntil`.
- Gradienter i SVG-symboler måste ha unika id (prefix per bild, till exempel `bg-us-`, `tgv-`).
- `mineT(t)` betyder "min ruta" (ägare eller ockupant). För trupper, källor och mål i lagspel: använd `standT(t)` (egen ruta eller lagkamrats ruta utom byn).
- `forecast(...)` får `n = null` vid förflyttning: kontrollera `n && n.camp`, inte `n.camp`.
- `showWin` får inte läsa `best.ms` utan att `best` finns (felet i Dagens bana, rättat i v53).

**Veckospelet**
- Hoppa över `t.off`. Räkna fram tider med motorns funktioner. Guld per timme via `gpmTxt`.

**Ljud**
- Läs aldrig ut base64 i `sounds.js`.

### 2.9 Testa

**I Claude Codes molnmiljö (gäller nu)**
- Playwright och Chromium är förinstallerade: `require('playwright')` fungerar och `chromium.launch()` behöver inga inställningar. Installera inte om Playwright.
- Att starta en lokal webbserver kan vara blockerat. **Öppna då filen direkt:** `file:///<repo>/index.html?lokal&debug` (eller `dist/guld-och-potatis.html`). Service workern registreras inte på `file://`, vilket är väntat.
- **Mocka externa tjänster** med `context.route(...)`: Supabase (`*.supabase.co`), jsdelivr (`supabase-js`) och Google Fonts. Ett enkelt sätt är att svara tomt på alla `http(s)://`-anrop. Med `?lokal` behövs Supabase inte alls (BroadcastChannel och `dailylocal:v1`). Vill du testa topplistan mot "Supabase": svara med påhittad JSON i `route` för `gp_daily`.
- **Minsta test före varje push:** öppna spelet, klicka `#modeSeg [data-mode=solo]` och `#newBtn`, vänta några sekunder och kontrollera att `GP_DEBUG().S` finns och att konsolen saknar fel (`console` av typen `error` och `pageerror`). Gör det i mobil- (390×800, `isMobile`) och datorstorlek (1280×820). Testa dessutom det som ändrats.
- Testskript läggs i scratchpad-mappen, inte i repot (om inte användaren vill det).

**Lokal server (om den går att starta)**
- Kör `python3 -m http.server 8765` i `dist/` i bakgrunden. Den stängs efter en stund och måste startas om; kontrollera med `curl`.
- Adress: `http://localhost:8765/guld-och-potatis.html?lokal&debug`.
- `?lokal` använder `BroadcastChannel` mellan flikar i stället för Supabase, och topplistan sparas då i `dailylocal:v1`.
- `?debug` ger `GP_DEBUG()` = `{S, NET, ME, E, cam, ui, sfx, SFX, avatarSVG, SFX_VOL, playSfx, sfxCheck, sfxSeen, drawLand, waterBase, shapesFor, decorFor, pickTile}`.

**Starta spel i testerna**
- Startskärmen visar fliken "Lär dig spela" i en ny webbläsare. Klicka **`#modeSeg [data-mode=solo]`** före `#newBtn` (eller `[data-act=daily-play]`).
- Tutorial: `[data-mode=tut]` och sedan `[data-act=tut-play][data-level="N"]`.
- Online: `[data-mode=online]`, `#onlineBtn`, fyll `#onName`, `[data-act=on-host]`; gästen klickar `[data-act=on-join]` i en andra flik i **samma** webbläsarkontext. Lag: `#onTeams`, `[data-act=on-team]`.
- På dator finns ingen Karta-flik: kartan syns alltid. `cam.ox/oy` är relativa till `#map`, som börjar cirka 420 px in.

**Testfiler** (från tidigare konversationer, finns inte längre; skriv nya vid behov):

| Fil | Testar |
|---|---|
| `t_engine.js` | motorn i stort |
| `t_v36.js` | fältslag och hemvändande trupper |
| `t_v41.js` | Fribo, En gång till!, Gruvtjuv, migrering |
| `t_v44.js` | Byggmästare 8, Ensam är stark (ruta och by), Klappat och klart, Kloning |
| `t_tut4.js` | bana 4:s anfall |
| `t_ui.py` | gränssnittet i stort |
| `t_online.py` | två sidor med `?lokal`; ibland tidsflakigt, kör om |
| `t_tut.py` | bana 1 via knapparna |
| `t_tut2.py` | bana 2–7 via motorn |
| `t_quick.py mob\|desk` | snabbtutorialen |
| `t_v34.py`–`t_v39.py`, `t_skills.py`, `t_art.py`, `t_snd.py` | äldre versioner, talangträd, grafik, ljud |

I v47–v53 användes dessutom (inte heller sparade): `t_wait.py` (tempotips i bana 2), `t_team*.py` (lag i lobbyn, vinst, prognos med fiendens verkstad), `t_park.py` (parkering hos lagkamrat), `t_camp*.py` och `t_v52.py` (banditläger, Flytta armé från lagkamrat), `t_vis.py` (järnspikar och röd puls), `t_daily*.py` (dagens bana, topplistan och felmeddelande utan nät), `ref/t51.js` och `ref/t52.js` (motortester för lag och läger), `ref/botcmp.js` (nya mot gamla bottar via `p.oldBot`), `ref/teamsim.js`/`teamsim2.js` (lagmatcher mellan bottar), `ref/mapstat.js` (kartstorlek).

- `t_v34` väntar sig "ROI 10m" men 5m är rätt sedan v39.

**Skärmbilder**
- Mobil 390×800 med `is_mobile=True` och `device_scale_factor=2`; dator 1280×820.
- `locator(...).screenshot()` blir tomt för element högre än skärmen. Rulla dit i stället.

**Simulering:** se 3.11. Spara en kopia av motorn innan du ändrar den och jämför mot den.

---

## 3. Viktiga system och hur de hänger ihop

Alla tider är speltid vid 1× i timmesspelet. Veckospelets avvikelser står i 3.12.

### 3.1 Sparning (localStorage, alltid via `store` med try/catch)

| Nyckel (`guld-och-potatis:…`) | Innehåll |
|---|---|
| `save:v1` | Timmesspelet: `{state, speed, acc, savedAt, paused}` (`SAVE_KEY`) |
| `week:v1` | Veckospelet, samma form (`WSAVE_KEY`) |
| `daily:v1` | Pågående Dagens bana, samma form (`DAILY_KEY`) |
| `dailybest:v1` | Ditt bästa per veckodag `{dag: ms}` (`DBEST_KEY`) |
| `dailylocal:v1` | Topplistan i testläget `?lokal` (`DLOCAL_KEY`) |
| `online:v1` | Värdens onlinespel plus `lobby` (`OSAVE_KEY`) |
| `rejoin:v1` | Gästens senaste lobby och token |
| `tut:v1` | Pågående tutorialbana eller snabbtutorial (`TSAVE_KEY`) |
| `tutdone:v1` | Klara banor, en lista som `[0,1,2…]` där 0 = snabbtutorialen (`TDONE_KEY`) |
| `mode:v1` | Startskärmens flik: `'tut'`, `'solo'` eller `'online'` |
| `avatar:v1` | Vald avatar 0–11 |
| `stay:v1` | "Stanna och försvara" är förvalt tills spelaren tar bort det |
| `lock0:v1` | Trupptyper som är låsta till 0 när man skickar trupper |
| `name:v1` | `{name, village}`: namnet online och på topplistan |
| `best:v1`, `train:v1`, `lang:v1` | Bästa tid (bara vanliga spel, inte Dagens bana), senaste träningsantal, språk |
| `sound:v1`, `vol:v1` | Ljud på/av, volym `{s}` 0–100 (standard 70) |

- Spelet sparas vid `pagehide` och `visibilitychange`. Gästen sparar inget.
- `save()` väljer nyckel efter läge: värd → `online:v1`; tutorial → `tut:v1` (sparas inte när banan är klar); veckospel → `week:v1`; Dagens bana → `daily:v1`; annars `save:v1`.
- "Nytt spel" (`really-new`) raderar nyckeln för det aktuella läget.

### 3.2 Sparversion och migrering (viktigt)
- `createGame` **kopierar `CONFIG` in i `s.cfg`**. Ändrar du ett värde i `CONFIG` når det **inte** gamla sparningar.
- `isValidSave` godtar bara `s.v === 19`.
- `migrate(s)` körs i `beginGame`. Den gör i dag:
  - färdigheterna: `s.cfg.skills[k] = Object.assign({}, CONFIG.skills[k], s.cfg.skills[k])` ger nya färdigheter och nya fält. Varje spelare får `skills[k] = 0` för nya färdigheter.
  - v47: `expGrowth` 1,3 → 1,2; spelare som redan har nog exp går upp direkt.
  - v48: `researchBonusPerLevel` 0,06 → 0,08; `mineBoost` fylls i (1,2); ekonomicentrets `costBase` 20 → 10.
  - v50: `unlockMinutes` 2 → 1 (tutorial 0,5 → 0,25).
  - v51: draugens anfall 1 → 0,9; kryptans `trainSeconds` 20 → 10 (tutorial 10 → 5); `cfg.camp` och `s.nextCampAt` för spel som inte är veckospel.
  - v52: gamla läger på en ruta (`t.camp`) tas bort; `s.camps = []` om det saknas.
- **Mönster:** lägg nya regelvärden i `CONFIG` och fyll i dem i gamla `s.cfg` i `migrate`, i stället för att höja `VERSION`. Villkora på det gamla värdet så att migreringen inte körs om och inte skriver över värden som en bana eller ett läge har ändrat.
- `rulesHTML(cfg)` gör `Object.assign({}, Engine.CONFIG, cfg)`, så gamla cfg utan nya fält kraschar inte.
- Kartstorlek ändras inte i gamla spel (kartan skapas vid start).

### 3.3 Kartan
- **Rund ö**, ny för varje match (`genMapRound`), vridsymmetrisk med K delar, en per byplats.
- **Alla byar har exakt lika många steg till kullen** (3–4 steg).
- Ruta **0 = Kullen**, rutorna **1..K = byarna**, sedan K rutor i taget (en per del, "varv"). Antal rutor: `1 + 15 × K` (`regionsPerPlayer` **15** sedan v48, tidigare 12), minst **27** (`minRegions`).
  - Tutorialbana 0–5 använder fortfarande 12 per spelare och minst 24, eftersom banorna är byggda för den kartan. Bana 6–7 får den nya storleken.
- Fungerar för 2–8 spelare. Med lag får lag 1 byplatserna i följd och lag 2 resten, så att lagkamraterna ligger bredvid varandra.
- **Grannar:** rutor som delar gräns. Vissa gränser är **berg** (`map.blocked`). Små sjöar finns. Namn med två stavelser.

### 3.4 Vinstpoäng och seger
- Varje ruta du **kontrollerar** (`owner`, byn inräknad) ger **1 vinstpoäng per 10 minuter**.
- **Kullen** ger **1 per minut**.
- Först till **100** (`vpToWin`) vinner. Online väljer värden 25–500 i steg om 25.
- **Lag:** lagets poäng räknas ihop (`teamVp`) och målet är **poängmålet × antalet spelare i det minsta laget** (3.14).

### 3.5 Rutornas lägen och utposter
- **Neutral:** `owner = null, occ = null`, med banditer i `tile.u`.
- **Ockuperad:** `occ = spelare`. Räknas inte som kontrollerad. Ritas randig.
- **Kontrollerad:** `owner = spelare` med en utpost (`tile.post = {lvl, wall, tower}`) eller byn. **Kullen kontrolleras utan utpost.**
- **Utpost:**
  - Den som senast tog rutan bygger den för **5 guld** (`build`).
  - Nivå L kostar **5 × L** guld (`postUp`).
  - Högsta nivå **6**, eller **8 med Byggmästare** (`postMax(s, p)` = `maxLevel + skills.build.extra`).
  - Varje nivå ger **+1 guld/min** (× Guldpost) och **+1 grundförsvar**.
- **Mur i utposten** (`postWall`): nivå 1–10, nivå L → L+1 kostar 10 + 10 × L, ger **+5 % försvar per nivå**.
- **Utkikstorn** (`postTower`, 20 och 40 guld):
  - nivå 1: du ser trupper två rutor bort,
  - nivå 2: du kan också anfalla två steg bort (`towerNear`).
- **Rasering:** tar du en motspelares kontrollerade ruta förstörs utpost, mur och torn, och du får **50 %** av vad de kostat.
- **Byggmästare:** utposter och murar 30 % billigare och 2 nivåer till.

### 3.6 Neutrala (banditer)
- **Startantal:** rutorna närmast byarna har **1–2**, lika för alla spelare (`groupOf` ger samma antal i varje del); längre bort 2–4. Kullen har **6**.
- **Tak 3** (`neutralCap`).
- **Nya banditer** (`spawnRound`):
  - De första **5 minuterna** dyker inga nya upp (`spawnGraceMinutes`).
  - Därefter får varje neutral ruta under taket +1 varje minut med chansen `min(1, 0,20 + 0,005 × (minut − 1))`.
  - **Aldrig på en ruta som ett anfall är på väg mot.**
- Varje dödad neutral ger **5 guld** (`killReward`) och 1 erfarenhet (`expPerNeutralKill`).
- Banditläger är något annat: se 3.16.

### 3.7 Guldgruvor på kartan och ekonomicentrum
- Ungefär **20 %** av varven har en guldgruva (`t.mine`), aldrig på kullen eller bredvid en by. Varje spelare får minst en.
- **Guld:** `regionMineGph = (2 + 2 × mineLvl) guld/min × (1 + Gruvdrift)` till den som kontrollerar rutan.
- **Ekonomicentrum** (`econ`, i byn) låter dig bygga ut gruvorna på dina rutor:
  - handlingen `mineUp {tile}` kostar **10 guld**,
  - gruvan når högst ekonomicentrets nivå (max 10),
  - nivån sitter på rutan (`t.mineLvl`) och följer med om någon annan tar den.
- **Gruvtjuv** (färdighet): andra spelares gruvor som gränsar till din ruta ger dig en del av sitt guld (3.9). Aldrig från lagkamrater.
- ROI-chips (3.8) visar återbetalningstiden.

### 3.8 Ekonomi och byn (Travian-lik)
- **Byn har 8 tomter** (`PLOTS`, `town.plots`). Guldgruvan står på tomt 0. Övriga byggnader byggs på lediga tomter (`upgrade` med `plot`). **Muren** byggs på ringen runt byn (gränssnittet `WALL_PLOT = 8`).
- **Guldgruvan i byn:** `goldPerMinAt(L) = round(8 × 1,2 × 1,4^(L−1))` = **10, 13, 19, 26, 37, 52** … guld/min (`mineBoost` 1,2 sedan v48; före det 8, 11, 16, 22, 31 …).
  - Kostnaden räknas på värdet **utan** ökningen (`baseGoldPerMinAt`), så att uppgraderingen L → L+1 kostar som förut (`roi: [10, 2]` = 10 + 2 × (L−1) minuters ökning). Den betalar sig därför snabbare än förr. Reglerna räknar fram återbetalningstiden ur `upgradeCost`.
  - Gruvdrift ger +5 % per nivå på alla dina gruvor (byn och kartan).
- **Total produktion** (`goldPerHour`): guldgruvan + utposterna + kartans gruvor + Gruvtjuv, × botbonus × `handicap`. Motorns enhet är guld per timme.
- **Förråd:** 800 + 1 200 × skattkammarens nivå.
- **Start:** **200 guld**, 0 trupper, guldgruvan på nivå 1.
- **ROI-chips** (`roiChip`, `setRoi`, `roiShort`): en blå ruta "ROI 10m" visar återbetalningstiden för guldgruvan (`gm`), kartans gruvor (`rm`) och utposternas nivåer. Tryck för förklaring (`roiMore`).

| Byggnad | Nyckel | Max | Kostnad L → L+1 | Effekt |
|---|---|---|---|---|
| Guldgruva | goldmine | inget tak | `roi: [10, 2]` (på grundvärdet) | guld/min |
| Barrack | barracks | 20 | 20 + 20L, från nivå 10 × 1,35 | träning 60 s × 0,8^(L−1); över 10 × 0,9 |
| Verkstad | workshop | 20 | 40 + 20L, från nivå 10 × 1,35 | förbättringar |
| Krypta | crypt | 20 | som barracken | draugar: **10 s** × 0,9^(L−1) (20 s före v51) |
| Ekonomicentrum | econ | 10 | **10 + 20L** (20 + 20L före v48) | kartans gruvor upp till dess nivå |
| Forskningscenter | lab | 3 | 30 / 50 / 100 | låser upp berserker (1), sköldgrabb (2), siegeman (3) |
| Skattkammare | treasury | 10 | 40 + 40L | +1 200 guld i förrådet |
| Mur (byn) | wall | 10 | 40 + 40L | +8 % försvar per nivå i byn |

I timmesspelet går byggen **direkt**; i veckospelet tar de tid.

**Trupper** (`UNIT_KEYS = soldier, berserker, shield, siege, draug`):

| Typ | Namn | Anfall | Försvar | Guld | Krav |
|---|---|---|---|---|---|
| soldier | Soldat | 1 | 1 | 10 | barrack |
| berserker | Berserker | 1,5 | 0,3 | 12 | forskningscenter 1, upplåsning 50 guld, **1 min** |
| shield | Sköldgrabb | 0,5 | 1,5 | 12 | forskningscenter 2, upplåsning 50 guld, **1 min** |
| siege | Siegeman | 2 | 1 | 30 | forskningscenter 3, upplåsning 100 guld, **1 min** |
| draug | Draug (plural draugar) | **0,9** (1 före v51) | 0,5 | 5 + 1 lik | krypta |

- **Forskningscentrets upplåsning** tar **1 minut** (`unlockMinutes` 1 sedan v50, 2 före det; 15 s i tutorialbana 2–5).
- **Barracken:** kö per by (`tq`), betalas direkt. Barracken tränar inte draugar.
- **Kryptan** (`raise {count}`):
  - draugar för 5 guld + 1 lik styck,
  - med **Kloning** blir resten utan lik **10 guld** styck,
  - egen kö (`town.cq`).
- **Verkstaden:**
  - förbättrar `attack`, `defense`, `soldier`, `berserker` och `shield` med **+8 % per nivå** (`researchBonusPerLevel` 0,08 sedan v48; 6 % före det, 4 % före v25), upp till verkstadens nivå,
  - kostnad `round(40 × 1,5^(L−1))`,
  - tid L × **1,4 min** × 0,9^(verkstadsnivå − 1),
  - kö 5, nivåerna ligger på spelaren (`p.up`).
- **Ordningar:** `ATK = berserker, soldier, draug, shield` och `DEF = shield, soldier, berserker, draug` (används av spelaren). Bottarna har egna ordningar (3.11). Siegemen väljs aldrig automatiskt.

### 3.9 Erfarenhet och färdigheter (talangträd)
- **Erfarenhet:** 2 per dödad fiendetrupp (båda sidor får), 1 per dödad neutral eller bandit i ett läger.
- **Nivå:** `expToNext(L) = round(10 × 1,2^L)` (`expGrowth` **1,2** sedan v47; 1,3 före det, 1,5 före v27). Varje nivå ger 1 färdighetspoäng (ljudet `levelup`).
- **Tre träd med tre tiers:**
  - tier 2 kräver **3 poäng** i trädet (`tierPoints`),
  - tier 3 kräver **6**,
  - tier 1–2 har max 3 nivåer, tier 3 max 1.
  - Funktioner: `skillBlock`, `treePoints`, `tierNeed`.

| Träd | Tier | Nyckel | Namn | Effekt |
|---|---|---|---|---|
| attack | 1 | atk | Blodtörst | +8 % anfallspoäng per nivå |
| attack | 1 | grim | Dödsångest | +20 % lik per nivå |
| attack | 2 | blitz | Snabbfotad | anfallssteget 25 % snabbare per nivå |
| attack | 2 | bridge | **Fribo** | en ruta du tar kan inte anfallas av andra spelare på **30 s per nivå** (`t.safeUntil`, skalas med tempot). Anfall som redan är på väg vänder (logg `bounce`). Sköld med nedräkning på kartan och i rutpanelen. |
| attack | 3 | vet | Stridsduglig | ignorerar utposternas platta försvar och halva murbonusen. **Spelarens anfall pulserar rött på kartan** för alla (sedan v50). |
| attack | 3 | auto | **Klappat och klart** | en ruta du tar blir **din direkt med en gratis utpost nivå 3** (inte kullen); loggen får `auto` |
| defense | 1 | def | Hårdhudad | +8 % försvarspoäng per nivå |
| defense | 1 | wire | Järnspikar | +1 platt försvar per nivå på alla dina rutor, byn inräknad. **Syns som järnspikar på kartan** vid ägarens utposter, kullen och byn (2–5 spikar efter nivå, `drawSpikes`), och som etiketten "Järnspikar +N" i rutpanelen (sedan v50). |
| defense | 2 | move | En för alla, alla för en | förflyttningar 25 % snabbare per nivå |
| defense | 2 | again | **En gång till!** | 0,3 lik per nivå för varje draug som dör när du försvarar dig (logg `revD`) |
| defense | 3 | dead | Mur av döda | draugar +0,5 i försvar |
| defense | 3 | alone | **Ensam är stark** | när du försvarar dig (rutor och by) ignoreras **50 %** av anfallarens bonus för överlägsenhet (`sup: 0.5` i loggen) |
| economy | 1 | eco | Guldpost | utposterna +10 % guld per nivå |
| economy | 1 | mine | Gruvdrift | alla dina guldgruvor (by och karta) +5 % per nivå |
| economy | 2 | loot | Som ny! | 2 guld per nivå för varje fiendetrupp du dödar |
| economy | 2 | leech | **Gruvtjuv** | 30 % per nivå av guldet från **andra spelares** gruvor som gränsar till en ruta du äger (`leechAt`, `leechGph`); ägaren förlorar inget. Inte från lagkamrater. |
| economy | 3 | build | Byggmästare | utposter och murar 30 % billigare, utposterna 2 nivåer till (`extra: 2`) |
| economy | 3 | clone | **Kloning** | draugar utan lik för 10 guld styck |

### 3.10 Anfall, förflyttning, reträtt och strid

**Anfall och förflyttning**
- **Anfall:**
  - Målet måste **gränsa till en ruta du kontrollerar** (i lagspel räcker en **lagkamrats** ruta, `passable`), eller ligga två steg från ditt utkikstorn nivå 2.
  - Trupperna kan skickas från byn eller vilken ruta som helst där du har trupper (även en lagkamrats ruta där du parkerat).
  - Vägen (`route`) går bara genom egna rutor och i lagspel lagkamraters rutor (`passable`), utom start och mål.
  - `attackBlock` nekar bland annat: en lagkamrats ruta ("Ni är i samma lag."), Fribo, immunitet.
- **Tider:**
  - varje steg **15 s**, sista steget in i ett anfall **30 s**,
  - Snabbfotad gör anfallssteget 25 % snabbare per nivå,
  - En för alla gör förflyttningar 25 % snabbare per nivå,
  - siegemen mot en by går i **halv fart**.
- **Efter ett anfall:** de överlevande går till **närmaste ruta du kontrollerar** (`nearestOwn`; i lagspel även lagkamraters rutor utom byar; vid lika avstånd rutan de kom ifrån), annars hem.
  - Undantag: **"Stanna och försvara"** (`stay: true`, inte mot byar). Valet är förvalt så länge spelaren har det ikryssat (`stay:v1`).
- **Förflyttning** till en egen ruta (eller en lagkamrats, 3.14): trupperna stannar där. Är rutan inte din (eller lagkamratens) vid ankomst går de till närmaste egna ruta (logg `moveFail`).
- **Kalla hem:** `recall {tile, half?}` och `recallAll` (även parkerade trupper hos lagkamrater).
- **Fiendens trupper på väg hem** efter ett anfall mot dig syns för dig: armén får `seen: [pid]`.
- **Fribo-skydd:** ett anfall mot en ruta som skyddas av Fribo blockeras (`attackBlock`). Anfall som redan är på väg vänder utan strid (logg `bounce`).

**Strid** (`battleUnits(s, aU, dU, aMul, dMul, dFlat, dKind, aSup)`)
- **Poäng:** `aPow = Σ antal × anfall × bonus` och `dPow = Σ antal × försvar × bonus + platt försvar`.
- **Överlägsenhet:** den starkare sidan får skillnaden adderad (10 mot 5 blir 15 mot 5).
  - `aSup` = hur stor del av **anfallarens** överlägsenhet som läggs till: 1, eller **0,5 mot Ensam är stark**.
  - `tileDefense(s, i, full, att)` returnerar `{mul, flat, sup}`. Skicka alltid `def.sup` vidare, även till `fillAttack(..., dFlat, aSup)`.
- **Förluster:**
  - Varje sida förlorar andelen motståndarens poäng delat med de egna, högst allt, avrundat nedåt, fördelat på trupptyperna.
  - Den svagare sidan förlorar alltid allt.
  - Överlägsenheten avgör alltså inte vem som vinner, bara förlusterna.
- **Anfallsbonus** (`attackVec`): 1 + verkstadens anfall (8 %/nivå) + Blodtörst (8 %/nivå) + verkstadens trupptypsnivå (8 %/nivå för soldat, berserker, sköldgrabb).
- **Försvarsbonus** (`tileDefense`, `defenseVec`): motsvarande för försvar (Hårdhudad 8 %/nivå), plus utpostens mur, kullens bonus (3.10 Kullen) och i en by byns mur (+8 %/nivå).
- **Platt försvar:** utposten +1/nivå, Järnspikar +1/nivå på alla dina rutor (byn inräknad), startbyn +2.
- Stridsduglig: dina anfall ignorerar utposternas platta försvar och halva murbonusen.
- **Lagkamraters trupper på rutan** försvarar med **sina egna** bonusar plus rutans mur och kulle. `tileDefense` räknar ett **viktat medel per trupptyp** så att försvarspoängen blir summan av allas. Förlusterna fördelas efter hur många av varje typ var och en hade (`splitLoss`); lik och statistik går till var och en. Försvarets exp går bara till ägaren.
- **Prognosen** (`needs`/`forecast` i UI) räknar sedan v49 med **alla bonusar som i den riktiga striden**, även **försvararens verkstad** (`tileDefense(S, idx, true, p)`). Testat: prognos 11,7 mot verklig 11,66 i försvar, samma förluster. Tidigare räknades försvararens verkstad bort med flit. Andra spelares `up` skickas därför i onlinevyn.
- **Lik:** varje stupad trupp som inte är en draug ger ägaren ett lik (`p.corpses`, `addCorpses(s, p, lossU, defending)`), +20 % per nivå Dödsångest. Med En gång till! ger döda draugar i försvar också lik.
- **Fältslag** (`fieldBattles`, körs i `step()` före ankomsterna). Två fiendeanfall möts:
  1. när de går **samma vägsträcka från var sitt håll** och tillsammans har gått hela sträckan, eller
  2. när de **anfaller varandras startrutor** (`a.from === b.to && b.from === a.to`) längs olika vägar, när summan av hur stor del av hela restiden var och en har gått når 1. Det gäller även byar och rutor som inte är grannar.
  - Båda slåss med **anfallspoäng**, utan murar och utposter (`fieldBattle`, logg `field`). De överlevande fortsätter mot sitt mål.
  - **Aldrig mellan lagkamrater** (`ally`).

**Startbyarna, plundring och siegemen**
- Kan **anfallas från en ruta bredvid** men **aldrig tas**. Lagkamraters byar kan inte anfallas, och man kan inte parkera i dem.
- **Försvarare:** trupperna hemma (`town.hu`), **2 i grundförsvar** och byns mur. Ensam är stark gäller även i byn.
- **Plundring:** vinner anfallaren bär de överlevande **5 × sitt grundanfall** i guld (`carryCapacity`). Bytet följer armén hem (logg `lootHome`).
- **Siegemen** (`siegeHit`):
  - Vinner anfallet sänks byns högsta byggnad **en nivå för varje siegeman som överlever**, slumpat bland de högsta.
  - Anfallaren får **halva kostnaden** för de rivna nivåerna i bytet.
  - Guldgruvan går aldrig under sin startnivå. En byggnad på nivå 0 lämnar sin tomt.
  - Logg `raid.siege = {key, level, drop, gold}`.
- Immuna spelares byar (veckospelet) syns med en sköld.

**Kullen**
- Kullen har ingen utpost och ingen mur. Den som vinner där kontrollerar den direkt (`owner`, `t.held = s.time`).
- **Försvarsbonus** (`hillDef`): **+10 %** när man tar den, sedan **−2 procentenheter per minut**, lägst **−50 %**. I veckospelet −1 procentenhet per timme (`week.hillDef`: `every` 3 × tempot 20 = 60 min).
- Bonusen visas på kartan som en grön eller röd skylt med sköld till vänster om kullen.

**Dimma och synlighet**
- **Vem som äger en ruta syns alltid.**
- **Antalet trupper** syns bara (`canSee`):
  - på egna rutor (`owner` eller `occ`),
  - på grannar till rutor du kontrollerar,
  - två steg från ett eget utkikstorn,
  - på kullen,
  - i lagspel: allt som **lagkamraterna** ser (delad dimma).
- **Andras arméer** (`armyVisible`):
  - anfall syns när start eller mål syns,
  - förflyttningar (och lägeranfall, `kind: 'camp'`) syns först på sista steget,
  - arméer med `seen` som innehåller dig syns alltid för dig,
  - lagkamraters arméer syns alltid (utan innehåll online).
- På kartan visas trupperna som **symboler per trupptyp med antal**, staplade lodrätt (`drawUnitStack`), även för fiender du ser.

### 3.11 Bottarna
Bottarna använder bara `apply()`. **De bygger inte utkikstorn och använder inte siegemen eller Kloning.** Sedan v50 bygger de **krypta** och använder **draugar**.

**Profiler** (`cfg.rivals`, oförändrade sedan v32)

| Fält | Lätt | Normal | Svår |
|---|---|---|---|
| thinkSeconds | 25 | 12 | 8 |
| raidFrom (minut) | 20 | 6 | 3 |
| margin | [0,2] | [1,3] | [1,4] |
| maxAttacks | 1 | 2 | 3 |
| defend / research / lab | nej | ja | ja |
| goldBonus | 0,8 | 1 | 1,3 |
| gather, gatherW | 0 | 1, 0,8 | 2, 1,2 |
| reinf | 0 | 0,3 | 0,4 |
| memHold, memFade | 0,5, 1 | 1,5, 1,5 | 2, 2 |
| aggro | 0 | 0,5 | 1 |
| rotate | 2 | 3 | 5 |
| army | [8, 0,4] | [10, 0,5] | [14, 0,9] |
| barr | 20 | 15 | 5 |
| postCap | – | – | [2, 25] |
| camp (fälttåg, inte banditläger) | – | from 15, reach 0,8, 8 min | from 8, reach 1, 6 min |

**`botThink`** – ordning: minne → färdigheter → utposter → (lag: hämta parkerade trupper, 1a) → (banditläger, 1b) → försvar → ekonomi → anfall (direkta, samlingar, fälttåg) → vakter.

**Färdighetsplan:** eco, atk, eco, atk, eco, atk, blitz, mine, def, mine, def, mine, build, def, loot, leech, blitz, wire, loot, bridge, leech, blitz, wire, loot, leech, bridge, wire, vet, bridge, auto, move, move, move, alone. Botten tar den första som går att lära. Bottar når sällan de sena i en timmesmatch. De tar inte grim, dead, again eller clone.

**Anfall:**
- Bara när `fillAttack` (med `def.sup`) visar att anfallet vinner mot uppskattat försvar (`defGuess`).
- Ordningen (`ORD`) är **`draug, berserker, soldier`** (v50; draugar först eftersom de ger mest anfall per guld). I nödläge (`botPanic`) `ATK` med sköldgrabbar.
- Siegemen används inte.

**Försvar utan berserkers (v50):**
- `BDEF = shield, soldier, draug` (bottarna förstärker och vaktar aldrig med berserkers).
- `BKEEP = shield, soldier, draug, berserker` (berserkers stannar sist som vakt och blir lediga för anfall).
- Håller en hotad ruta ändå inte flyttar boten berserkerna därifrån till närmaste egna ruta som inte anfalls.
- Vakter (steg 5) räknar bara försvarstrupper (`defN`).
- **Träningsmix:** `botEconomy(s, p, tw, prof, act, rnd, min, needDef)`. `needDef` = vakterna gränsen behöver. Har gränsen för få försvarare (sköldgrabbar + soldater + draugar) tränas sköldgrabbar (eller soldater) i stället för berserkers; annars som förut (sköldgrabbar upp till 3 + minut/4, sedan 70 % berserkers).
- Resultat: andelen berserkers bland försvararna sjönk från 10 % (normal) och 32 % (svår) till 0–0,6 %. Nya normala bottar vann 15 av 24 matcher mot två gamla, svåra 8 av 24 (= lika bra).

**Draugar (v50):**
- Krypta byggs när boten har minst 5 lik; nivå 2–3 vid 12 × nivå lik.
- `raise` före träningen: varje lik blir en draug för 5 guld (högst 12 i kön).
- Mätning: draugar var 33 % (normal) och 12 % (svår) av de anfallande trupperna, och liken tog nästan slut.

**Banditläger:** bottarna rensar sina läger när trupperna på en av lägrets rutor eller en närliggande ruta räcker (cirka 70 % av lägren rensas).

**Lag:** bottarna är lagmedvetna (`ally`): `hostileNear`, `threatAt`, `hostile`, `botMemory`, `hillOwner`, `enemyNear` och `botPanic` (med `teamVp`) räknar bara fiender. Trupper som hamnat på en lagkamrats ruta skickas till närmaste egna ruta (bottarna använder bara egna rutor). Bottarna parkerar inte själva hos lagkamrater.

**`p.oldBot`** (bara för jämförelser): botten beter sig som före v50 (inga draugar, inga krypta, gamla ordningar).

**Simulera:** bot mot bot: `createGame({seed, rival:'hard', rivalCount:2|3})`, sätt `s.players.p1.bot = 'hard'`, kör `E.step(s)` till vinnare eller 150 min och mät loggen. Jämför alltid mot en kopia av förra motorn.
- Senaste mätningar: timmesmatcher (3 bottar, normal) på 61–71 minuter (snitt cirka 64–68); svåra cirka 58 minuter; cirka 1 fältslag per match; cirka 17 banditläger per match, varav cirka 70 % rensas.
- Lag (v51): 2 svåra mot 4 normala med mål 100 × 2: lag 2 vann 10 av 10 på 41–50 min. 3 mot 3 normala med mål 100 × 3: lag 1 vann 16 av 30 (ingen fördel), 68–76 min.
- Dagens bana: en svår bot i spelarens plats vann 5 av 7 banor på 48–67 min.

### 3.12 Veckospelet (`cfg.week`, `s.week = true`)
- **Kartan:**
  - 10 byplatser, **23 rutor per plats** (`regionsPerSlot` 23 sedan v53; 18 i v48–v52, 15 före det).
  - Tomma platser är hav (`s.map.active`, `tile.off`). Basen finns alltid. Platserna fylls som en stjärna.
  - Kartan tar 1–2 s att skapa.
- **Nya spelare och bottar** (`addWeekBot`):
  - `handicap = 1 + 0,2 × hela dagar sedan start`,
  - efter första timmen immun i 6 timmar (`immuneUntil`).
- **Tempo** `pace = 20`:
  - `mul`: träning ×0,5, forskningscentret ×0,5, verkstaden ×0,3, anfall ×0,5, förflyttning ×0,4,
  - guld visas per timme,
  - `stepMs` 2 000.
- **Byggen tar tid:** `min(12, 0,6 + 0,6 × (nivå − 1))` minuter, kö 2 (`town.bq`).
- **Slut:** efter 7 dagar vinner den med flest vinstpoäng (`endWeek`).
- **Lokalt läge:** under Spela online (Veckoserver: bottar 0/3/5/9, nivå, Fortsätt, Starta nytt). `catchUp(ms)` räknar ikapp frånvarotid (överlägget `ov-catch`).
- **Timer på egna arméer:** i veckospelet visas tiden kvar i en bricka bredvid dina egna anfall och förflyttningar på kartan (bara dina egna, sedan v53).
- **Hastigheter** 1/5/15/30/100× (bara för test).
- **Inga banditläger** i veckospelet.
- Hastighetsknappen och Lägg till bot finns bara för test och ska bort när veckospelet går live.
- Loggen i veckospelet sparar inte händelser som bara rör bottar.

### 3.13 Online (2–8 spelare, P2P)
- **Värden** är `p1` och kör motorn. Var 500:e ms skickar den varje gäst en vy med dimma (`encodeView(S, pid, logFrom)`). Gästen bygger ett tillstånd med `decodeView` och kör inte motorn.
- **Vyn:**
  - Rutor: `[ägare#, ockupant#, ägarens truppantal (UNIT_KEYS-ordning; i byar trupperna hemma) om synligt annars 0, post ? [lvl, wall, tower] : 0, by?1:0, held|null, mineLvl, safeUntil|0, lagkamraters trupper [[spelare#, truppantal]] om synligt annars 0]`.
  - `tm: 1` om spelet har lag; `cp: [[id, a, b, n]]` = **bara mottagarens egna** banditläger.
  - Andras byar bara med namn, ägare, mur och vilka byggnader som finns (`VIS_BLD`).
  - Andras arméer utan innehåll och bara när de syns. Lägeranfall (`kind: 'camp'`) skickas som `'move'` till andra.
  - Spelarnas fält för andra: id, name, villageName, color, hi, bot, avatar, village, towns, vpMs, level, skills, **up** (verkstaden, för prognosen), **team**, immuneUntil.
- **Meddelanden:**
  - gäst → värd: `hello {v: PROTO, …}`, `act`, `bye`, `ava {a}` (avatar i lobbyn), `team {t}` (lag i lobbyn),
  - värd → gäst: `room`, `deny`, `start`, `view`, `res`, `end`.
- **`PROTO = 19`.** Höj när vyn eller meddelandena ändras, när `UNIT_KEYS` ändras, eller när reglerna ändras så att olika versioner inte kan spela ihop (nya färdigheter, nya fält i strid). En gäst med annan `PROTO` nekas. (v52 ändrade vyn för lägren utan att höja `PROTO`; värd och gäster bör ändå ha samma fil.)
- **Lobbyn:**
  - upp till **8 spelare** (`MAXP`) och 8 färger (`playerColors`),
  - **avatarer** (12 st, `AVAS`, `avatarSVG`, `renderAvaPick`; den valda sparas i `avatar:v1` och används även i singleplayer),
  - värden väljer **poängmål** 25–500 i steg om 25 (`VP_STEP`), hastighet och bottar och kan pausa,
  - **Två lag** (3.14),
  - gäster återansluter med token, och värden kan fortsätta ett sparat onlinespel.
  - `lobbyInfo` (lobbylistan) har `teams`, och listan visar "· två lag".
- **Transport:** Supabase Realtime bara för lobbylistan och WebRTC-signaleringen (2.5). Resten går P2P.
- **Lokalt test:** `?lokal` använder `BroadcastChannel` mellan flikar.

### 3.14 Lag (sedan v49, utökat i v51–v52)
- **Lobbyn:** värden kryssar i **Två lag** (`#onTeams`, `setLobbyTeams`). Då hamnar människorna i Lag 1 och bottarna i Lag 2 (finns inga bottar delas människorna upp).
  - Varje spelare byter själv lag med knappen **Till Lag X** på sin rad (`lobbyTeam`; gästen skickar `team`). Värden flyttar bottarna. Värden kan inte flytta gäster.
  - Nya människor hamnar i laget med minst människor (lika: Lag 1), nya bottar i laget med minst spelare (lika: Lag 2) (`newTeam`).
  - Spelet kan bara startas om båda lagen har minst en spelare (`teamsOk`).
  - Raden visar "Två lag · 100 × 2 = 200 vinstpoäng för laget".
  - På smala skärmar hamnar knapparna på en egen rad under namnet (`.stand.with-ava.tm`).
- **Motorn:** `createGame({humans: [{…, team}], teams: true})` sätter `s.teams = true` och `player.team` (0/1).
  - `teamOf`, `ally(s, a, b)` (samma spelare eller samma lag), `teamVp`, `teamColorIdx` (`TEAM_COLS`: lag 1 varma färger 0, 4, 5, 7; lag 2 kalla 1, 6, 3, 2).
  - Lagkamraterna får byplatser i följd.
  - **Vinst:** lagets `vpMs` tillsammans ≥ `vpToWin`; `s.winner` = lagets bästa spelare, `s.winTeam`, logg `win {team}`.
  - **Mål:** `cfg.vpToWin × antalet spelare i det minsta laget` (×2, ×3, ×4; sedan v51).
  - Inga anfall, fältslag eller Gruvtjuv mellan lagkamrater; delad dimma.
- **Parkera hos lagkamrater (v51):**
  - `parkable(s, t, pid)`: lagkamratens ruta (ägd eller ockuperad), inte byn.
  - `standsOn(s, t, pid)` = egen ruta eller parkerbar. `passable(s, t, pid)` = egen eller lagkamrats ägda ruta (för vägar).
  - Trupperna ligger i `t.al = { pid: U }`. `syncTile` räknar dem i `t.troops` och tar bort tomma poster.
  - `srcUnitsOf(s, i, pid)` ger en spelares trupper på rutan (skapar `t.al[pid]` vid behov). `join(s, idx, u, pid)` lägger till dem.
  - `armyUnits` räknar parkerade trupper.
  - Ett anfall som når en ruta som en lagkamrat hunnit ta slår sig ner där. Logg `allyHeld` finns kvar för fallet med en lagkamrats by.
- **UI:**
  - Rutpanelens läge `'ally'`: text om lagkamraten, "Dina trupper här", försvarspoäng, Flytta armé och Kalla hem, och "Flytta trupper hit".
  - Egna rutor visar "· lagkamrater: …" om lagkamrater står där.
  - Taggen i rutpanelen och ställningen visar "· lagkamrat".
  - Trupper-fliken listar lagkamraters rutor där du har trupper som "Lagkamratens ruta".
  - Flytta armé: målen visar "· lagkamrat" eller "· anfall". (Felet att Flytta armé stängdes direkt på en lagkamrats ruta rättades i v52: `updateFwd` använder `standT`.)
  - HUD: lagets poäng och motståndarlagets som en mätare ("mot X"). Ställningen: lagen först (poäng tillsammans, takt, namn), sedan spelarna med "Lag N". Vinst- och förlustrutan gäller laget ("Ert lag (…) nådde …").
  - Hjälpare i UI: `teamName`, `isAlly`, `teamIds`, `standT`.

### 3.15 Tutorialen

**Motorn**
- `createGame({tutorial: n})` → `tutorialGame(opts)`.
- `TUT_GAMES` har seed, rivaler och poängmål per bana.
- `s.tut = {level, done: [], …}` plus banans fält: `target`, `mine`, `path`, `stage`, `attackAt`, `enemy`, `occ`, `front`, `held`, `sent`, `moved`, `hadHill`.
- Banorna 2–5 har passiva bottar (`'idle'`).
- **All truppträning går dubbelt så fort i bana 1–7:** 10 s i bana 1–3, 15 s i bana 4, 12,5 s i bana 5, 30 s i bana 6–7, kryptan 5 s.
- Bana 2–5: forskningscentrets upplåsning 15 s.
- Bana 0–5 använder den gamla kartstorleken (12 per spelare).

**Banorna** (`TUTS` i `ui.js`)

| Bana | Namn | Innehåll |
|---|---|---|
| 0 | **Snabbtutorial** (`tour: true`) | 22 steg med Nästa och Tillbaka. Varje steg öppnar sin vy själv (`go`) och markerar: HUD, byn och byggnaderna, trupptyperna, kartan, anfall, utposter, gruvor, Flytta armé, kullen, andra spelare, hur strider fungerar (med en riktig försvarsrapport), rapporter och färdigheter. Startläget är en färdig by med två rapporter. Avslutas med **Spela ensam**. |
| 1 | Grunderna | guldgruva, barrack, 3 soldater, anfall på 1 bandit, utpost, utpost nivå 2. Inga fiender. Texten om guldgruvan räknas fram (`E.goldPerMinAt`). |
| 2 | Forskning och expansion | forskningscenter, berserkers, 5 rutor, Flytta armé, grannarna och dimman |
| 3 | Vinstpoäng och kullen | vinstpoäng, 8 berserkers, ta en annan spelares guldgruva, tempo 2×, 12 berserkers, ta kullen |
| 4 | Försvara kullen | nedräkning 20 min. Barrack 3, forskningscenter 2, sköldgrabbar, verkstad 2, försvar 2, sköldgrabbar 2, 20 sköldgrabbar, flytta till kullen, håll den (`wait: true`), läs rapporten. Startguld 750. Anfallet (10 berserkers och 7 soldater) skickas av `tutTick` och förlorar mot 20 förbättrade sköldgrabbar. Faller kullen visas Försök igen. |
| 5 | Belägring | forskningscenter 3, siegemen, 4 siegemen, samla armén vid fiendens by, sänk 3 nivåer, plundringsrapporten |
| 6 | Första matchen | mot 2 normala bottar, först till **50**, uppdragen som tips |
| 7 | Mästarprovet | mot 2 svåra bottar, först till 100, 4 tips |

Texterna i verkstadsuppdragen säger **+8 %** per nivå.

**Ett uppdrag**
- Fält: `{id, title, text, check(), hl(), tile(), go(), ack?, prog?(), wait?}`.
  - `title` och `text` är `LX(sv, en)` eller funktioner.
  - `hl()` ger CSS-väljare eller element som får klassen `.tut-hl` (pulserande blå ram).
  - `tile()` ger rutan som får en pulserande blå ring på kartan.
  - `wait: true`: uppdraget är att vänta (bana 4 "Håll kullen").
- `tutTick()`:
  - bockar av uppdrag i ordning,
  - spelar `unlock` per uppdrag och `levelup` per bana,
  - kör bana 4:s anfall,
  - uppdaterar kortet,
  - visar `ov-tut` när banan är klar (bana 6–7 via `showWin`).
- **Tempotips (v47):** när spelaren väntar på något (`tutWaiting(m)`: träning, kryptkö, upplåsning, förbättring, bygge, egna trupper på väg eller `wait`) visas `#tutTip` ("Tips: medan du väntar kan du snabba upp spelet med + bredvid klockan") och `#speedUp` pulserar. `ui.tutWait` håller kvar läget tills uppdraget är klart. Tipset försvinner vid 5× i bana 1–5 och vid 2× i bana 6–7, och visas inte i snabbtutorialen.
- Startskärmen ritar korten med `renderTutPane()`; en påbörjad bana kan fortsättas.

**Kortet på mobil (< 960 px)**
- `#tut` ligger **ovanpå** spelet (`position: fixed`):
  - överst över resursraden som standard,
  - nederst (`.dock-bottom`) när det markerade sitter i HUD,
  - som en smal list under HUD (`.mini`) när det är hopfällt,
  - **under resursraden** (`.below`) medan spelaren väntar, så att `−`/`+` bredvid klockan syns (v47; `ui.tutWaitNow`).
- `tutDock()` sätter `--hudH` och `--tabH`.
- `tutReveal(el)` rullar det markerade till den fria delen och `tutFrame(i)` flyttar kameran.
- "Visa mig" fäller ihop kortet bara när rutpanelen är öppen på kartan.

### 3.16 Banditläger (v51, flyttade till gränser i v52)
- `cfg.camp = { from: 7, every: 2, chance: 0.05, perMinutes: 8 }`.
- `s.nextCampAt` (inte i veckospelet). Var annan minut från minut 7 (`campRound`): varje ruta som en spelare kontrollerar (inte byar och kullen) har **5 %** chans. Vid träff väljs en slumpad granne som samma spelare äger (byn räknas, inte kullen) där det inte redan finns ett läger på den gränsen.
- **Antal banditer:** `1 + floor(minut / 8)` när lägret dyker upp.
- `s.camps = [{id, pid, a, b, n, at}]`. `campById(s, id, pid)` (bara om ägaren fortfarande äger båda rutorna), `campsOf(s, pid)`, `campPos(s, c)` (mitt mellan rutornas mittpunkter).
- **Bara ägaren ser lägret.** Tar någon annan en av rutorna försvinner lägret (kontrolleras i `step`).
- **Anfall:** `send {from, to: from, units, camp: id}` → `campPlan(s, pid, from, c)`: väg genom egna rutor (och lagkamraters) till den närmaste av lägrets två rutor, sedan ett anfallssteg ut till gränsen. Från en av lägrets rutor: bara anfallssteget (30 s).
  - Armén: `kind: 'camp'`, `camp`, `cx`, `cy`. `armyPos` låter sista steget gå ut till lägret.
  - `campBattle`: som mot en neutral ruta (multiplikator 1, inget platt försvar): 5 guld och 1 exp per dödad bandit. Logg `battle` med `camp: true`, `cleared`, `ca`, `cb`, `left`, `back`.
  - **Trupperna kan inte stanna:** de överlevande går tillbaka dit de kom ifrån (`campReturn`).
  - Finns lägret inte längre vid ankomst går trupperna tillbaka.
- **UI:**
  - Kartan: ett tält med fladdrande eld och en banditbricka med antalet (`drawCamp`), ritat i `drawMarks` för `viewer`. Det valda lägret får en pulserande guldring.
  - Tryck på tältet (`campAt`) → `selectCamp(id)`: `ui.camp = id`, `ui.sel = c.a`, rutpanelens läge `'camp'` med rubriken "Banditläger · Bara du ser det", "Mellan A och B", antal banditer, guld och exp per bandit, förklaring och **Anfall banditerna**. Från-listan visar "(vid lägret)" för lägrets rutor.
  - Prognosen: "Lägret: Rensas/Räcker inte", "+X guld · +Y exp", "N trupper går tillbaka till …". Vägen ritas till lägret.
  - Lägrets rutor visar en rad "Banditläger vid gränsen mot X: N banditer" med knappen **Visa lägret** (`camp-sel`).
  - Rapporter: "Ett banditläger med N banditer har slagit läger på gränsen mellan A och B …" och stridsrapporten "Lägret rensat"/"Avvärjt".
  - Försvinner lägret medan panelen är öppen stängs panelen.

### 3.17 Dagens bana och topplistan (v53)
- `CONFIG.daily` (index = `Date.getDay()`, 0 = söndag), fasta frön:

| Dag | Namn | Frö | Bottar |
|---|---|---|---|
| Sön | Söndagsstormen | 7707 | lätt, normal, normal, svår, svår |
| Mån | Lugn start | 7101 | lätt |
| Tis | Grannfejden | 7202 | normal, normal |
| Ons | Mot den starke | 7303 | svår |
| Tor | Trängsel | 7404 | normal × 3 |
| Fre | Fredagsfejden | 7505 | svår, svår |
| Lör | Kaos | 7606 | normal, normal, svår, svår |

- `createGame({daily: dag, villageName, avatar})` ger samma karta för alla (kontrollerat). `s.daily = {day}`. Med fler än två rivaler används `playerColors`.
- Dagen räknas i telefonens lokala tid (`todayD()`). En påbörjad bana behåller sin dag.
- **Startskärmen:** `renderDailyBox()` i `#dailyBox` (Spela ensam): dag, namn, bottar (`dailyBots`, till exempel "4 bottar (2 normala och 2 svåra)"), ditt bästa, **Fortsätt dagens bana**, **Spela dagens bana**/**Börja om** och **Topplista**.
- **Poäng:** snabbaste seger i **speltid** (`S.endedAt`), så hastigheten spelar ingen roll. Bara vinster.
- **Vinstrutan:** `#winDaily` visar din tid och personbästa (`DBEST_KEY`), ett namnfält (förifyllt från `name:v1`) och **Spara på topplistan** (`submitDaily`). Efter sparning visas placeringen och **Visa topplistan**. `best:v1` uppdateras inte av Dagens bana.
- **Topplistan:** överlägget `ov-daily` med flikar Mån–Sön (`#dbTabs`, dagens flik har guldkant), info om banan, listan `#dbList` (topp 20, guld/silver/brons-prickar, namn, datum, tid) och förklaringen. Varje namn visas en gång med sin bästa tid (`boardTop` hämtar upp till 300 rader och tar bort dubbletter på klienten).
- **Supabase:** tabellen `gp_daily` (2.5). Funktioner: `dailySb`, `boardRows`, `boardTop`, `boardAdd` (`insert {day, name, ms, ver: 'v53'}`), `boardErr` (saknad tabell, saknad behörighet, eller "Kunde inte nå topplistan"). Med `?lokal` används `dailylocal:v1`.
- Händelser: `daily-play`, `daily-continue`, `daily-board` (med `data-day`), `daily-day`, `daily-close`, `daily-submit`.

### 3.18 Språk (svenska och engelska)
**Funktioner**
- `TR('svensk text')`: engelska ur `GP_EN`.
- `LX(sv, en)`: direkt, används för längre texter som tutorialen och inforutorna.
- `TE(msg)`: motorns felmeddelanden (även mönster i `GP_EN_PAT`).
- `translateDom`: byter fast text i `body.html` mot `GP_EN_BODY`.

**`i18n.py`** (följde inte med)
- `python3 i18n.py`: listar saknade texter (TR och fast text i body.html).
- `python3 i18n.py add fil.json`: lägger till `{"svensk": "engelsk"}`.
- `python3 i18n.py prune`: tar bort oanvända poster.
- Skriptet använder `strings.js`, som kräver acorn: `/opt/npm-tools/node_modules/acorn` (npm-installationer kan vara blockerade).
- Sex poster listas alltid och kan ignoreras: `+0/min`, `+60/h`, `English`, `Guld & Potatis`, `Språk · Language`, `Svenska`.

**Motorns felmeddelanden:** nya meddelanden (till exempel `'Ni är i samma lag.'`, `'Det finns inget banditläger där.'`) läggs också i `GP_EN`. Ny text i fast markup sätts hellre från JS med `TR` än i `body.html`.

### 3.19 Gränssnittet

**Layout**
- **Mobil:** HUD överst, tutorialkortet (svävar, 3.15), vyn och flikraden längst ned.
- **Dator (≥ 960 px):** sidopanel till vänster (Karta-fliken döljs) och kartan alltid synlig till höger. Rutpanelen `#sheet` flyter nere till höger.
- **Grid-områden:**
  - mobil `"hud" "tut" "main" "tabs"`,
  - dator `"hud hud" "tut map" "tabs map" "side map"`.

**HUD**
- Nivåchip → Färdigheter, bynamn, klocka, `−` / hastighet / `+`, paus, meny.
- Tre statistikrutor med bakgrundsbilder och tonad färg:
  - **guld** `#st-gold` (kista),
  - **trupper** `#st-army` (sköldar och hjälmar),
  - **vinstpoäng** `#st-vp` (kullen med fana) → ställningen. Med lag: lagets poäng och "mot X".

**Flikraden**
- Byn, Karta, Trupper, Rapporter, Färdigheter med **färgglada ikoner** (`tab-village`, `tab-map`, `tab-troops`, `tab-reports`, `tab-skills`, viewBox 32):
  - vikingaby, gammal karta, svärd och sköld, skriftrulle, gyllene stjärna.
- Ovald flik har dämpade färger, vald flik ett guldsken.
- De gamla enfärgade `t-*`-symbolerna används fortfarande på andra ställen (knappar, listor, nivåchip). Ändra inte dem till färg.

**Byn**
- **Byscenen** (`#vscene`, canvas plus knappar `.plot[data-plot=N]` och `.wall-btn`).
- Tryck på en ledig tomt → byggmenyn `#vbuild`. Tryck på en byggnad → `#ledger`.
- **Byggnadsraderna** (`.bld`) är kort med en egen bild till höger (`bg-<byggnad>`).
- **Forskningscentret** (`labHTML`/`updateLab`): ett kort per trupptyp (`.res-row.card-row[data-unit]`) med bild (`bg-u-<typ>`).
  - **Soldaten** visas också, med "Från början · Tränas i barracken".
  - Varje kort har en **inforuta** (`<details class="lore">`, `unitLore(k)`) med kuriosa. Siegemannens ruta förklarar också hur han fungerar.
- **Verkstaden** (`researchHTML`): kort per förbättring med bild (`bg-r-attack`, `bg-r-defense`, `bg-u-<typ>`).
- **Kryptan** (`cryptHTML`/`updateCrypt`/`cryptCalc`): räknar med Kloning för Max och kostnad.

**Karta och rutpanel**
- **Kameran:** kan dras förbi kanterna. Minst 65 % av kartan, eller av vyn, syns alltid (`CAM_KEEP` i `clampCam`).
- **Rutpanelen** (`renderSheet`, `sheetMode`; lägen `home`, `mine`, `occ`, `ally`, `camp`, `target`, `far`, by):
  - kompassros som vattenstämpel,
  - avatar uppe till vänster (ägarens, eller en bandit på neutrala rutor och läger),
  - taggar för **Järnspikar +N**, immunitet och **Fribo** (`#sh-safe` med nedräkning), "· lagkamrat",
  - `mineNote` (guldgruva, Gruvtjuv),
  - kullens ruta,
  - utpostrad med ROI,
  - rader för banditläger vid rutan.
- **Skicka-panelen** (`sendHTML`, `updateSheet`, `sourcesFor`, `defaultFrom`, `updateFromSel`, `prefillSend`, `needs`, `forecast`):
  - per trupptyp knapparna **Ingen** och **Lås till 0** (`ui.lock0`) samt −/+/Alla,
  - snabbval Behövs/Säkert/Alla/Rensa,
  - "Stanna och försvara",
  - prognos (`forecast`, räknar med Ensam är stark och försvararens verkstad),
  - vid anfall går det att skriva in fler trupper än man har ("Bara simulering"),
  - anfallsknappen sitter fast nederst på mobil.
- **Flytta armé:** `ui.fwd` (`startFwd`, `renderFwd`, `updateFwd`, `fwdTargets`, `fwdAtk`).
- **Armémarkörer:** anfall i ägarens färg, förflyttningar grå. Stridsduglig: pulserande röd ring runt anfall. Veckospelet: tidsbricka bredvid egna arméer.

**Trupper**
- Gillehallen överst (`.view-art`).
- Trupptyperna som rutor med stor tonad ikon och färgkant (`.ucell[data-unit]`).
- Träning, kö, trupper ute och anfall på väg; "Dina rutor" (även lagkamraters rutor där du har trupper).

**Rapporter**
- Biblioteket överst.
- Filter **Anfall** / **Försvar** (`ui.repAtk`, `ui.repDef`). Andra besked visas bara när båda är ikryssade.
- Korten ser ut som pergament med grön (vunnet) eller röd (förlorat) kant.
- Fältslag, Fribo-vändningar, siegemen, Ensam är stark, Klappat och klart, lagvinster, banditläger och `allyHeld` nämns i texten.

**Färdigheter**
- Nivåkort med runsten.
- Tre träd (`.tal-tree`) med tierrader och trädets bild (`art-attack`, `art-defense`, `art-economy`) i bakgrunden.
- Den valda färdigheten visas i `.tal-info` med trädets bild tonad till höger. Beskrivningarna av Järnspikar och Stridsduglig nämner hur de syns på kartan.

**Överlägg och reglerna**
- **Överlägg:** `ov-start` (fjord med långskepp bakom kortet), `ov-catch`, `ov-stand`, `ov-rename`, `ov-pause`, `ov-menu`, `ov-win` (kronan bara vid seger, klassen `lost` döljer den; `#winDaily`), `ov-daily` (topplistan, ligger efter `ov-win` i DOM så att den hamnar ovanpå), `ov-online`, `ov-tut`, `ov-lost`.
  - Menyn: Tillbaka, ljudeffekternas volym och Ljud på/av, Så spelar du (reglerna), Nytt spel.
- **Reglerna** genereras av `rulesHTML(cfg)`. **Uppdatera dem när reglerna ändras** (färdighetslistan finns där). Online-stycket nämner Två lag, parkering och lagmålet; ett stycke om banditläger visas utanför veckospelet.

**Händelser** (`data-act`, urval)
- **Spel:** `new`, `continue`, `pause`, `speed-up/down`, `menu`, `sound`, `ask-new`, `really-new`, `ask-new-win`, `close-win`.
- **By:** `upgrade`, `plot`, `build-plot`, `train`, `tkind`, `unlock`, `research`, `raise`, `cmax`, `roi`.
- **Kartan:** `send`, `u-none`, `u-all`, `snneed`, `snsafe`, `fwd-*`, `recall*`, `build`, `post-up`, `post-wall`, `post-tower`, `mine-up`, `goto`, `tab`, `standings`, `tal`, `skill`, `camp-sel`, `close-sheet`.
- **Online:** `online`, `on-*` (bland annat `on-team`, `on-vp`, `on-addbot`, `on-rmbot`), `ava`.
- **Veckospel:** `week-*`.
- **Dagens bana:** `daily-*`.
- **Tutorial:** `tut-play`, `tut-continue`, `tut-show`, `tut-ack`, `tut-back`, `tut-toggle`, `tut-next`, `tut-quit`.

### 3.20 Grafiken

**Kartan**
- Allt ritas i `ui.js` på canvas; inget påverkar motorn.
- `shapesFor`, `decorFor` (åkrar, detaljer, kullens ingångar, gruvornas plats), `drawLand` (kartenheter) och `drawMarks` (css-pixlar).
- `drawMarks(c, st, s, ox, oy, viewer, opts)` ritar:
  - byar med bara de byggnader som finns,
  - sköld för immuna,
  - utposttorn, utkikstorn,
  - **järnspikar** (`drawSpikes`),
  - **truppstaplar** (`drawUnitStack`),
  - kullens bonusskylt,
  - **Fribo-sköld med nedräkning**,
  - **banditläger** (`drawCamp`, `opts.selCamp`),
  - **Gruvtjuv-bricka** (+guld) under fiendens gruva,
  - nivåbricka på uppgraderade gruvor,
  - namn.
- `drawMap` ritar markeringar, tutorialens ring, vägen till målet (även till läger), arméerna med Stridsdugligs röda puls och veckospelets tidsbrickor.

**Byscenen och avatarerna**
- Byscenen: `drawScene`, `BART` (byggnadsbilder, även på kartan), `PLOT_XY`, muren som ring.
- Avatarer: `avatarSVG(i | 'bandit')`.

**Illustrationer (SVG-symboler)**
`python3 art/art.py` (kör i projektmappen) skriver in `<svg id="talArt">` sist i `src/body.html` (ersätter den gamla). Skripten (följde inte med):

| Skript | Symboler |
|---|---|
| `art/art.py` | talangträden `art-attack` (barbar med yxa), `art-defense` (sköldman i pilregn), `art-economy` (liten man på guldsäckar), viewBox 120×280 |
| `art/art2.py` | `art-hall` (gillehallen: sköldgrabb, soldater och berserker dricker mjöd vid långelden) och `art-library` (biblioteket med skriftrullar och gamla bibliotekarier), 360×300 |
| `art/art3.py` (listan `SYMS`) | `bg-gold`, `bg-army`, `bg-vp` (120×60); `bg-goldmine`, `bg-barracks`, `bg-workshop`, `bg-lab`, `bg-treasury`, `bg-econ`, `bg-crypt`, `bg-wall` (160×64); `bg-land` (fjord, 400×200); `bg-rune` (160×80); `bg-compass` (100×100); `bg-win` (krona, 200×120); `bg-u-soldier`, `bg-u-berserker`, `bg-u-shield`, `bg-u-siege`, `bg-r-attack`, `bg-r-defense` (160×64) |

- Hjälpfunktionerna `P`, `C`, `E`, `R`, `f`, `dots`, `coin`, `spark` finns i `art.py` och `art3.py`.
- **I gränssnittet:** `bgArt(id, viewBox, klass)` ger `<svg class="bg-art …" preserveAspectRatio="xMaxYMid slice"><use href="#id"/></svg>`. Bilden ligger absolut till höger med `z-index: -1` och en mask som tonar mot texten.
- **CSS-klasser:** `.bg-art`, `.bld-art`, `.row-art`, `.view-art` (överst i Trupper och Rapporter), `.card-art.top/.corner/.bottom/.win`, `.tal-art`, `.tal-info-art`, `.sheet-art`, `.start-art`, `.daily-box`, `.daily-win`, `.camp-note`, `.team-head`, `.day-tabs`.
- **Ny bild:**
  1. lägg till en funktion och en rad i `SYMS` i `art3.py`,
  2. kör `art/art.py`,
  3. lägg in `bgArt(...)` eller en svg i markupen,
  4. ge rutan `position: relative; isolation: isolate` och, vid behov, `overflow: clip` (se 2.8).
- Förhandsgranska nya bilder genom att rendera dem med Playwright innan de läggs in.
- **Appikonen** är symbolen `i-gold` (guldmynt med krona) renderad med Playwright till PNG (2.6).

### 3.21 Ljud
- **Ingen musik.** Den togs bort i v33; användaren vill kanske lägga in en låt igen senare.
- Allt ljud går genom en `AudioContext` (`sfx.ctx`) som skapas vid första tryckningen. Volymen (`vol.s`, reglaget i menyn) går via `sfxBus()`.
- **`trained`:** MP3 i `sounds.js` när en trupp blir klar (`playTrained`).
- **Syntetiska händelseljud** (`SFX`, Web Audio, kalibrerade till cirka −19,8 LUFS med `SFX_VOL`):
  - `charge`: du skickade ett anfall,
  - `alarm`: ett anfall är på väg mot dig,
  - `unlock`: ny trupptyp, och tutorialuppdrag klart,
  - `hill`: ny ägare av kullen,
  - `levelup`: ny nivå, och tutorialbana klar.
- `sfxCheck()` jämför med förra kontrollen. Prioritet: alarm > hill > levelup > unlock > charge.
- **Mäta ljud:** rendera med `OfflineAudioContext` i Playwright och räkna K-vägd nivå med numpy/scipy (som i `t_snd.py`).

### 3.22 Datamodell

**`s`** (veckospelet har också `week: true`; tutorialen `tut`; Dagens bana `daily`):

```
{ v:19, cfg, seed, rng, time, nextSpawnAt, nextCampAt?,
  map:{seed, n, k, core, shape:'round', w, h, c, blocked, ncount, active?},
  tiles[], towns{idx: town}, players{p1…}, order:['p1',…], armies[], log[], camps[]?,
  nextId, winner, winTeam?, endedAt, online, teams?, tut?, daily?:{day} }
```

Kartans former finns inte i sparningen; `E.mapGrid(s)` räknar fram dem.

**tile:**

```
{ id, x, y, name, adj[], cells, look, slot, type:'land'|'village', owner, occ,
  u:{soldier, berserker, shield, siege, draug}, troops (inkl. al),
  post:{lvl, wall, tower}|null, held?, hill?, mine?, mineLvl?, safeUntil?, base?, off?, core?,
  al?:{pid: U} }
```

**town:**

```
{ idx, owner, name, start:true, gold,
  buildings{goldmine, barracks, workshop, lab, treasury, wall, crypt, econ},
  hu, home, tq:[{k,n}], queue, trainProgress, cq, cqProgress,
  unlocked{berserker, shield, siege}, labbing, rq[], plots[8], bq? }
```

**player:**

```
{ id, name, villageName, color, hi, avatar, bot:null|'easy'|'normal'|'hard'|'idle', nextThink,
  village, towns[], exp, level, levelExp, points, corpses,
  skills{atk, grim, blitz, bridge, vet, auto, def, wire, move, again, dead, alone, eco, mine, loot, leech, build, clone},
  up{attack, defense, soldier, berserker, shield}, vpMs, stats{…}, handicap?, immuneUntil?, team?,
  style?, mem?, plan?, camp?, postStrat?, oldBot? }
```

`'idle'` är en passiv bot som aldrig tänker; den används i tutorialen. `player.camp` är botens fälttåg, inte ett banditläger.

**camp** (banditläger): `{ id, pid, a, b, n, at }`.

**army:**

```
{ id, owner, from, to, path[], legs[], u, count, kind:'attack'|'move'|'camp', depart, arrive,
  loot?, stay?, seen?[pid], camp?, cx?, cy? }
```

**log** (alla poster har `id` och `t`):
- `battle`: med `back`, `hill`, `safe`, `sup`, `auto`, `revD`, `bountyA/D`, `expA/D`; för banditläger `camp: true`, `cleared`, `ca`, `cb`, `left`
- `raid`: med `plunder`, `siege`, `sup`, `revD`
- `camp` (`tile`, `tileB`, `n`), `allyHeld` (`ally`, `back`), `win` (`team?`, `week?`)
- `field`, `bounce`, `lootHome`, `reinforce`, `moveFail`, `trained`, `raised`, `research`, `building`, `unlocked`, `levelup`, `built`, `joined`

Taket är 400 poster (800 i veckospelet).

**Ordningen i `step()`:**
1. ekonomi per by,
2. **fältslag**,
3. arméer som kommer fram,
4. nya neutrala,
5. banditläger (ta bort läger på rutor som bytt ägare, sedan `campRound`),
6. botbeslut (inte `'idle'`),
7. vinstpoäng och vinnare (enskilt eller per lag),
8. `endWeek`.

### 3.23 Motorns API

**Actions** (`apply`, alltid med `player`):
- `upgrade {building, plot?}`
- `train {unit, count}`, `raise {count}`, `unlock {unit}`, `research {kind}`
- `send {from, to, units|count, stay?, camp?}` (`camp` = lägrets id)
- `build {tile}`, `postUp {tile}`, `postWall {tile}`, `postTower {tile}`, `mineUp {tile}`
- `recall {tile, half?}`, `recallAll {}`, `rename {name}`, `skill {skill}`

**Viktiga exporter:**
- **Skapa och köra:** `createGame(opts)`, `step`, `advance`, `migrate`, `isValidSave`, `botThink`.
  - `opts`: `seed`, `villageName`, `rival`, `rivalCount`, `week`, `bots`, `vpToWin`, `avatar`, `tutorial`, `humans`, `teams`, `daily`, `config`, `playerName`.
  - `createGame({tutorial: n})` med n = 0–7 ger en tutorialbana; `createGame({daily: d})` dagens bana.
- **Online:** `initFor`, `encodeView`, `decodeView`, `logRelevant`.
- **Karta och rutter:** `mapGrid`, `hops`, `route`, `landPath`, `plan`, `sendMs`, `attackMs`, `hopMs`, `armyPos`, `nearestOwn`.
- **Anfall och synlighet:** `attackBlock`, `canSee`, `towerNear`, `armyVisible`, `visibleTroops`, `defendersAt`, `srcUnits`, `srcUnitsOf`, `isMine`, `safeAt`.
- **Lag:** `teamOf`, `ally`, `teamVp`, `teamColorIdx`, `standsOn`, `parkable`, `passable`.
- **Banditläger:** `campById`, `campsOf`, `campPos`, `campPlan`.
- **Strid:** `battleUnits`, `fillAttack`, `needSoldiers`, `tileDefense`, `defensePoints`, `attackVec`, `defenseVec`, `attackMult`, `defenseMult`, `unitBonus`, `hillDef`, `carryCapacity`.
- **Utposter:** `postUpCost`, `postWallCost`, `postValue`, `postMax`.
- **Ekonomi:** `goldPerHour`, `goldPerMinAt`, `villageMineGph`, `regionMineGph`, `mineGoldPerHour`, `outpostGoldPerHour`, `postLevelGph`, `leechAt`, `leechGph`, `roiMs`, `goldCap`, `upgradeCost`, `trainMs`, `draugMs`, `unlockMs`, `researchMs`.
- **Poäng och färdigheter:** `vp`, `vpPerMinute`, `countControlled`, `expToNext`, `skillBlock`, `treePoints`, `tierNeed`.
- **Konstanter:** `CONFIG`, `VERSION`, `UNIT_KEYS`, `RES_KINDS`, `UNIT_UP`, `ATK`, `DEF`, `PLOTS`, `VIS_BLD`, `MINUTE`, `HOUR`, `DAY`.
- **Trupper:** `U`, `total`, `addTo`, `subFrom`, `pick`, `armyUnits`, `soldierCount`.

---

## 4. Viktiga beslut och regler vi har kommit överens om

### 4.1 Hur användaren vill att Claude arbetar
- Användaren skriver på svenska, ofta kortfattat och med stavfel. **Svara kort på svenska** för att spara användning.
- Gör den mest rimliga tolkningen och genomför den. Fråga bara när svaret avgör vad du bygger (till exempel vägval som kräver något av användaren, som inställningar i Supabase).
- Redovisa varje tolkning som **[antagande]**.
- **Leverans:** varje färdig och testad ändring pushas direkt till `main` (avsnitt 0). Fråga först vid stora eller osäkra ändringar. (I claude.ai bifogades `index.html` bara när användaren bad om det; det gäller inte längre.)
- Säg alltid **om gamla sparningar fungerar** (helst ska de det: lägg nya fält via `migrate`) och **om `PROTO` höjts**.
- **Instruktioner** (till exempel i Supabase) ska vara tydliga steg-för-steg-listor som säger exakt var man ska klicka. Ge inga instruktioner om att ladda upp filer till GitHub; Claude Code pushar själv.
- Användaren spelar och testar på en **Android-telefon** (Chrome).
- **Kontextfilen** `CLAUDE.md` uppdateras vid **varje** uppladdning, i samma commit (avsnitt 0).

### 4.2 Testning
- Alltid snabba motortester (Node) plus webbläsartester av det som ändrats.
- Ta skärmbilder i mobil- och datorstorlek och titta på dem, särskilt vid grafik och layout.
- **Botsimuleringar** vid ändringar av bottar, ekonomi eller strid. Jämför mot en kopia av förra motorn.

### 4.3 Användarens preferenser för spelet
- **Inga notiser eller popups vid anfall**, vid spelstart eller när man bygger. Ljud vid händelser är däremot önskat.
- Saker ska vara intuitiva och **synas på kartan**: truppsymboler, skydd, kullens bonus, guldgruvor, järnspikar, Stridsduglig, banditläger och liknande.
- Tider och texter ska stämma i varje läge. Veckospelet har andra tider, så räkna fram tider ur tempot.
- **Guld visas per minut i timmesspelet och per timme i veckospelet.**
- **Bottarna** ska vara aktiva, smarta och utmanande, särskilt på svår nivå. De ska inte försvara med berserkers och ska använda draugar effektivt.
- **Grafik:** användaren gillar detaljerade, färgglada SVG-illustrationer i vikinga- och medeltidsstil, till exempel talangträdens bilder, gillehallen och biblioteket. Gråa, tomma rutor ska få passande bakgrundsbilder (avsnitt 3.20).
- **Mobilen är viktig:** inget får skymma spelet i onödan, och knappar och markeringar måste sitta rätt. Tutorialens inforuta får inte skymma hastighetsknapparna när man ska vänta.
- I talangträden betyder **"(3)" max 3 nivåer**. Värdet användaren anger har tolkats som värdet **per nivå**.
- Simuleringen av anfall ska räkna med **alla** bonusar (verkstaden och talanger på båda sidor).

### 4.4 Balansbeslut (med anledning)
- **Exp:** 20 % mer per nivå (v47, användarens önskan; tidigare 30 %).
- **Verkstaden:** 8 % per nivå (v48; tidigare 6 %).
- **Byns guldgruva:** +20 % (v48). [antagande] Kostnaden räknas fortfarande på det gamla värdet, så uppgraderingarna betalar sig snabbare.
- **Kartan:** 15 rutor per spelare (v48; +3). Tutorialbana 0–5 behåller 12, eftersom de är byggda för den kartan. Botmatcher blev något kortare (64 mot 68 min).
- **Ekonomicentrum:** 10 guld billigare per nivå (v48).
- **Forskningscentret:** halva upplåsningstiden (v50).
- **Draug:** anfall 0,9 och halva tiden i kryptan (v51; draugen var mycket kostnadseffektiv, 0,2 anfall per guld).
- **Lagspel:** lagets poäng räknas ihop. Målet = poängmålet × antalet spelare i det minsta laget (v51, användarens önskan; före det blev lagmatcher hälften så långa).
- **Veckospelet:** 23 rutor per spelare och hastigheterna 1/5/15/30/100× (v53, användarens önskan).
- **Banditläger:** 5 % per kontrollerad ruta var annan minut från minut 7, 1 + 1 per 8 minuter, bara ägaren ser dem, de gör ingen skada, försvinner om någon annan tar rutan, trupperna kan inte stanna, inte i veckospelet (användarens specifikation, v51–v52).
- **Dagens bana:** 7 banor efter veckodag, olika många bottar, snabbaste seger i speltid (användarens önskan, v53).

### 4.5 Saker som inte får ändras eller påverkas
- **Kinguin's Försvar** (användarens andra spel med ett annat Supabase-projekt) får aldrig påverkas.
- Singleplayer och P2P-online ska fungera oförändrat när veckoservern byggs.
- Spelet ska fortsätta fungera som en fristående HTML-fil som fungerar bra på mobil.
- De gamla enfärgade `t-*`-symbolerna ändras inte till färg.
- `VERSION` (19) höjs inte i onödan.
- **Kinguin's Defence lanseras före** Guld & Potatis i Google Play.

### 4.6 Kvarstående antaganden från tidigare versioner
- **Fribo:** skyddet sätts när anfallet vinner (även neutrala rutor och kullen), inte när utposten byggs [antagande från v41]. Det gäller bara andra spelare och inte byar.
- **Klappat och klart:** ger en gratis utpost nivå 3 [antagande]. De överlevande går ändå till närmaste andra egna ruta om "Stanna och försvara" inte är ikryssat.
- **Tempotipset** försvinner vid 5× i bana 1–5 och vid 2× i bana 6–7 [antagande].
- **Lag:** människor i Lag 1 och bottar i Lag 2 när lagen slås på [antagande].
- **Banditläger:** aldrig på kullen; kan hamna på gränsen mot byn; kan dyka upp i tutorialbanorna [antagande].

---

## 5. Kända buggar (inte lösta)

- Utkikstornet kan nudda truppsymbolerna på kartan vid vissa zoomnivåer.
- `t_online.py` var ibland tidsflakigt.
- **Banditlägrets plats** är mitt mellan rutornas mittpunkter och kan hamna en bit in i den ena rutan i stället för exakt på gränsen.
- **Lagkamrater som försvarar** en ruta får ingen stridsrapport (bara rutans ägare får den), och försvarets exp går bara till ägaren.
- **Topplistan** saknar skydd mot påhittade tider (ingen inloggning, allt sker i webbläsaren). Dubbletter tas bort på klienten; tabellen växer med varje sparning.
- **v52 ändrade onlinevyn** (lägren skickas som `cp`) utan att höja `PROTO` (19). En gäst med v51 och en värd med v52+ kan spela ihop men ser inte lägren rätt.
- Värden kan inte flytta gäster mellan lagen i lobbyn.
- Veckospelets karta (23 rutor × 10 platser) tar 1–2 s att skapa.
- Banditläger kan dyka upp i tutorialbanorna, vilket kanske förvirrar nya spelare.
- Små tält är svåra att träffa på mobil vid låg zoom (läger ritas och kan väljas först från zoom 7).
- **`sw.js` kan radera de andra spelens cache** (upptäckt 6 dec 2026, inte åtgärdat): vid `activate` tas alla cacher bort vars namn inte är `gp-v1`. Cache Storage delas av alla spel på `murwel1337.github.io`, så om Kinguin eller Jaktmarken använder en egen cache kan den försvinna när Guld & Potatis uppdateras (och tvärtom om deras service worker gör likadant). Åtgärd: radera bara cacher som börjar på `gp-` (och höj `CACHE`). Fråga användaren innan.

---

## 6. Påbörjat men inte klart

**Veckospelet mot användarens bror (pausat sedan 31 oktober 2026)**
- Användaren vill spela veckospelet 1 mot 1 mot sin bror utan bottar, där andra kan gå med, tiden spolas fram även när den andra öppnar spelet, och inga problem uppstår med upplägget.
- Gjort hittills: 23 rutor per spelare, timer på egna arméer, hastigheterna 1/5/15/30/100×.
- **Valt upplägg** (användaren valde det före pausen): **veckospelet sparas i Supabase**, så att båda kan spela var för sig när som helst och tiden spolas fram för den som öppnar. Alternativet "din webbläsare är värd" valdes bort (då kan brodern bara spela när användaren har spelet öppet).
- Skissad design (inte byggd):
  - en tabell för veckospelet (till exempel `id`, komprimerat tillstånd, `ver`, `host`, `host_at`, `updated_at`) med RLS-regler, skapad av användaren via SQL Editor,
  - den som öppnar spelet och inte hittar någon aktiv värd blir värd: läser tillståndet, räknar ikapp tiden sedan senaste sparning (`catchUp`) och sparar regelbundet (cirka var 30:e s och vid `pagehide`) med versionsnummer för att undvika krockar,
  - är den andra redan inne går man med som gäst via den befintliga P2P-lösningen,
  - försvinner värden tar gästen över från senaste sparning,
  - människor går med som nya spelare i lediga platser (som `addWeekBot` men mänskliga, med immunitet och gåvobonus).
  - Datamängden är liten (2.5).
- Den äldre planen i kontextfilen: "Veckospelet på en server (spelets eget Supabase-projekt, Edge Function med komprimerat tillstånd). Användaren säger till när. Föreslå en design innan du bygger. När veckospelet går live: ingen hastighetsknapp, och Lägg till bot tas bort eller ändras (fråga)."

**Topplistan för Dagens bana**
- Byggd och testad lokalt (`?lokal`) och mot ett nät utan Supabase (felmeddelandet), men **inte bekräftad mot den riktiga tabellen**. Användaren var i SQL Editor och skulle köra skriptet; om det lyckades är inte bekräftat.

---

## 7. Idéer och önskemål inför framtiden

1. **Fortsatt grafik:** användaren tycker om de illustrerade bakgrunderna och vill ha mer av det där rutor fortfarande är enkla. Kandidater:
   - truppkorten i träningsrutan (`.train`),
   - onlinelobbyn och veckoserverns ruta,
   - kryptans rad,
   - ställningens rader,
   - tutorialkorten på startskärmen,
   - rapporternas statistikrutor,
   - Dagens bana-rutan och topplistan.

   Behåll stilen: detaljerade SVG-scener, tonade mot texten, läsbara på mobil.
2. **Musik:** en låt kan läggas in igen senare (förut användarens egen "Under the Iron Banners"). Håll filen liten; i en app kan musiken ligga som en separat fil.
3. **En ny resurs** i stället för maten, eftersom bara guld blir enformigt. Förslag:
   - järn (gruvor på kartan och en smedja),
   - trä,
   - manskap eller befolkning (tak för armén),
   - ära.

   Claudes tidigare rekommendation: järn + manskap. Användaren har inte bestämt sig. Fråga innan du bygger och simulera bottarnas ekonomi.
4. **Namnet** "Guld & Potatis" kan komma att bytas.
5. **Veckospelet på en server** (avsnitt 6).
6. **App:** målet är Google Play (användaren har ett utvecklarkonto) och eventuellt App Store. Kinguin's Defence lanseras först. Webbappen (PWA) finns sedan december 2026 och kan vara ett steg mot det (till exempel via en TWA).
7. **Balansförslag från v50** (inte beslutade):
   - draugen kostar 7 guld (anfallet sänktes i stället till 0,9 i v51),
   - siegemannen är svag (0,067 anfall per guld): 20 guld eller ignorera halva muren,
   - verkstadsnivåer över 10 ger 4 % i stället för 8 %,
   - kullens försvarsbonus sjunker lite snabbare (vinnaren höll kullen i 4 av 6 botmatcher).
8. **Funktionsförslag från v50:**
   - signaler i lagspel ("Anfall här", "Hjälp") som markeringar på kartan,
   - graf efter matchen med vinstpoängen över tid,
   - en ny resurs (se 3).
   (Förstärka lagkamrater, händelser på kartan och dagens karta med topplista är byggda.)
9. **Inte gjort (äldre lista):**
   - bottar som använder siegemen, Kloning och utkikstorn,
   - gömställe mot plundring,
   - samordnade anfall med gemensam ankomsttid,
   - statistik och grafer efter spelet,
   - animerade detaljer.
10. Möjliga förbättringar som dykt upp: stridsrapport även till lagkamrater som försvarar; värden flyttar gäster mellan lag; skydd mot fusk på topplistan (till exempel en Edge Function); veckovis topplista för Dagens bana.
11. **Nästa steg (fråga mig först):** dela upp `index.html` i mindre filer, så att framtida ändringar kräver mindre läsning. (`split.py`/`build.py` i 2.2 fungerar: kontrollerat 6 dec 2026 att bygget blir byte för byte identiskt med `index.html`.)

---

## 8. Ändringslogg

**Fram till v46 (i korthet)**
- **Fram till v32:**
  - rund rättvis ö med berg, ockupation och utposter, vinstpoäng, kullen,
  - Travian-by med tomter, verkstad, forskningscenter, krypta och draugar, utkikstorn,
  - startbyar som plundras, siegemen,
  - bottar med minne, samlingar och fälttåg,
  - veckospelet, online P2P, engelska,
  - musik och ljud,
  - mat borttagen.
- **v33:** musiken bort; mindre ljudkod; matkod bort; gamla sparningar ignoreras (`VERSION` 19); start i 1×, hastigheter 0,5–10×; språkflaggor; flikarna Spela ensam och Spela online.
- **v34:** rapportfilter; ROI-chips; siegemen river en nivå per överlevande; ekonomicentrum och utbyggbara guldgruvor på kartan; nya talangträd med tre träd och tre tiers.
- **v35:** fast anfallsknapp på mobil; mindre info om neutrala; avatarer (även bandit); avatarval i lobbyn; poängmål i lobbyn; upp till 8 spelare online.
- **v36:** talangträdens bilder; inga nya banditer på rutor som anfalls; "Stanna och försvara" kvar mellan anfall; hemvändande fiender syns; fältslag.
- **v37:** ljud vid ny nivå; 1–2 banditer bredvid byarna, lika för alla; inga nya banditer de första 5 min.
- **v38:** truppsymboler med antal på kartan; Ingen och Lås till 0 i skicka-panelerna.
- **v39:** verkstaden 30 % snabbare; Guldpost 10 %; Blodtörst och Hårdhudad 8 %; gruvuppgradering 10 guld; kullens bonus på kartan; Gruvdrift även för kartans gruvor.
- **v40:** Lär dig spela med 7 tutorialbanor; "Så spelar du" bort från startskärmen (kvar i menyn).
- **v41:** tier 2: Brohuvud (senare Fribo), En gång till!, Gruvtjuv; Snabbtutorial; `PROTO` 15.
- **v42:** tutorialkortet svävar på mobil; markeringen flyttar inte tomterna; tutorialträning halverad.
- **v43:** fältslag även längs olika vägar; Brohuvud → **Fribo**; kartan kan dras förbi kanterna; gillehallen och biblioteket; bilder i färdighetsrutan.
- **v44:** färgglada flikikoner; Byggmästare +2 utpostnivåer; tier 3: Klappat och klart, Ensam är stark, Kloning; `PROTO` 16.
- **v45:** bakgrundsbilder i resursraden, byggnaderna, trupperna, rapporterna, nivåkortet, rutpanelen, startskärmen och överläggen; Ensam är stark gäller i byn (texten förtydligad).
- **v46 (27 okt 2026):** bilder i forskningscentret och verkstaden; soldaten i forskningscentret; inforutor med kuriosa och siegemannens funktion.

**v47–v53 och webbappen**
- **v47 (29 okt 2026):** exp per nivå +20 % i stället för +30 % (med migrering); tutorialen tipsar om att öka tempot när man väntar (`#tutTip`, pulserande `+`), och på mobil flyttas kortet under resursraden medan man väntar.
- **v48 (29 okt 2026):** verkstaden +8 % per nivå; byns guldgruva +20 % (`mineBoost`, kostnaden oförändrad); kartan 15 rutor per spelare (minst 27; veckospelet 18 per plats; tutorialbana 0–5 oförändrade); ekonomicentrum 10 guld billigare per nivå; tutorialens texter räknas fram; `PROTO` 17.
- **v49 (30 okt 2026):** anfallsprognosen räknar med försvararens verkstad (alla bonusar); **Två lag** i lobbyn (lagval, bottar i lag, lagfärger, byar bredvid varandra, delad dimma, inga anfall mellan lagkamrater, lagpoäng, lagvinst, lag-HUD och lagställning); `PROTO` 18.
- **v50 (31 okt 2026):** forskningscentrets upplåsning halverad (1 min); järnspikar syns på kartan och i rutpanelen; Stridsdugligs anfall pulserar rött; bottarna försvarar inte med berserkers (BDEF/BKEEP, utrymning, träningsmix) och använder krypta och draugar (draugar först i anfall); `p.oldBot` för jämförelser; balans- och funktionsförslag till användaren.
- **v51 (31 okt 2026):** parkera trupper hos lagkamrater (`t.al`), gå genom deras rutor och anfalla från deras gräns; lagmålet × minsta lagets storlek; draugens anfall 0,9 och halva kryptatiden; **banditläger** (först på en ruta); bottarna hämtar parkerade trupper; `PROTO` 19.
- **v52 (31 okt 2026):** Flytta armé fungerar från en lagkamrats ruta; banditlägren ligger på **gränsen mellan två egna rutor**, väljs genom att trycka på tältet och anfalls som en neutral ruta utan att trupperna kan stanna; gamla läger på rutor tas bort.
- **v53 (31 okt 2026):** veckospelet 23 rutor per spelare, timer bredvid egna anfall och förflyttningar, hastigheterna 1/5/15/30/100×; **Dagens bana** (7 banor efter veckodag) med **topplista i Supabase** (`gp_daily`) och personbästa; vinsttexten kraschade inte längre utan bästa tid.
- **4 dec 2026 (webbapp, ingen ny leveranssiffra):** `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` och PWA-taggar i `index.html`. Spelet kan installeras med guldmyntet som ikon och startar offline.
- **6 dec 2026 (flytt till Claude Code, ingen ändring i spelet):** utvecklingen flyttas från claude.ai-chattar till Claude Code; kontextfilen blir `CLAUDE.md` i repots rot med arbetsregler (avsnitt 0), testinstruktioner för molnmiljön (2.9) och publicering direkt till `main`. Kontrollerat att `index.html` i repot är v53 + webbappen, att alla `localStorage`-nycklar har prefixet `guld-och-potatis:`, att `split.py`/`build.py` återskapar `index.html` exakt, och att spelet startar utan konsolfel (`file://`, externa tjänster mockade).
