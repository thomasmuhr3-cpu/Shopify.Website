# PRD – Gentleman Combat Online-Shop (Shopify)

**Version:** 3.0 · **Datum:** 08.07.2026 · **Status:** Zur Freigabe an Dev & Design
**Änderung ggü. v2.0:** Vollständige Design-Language-Spezifikation auf Basis der Code-Analyse von kingsplace.shop (Uncode/WooCommerce). Typografie umgestellt auf reines Helvetica-Neue-System (kein Monospace, kein Serif-Zwang). Neue Kapitel: Abstands-Skala, Motion-System mit zwei Geschwindigkeiten, Zustands-Matrix aller Komponenten, Seiten-Wireframe-Beschreibungen Sektion für Sektion.

---

## 1. Produktvision

Gentleman Combat verkauft Premium-Boxausrüstung mit einer unverwechselbaren Identität: viktorianischer Gentleman trifft Ring. Der Shop soll sich anfühlen wie die Website eines Luxus-Modehauses, das zufällig Boxhandschuhe verkauft – nicht wie ein Sportartikel-Shop mit dunklem Theme.

**Design-Leitsatz für alle Entscheidungen:** *Ruhe, Schwere, Präzision.* Wenige Elemente, viel Raum, langsame Übergänge, keine laute Verkaufsrhetorik.

**Referenz:** kingsplace.shop – wir extrahieren die Design-Sprache (Raum, Rhythmus, Motion, Inszenierung), kopieren aber weder Layout-Details noch Inhalte. Technisch: Referenz läuft auf WordPress/WooCommerce (Uncode-Theme, Slider Revolution, Germanized); wir bauen auf **Shopify**.

**Nordstern:** Erster Verkauf ≤ 30 Tage nach Launch; danach CR ≥ 1,5 %, AOV ≥ 89 €.

---

## 2. Extrahierte Design-Sprache der Referenz (Code-Audit)

Diese Prinzipien wurden aus dem Quellcode und den Screens der Referenz abgeleitet und bilden die verbindliche Grundlage:

### 2.1 Raum vor Inhalt
Die Referenz arbeitet mit einem Raster aus Gutter-Multiplikatoren (halb/einfach/doppelt/dreifach/vierfach) und Padding-Stufen statt individueller Pixelwerte. Sektionen sind full-width, Inhalte vertikal und horizontal zentriert (`pos-center pos-middle`). **Konsequenz für uns:** Eine feste Abstands-Skala (Kap. 5.3), keine Ausnahmen. Jede Sektion bekommt mehr Weißraum, als sich zunächst „richtig" anfühlt.

### 2.2 Zwei Geschwindigkeiten der Bewegung
Der Code zeigt zwei klar getrennte Timing-Welten:
- **Atmosphäre (langsam):** `1000ms cubic-bezier(0.25, 1, 0.5, 1)` für Opacity-, Farb- und Hintergrund-Übergänge. Diese Trägheit erzeugt den Eindruck von Gewicht und Wertigkeit.
- **Reaktion (schnell):** `200–300ms ease` für Hover und Klick-Feedback, Buttons heben sich um `translateY(-2px)`.
**Konsequenz:** Unser Motion-System (Kap. 7) übernimmt exakt diese Zweiteilung.

### 2.3 Ein Objekt pro Bühne
Die Startseite der Referenz inszeniert ein zentrales Objekt (Emblem-Medaillon) riesig in der Mitte, flankiert von zwei kleinen Neben-Einstiegen. Produktbilder stehen einzeln auf Schwarz, wie Exponate. **Konsequenz:** Jede Sektion hat genau einen Helden – ein Bild, eine Botschaft, ein CTA. Nie zwei konkurrierende Elemente.

### 2.4 Der Header verschwindet fast
Zentriertes, kleines Logo; Menü links/rechts gesplittet; Icons dünn; Header transparent über dem Hero. Zwei Logo-Varianten (Light/Dark als SVG) werden je nach Untergrund getauscht. **Konsequenz:** Header-Spez. in Kap. 6.3 inkl. Logo-Swap-Logik.

