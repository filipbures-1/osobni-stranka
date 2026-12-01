# Filip Bureš – osobní stránka

Jednostránková osobní vizitka studenta IT na SPŠE Ječná vytvořená s důrazem na sémantické HTML5, responzivní rozvržení a přístupnost podle standardu WCAG 2.2 (úroveň AA).

## Živá verze webu

Stránka je automaticky nasazena přes GitHub Actions na adrese:  
[https://filipbures-1.github.io/osobni-stranka/](https://filipbures-1.github.io/osobni-stranka/)

## Struktura a funkce

- **O mně** – stručné představení.
- **Projekty** – přehled školních a vlastních projektů (např. *FinanceManager*, hry v Unity).
- **Dovednosti** – přehledná tabulka dovedností.
- **Kontakt** – přímý e-mailový kontakt.

## Media rules

| Media rule | Co se mění a proč |
| :--- | :--- |
| `prefers-color-scheme: dark` | Přepne stránku do tmavého barevného schématu s tlumenějším jasem, aby šetřil zrak uživatele v tmavém prostředí. |
| `prefers-contrast: more` | Nahrazuje barvy čistou bílou a černou barvou, podtrhuje odkazy a odstraňuje stíny či textury, aby zajistila maximální čitelnost a kontrast minimálně 7 : 1 (WCAG AAA). |
| `prefers-contrast: more` + `prefers-color-scheme: dark` | Kombinuje vysoký kontrast s tmavým pozadím a čistě bílým textem či žlutými odkazy pro uživatele vyžadující tmavý režim i vysoký kontrast zároveň. |
| `prefers-reduced-motion: reduce` | Vypíná plynulé posouvání stránky a animace, aby předešla nevolnosti u uživatelů citlivých na pohyb. |
| `prefers-reduced-transparency: reduce` | Nahrazuje poloprůhledné pozadí karet a rozostření plnou neprůhlednou barvou pro lepší čitelnost textu na pozadí. |
| `forced-colors: active` | Přemapuje barvy na systémová klíčová slova (`Canvas`, `ButtonText`, `Highlight` apod.) a přidává zřetelné okraje i obrys fokusu, aby zůstaly prvky a navigace přehledné v režimu vysokého kontrastu ve Windows. |