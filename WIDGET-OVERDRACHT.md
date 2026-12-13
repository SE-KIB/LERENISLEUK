# Overdracht: ECO-widget weg uit Scriptable, naar een ander programma

Status gecontroleerd op **13 december 2026**. Dit document is geschreven voor de ontwikkelaar of AI die de widget opnieuw bouwt
in een ander programma (bijvoorbeeld een eigen WidgetKit-widget in de iPhone-app in `ios/`, of een andere widget-app).
Je hoeft niets aan de server te veranderen: alle gegevens komen al kant-en-klaar uit één API-aanroep. De nieuwe widget hoeft
alleen **in te loggen, één POST te doen en het antwoord te tekenen**.

---

## 1. Huidige status van alle onderdelen

| Onderdeel | Waar | Status nu |
|---|---|---|
| Widget-script (Scriptable) | `widget/eco-widget.js` (326 regels) | Live op https://sekibar.nl/widget/eco-widget.js, **gelijk aan de repo** (`main`, laatste commit `6556dc6`, PR #167). Laatste inhoudelijke wijziging: commit `a375557` (6 uur weer + avondweergave). |
| Installatiescript | `widget/installeer.js` | Live. Haalt het script op en slaat het op als `ECO.js` in Scriptable. |
| Server (data voor de widget) | `supabase/functions/ai-chat/index.ts`, functie `widgetData()` (regel ~1800), aangeroepen bij `body.widget` (regel ~4524) | Live als Supabase Edge Function met slug **`smooth-service`**. Zonder inlog geeft hij netjes `401 {"error":"Geen toegang: niet (meer) ingelogd, log opnieuw in"}`. |
| Uitrol server | `.github/workflows/deploy-function.yml` | Elke merge naar `main` rolt de functie automatisch uit. |
| Website / hosting | GitHub Pages, domein `sekibar.nl` (`CNAME`) | Live. Alles in `main` staat binnen een paar minuten online. |
| Tests | `tests/website.test.mjs` (blok "iPhone-widget") | Bootst Scriptable na en bouwt elke grootte, dag en avond. Bij verwijderen van Scriptable dit blok aanpassen of vervangen. |
| iPhone-app | `ios/` (SwiftUI, gebouwd met xtool vanaf Windows/WSL) | Bestaat; opent sekibar.nl in een venster. **Heeft nog geen widget** en deelt de inlog nog niet. Zie `ios/LEESMIJ.md`. |
| Handleidingen | `AI-SETUP.md` § "iPhone-widget", `OVERDRACHT.md`, `.claude/commands/controle.md` | Beschrijven allemaal nog Scriptable; bijwerken na de overstap (zie §8). |

---

## 2. Hoe de widget nu werkt (in het kort)

1. **Inloggen** met hetzelfde account als sekibar.nl (Supabase Auth, e-mail + wachtwoord). Het wachtwoord wordt niet bewaard;
   alleen `access_token`, `refresh_token` en de vervaltijd staan in de iOS-sleutelhanger (sleutel `eco-sessie`).
   Alternatief: een vaste sleutel `JARVIS_KEY` (sleutelhanger `eco-jarvis-key`), die gaat voor als hij bestaat.
2. **Elke ~15 minuten** (`refreshAfterDate`): één `POST` naar de server met `{"widget": true}`.
3. Het antwoord wordt **gecached** (`eco-widget-cache.json`); zonder internet toont de widget de cache met "offline".
4. **Tekenen** in 6 formaten: klein, middel, groot (beginscherm) en rechthoekig, rond, inline (vergrendelscherm).
5. **Tik** op de widget opent https://sekibar.nl.
6. **Zelf bijwerken**: één keer per dag haalt hij de nieuwste versie van sekibar.nl op (alleen relevant voor Scriptable;
   een native widget wordt bijgewerkt via een nieuwe app-build).

---

## 3. De API (dit is alles wat het nieuwe programma nodig heeft)

### Vaste gegevens (openbaar, staan ook in de website)
```
SUPABASE_URL = https://wlpfgbrvnzjclnjocewj.supabase.co
ANON_KEY     = sb_publishable_uzfw5GWuAc7ys44q4DNHsw_r9mDstF9     (publishable key, mag in de app)
ECO_URL      = https://wlpfgbrvnzjclnjocewj.supabase.co/functions/v1/smooth-service
SITE         = https://sekibar.nl
```
Geheimen (wachtwoord, `JARVIS_KEY`) **nooit** in code, repo of chat zetten. Alleen in de sleutelhanger van het apparaat.

