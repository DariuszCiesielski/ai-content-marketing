# 04. SEO z AI — optymalizacja treści pod wyszukiwarki

## Dlaczego SEO + AI to potężne combo?

SEO bez AI to żmudna analiza danych. AI bez SEO to treści, których nikt nie znajdzie. Razem: tworzysz treści, które Google kocha i ludzie czytają.

## Krok 1: Analiza słów kluczowych z AI

### Tradycyjne podejście
Wchodzisz do Ahrefs, wpisujesz frazę, eksportujesz 500 wierszy, filtrujesz ręcznie.

### Podejście AI-wspomagane
```
Jestem [branża]. Moi klienci to [persona].
Zaproponuj 20 słów kluczowych long-tail (3-5 słów) związanych z [temat].
Dla każdego podaj:
- Intencję wyszukiwania (informacyjna / transakcyjna / nawigacyjna)
- Trudność szacunkową (łatwe / średnie / trudne)
- Sugerowany typ treści (artykuł / landing page / FAQ)
```

Potem weryfikuj wolumeny w NeuronWriter lub Ahrefs — AI nie zna aktualnych danych o ruchu.

## Krok 2: Analiza SERP

Zanim zaczniesz pisać, sprawdź co jest w TOP 10 Google dla Twojej frazy.

### Narzędzia
| Narzędzie | Co robi | Cena |
|-----------|---------|------|
| NeuronWriter | Analiza TOP 10, sugerowane nagłówki, NLP score | od ~100 zł/mies. |
| Surfer SEO | Content editor, keyword density, struktura | od ~250 zł/mies. |
| Ahrefs | Kompleksowa analiza SEO, backlinki, pozycje | od ~400 zł/mies. |
| Google Search Console | Dane o Twoich pozycjach (darmowe) | 0 zł |

### Co sprawdzić w SERP
- Jakie nagłówki H2 mają artykuły z TOP 3?
- Jaka jest średnia długość artykułu?
- Czy są featured snippets? (szansa na pozycję 0)
- Jakie pytania „People Also Ask" się pojawiają?

## Krok 3: Optymalizacja treści

### On-page SEO checklist

- [ ] **Title tag** — fraza kluczowa na początku, max 60 znaków
- [ ] **Meta description** — zachęcający, 120-155 znaków, z frazą
- [ ] **H1** — jeden na stronę, z frazą kluczową
- [ ] **H2/H3** — fraza główna w 2-3 nagłówkach, frazy poboczne w pozostałych
- [ ] **Pierwszy akapit** — fraza kluczowa w pierwszych 100 słowach
- [ ] **Alt text** — opisowy, z frazą gdzie pasuje naturalnie
- [ ] **URL** — krótki, z frazą, bez polskich znaków (`/content-marketing-dla-firm`)
- [ ] **Linkowanie wewnętrzne** — 3-5 linków do powiązanych artykułów
- [ ] **Linkowanie zewnętrzne** — 2-3 linki do autorytatywnych źródeł

### Prompt do optymalizacji SEO
```
Przeanalizuj ten artykuł pod kątem SEO dla frazy "[fraza kluczowa]".
Sprawdź:
1. Czy fraza jest w H1, pierwszym akapicie i nagłówkach H2?
2. Czy są frazy poboczne (LSI)?
3. Czy struktura nagłówków jest logiczna?
4. Zaproponuj meta title i meta description.
5. Zaproponuj 3 linki wewnętrzne (tematy powiązane).

[wklej artykuł]
```

## Krok 4: NeuronWriter — praktyczny workflow

NeuronWriter to polskie narzędzie, więc świetnie radzi sobie z polskim SEO.

### Proces
1. Stwórz nowy dokument → wpisz frazę kluczową
2. Poczekaj na analizę SERP (2-3 min)
3. Sprawdź zakładkę **Sugestie** — jakie słowa i frazy powinny się pojawić
4. Napisz artykuł (lub wklej draft z AI)
5. Sprawdź **NLP Score** — celuj w 80%+
6. Dodaj brakujące frazy sugerowane przez narzędzie

### Wskazówka
Nie pakuj fraz na siłę. Google rozumie synonimy i kontekst. Lepiej naturalny tekst z NLP Score 75% niż naszpikowany frazami z 95%.

## Krok 5: Techniczne SEO (minimum)

Nawet najlepszy artykuł nie wypozycjonuje się, jeśli strona ma problemy techniczne.

### Minimum do sprawdzenia
- **Szybkość strony** — Google PageSpeed Insights > 70 na mobile
- **Mobile-friendly** — responsywny design
- **HTTPS** — certyfikat SSL aktywny
- **Sitemap** — XML sitemap zgłoszona w Search Console
- **Core Web Vitals** — LCP < 2.5s, FID < 100ms, CLS < 0.1

## Krok 6: Monitorowanie pozycji

Po publikacji, śledź pozycje co tydzień:
- **Google Search Console** → Wydajność → filtr po stronie
- **Ahrefs / Semrush** → śledzenie pozycji
- **NeuronWriter** → monitoring SERP

### Kiedy optymalizować ponownie?
- Artykuł jest na pozycji 5-15 (blisko, warto poprawić)
- Ruch spada po 3-6 miesiącach (odśwież treść)
- Pojawił się nowy konkurent w TOP 3

## Podsumowanie

1. Zacznij od researchu fraz (AI + narzędzie SEO)
2. Zbadaj SERP zanim zaczniesz pisać
3. Optymalizuj on-page (checklist powyżej)
4. Użyj NeuronWriter/Surfer do walidacji
5. Monitoruj i odświeżaj co 3-6 miesięcy

**Następny krok:** [05. Social media content](05-social-media-content.md) — jak przerabiać artykuły na posty social media.