### 2.5 Interaktive Veredelung statt Dekoration
Der Hero-CTA der Referenz trägt einen Magnetic-Effekt (Button folgt dem Cursor). Es gibt keine dekorativen Animationen – Bewegung existiert nur an interaktiven Elementen oder als Szenen-Übergang. **Konsequenz:** Magnetic-CTA im Hero (nur Desktop), sonst keine Spielereien.

### 2.6 Was wir bewusst NICHT übernehmen
| Referenz | Unsere Entscheidung | Grund |
|---|---|---|
| Gelb-goldene „ANGEBOT!"-Badges, Streichpreise | Keine Rabatt-Optik; stattdessen „First Edition"-Kennzeichnung | Rabatte zerstören Premium-Positionierung |
| Typewriter-/Monospace-Font für Nav & Labels | **Kein Monospace.** Reines Helvetica-Neue-System | Vorgabe; moderner Fashion-Look statt Retro-Tech |
| Gold als Akzentfarbe | Monochrom (Off-White auf Near-Black) | Logo ist s/w; Monochromie wirkt härter und luxuriöser |
| Slider Revolution als Hero-Technik | Statischer Hero mit Layer-Fade beim Laden | Performance (LCP), Wartbarkeit in Shopify |
| Abstraktes Logo-Artwork als Hero-Motiv | Kämpferfoto als Hero | Emotion + sofortige Produktklarheit |
| Gemischtes Sortiment | Eine Nische, ein Heldenprodukt | Fokus |

---

## 3. Zielgruppe & Positionierung

**Primär:** Männer 20–40, Hobby-/Amateurboxer, 2–5 Einheiten/Woche, stilbewusst; kaufen bisher Venum, Leone, Paffen Sport, suchen Charakter statt Massenware.
**Sekundär:** Geschenkkäufer:innen → Größenberatung muss laienverständlich sein.
**Positionierung:** „Ausrüstung für Kämpfer mit Klasse – kompromisslos in Qualität, unverwechselbar im Auftritt."
**Tonalität:** Knapp, souverän, leicht britisch. Keine Ausrufezeichen, kein „JETZT". Produkttexte sprechen über Material und Handwerk, nicht über „Deals".

---

## 4. Informationsarchitektur

```
Home
├── Kollektion (Shop)
│   └── Produktdetailseite (PDP)
├── Das Manifest (Marke)
├── Größenguide
├── Kontakt / FAQ
└── Footer: AGB · Impressum · Datenschutz · Widerruf · Versand & Zahlung
```

- Header: max. 4 Navigationspunkte. Warenkorb als Drawer (kein Seitenwechsel).
- Sprachen: DE zum Launch; Struktur EN-ready (Referenz nutzt TranslatePress – wir bereiten Shopify Markets vor, aktivieren aber erst Phase 2).

---

## 5. Design-System

### 5.1 Farb-Tokens

```css
:root {
  /* Flächen */
  --bg:              #0A0A0A;   /* Seitenhintergrund (Near-Black, nicht #000 – Schatten brauchen Tiefe) */
  --bg-deep:         #000000;   /* Footer, Hero-Overlays – eine Stufe dunkler */
  --bg-elevated:     #121212;   /* Drawer, Overlays, Cards bei Bedarf */

  /* Text & Linien */
  --ink:             #F4F1EB;   /* Primärtext, Off-White (nie reines Weiß im Fließtext) */
  --ink-strong:      #FFFFFF;   /* Nur Headlines & Buttons */
  --ink-muted:       #9A9A9A;   /* Sekundärtext, Meta, Preise-Zusatz */
  --hairline:        #262626;   /* Trennlinien 1px */
  --border-input:    #3F3F3F;   /* Formular-Rahmen */

  /* Interaktion */
  --btn-bg:          #FFFFFF;
  --btn-ink:         #000000;
  --overlay:         rgba(0,0,0,0.6);
  --focus:           #F4F1EB;

  /* Einzige Funktionsfarbe */
  --error:           #A8423C;   /* nur Formfehler, nie Marketing */
}
```

