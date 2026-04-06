# 06. Grafiki i wizualizacje — AI do tworzenia obrazów

## Po co grafiki w content marketingu?

- Artykuł z grafikami dostaje **94% więcej wyświetleń** niż sam tekst
- Posty z obrazem na LinkedIn mają **2x wyższy engagement**
- Infografiki są udostępniane **3x częściej** niż zwykłe posty

## Rodzaje grafik i narzędzia

### 1. Grafiki wyróżniające (hero images)

| Narzędzie | Typ | Cena | Najlepsze do |
|-----------|-----|------|-------------|
| Midjourney | Generatywne AI | $10/mies. | Artystyczne, unikalne ilustracje |
| DALL-E 3 | Generatywne AI | W ramach ChatGPT Plus | Szybkie, dobre jakościowo |
| Canva AI | Edytor + AI | Od 0 zł | Szablony, proste edycje |
| Placid | Automatyzacja | Od $29/mies. | Szablony z dynamicznymi danymi |

### 2. Infografiki i diagramy

Najlepsze podejście: AI generuje treść → Ty tworzysz w Canva lub Placid.

**Prompt do treści infografiki:**
```
Stwórz treść infografiki na temat [temat].
Format: 5-7 punktów, każdy z ikoną emoji, tytułem (3-5 słów) i opisem (1 zdanie).
Na górze: nagłówek chwytający uwagę.
Na dole: CTA i źródło danych.
```

### 3. Grafiki do social media

Stały szablon (brand template) + zmieniająca się treść = spójność + szybkość.

**Workflow z Placid:**
1. Zaprojektuj szablon w Placid (logo, kolory, fonty)
2. Generuj grafiki przez API lub ręcznie, zmieniając tylko tekst
3. Eksportuj w rozmiarach: 1200x628 (blog/LinkedIn), 1080x1080 (Instagram), 1200x675 (X)

### 4. Screenshots i tutoriale

- **CleanShot X** (macOS) — screenshots z adnotacjami
- **Loom** — nagrania ekranu → screenshoty z kluczowych momentów

## Prompt engineering dla grafik AI

### Midjourney — struktura promptu
```
[Opis sceny], [styl], [oświetlenie], [kąt kamery], [kolory] --ar [proporcje] --v 6
```

**Przykład:**
```
Professional business workspace with laptop showing analytics dashboard,
warm natural lighting, overhead angle, blue and white color palette,
modern minimalist style --ar 16:9 --v 6
```

### DALL-E 3 — wskazówki
- Bądź konkretny w opisie (nie "biuro" ale "małe biuro księgowe z 2 biurkami")
- Określ styl: "flat illustration", "photorealistic", "watercolor"
- Dodaj "no text" jeśli nie chcesz tekstu na grafice (DALL-E lubi dodawać napisy)

### Czego unikać
- **Twarzy ludzi** — AI generuje je nierówno, mogą wyglądać dziwnie
- **Tekstu na grafice** — AI często generuje bezsensowne napisy, dodaj tekst w edytorze
- **Logo** — AI nie odtworzy Twojego logo, dodaj je osobno
- **Zbyt szczegółowych promptów** — 1-2 zdania > 10 zdań

## Spójność wizualna

### Stwórz brief graficzny (raz!)
```
KOLORY: #2563EB (niebieski główny), #1E293B (tekst), #F8FAFC (tło)
FONTY: Nagłówki — bold, sans-serif. Tekst — regular, sans-serif.
STYL: Czysty, minimalistyczny, profesjonalny. Bez clipartów.
PROPORCJE: Blog 1200x628, Social 1080x1080, LinkedIn 1200x627
ELEMENTY STAŁE: Logo w prawym dolnym rogu, URL strony na dole.
```

Każdą grafikę generuj zgodnie z tym briefem — budujesz rozpoznawalność marki.

## Workflow: artykuł → grafiki (15 min)

1. **Hero image** — Midjourney lub DALL-E (2 min na prompt + generowanie)
2. **Infografika** — AI generuje treść → Canva / Placid (5 min)
3. **Grafika social media** — szablon Placid + tekst z artykułu (3 min)
4. **Alt text** — opisz każdą grafikę dla SEO i dostępności (2 min)

## Banki zdjęć (backup)

Jeśli AI-grafika nie pasuje, użyj darmowych banków:
- **Unsplash** — najwyższa jakość
- **Pexels** — dobra jakość, dużo polskich zdjęć
- **Pixabay** — ok jakość, duży wybór

## Podsumowanie

1. Każdy artykuł potrzebuje min. 2-3 grafik
2. AI generuje w minuty to, co grafik robi godzinami
3. Ustal spójny brief graficzny i trzymaj się go
4. Tekst na grafikach dodawaj w edytorze, nie w AI

**Następny krok:** [07. Newsletter](07-newsletter.md) — strategia i automatyzacja newslettera.