### 3a. Inloggen (eenmalig, in de app zelf, niet in de widget)
```
POST {SUPABASE_URL}/auth/v1/token?grant_type=password
Headers: content-type: application/json, apikey: {ANON_KEY}
Body:    {"email": "...", "password": "..."}
→ {"access_token": "...", "refresh_token": "...", "expires_in": 3600, ...}
```
Bewaar `access`, `refresh` en `exp = nu + (expires_in − 120) s`. Alleen e-mailadressen uit de secret `ALLOWED_EMAILS` komen
verder dan de server; een ander account krijgt een foutmelding.

### 3b. Sessie verversen (in de widget, als `exp` voorbij is)
```
POST {SUPABASE_URL}/auth/v1/token?grant_type=refresh_token
Headers: content-type: application/json, apikey: {ANON_KEY}
Body:    {"refresh_token": "..."}
```
Let op: Supabase geeft bij elke verversing een **nieuwe** refresh-token en de oude vervalt. Sla het nieuwe paar altijd meteen op,
anders is de gebruiker na één ververs-ronde uitgelogd. Lukt verversen niet: toon "Open de app en log opnieuw in".

### 3c. Widgetgegevens ophalen
```
POST {ECO_URL}
Headers (sessie):   content-type: application/json, Authorization: Bearer {access}, apikey: {ANON_KEY}
Headers (sleutel):  content-type: application/json, x-jarvis-key: {JARVIS_KEY}
Body:               {"widget": true}
Timeout:            20 s
```
Status ≥ 400 → `{"error": "..."}`. Bij een fout: laatste cache tonen met "offline", of de fouttekst als er geen cache is.

### 3d. Het antwoord (precies wat `widgetData()` teruggeeft)
```jsonc
{
  "tijd": "2026-12-13T14:05:00.000Z",
  "avond": false,                 // true vanaf 19:00 lokale tijd (Europe/Amsterdam): toon dan ALLEEN morgen
  "items": [                      // max 6, gesorteerd op begintijd; lessen/afspraken van vandaag en morgen
    {
      "titel": "Water in de Stedelijke Delta: Vragenuurtje",
      "tijd": "08:45–10:15",      // let op: en-dash "–", geen streepje
      "gezegd": "", "locatie": "D1.05",
      "soort": "",                // kan "vervalt", "belangrijk", "toets", "deadline", "zelfstudie" bevatten
      "afwijking": "",            // niet leeg = anders dan normaal
      "wijziging": "...",         // optioneel: gewijzigd via schoolmail/Brightspace
      "info": "Werkcollege",      // max 70 tekens (wat voor les)
      "bron": "rooster",
      "dag": "vandaag" | "morgen",
      "nu": true                  // les is al begonnen
    }
  ],
  "deadlines": ["Mail: Vr: Engels online", "Morgen: Toets Wiskunde"],   // max 3
  "weer": {                       // null als er geen locatie bekend is
    "plaats": "Den Haag", "temp": 9, "gevoel": 6, "omschrijving": "Bewolkt",
    "regen": 10, "max": 11, "min": 4,
    "tip": "Trek een jas aan",    // kan "" zijn
    "icoon": "cloud.fill",        // naam van een SF Symbol
    "strip": [ { "t": "15", "temp": 20, "icoon": "cloud.fill" }, ... ],   // komende uren; "t" kan ook "16:42" zijn (zonsondergang/-opkomst)
    "morgen": { "min": 4, "max": 11, "regen": 60, "omschrijving": "Regen", "ochtend": 6,
                "icoon": "cloud.rain.fill", "tip": "Morgen paraplu mee" }   // of null
  },
  "actie": ["..."],               // max 3, actiepunten uit het dagrapport
  "melding": "",                  // bv. "Agenda rooster: ..." of "Brightspace: ..."; "" = niets aan de hand
  "taken": ["..."],               // max 4 open taken
  "timer": { "label": "Pasta", "eind": "2026-12-13T14:20:00.000Z" }    // of null
}
```
SF Symbol-namen die de server kan sturen: `sun.max.fill`, `moon.stars.fill`, `cloud.sun.fill`, `cloud.moon.fill`, `cloud.fill`,
`cloud.fog.fill`, `cloud.drizzle.fill`, `cloud.heavyrain.fill`, `cloud.sleet.fill`, `cloud.snow.fill`, `cloud.bolt.rain.fill`,
`cloud.rain.fill`, `sunrise.fill`, `sunset.fill`. Buiten iOS: zelf vertalen naar eigen iconen.

---

## 4. Ontwerp (zo moet het eruitzien; volg dit precies)

