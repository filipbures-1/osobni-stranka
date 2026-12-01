# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Všechny interaktivní prvky jsou dostupné a fokus je viditelný | Všechny interaktivní prvky jsou dostupné a fokus je viditelný |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Chybějící CSS styly pro `.skip-link` (odkaz je trvale viditelný bez zvýraznění při fokusu) | Testování klávesnicí a kontrola CSS | ccbbdd8 | 2.4.1 |
| Chybějící pravidlo `:focus-visible` v základním režimu (definováno pouze ve `forced-colors`) | Testování klávesnicí a kontrola CSS | 218804f | 2.4.7 |
| Chybějící odsazení (`padding`) a ohraničení buněk v tabulce dovedností | Vizuální kontrola při procházení stránky a kontrola CSS | 3aab88e | 1.3.1, 1.4.12 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Pozadí se přepnulo na tmavě šedé (`#252525`), text na světlý (`#F0F0F0`) a odkazy na světle modrou se zachováním dostatečného kontrastu | Ano |
| prefers-contrast: more | Pozadí se změnilo na čistě bílé (`#FFFFFF`), text na černý (`#000000`), zmizely stíny a všechny odkazy se podtrhly  | Ano |
| prefers-reduced-motion: reduce | Vypnulo se plynulé posouvání stránky (`scroll-behavior: auto`) i barevné přechody (`transition: none`) při najetí na odkazy | Ano |
| prefers-reduced-transparency: reduce | Poloprůhledné pozadí karet se nahradilo plnou neprůhlednou barvou a zrušil se efekt `backdrop-filter: blur()` | Ano |
| forced-colors: active | Barvy byly nahrazeny systémovými klíčovými slovy (`Canvas`, `CanvasText`, `LinkText`), tlačítka v navigaci mají viditelný okraj `ButtonText` a při fokusu se zobrazí obrys `Highlight` | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky mají popisný atribut `alt` |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje žádné samostatné zvukové ani video záznamy |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje žádné předtočené video se zvukem |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádný video obsah vyžadující audiokomentář |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje žádné živé vysílání |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné předtočené video |
| 1.3.1 | Info and Relationships | A | Splněno | Stránka využívá sémantické značky (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), hierarchii nadpisů `<h1>`–`<h3>` a tabulku s `<caption>` a `<th scope="...">` |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML kódu odpovídá logickému vizuálnímu pořadí čtení (hlavička, navigace, O mně, Projekty, Dovednosti, Kontakt, patička) |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny ani popisky neodkazují pouze na tvar, barvu nebo umístění prvku |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení je plně responzivní (CSS Grid a Flexbox) |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje žádné vstupní formulářové prvky pro zadávání osobních údajů |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou odlišeny nejen barvou, ale i podtržením a fokus má výrazný obrys |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává žádný automatický zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno |  Kontrast veškerého textu vůči pozadí splňuje minimálně 4,5 : 1 (ve vysokém kontrastu dosahuje úrovně AAA 7 : 1) |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti písma i rozestupů jsou definovány v relativních jednotkách `rem` a při zvětšení textu na 200 % se neztrácí obsah ani funkce |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text na stránce je zapsán jako HTML text, nikoli jako obrázek textu (kromě náhledů aplikací) |
| 1.4.10 | Reflow | AA | Splněno | Při přiblížení stránky na 400 % se obsah zalomí do jednoho sloupce bez nutnosti vodorovného posouvání |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet, tlačítek v navigaci i obrysy fokusu mají dostatečný kontrast vůči okolí |
| 1.4.12 | Text Spacing | AA | Splněno | Při úpravě `line-height`, `letter-spacing` a `word-spacing` v DevTools nedochází k oříznutí ani překrývání textu |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Stránka nezobrazuje žádný dodatečný obsah při najetí myší či zaostření |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Veškeré odkazy v navigaci, skip link i odkaz v sekci Kontakt jsou plně ovladatelné klávesnicí |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při procházení stránky klávesnicí ji lze projít tam i zpět bez uvíznutí fokusu |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá žádné jednopísmenné klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou žádné časově omezené akce |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Stránka neobsahuje žádné automaticky běžící animace, pohybující se ani blikající obsah |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádný blikající obsah |
| 2.4.1 | Bypass Blocks | A | Splněno | Na samém začátku stránky je umístěn odkaz pro přeskočení navigace („Přejít na obsah“ vedoucí na `#obsah`) |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný název v elementu `<title>` („Filip Bureš – osobní stránka“) |
| 2.4.3 | Focus Order | A | Splněno | Pořadí procházení klávesnicí odpovídá logickému pořadí čtení prvků od skip linku až po kontakt v patičce |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy mají srozumitelný text  („O mně“, „Projekty“, „Dovednosti“, „Kontakt“, e-mailová adresa) |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Celý obsah webu se nachází na jedné hlavní stránce, nejedná se o web s více podstránkami |
| 2.4.6 | Headings and Labels | AA | Splněno | Každá sekce a karta projektu má jasný a výstižný nadpis (`<h1>`, `<h2>`, `<h3>`) |
| 2.4.7 | Focus Visible | AA | Splněno | Všechny interaktivní prvky mají při ovládání klávesnicí výrazný viditelný rámeček fokusu (`:focus-visible`) |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá fixní hlavičku ani lištu, která by mohla zakrýt prvek se zaostřením |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje žádná vícedotyková gesta ani tažení po dráze |
| 2.5.2 | Pointer Cancellation | A | Splněno | Aktivace odkazů probíhá až po uvolnění tlačítka myši nebo dotyku |  bacha
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů se shoduje s jejich přístupným názvem |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyužívá ovládání pohybem ani nakláněním zařízení |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje žádné prvky ovládané tažením |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Položky navigace mají dostatečný vnitřní okraj i mezery, takže bezpečně přesahují minimální rozměr 24 × 24 px, e-mailový odkaz spadá pod výjimku řádkového textu |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Hlavní jazyk stránky je definován atributem `lang="cs"` na elementu `<html>` |
| 3.1.2 | Language of Parts | AA | Splněno | Celý souvislý text stránky je v češtině, vlastní názvy technologií a projektů jako JAVA, Unity nebo FinanceManager jsou odborné nebo vlastní názvy |
| 3.2.1 | On Focus | A | Splněno | Zaostření prvku klávesnicí nevyvolá žádnou neočekávanou změnu kontextu |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje žádné formulářové prvky měnící nastavení či obsah stránky |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web tvoří jediná stránka, takže nedochází ke změnám navigace mezi podstránkami |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web tvoří jediná stránka, takže nedochází ke změnám ani nekonzistenci identifikace prvků mezi více podstránkami |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Na stránce se nenachází žádný chat, nápověda ani kontaktní prvek opakující se na více podstránkách |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce nejsou žádné vstupní formuláře, u kterých by mohla nastat chyba zadání |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje žádná vstupní pole vyžadující popisky |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje žádné formuláře s validací vstupu |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neumožňuje odesílání právních, finančních ani uživatelských dat |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není žádný vícekrokový proces vyžadující opakované zadávání údajů |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje přihlášení ani ověření uživatele |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Všechny prvky používají standardní sémantické HTML značky (`<a>`, `<nav>`, `<table>`, `<th>`) a atributy (`scope`, `aria-label`, `aria-labelledby`) se správným názvem a rolí |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka dynamicky nezobrazuje žádné stavové zprávy |
