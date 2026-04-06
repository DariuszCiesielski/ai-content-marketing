# 07. Newsletter — strategia i automatyzacja

## Dlaczego newsletter to fundament?

- **Własna lista** — niezależna od algorytmów social media
- **Bezpośredni kontakt** — email ląduje w skrzynce, nie ginie w feedzie
- **Konwersja** — email marketing ma średni ROI 36:1 (najwyższy z kanałów digital)
- **Relacja** — regularny newsletter buduje zaufanie

## Strategia newslettera

### Krok 1: Zdefiniuj wartość

Newsletter musi odpowiadać na pytanie: **dlaczego ktoś miałby podać mi swój email?**

Dobre obietnice:
- "Co tydzień 3 sprawdzone narzędzia AI dla Twojego biznesu"
- "Tygodniowa porcja wiedzy o marketingu — bez ściemy, same konkrety"
- "5 minut, które oszczędzą Ci 5 godzin pracy"

### Krok 2: Ustal rytm

| Częstotliwość | Dla kogo | Zaangażowanie czytelnika |
|---------------|----------|------------------------|
| Co tydzień | Aktywni twórcy treści | Wysokie (ale wymaga dyscypliny) |
| Co 2 tygodnie | Większość biznesów | Optymalne |
| Co miesiąc | Firmy z mniejszym zasięgiem | Niskie ryzyko wypalenia |

**Złota zasada:** lepiej regularny co 2 tygodnie niż nierówny co tydzień.

### Krok 3: Struktura wydania

```
1. NAGŁÓWEK — obietnica wartości (max 50 znaków)
2. INTRO — 2-3 zdania: co dziś i dlaczego
3. SEKCJA GŁÓWNA — artykuł/tip/case study (300-500 słów)
4. 3 SZYBKIE LINKI — artykuł z bloga, narzędzie, zasób
5. CTA — co czytelnik może zrobić od razu
6. PS — osobista notatka lub zapowiedź
```

## AI w tworzeniu newslettera

### Prompt do draftu
```
Napisz newsletter na temat [temat].
Struktura:
- Temat wiadomości (subject line) — max 50 znaków, ciekawy, bez clickbaitu
- Preheader — 1 zdanie uzupełniające temat
- Intro — 2 zdania: dlaczego to ważne
- Sekcja główna — 300-400 słów, konkretny tip lub case study
- 3 szybkie linki z opisem (1 zdanie każdy)
- CTA — co czytelnik ma zrobić
- PS — osobista notatka

Ton: [Twój ton]
Grupa docelowa: [Twoja persona]
```

### Prompt do subject lines (A/B test)
```
Wymyśl 10 wariantów tematu wiadomości email na temat [temat].
5 wariantów z ciekawością (curiosity gap)
3 warianty z korzyścią (benefit-driven)
2 warianty z liczbą (number-based)
Max 50 znaków każdy. Język polski.
```

## Lead magnety — jak zbierać adresy

### Co działa w 2026?
| Lead magnet | Konwersja | Wysiłek |
|-------------|-----------|---------|
| Checklist / cheatsheet (PDF) | Wysoka | Niski |
| Mini-kurs email (5 dni) | Bardzo wysoka | Średni |
| Szablon / template | Wysoka | Niski |
| Ebook (10-20 stron) | Średnia | Wysoki |
| Webinar | Bardzo wysoka | Wysoki |

### AI do tworzenia lead magnetów
```
Stwórz checklistę [temat] w formacie:
- Tytuł chwytający uwagę
- Intro (2 zdania — dlaczego ta checklista jest przydatna)
- 15-20 punktów pogrupowanych w 3-4 kategorie
- Każdy punkt: [ ] + konkretna akcja (nie ogólnik)
- Sekcja bonus na końcu
```

## Automatyzacja

### Narzędzia
| Narzędzie | Cena | Dla kogo |
|-----------|------|----------|
| MailerLite | Od 0 zł (1000 subskrybentów) | Start i małe listy |
| ConvertKit | Od $9/mies. | Twórcy treści |
| Brevo (ex Sendinblue) | Od 0 zł (300 emaili/dzień) | Firmy z ograniczonym budżetem |

### Automatyzacje do ustawienia
1. **Welcome sequence** — 3-5 emaili po zapisie (budowanie relacji)
2. **Nowy artykuł** — automatyczny email po publikacji na blogu (RSS-to-email)
3. **Re-engagement** — email po 60 dniach braku otwarć ("Czy jeszcze chcesz...")
4. **Segmentacja** — tagowanie po kliknięciach (zainteresowania)

## Metryki do śledzenia

| Metryka | Dobry wynik | Alarm |
|---------|-------------|-------|
| Open rate | >25% | <15% |
| Click rate | >3% | <1% |
| Unsubscribe rate | <0.5% | >1% |
| List growth | >5%/mies. | Stagnacja |

## Podsumowanie

1. Newsletter = Twój najcenniejszy kanał (własna lista!)
2. Ustal rytm i strukturę — trzymaj się ich
3. AI pisze draft, Ty edytujesz i dodajesz osobowość
4. Zautomatyzuj welcome sequence od pierwszego dnia

**Następny krok:** [08. Analityka](08-analityka.md) — jak mierzyć wyniki content marketingu.