### Kleuren
| Naam | Hex | Gebruik |
|---|---|---|
| bg | `#01070c` | achtergrond onder (verloop) |
| bg2 | `#04263a` | achtergrond boven (verloop van boven naar onder: bg2 → bg) |
| cyan | `#00e1ff` | "E.C.O."-kop, les die NU bezig is, "MORGEN"-label 's avonds, timer, regen-iconen |
| text | `#e9fdff` | gewone tekst, wolk- en maan-iconen |
| muted | `#7aa3ae` | tijd rechtsboven, locatie, labels, uren in de weerstrip |
| amber | `#ffb24a` | tip, deadlines, ⚠-meldingen, GEWIJZIGD/ANDERS/!, onweer-iconen |
| red | `#ff6b6b` | VERVALT, foutmeldingen |
| zon | `#ffd23f` | zon-, zonsopkomst- en zonsondergang-iconen |

Vergrendelscherm: alles wit, geen achtergrond (iOS kleurt zelf).

### Lettertypen
Systeemfont. Tijden en labels in **semibold monospaced**; titels **bold**. Kop "E.C.O." 11 pt mono cyan; rechtsboven de
huidige tijd `HH:MM` (of "offline") 10 pt mono muted. Binnenmarge 12 (boven/onder) × 14 (links/rechts).

### Labels bij een les (eerste die past)
`NU` (cyan) als `nu` → `VERVALT` (rood) als `soort` "vervalt" bevat → `GEWIJZIGD` (amber) als `wijziging` → `!` (amber) bij
belangrijk/toets/deadline → `ZELFSTUDIE` (muted) → `ANDERS` (amber) als `afwijking`.

### Vaknaam afkorten
Titels met een vaknaam van 16+ tekens vóór ": " worden afgekort tot de hoofdletters:
"Water in de Stedelijke Delta: Vragenuurtje" → "WSD: Vragenuurtje" (geen 2 hoofdletters → eerste letter van woorden > 2 tekens).

### "Volgende les"
De eerste les die **niet** vervalt (anders de eerste). Een vervallen les is nooit "volgende".

### Per formaat
- **Klein:** label (NU BEZIG / MORGEN / VOLGENDE, 9 pt) → tijd (18 pt mono) → titel (13 pt bold, 2 regels) → locatie (10 pt).
  Onderaan: weericoon + `temp° · tip` (amber als er een tip is). Geen les: "Geen lessen meer vandaag" / 's avonds "Morgen geen lessen".
- **Middel:** links max **3** lessen (13 pt: begintijd mono, titel, daaronder label + `morgen · locatie`). Rechts een kolom van
  **116 pt** breed: temperatuur 20 pt + icoon 16, daaronder de komende **6 uur in 2 rijen van 3** (uur, icoon, temp), de tip
  gecentreerd eronder in amber. Loopt er een timer, dan vervalt de tip en staat er `⏱ label` + live aftellende timer (cyan, 14 pt
  mono). Onder de lessen links 1–2 regels uit deadlines/melding (10 pt amber).
- **Groot:** als middel, maar **5** lessen (14 pt), rechterkolom **136 pt** (temp 26 pt, omschrijving erbij, uren 11 pt, tip
  2 regels). Onderaan over de hele breedte max 6 regels: `⚑ deadline`, `✉ actie`, `☐ taak` (wit), `⚠ melding`.
- **Vergrendelscherm rechthoekig:** `NU/MORGEN/VOLGENDE · tijd`, titel (2 regels), `temp° · tip`.
- **Rond:** temperatuur groot, begintijd volgende les klein.
- **Inline:** `08:45 WSD: Vragenuurtje`, anders `9° Bewolkt`.

### Avondmodus (`avond: true`, vanaf 19:00)
Alleen morgen. Links bovenaan "MORGEN" (cyan). In groot staat achter de locatie ook `info` (wat voor les). Rechts het weer van
**morgen**: `min–max°` + icoon, omschrijving, `8:00 {ochtend}° · {regen}% regen` (regen alleen bij ≥ 20%), tip in amber.
Op klein en vergrendelscherm: `min–max°` met de tip van morgen.

### Gedrag
- Verversen: elke 15 minuten aanvragen (iOS bepaalt zelf het echte moment).
- Tik → open https://sekibar.nl.
- Fout zonder cache: fouttekst in rood (max 4 regels). Niet ingelogd: "Open de app en log in".

Ter referentie staat alles in code in `widget/eco-widget.js` (functies `build`, `itemRow`, `weerHoek`, `morgenHoek`, `badge`, `short`).

---

## 5. Aanbevolen route: eigen widget in de iPhone-app (`ios/`)

Dit is de logische opvolger: de app bestaat al en xtool kan widgets bouwen.

1. **App Group** aanmaken (bv. `group.nl.sekibar.eco`) en toevoegen aan zowel de app als de widget-extensie, plus een gedeelde
   **Keychain Access Group**. Zo kan de widget de inlog van de app lezen.