**Regeln:** Keine dritte Farbe, kein Gold, keine Farbverläufe außer Foto-Overlays. Hover-Zustände entstehen durch Invertierung oder Opazität, nie durch Farbwechsel. Bilder liefern die einzige „Farbe" (Hauttöne, Leder).

### 5.2 Typografie – Ein-Schrift-System (Helvetica Neue)

Gesamte Site in **Helvetica Neue** (Fallback-Stack unten). Hierarchie entsteht ausschließlich über Gewicht, Größe, Laufweite und Versalien – der klassische Ansatz internationaler Luxus-Modehäuser.

```css
--font: "Helvetica Neue", Helvetica, "Neue Haas Grotesk", Arial, sans-serif;
```

**Hinweis Lizenz/Delivery:** Helvetica Neue ist Systemschrift auf Apple-Geräten; auf Windows/Android greift der Fallback (Arial). Für 100 % Konsistenz optional Webfont-Lizenz „Neue Haas Grotesk" (Monotype) – Budgetfrage, Entscheidung offen (Kap. 13).

| Rolle | Größe D / M | Gewicht | Laufweite | Transform | Einsatz |
|---|---|---|---|---|---|
| Display (H1) | 64 / 38px | 500 Medium | 0.02em | Uppercase | Hero-Claim, Seitentitel |
| H2 | 40 / 28px | 500 | 0.02em | Uppercase | Sektions-Titel |
| H3 | 24 / 20px | 500 | 0.01em | – | Produkttitel, Card-Titel |
| Eyebrow/Label | 12 / 11px | 500 | **0.18em** | Uppercase | Kicker über Headlines, Nav, Badges, Footer-Links |
| Body | 16 / 16px | 400 | 0 | – | Fließtext, Zeilenhöhe 1.65 |
| Body Small / Meta | 13 / 12px | 400 | 0.02em | – | Preishinweise, Bildunterschriften |
| Preis (PDP) | 20 / 18px | 400 | 0.04em | – | tabellarische Ziffern (`font-variant-numeric: tabular-nums`) |
| Button | 13 / 13px | 500 | 0.14em | Uppercase | alle CTAs |
| Claim/Zitat | 22 / 18px | 300 Light, kursiv | 0.01em | – | Markenclaim im Footer & Manifest (ersetzt die Script-Type der Referenz) |

**Grundsätze:**
- Nie mehr als zwei Gewichte pro Ansicht sichtbar.
- Extreme Laufweite (0.14–0.18em) nur bei Uppercase-Kleingrößen – das ist der Luxus-Marker.
- Fließtext-Spaltenbreite max. 640px (Lesbarkeit).
- Keine Kursive außer der Claim-Rolle.

### 5.3 Abstands-Skala (abgeleitet aus dem Gutter-Multiplikator-System der Referenz)

Basiseinheit **8px**. Erlaubte Werte – keine anderen:

```
--s-1:  8px    (Icon-Abstände, Label→Wert)
--s-2: 16px    (Element-Innenabstände)
--s-3: 24px    (Grid-Gutter, Card-Innenraum)
--s-4: 40px    (Gruppenabstand innerhalb Sektion)
--s-5: 64px    (Sektions-Padding mobil)
--s-6: 96px    (Sektions-Padding Desktop, Standard)
--s-7: 144px   (Hero→erste Sektion, Manifest-Umfeld – „Luxus-Luft")
```

- Vertikaler Sektionsrhythmus: Desktop `--s-6` oben+unten, herausgehobene Sektionen (Manifest, Newsletter) `--s-7`.
- Seitenränder: 24px mobil / 48px ≥1024px.
- Max. Content-Breite: 1360px; Text-Sektionen limitiert auf 720px (`limit-width`-Prinzip der Referenz).

### 5.4 Grid
- 12 Spalten, Gutter 24px, fluid bis 1360px.
- Standard-Layouts: Produktgrid 3 Spalten (Desktop) / 2 (Tablet) / 1 mit 80 %-Peek der nächsten Card (Mobil, horizontales Scroll-Snapping optional Phase 2 – v1: einfach 1-spaltig).
- 50:50-Split-Sektionen (Bild|Text) brechen bei <768px auf gestapelt, Bild zuerst.
- Asymmetrie als Stilmittel erlaubt: einzelne Bilder dürfen 7/12 statt 6/12 einnehmen – aber nur an einem Ort pro Seite.

