# 08. Analityka — mierzenie wyników content marketingu

## Dlaczego mierzyć?

Bez danych nie wiesz co działa. Będziesz produkować treści w ciemno, tracąc czas i pieniądze. Analityka mówi Ci: **rób więcej tego, mniej tamtego**.

## Kluczowe metryki content marketingu

### Warstwa 1: Ruch (czy treści przyciągają ludzi?)

| Metryka | Narzędzie | Cel |
|---------|-----------|-----|
| Sesje organiczne | Google Analytics 4 | Wzrost m/m |
| Pozycje słów kluczowych | Search Console / Ahrefs | TOP 10 |
| CTR w wynikach | Search Console | >3% |
| Nowe vs. powracające | GA4 | Zdrowy mix 60/40 |

### Warstwa 2: Zaangażowanie (czy treści są wartościowe?)

| Metryka | Narzędzie | Cel |
|---------|-----------|-----|
| Czas na stronie | GA4 | >2 min na artykuł |
| Scroll depth | Hotjar / GA4 | >60% |
| Bounce rate | GA4 | <60% |
| Komentarze / udostępnienia | Social media | Wzrost trendu |

### Warstwa 3: Konwersja (czy treści generują biznes?)

| Metryka | Narzędzie | Cel |
|---------|-----------|-----|
| Zapisy na newsletter | GA4 (event) | >2% odwiedzających |
| Pobrania lead magnetu | GA4 (event) | >5% z landing page |
| Zapytania / kontakt | CRM + GA4 | Wzrost m/m |
| Przychód z contentu | CRM + atrybucja | Mierzalny ROI |

## Google Analytics 4 — minimum do ustawienia

### Krok 1: Cele (events)
Skonfiguruj śledzenie:
- `newsletter_signup` — zapis na newsletter
- `lead_magnet_download` — pobranie materiału
- `contact_form_submit` — wysłanie formularza
- `scroll_90` — przewinięcie 90% artykułu

### Krok 2: Raporty
Stwórz niestandardowy raport:
- **Najlepsze artykuły** — posortowane po: sesje, czas, konwersje
- **Źródła ruchu** — skąd przychodzą czytelnicy
- **Ścieżki konwersji** — jakie treści prowadzą do zakupu

## AI do analizy danych

### Prompt do analizy wyników
```
Oto dane z mojego content marketingu za ostatni miesiąc:

ARTYKUŁY:
1. [Tytuł] — [sesje] sesji, [czas] śr. czas, [konwersje] konwersji
2. [Tytuł] — [sesje] sesji, [czas] śr. czas, [konwersje] konwersji
...

SOCIAL MEDIA:
- LinkedIn: [posty] postów, [zasięg] łączny zasięg, [engagement] engagement rate
- Instagram: [posty] postów, [zasięg] łączny zasięg

NEWSLETTER:
- [subskrybenci] subskrybentów, [open rate]% open rate, [click rate]% click rate

Przeanalizuj te dane:
1. Co działa najlepiej? (top 3 treści i dlaczego)
2. Co nie działa? (bottom 3 i co zmienić)
3. Jakie wzorce widzisz?
4. Co powinienem zrobić inaczej w następnym miesiącu?
```

### Prompt do raportowania
```
Na podstawie tych danych stwórz miesięczny raport content marketingowy.
Sekcje:
- Podsumowanie (3 zdania, najważniejsze wnioski)
- Kluczowe liczby (tabela: metryka, wynik, zmiana m/m, cel)
- TOP 3 treści miesiąca (z wyjaśnieniem dlaczego zadziałały)
- Rekomendacje na następny miesiąc (3-5 konkretnych działań)
```

## Dashboard — co śledzić tygodniowo vs. miesięcznie

### Tygodniowo (5 min)
- Ruch organiczny (trend w górę/dół?)
- Engagement social media (reakcje, komentarze)
- Nowe zapisy newsletter

### Miesięcznie (30 min)
- Pełna analiza GA4
- Porównanie artykułów (co zadziałało, co nie)
- Pozycje kluczowych fraz SEO
- ROI content marketingu (ile leadów/sprzedaży z contentu)

### Kwartalnie (2-3 h)
- Rewizja strategii (filary treści dalej aktualne?)
- Analiza konkurencji (co robią inni?)
- Planowanie następnego kwartału

## Narzędzia analityczne

| Narzędzie | Cena | Do czego |
|-----------|------|----------|
| Google Analytics 4 | 0 zł | Ruch, zachowanie, konwersje |
| Google Search Console | 0 zł | Pozycje, frazy, CTR |
| Hotjar | Od 0 zł | Heatmapy, nagrania sesji |
| Ahrefs | Od ~400 zł/mies. | SEO, backlinki, konkurencja |
| Mixpanel | Od 0 zł | Product analytics |

## Typowe błędy

1. **Mierzenie zbyt wielu rzeczy** — skup się na 5-7 kluczowych metrykach
2. **Brak celów** — "więcej ruchu" to nie cel, "10 000 sesji organicznych w Q2" to cel
3. **Ignorowanie trendu** — jedna liczba nic nie mówi, trend za 3 miesiące — dużo
4. **Brak atrybucji** — nie wiesz, który artykuł przyniósł leada? Ustaw śledzenie
5. **Analiza bez akcji** — dane bez decyzji to strata czasu

## Podsumowanie

1. Śledź 3 warstwy: ruch → zaangażowanie → konwersja
2. Ustaw GA4 z celami od pierwszego dnia
3. Używaj AI do analizy danych (szybciej i głębiej)
4. Tygodniowy przegląd (5 min) + miesięczny raport (30 min)
5. Dane → decyzje → działania → dane (pętla ciągłego doskonalenia)