2. **Inlogscherm in de app** (native SwiftUI, 2 velden): roept §3a aan, zet het tokenpaar in de gedeelde sleutelhanger.
   (De app toont nu alleen de website; de inlog van de website zit in de WebView en is níet bereikbaar voor de widget.)
3. **Widget-extensie** (WidgetKit + SwiftUI) met een `TimelineProvider`:
   - ververs het token indien nodig (§3b, nieuw paar opslaan), doe §3c, decodeer met `Codable` volgens §3d;
   - sla het antwoord op in de App Group-container als cache;
   - geef één entry terug met `.after(nu + 15 min)` als beleid;
   - de timer als `Text(eind, style: .timer)`.
4. **Formaten** (`supportedFamilies`): `.systemSmall`, `.systemMedium`, `.systemLarge`, `.accessoryRectangular`,
   `.accessoryCircular`, `.accessoryInline`. Ontwerp volgens §4. Achtergrond via `.containerBackground(for: .widget)`.
5. **Tik**: `.widgetURL(URL(string: "https://sekibar.nl"))`, de app opent die in zijn WebView.
6. **Bouwen/installeren:** zoals in `ios/LEESMIJ.md` (`xtool dev` vanaf de Windows-laptop met de iPhone aan USB). Widget-targets
   en App Groups in `xtool.yml`/`Package.swift` opnemen volgens de xtool-documentatie.
7. **Beperking:** met een gratis Apple ID verloopt de app (en dus ook de widget) na **7 dagen**; daarna opnieuw `xtool dev`.
   Met het betaalde Apple Developer Program (€99/jaar) is dat een jaar. Dat is de belangrijkste afweging tegenover Scriptable,
   dat nooit verloopt. App Groups werken bij gratis accounts mogelijk beperkt: eerst testen.

## 6. Andere route: een andere widget-app of ander platform

Elke widget-app of omgeving die een HTTP POST met eigen headers kan doen en JSON kan lezen, kan dit:
- doe §3c met `x-jarvis-key` (simpelst: geen token-verversing nodig) **of** met een sessie (§3a/§3b, refresh-token roteren!);
- teken volgens §4.
Kan de app geen eigen headers of POST? Dan lukt het niet zonder een kleine aanpassing aan de server (bv. een GET-route); dat
is een serverwijziging en moet via een PR + tests (zie §7).
Let op bij `x-jarvis-key`: wie die sleutel heeft, heeft volledige ECO-toegang (ook de laptop via NOVA). Alleen bewaren in een
veilige opslag, nooit in een gedeeld script of een publieke widget-galerij.

---

## 7. Regels als je iets aan de repo of server verandert

- Werk op een branch → PR naar `main`. Merge naar `main` = live (website én Supabase-functie via `deploy-function.yml`).
- Tests draaien in CI (`tests/website.test.mjs`, `tests/functie_test.ts`). Niets uitschakelen om groen te krijgen.
- Het antwoord van `widgetData()` niet breken: de Scriptable-widget leest het nog zolang die op telefoons staat. Velden
  **toevoegen** mag, hernoemen/weghalen niet zonder beide widgets tegelijk aan te passen.
- Nooit sleutels in code, commits of chat.

## 8. Stappenplan overstap (afvinken)

1. [ ] Nieuwe widget bouwen volgens §5 of §6.
2. [ ] Naast de Scriptable-widget testen: overdag, na 19:00, zonder internet (cache), uitgelogd, met lopende timer,
       met een vervallen/gewijzigde les, alle 6 formaten.
3. [ ] Als alles klopt: Scriptable-widget van beginscherm en vergrendelscherm halen, script `ECO` in Scriptable verwijderen
       (en eventueel de sleutelhanger-items `eco-sessie` / `eco-jarvis-key` laten staan of verwijderen).
4. [ ] Pas daarna in de repo (één PR):
   - `widget/` laten staan óf verwijderen. **Laat je hem staan**, dan blijft hij werken en zichzelf bijwerken.
     **Verwijder je hem**, dan ook het widget-blok in `tests/website.test.mjs`, de regel in `AI-SETUP.md` (§ "iPhone-widget"
     + bestandenlijst regel ~31), `OVERDRACHT.md`, `.claude/commands/controle.md` (regel ~107) en de zin over de widget in
     de systeemprompt van `supabase/functions/ai-chat/index.ts` (regel ~148: "Er is ook een iPhone-widget (Scriptable)").
   - Commentaar bij `widgetData()` ("iPhone-widget (Scriptable)") aanpassen naar de nieuwe widget.
   - `ios/LEESMIJ.md`: de zin "De app vervangt de Scriptable-widget (nog) niet" bijwerken.
5. [ ] `body.widget` op de server **niet** weghalen: de nieuwe widget gebruikt dezelfde route.