### 5.5 Ikonografie & Grafik
- Icons: Stroke 1.25px, 20×20px Raster, keine Füllungen (Cart, Account, Suche, Plus/Minus, Pfeil).
- Hairlines (1px `--hairline`) sind das einzige grafische Schmuckelement: als Sektions-Trenner, unter Nav-Hover, in Accordions.
- Logo: zwei SVG-Varianten anlegen – **Light** (weißes Emblem, für dunkle Untergründe) und **Dark** (schwarzes Emblem, Rein-Weiß-Kontexte wie E-Mails/Rechnungen). Im Shop wird praktisch immer die Light-Variante genutzt; Swap-Logik siehe Header.

### 5.6 Bildsprache
- **Kampagne/Lifestyle:** Low-Key, eine harte Lichtquelle, tiefe Schatten, Korn erlaubt. Schweiß, Textur, Ernsthaftigkeit – nie Stock-Lächeln.
- **Produkt (Grid & PDP):** einheitlich auf tiefem Schwarz freigestellt (kompatibel mit `--bg`), Objekt zentriert, dezenter Bodenschatten. Detail-Zooms (Naht, Verschluss) dürfen auf neutralem Hellgrau stehen – als bewusster Kontrastmoment, max. 1 pro Ansicht.
- Formate: WebP/AVIF. Hero ≤ 300 KB, Produkt ≤ 150 KB. Ratios: Produkt 1:1 (2000×2000px Master), Hero mobil 4:5, Hero Desktop 16:9, Editorial 3:4.
- Kein Text in Bildern (Übersetzbarkeit, A11y).

---

## 6. Seiten-Spezifikationen (Sektion für Sektion)

### 6.1 Startseite

**S1 – Hero (100svh):**
Vollflächiges Kämpferfoto (vorhandenes Asset). Overlay: linearer Verlauf `transparent → rgba(0,0,0,0.65)` untere 40 %. Inhalt unten links (Desktop) bzw. unten zentriert (Mobil): Eyebrow „GENTLEMAN COMBAT — FIRST EDITION" → H1-Claim (max. 2 Zeilen) → CTA „Zur Kollektion" (Magnetic, Kap. 7.3). Header darüber transparent. Laden: Bild fade-in 1000ms, Textzeilen staggered fade-up (je 600ms, Versatz 120ms). Kein Slider, kein Video in v1.

**S2 – Heldenprodukt:**
Padding `--s-7`. Handschuh freigestellt, zentriert, ca. 55 % Viewport-Höhe. Darüber Eyebrow „DER HANDSCHUH", darunter H2 Produktname, Preis (Meta-Stil, „inkl. MwSt."), CTA-Sekundär „Details ansehen". Bild reagiert auf Scroll mit minimalem Scale (1.00→1.03, an Scroll-Position gebunden, kein Parallax der Umgebung).

**S3 – Material-Trilogie:**
3 Spalten (Desktop) / gestapelt (Mobil): quadratische Detail-Zooms (Naht / Verschluss / Emblem-Print). Unter jedem Bild: Eyebrow-Label + 1 Satz Body Small. Hover Desktop: Bild-Scale 1.04, 700ms, `cubic-bezier(0.25,1,0.5,1)`.

**S4 – Das Manifest:**
Padding `--s-7`, Hintergrund `--bg-deep`, Hairline oben+unten. Zentriert, max. 640px: Emblem (48px) → 3–4 Sätze im Claim-Stil (Light, kursiv) → Textlink „Das Manifest lesen →".

**S5 – Edition & Vertrauen:**
Einzeilige Laufband-Alternative: statische, zentrierte Zeile im Eyebrow-Stil mit Punkt-Separatoren: „FIRST EDITION · NUMMERIERT · KOSTENLOSER VERSAND AB 100 € · 30 TAGE RÜCKGABE". Ab Phase 2 ergänzt um Bewertungs-Sterne.

