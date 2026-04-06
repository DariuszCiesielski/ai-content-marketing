# 03. Pipeline treści — od researchu do publikacji

## Przegląd procesu

```
Research → Brief → Outline → Draft → Edycja → Grafiki → Publikacja → Dystrybucja
   AI        Ty      AI       AI       Ty       AI         Ty           AI
```

Klucz: AI robi ciężką pracę, Ty podejmujesz decyzje i weryfikujesz jakość.

## Faza 1: Research (30 min)

### Co badasz?
- Jakie pytania zadaje Twoja grupa docelowa
- Co napisała konkurencja (i czego brakuje)
- Jakie słowa kluczowe mają potencjał

### Narzędzia
| Narzędzie | Zastosowanie |
|-----------|-------------|
| Google Search | Sprawdź TOP 10 dla frazy — czego brakuje? |
| AnswerThePublic | Pytania użytkowników |
| NeuronWriter / Surfer | Analiza SERP, sugerowane nagłówki |
| ChatGPT / Claude | "Jakie pytania ma [persona] na temat [temat]?" |

### Prompt do researchu
```
Wejdź w rolę [persona klienta]. Wypisz 10 pytań, które miałbyś
na temat [temat], zanim zdecydujesz się na [zakup/usługę].
Posortuj od najważniejszego.
```

## Faza 2: Brief (15 min)

Używając wyników researchu, wypełnij szablon briefu.
→ [templates/brief-template.md](../templates/brief-template.md)

## Faza 3: Outline — konspekt (10 min)

### Prompt
```
Na podstawie tego briefu stwórz szczegółowy konspekt artykułu.
Dla każdego nagłówka H2 podaj:
- 2-3 zdania opisu co powinno być w sekcji
- Kluczowe punkty do poruszenia
- Sugerowaną długość (w słowach)

[wklej brief]
```

### Twoja rola
Przejrzyj konspekt i:
- Usuń sekcje, które nie pasują
- Dodaj brakujące tematy
- Zmień kolejność, jeśli logika tego wymaga

## Faza 4: Draft — pierwszy szkic (5 min Twojej pracy + czas AI)

### Prompt
```
Napisz artykuł na podstawie tego konspektu.
Zasady:
- Pisz w języku polskim, używaj polskich znaków diakrytycznych
- Ton: [z briefu]
- Długość: [z briefu]
- Każda sekcja powinna zawierać konkretny przykład lub tip
- Nie używaj ogólników typu "w dzisiejszych czasach"
- Zakończ sekcją z jasnym CTA

[wklej zatwierdzony konspekt]
```

## Faza 5: Edycja (30-45 min)

To NAJWAŻNIEJSZA faza. AI napisze poprawny tekst, ale:

### Checklist edycji

- [ ] **Fakty** — czy wszystkie dane/statystyki są prawdziwe? (AI halucynuje!)
- [ ] **Głos marki** — czy brzmi jak Ty, nie jak robot?
- [ ] **Specyfika** — czy jest dość konkretny? (zamiast "wiele firm" → "7 na 10 firm")
- [ ] **Przykłady** — czy pochodzą z Twojej branży / polskiego rynku?
- [ ] **Powtórzenia** — AI lubi się powtarzać, wytnij duplikaty
- [ ] **CTA** — czy jest jasne co czytelnik ma zrobić dalej?
- [ ] **SEO** — czy fraza kluczowa jest w H1, pierwszym akapicie i 2-3 nagłówkach H2?
- [ ] **Linkowanie** — dodaj linki wewnętrzne do swoich artykułów i linki zewnętrzne do źródeł

### Typowe problemy AI-generowanego tekstu
1. **Za ogólny** — dodaj swoje doświadczenia, case studies
2. **Za pozytywny** — dodaj uczciwe „ale" i ograniczenia
3. **Brak głosu** — przeedytuj kluczowe akapity swoim stylem
4. **Fałszywe dane** — sprawdź KAŻDĄ liczbę, statystykę i cytat

## Faza 6: Grafiki (15 min)

→ Szczegóły w [06. Grafiki i wizualizacje](06-grafiki-i-wizualizacje.md)

Minimum na artykuł:
- Grafika wyróżniająca (hero image)
- 1-2 infografiki lub diagramy
- Screenshots narzędzi (jeśli tutorial)

## Faza 7: Publikacja

### Checklist przed publikacją
- [ ] Meta title (do 60 znaków, z frazą kluczową)
- [ ] Meta description (do 155 znaków, zachęcający)
- [ ] URL slug (krótki, z frazą kluczową, bez polskich znaków)
- [ ] Kategoria i tagi
- [ ] Alt text na wszystkich grafikach
- [ ] Linkowanie wewnętrzne (min. 2-3 linki do innych artykułów)
- [ ] CTA widoczne i jasne
- [ ] Podgląd na mobile

## Faza 8: Dystrybucja

→ Szczegóły w [05. Social media content](05-social-media-content.md)

W dniu publikacji:
1. Post na LinkedIn (skrót + link)
2. Newsletter (jeśli w cyklu)
3. Stories / post na Instagramie (grafika + CTA)
4. Udostępnij w grupach branżowych

W kolejnych dniach:
- Wątek na X / Twitter (kluczowe wnioski)
- Komentarze pod pokrewnymi postami z linkiem
- Email do osób, które mogą udostępnić

## Ile to kosztuje czasu?

| Faza | Bez AI | Z AI |
|------|--------|------|
| Research | 2-3 h | 30 min |
| Brief + Outline | 1 h | 25 min |
| Draft | 4-6 h | 5 min (+ czas AI) |
| Edycja | 1-2 h | 30-45 min |
| Grafiki | 1-2 h | 15 min |
| Publikacja + dystrybucja | 1 h | 30 min |
| **SUMA** | **10-15 h** | **~2-3 h** |

Oszczędność: **70-80% czasu** na każdy artykuł.

**Następny krok:** [04. SEO z AI](04-seo-z-ai.md) — jak optymalizować treści pod wyszukiwarki.