**S6 – Newsletter:**
Padding `--s-6`. H2 „Der innere Zirkel." Sub: „Zugang zur nächsten Auflage – vor allen anderen." Input-Spez. Kap. 8.4. Kein Rabatt-Incentive.

**S7 – Footer:** Kap. 8.7.

### 6.2 Kollektion (Shop-Grid)
- Seitentitel als eigene ruhige Zone: Eyebrow „KOLLEKTION" + H1, Padding `--s-6`, keine Filterleiste in v1 (ein Produkt in Varianten; Filter ab ≥6 Produkten).
- Grid nach 5.4. Card-Spez. Kap. 8.2.

### 6.3 Produktdetailseite (wichtigste Seite)

**Layout Desktop:** zweispaltig. Links 58 %: vertikal gestapelte Galerie (alle Bilder untereinander, Lazy-Load, kein Karussell – Scroll ist das Karussell). Rechts 42 %: sticky Buy-Box (Top-Offset 96px).
**Layout Mobil:** Swipe-Galerie (Snap, Dots als 4px-Punkte), darunter Buy-Box.

**Galerie-Inhalt (min. 6):** Front / Rück / Handfläche / Naht-Detail / Verschluss-Detail / am Körper. Erstes Bild ist LCP-Element → priorisiert laden.

**Buy-Box, Reihenfolge verbindlich:**
1. Eyebrow „FIRST EDITION — NUMMERIERT"
2. H1 Produktname (H3-Größe)
3. Preis + Meta-Zeile: „inkl. MwSt., zzgl. Versandkosten" (verlinkt, PAngV-Pflicht) + Lieferzeit („Lieferzeit: X–Y Werktage" – Pflichtangabe, Wert abhängig von Sourcing-Entscheidung, Kap. 13)
4. Größenwahl: Label „GRÖSSE (OZ)" + Textlink rechts „Größenguide" (öffnet Drawer). Toggles: 10 / 12 / 14 / 16 – Spez. 8.5
5. CTA full-width „In den Warenkorb"
6. Trust-Zeile (Body Small, `--ink-muted`): „Kostenloser Versand ab 100 € · 30 Tage Rückgabe"
7. Accordions: Material & Verarbeitung / Größen & Passform / Pflege / Versand & Rückgabe

**Below the fold:** Story-Sektionen im 50:50-Split (Bild|Text alternierend): (a) Material & Füllung, (b) Verarbeitung, (c) Einsatzzweck (Sparring/Sandsack). Abschluss: Manifest-Kurzblock + Newsletter.

**Add-to-Cart-Verhalten:** Klick → Button-Label wechselt 400ms zu „Hinzugefügt" → Cart-Drawer öffnet automatisch.

### 6.4 Das Manifest (Seite)
Hero-Zitat (Claim-Stil, `--s-7`-Umfeld) → 2 Editorial-Bilder (3:4, versetzt: eines 7/12 links oben, eines 5/12 rechts darunter – die eine erlaubte Asymmetrie) → max. 300 Wörter → CTA „Zur Kollektion".

### 6.5 Größenguide
Tabelle (Hairline-Linien, kein Zebra): Unzen ↔ Körpergewicht ↔ Einsatzzweck. Zusätzlich 3-Schritte-Anleitung „So misst du". Identischer Inhalt erscheint als Drawer aus der PDP.

### 6.6 Rechtsseiten
Impressum, AGB, Widerruf inkl. Musterformular, Datenschutz, Versand & Zahlung. Quelle: Rechtstext-Dienst (IT-Recht Kanzlei / Trusted Shops) – nicht selbst formulieren. Layout: 720px-Spalte, Body-Stil, H3-Zwischentitel. Referenz nutzt Complianz – wir setzen ein Shopify-DSGVO-Consent-Tool ein (Pandectes o. Consentmo), Banner im Site-Stil (dunkel, Pill-Buttons).

---

## 7. Motion-System

### 7.1 Zwei Geschwindigkeiten (Kernprinzip aus der Referenz)

```css
--ease-luxury: cubic-bezier(0.25, 1, 0.5, 1);   /* aus Referenz-Code übernommen */
--dur-scene: 1000ms;    /* Atmosphäre: Bild-Fades, Sektions-Reveals, Overlay-Blenden */
--dur-shift: 600ms;     /* mittlere Übergänge: Text-Reveals, Drawer */
--dur-react: 220ms;     /* Reaktion: Hover, Fokus, Toggles */
```

### 7.2 Anwendung
| Ereignis | Verhalten |
|---|---|
| Seitenladen Hero | Bild opacity 0→1, `--dur-scene`; Textzeilen fade-up 16px, `--dur-shift`, Stagger 120ms |
| Sektions-Reveal beim Scroll | opacity 0→1 + translateY 20px→0, `--dur-shift`, einmalig, Trigger bei 20 % Sichtbarkeit |
| Bild-Hover (Cards, Detail-Zooms) | scale 1→1.04, 700ms `--ease-luxury` |
| Button-Hover | translateY(-2px) + opacity .9, `--dur-react` (exakt wie Referenz) |
| Nav-Link-Hover | Hairline-Underline wächst von links, `--dur-react` |
| Drawer (Cart, Größenguide) | translateX 100 %→0, `--dur-shift`, Overlay-Fade parallel |
| Accordion | height auto-animate + Icon-Rotation 45°, `--dur-react` |
| Header bei Scroll > 40px | Hintergrund transparent→`--bg`, `--dur-shift` |

### 7.3 Magnetic CTA (nur Hero, nur Desktop ≥1024px mit Pointer)
Button folgt dem Cursor innerhalb eines 80px-Radius mit max. 12px Versatz (lerp-Faktor 0.15), Rückfederung 400ms `--ease-luxury` beim Verlassen. Implementierung: ~30 Zeilen Vanilla-JS, kein Library-Zwang. Deaktiviert bei Touch und `prefers-reduced-motion`.

### 7.4 Verbote
Kein Autoplay-Karussell, kein Parallax-Scrolling ganzer Sektionen, kein Scroll-Hijacking, keine Ladebalken/Preloader-Animationen, nichts blinkt. `prefers-reduced-motion: reduce` → alle Reveals/Magnetic aus, nur Opacity-Instant-States.

---

## 8. Komponenten-Bibliothek (mit Zustands-Matrix)

### 8.1 Buttons

```css
.btn {
  font: 500 13px/1 var(--font);
  letter-spacing: .14em; text-transform: uppercase;
  border-radius: 999px;                /* Pill – Signature aus der Referenz */
  padding: 16px 42px;
  transition: transform var(--dur-react) ease, opacity var(--dur-react) ease,
              background-color var(--dur-react) ease, color var(--dur-react) ease;
}
.btn--primary   { background: var(--btn-bg); color: var(--btn-ink); border: 0; }
.btn--secondary { background: transparent; color: var(--ink); border: 1px solid var(--ink); }
.btn--text      { background: none; border: 0; padding: 0; letter-spacing: .1em; /* mit Pfeil → */ }
```

| Zustand | Primary | Secondary |
|---|---|---|
| Hover | translateY(-2px), opacity .9 | Füllung weiß, Text schwarz (Invertierung) |
| Active | translateY(0), opacity 1 | wie Hover, ohne Lift |
| Fokus (Tastatur) | 2px Outline `--focus`, Offset 3px | dito |
| Disabled | opacity .35, kein Pointer | dito |
| Loading (Add-to-Cart) | Label → „…" 3-Punkt-Puls | – |

### 8.2 Produkt-Card
- Nur Bild (1:1) + Textblock darunter, zentriert. Kein Rahmen, kein Schatten, kein Card-Hintergrund.
- Textblock: H3 Produktname → Preis (Body Small, `--ink`) → „inkl. MwSt." (Body Small, `--ink-muted`).
- Badge „FIRST EDITION": Eyebrow-Stil, 1px Border `--ink`, transparent, Position im Bild oben links, Inset 16px.
- Hover (Desktop): Zweitbild-Crossfade 500ms + Bild-Scale 1.03; Titel erhält Hairline-Underline.
- Gesamte Card ist ein Link; Fokus-Ring um die ganze Card.

### 8.3 Header
- Höhe 76px Desktop / 64px mobil. Über Hero: transparent, Logo Light. Ab Scroll > 40px: `--bg` + Hairline unten.
- **Desktop (center-split wie Referenz):** links „Kollektion · Manifest" — Mitte Emblem-SVG (H 36px, verlinkt Home) — rechts „Größenguide" + Account-Icon + Cart-Icon mit Zähler (10px-Kreis, weiß, schwarze Ziffer).
- **Mobil:** Burger (2 Linien, 1.25px) links — Emblem Mitte — Cart rechts. Menü als Fullscreen-Overlay `--bg-deep`: Punkte in H2-Größe, untereinander, Stagger-Reveal; unten klein Rechtslinks im Eyebrow-Stil.
- Nav-Links: Eyebrow-Stil (12px, 0.18em, uppercase).

### 8.4 Input / Newsletter (Signature aus Referenz, adaptiert)

```css
.input-signature {
  width: 100%; max-width: 360px;
  padding: 18px 20px;
  background: transparent;
  border: 1px solid var(--border-input);
  border-radius: 4px;
  color: var(--ink);
  font: 400 14px/1 var(--font);
  letter-spacing: .12em;          /* reduziert ggü. Referenz (3px) – lesbarer ohne Mono */
  text-align: center; text-transform: uppercase;
  transition: border-color var(--dur-react) ease;
}
.input-signature:focus { border-color: var(--ink); outline: none; }
.input-signature::placeholder { color: var(--ink-muted); }
```
Zustände: Fokus = Border `--ink`; Fehler = Border `--error` + Meldung Body Small darunter; Erfolg = Input ausgeblendet, Zeile „WILLKOMMEN IM INNEREN ZIRKEL." (Eyebrow-Stil, fade-in `--dur-shift`).

### 8.5 Größen-Toggle (PDP)
Pills 48px hoch, min. 64px breit, 1px `--hairline`, Label 13px/0.08em. Zustände: Default transparent/`--ink` · Hover Border `--ink` · **Aktiv invertiert** (weiß gefüllt, schwarzer Text) · Ausverkauft: `--ink-muted`, diagonale 1px-Linie, nicht klickbar, darunter Textlink „Verfügbarkeit melden".

### 8.6 Accordion
Volle Breite, Hairline oben (letzte auch unten). Kopf: 20px vert. Padding, Titel Eyebrow-Stil links, Plus-Icon rechts (rotiert zu ×, `--dur-react`). Inhalt: Body, `--ink-muted`-Nuance, 16px Nachlauf. Nur eines gleichzeitig offen.

### 8.7 Footer
- Hintergrund `--bg-deep`, Hairline oben, Padding `--s-6`.
- Desktop 3 Zonen: links Rechtslinks gestapelt (Eyebrow-Stil, Zeilenabstand `--s-2`) · Mitte Emblem (44px) + Wortmarke + Claim (Claim-Stil, kursiv Light) + © (Body Small `--ink-muted`) · rechts Service-Links (Versand/Zahlung, Widerruf, Kontakt).
- Mobil: Mitte zuerst, dann Linkgruppen zweispaltig.
- Zahlungsarten als einfarbige weiße Icons, 24px, Opacity .7.

### 8.8 Cart-Drawer
Rechts, 440px (mobil 100 %), `--bg-elevated`, Overlay `--overlay`. Kopf: „WARENKORB (n)" Eyebrow + ×. Zeile: Thumb 88px quadratisch, Name H3-klein, „Größe: 12 oz" Meta, Preis, Mengen-Stepper (−/+, 1.25px Icons), „Entfernen" Textlink. Leerzustand: zentriert „Dein Warenkorb ist leer." + CTA-Sekundär „Zur Kollektion". Sticky Bottom: Hairline, Zwischensumme + „inkl. MwSt., zzgl. Versand", Versand-Fortschritt („Noch 21 € bis zum kostenlosen Versand" + 2px-Progressbar weiß auf `--hairline`), CTA Primary „Zur Kasse".

### 8.9 Consent-Banner
Unten fixiert, `--bg-elevated`, Hairline oben, Body Small, Buttons: Primary „Akzeptieren", Secondary „Ablehnen", Textlink „Einstellungen". Gleichrangige Ablehnen-Option = DSGVO-Pflicht.

---

## 9. Checkout & E-Mails
- Shopify-Checkout im Branding: Logo Light auf `--bg-deep` (sofern Plan-Feature verfügbar; sonst helle Standard-Variante mit Logo Dark – akzeptiert).
- Transaktions-E-Mails: Logo Dark auf Weiß, Helvetica-Stack, gleiche Tonalität. Templates: Bestellbestätigung, Versand, Rückerstattung.

---

## 10. Technischer Rahmen

- **Plattform:** Shopify Basic. **Theme-Empfehlung:** „Dawn" als Basis + Custom-CSS/Sections nach diesem PRD (volle Token-Kontrolle) *oder* Premium-Theme „Prestige" (bringt Editorial-Layouts nativ). Entscheidung nach Budget (Kap. 13).
- **Apps v1 (minimal):** Consent (Pandectes/Consentmo) · E-Mail (Shopify Email o. Klaviyo Free). Phase 2: Judge.me.
- **Zahlarten:** Shopify Payments (Karten, Apple/Google Pay), PayPal (DACH-kritisch), Klarna.
- **Versand:** DHL; 4,90 € / kostenlos ab 100 €.
- **Performance-Budget:** LCP < 2,5s mobil, CLS < 0,1, INP < 200ms. System-Font-Stack = 0 KB Font-Load (Vorteil der Helvetica-Entscheidung); bei Kauf von Neue Haas Grotesk: max. 2 Schnitte WOFF2, `font-display: swap`.
- **A11y:** Kontraste (Off-White auf `#0A0A0A` ≈ 16:1, `--ink-muted` auf `--bg` ≥ 4.6:1 ✓), Fokus sichtbar überall, Touch ≥ 44px, Galerie mit Alt-Texten, Drawer mit Fokus-Trap + ESC.
- **SEO-Basis:** Title/Meta pro Seite, Produkt-Schema (JSON-LD), saubere H-Hierarchie, deutsche URLs (/kollektion, /manifest).

---

## 11. Messung
Shopify Analytics + GA4 (nach Consent). KPIs: CR ≥ 1,5 %, AOV ≥ 89 €, Checkout-Abbruch < 70 %, Newsletter-Rate > 2 %. Events: view_item, add_to_cart, begin_checkout, purchase, sign_up.

---

## 12. Roadmap

| Phase | Inhalt | Zeit |
|---|---|---|
| 1 – Launch | Heldenprodukt (4 Größen), alle Seiten & Komponenten dieses PRD, Rechtstexte, Zahlarten | Woche 1–3 |
| 2 – Traction | Judge.me, E-Mail-Flows (Willkommen, Warenkorbabbruch), EN via Shopify Markets | Woche 4–8 |
| 3 – Ausbau | Produkt #2 (Bandagen/Shorts), Bundles, Editorial-Content/SEO | Monat 3+ |

---

## 13. Offene Entscheidungen (blockierend)

1. **Sourcing-Modell** – Eigenware/Private Label vs. Dropshipping. Bestimmt die Pflicht-Lieferzeitangabe der Buy-Box, Marge und Preisanker. *(Seit v1.0 offen – wichtigste Entscheidung des Projekts.)*
2. **Preis:** Ziel-VK & EK des Handschuhs.
3. **Budget:** Theme (0 € Dawn vs. ~350–400 € Prestige), ggf. Font-Lizenz Neue Haas Grotesk, Fotografie.
4. **Rechtsform & Impressumsdaten** vorhanden?
5. **Assets:** Aktuelle Produktbilder wirken KI-generiert – für Verkauf, Widerrufsrecht und Kundenerwartung sind Fotos des realen Produkts erforderlich. Fotoshooting einplanen (Produkt auf Schwarz + 1 Kampagnenmotiv genügt für Launch).
