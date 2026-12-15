# 2. Specyfikacja Wymagań Systemowych

<!--
Właściciel wiodący: Analityk Biznesowy (FR, procesy) + QA / Tech Writer (NFR, testowalność). Termin: v0.5.
Minimum: ≥ 2 profile aktorów; ≥ 2 diagramy procesów (UML aktywności lub BPMN) ze ścieżkami błędów;
10–15 User Stories z MoSCoW, Given/When/Then dla każdego "Must"; 6–8 mierzalnych NFR z ≥ 4 charakterystyk ISO/IEC 25010.
Typowe błędy: wiele funkcji w jednej US ("…i…i…"); US z perspektywy systemu ("Jako system…");
NFR bez liczby i warunków pomiaru; diagram bez ścieżki błędu; inne nazwy aktorów w diagramie i w tabeli.
-->

## 2.1. Aktorzy systemu (role użytkowników i uprawnienia)

| ID | Aktor | Opis | Kluczowe uprawnienia | Interesariusz |
|---|---|---|---|---|
| ACT-01 | [Gość] | [niezalogowany użytkownik] | [przeglądanie oferty] | INT-02 |
| ACT-02 | [Klient] | [ ] | [ ] | INT-02 |
| ACT-03 | [Pracownik obsługi] | [ ] | [ ] | INT-03 |
| ACT-04 | [Administrator] | [ ] | [zarządzanie kontami i słownikami] | INT-04 |
| ACT-05 | [System zewnętrzny — np. bramka płatności] | aktor systemowy | [ ] | INT-05 |

## 2.2. Modele procesów biznesowych

<!--
Każdy proces: ID, nazwa, wyzwalacz, aktorzy, ścieżka główna (happy path) + ≥ 1 ścieżka błędu/alternatywna.
Tory (swimlanes) w Mermaid: subgraph na aktora. BPMN z innego narzędzia → źródło w docs/diagramy/, SVG w docs/img/.
Wzorce: S08 — atlas diagramów.
-->

### PROC-01: [Nazwa procesu, np. Rezerwacja terminu]

**Wyzwalacz:** [ ] · **Aktorzy:** ACT-02, ACT-03 · **Powiązane wymagania:** FR-01, FR-02, FR-03

```mermaid
flowchart TD
    subgraph K["Klient (ACT-02)"]
        S([Start]) --> A1[Wybiera usługę i termin]
        A1 --> A2[Potwierdza dane]
    end
    subgraph SYS["System"]
        A2 --> B1{Termin wolny?}
        B1 -- tak --> B2[Zapisuje rezerwację<br/>status: NOWA]
        B1 -- nie --> B3[Wyświetla komunikat<br/>i proponuje inne terminy]
        B3 --> A1
        B2 --> B4[Wysyła potwierdzenie e-mail]
    end
    subgraph P["Pracownik obsługi (ACT-03)"]
        B4 --> C1{Akceptuje?}
        C1 -- tak --> C2[Zatwierdza rezerwację]
        C1 -- nie --> C3[Odrzuca z uzasadnieniem]
    end
    C2 --> E([Koniec])
    C3 --> E
```

**Opis:** [1–3 zdania: co pokazuje diagram, jakie są ścieżki błędów]

### PROC-02: [Nazwa procesu]

**Wyzwalacz:** [ ] · **Aktorzy:** [ ] · **Powiązane wymagania:** [ ]

```mermaid
flowchart TD
    S([Start]) --> A[Krok 1]
    A --> D{Warunek?}
    D -- tak --> B[Krok 2]
    D -- nie --> X[Obsługa błędu]
    B --> E([Koniec])
    X --> E
```

**Opis:** [ ]

## 2.3. Wymagania funkcjonalne (User Stories)

<!-- Priorytet MoSCoW: Must / Should / Could / Won't. Kryteria akceptacji Given/When/Then — obowiązkowo dla każdego Must. -->

### Zestawienie

| ID | Tytuł | User Story | Aktor | Priorytet | Proces | Moduł |
|---|---|---|---|---|---|---|
| FR-01 | Rejestracja zgłoszenia przez WWW | Jako klient chcę złożyć zgłoszenie przez formularz internetowy, aby zgłosić problem z zakupionym sprzętem. | ACT-02 | Must | PROC-01 | MOD-01 |
| FR-02 | Rejestracja reklamacji z e-maila | Jako pracownik obsługi chcę rejestrować reklamacje otrzymane pocztą elektroniczną, aby wszystkie reklamacje były dostępne w jednym systemie. | ACT-03 | Must | | MOD-01 |
| FR-03 | Automatyczne przypisanie sprawy do grupy wsparcia | Jako pracownik obsługi chcę, aby sprawy były automatycznie przypisywane do odpowiednich grup wsparcia, aby ograniczyć liczbę błędnych przypisań. | ACT-03 | Must | | MOD-03 |
| FR-04 | Zmiana statusu sprawy | Jako pracownik obsługi chcę zmieniać status sprawy, aby jej aktualny etap realizacji był widoczny w systemie. | ACT-03 | Must | | MOD-02 |
| FR-05 | Kontrola terminu pierwszej odpowiedzi | Jako pracownik obsługi chcę monitorować termin pierwszej odpowiedzi na zgłoszenie, aby ograniczyć liczbę spraw obsługiwanych z opóźnieniem. | ACT-03 | Must | | MOD-04 |
| FR-06 | [ ] | | | Should | | |
| FR-07 | [ ] | | | Should | | |
| FR-08 | [ ] | | | Should | | |
| FR-09 | [ ] | | | Could | | |
| FR-10 | [ ] | | | Won't (v1.0) | | |

### Kryteria akceptacji

#### FR-01: Rejestracja zgłoszenia przez WWW

- **Given** Klient ma otwarty formularz zgłoszeniowy.
- **When** Klient uzupełnia wymagane pola i wysyła formularz.
- **Then** System zapisuje zgłoszenie, wyświetla jego unikalny numer referencyjny oraz potwierdzenie przyjęcia.

*Scenariusz błędu:*

- **Given** Klient nie uzupełnił wymaganego pola formularza.
- **When** Klient próbuje wysłać formularz.
- **Then** System wyświetla komunikat o brakujących danych i nie rejestruje zgłoszenia.

#### FR-02: Rejestracja reklamacji z e-maila

- **Given** Pracownik obsługi otrzymał wiadomość e-mail zawierającą reklamację klienta.
- **When** Pracownik wprowadza dane reklamacji do systemu i zatwierdza formularz.
- **Then** System zapisuje reklamację, nadaje jej unikalny numer, wyświetla ją na liście spraw oraz wysyła klientowi wiadomość e-mail z potwierdzeniem przyjęcia reklamacji i jej numerem.


*Scenariusz błędu:*

- **Given** Wiadomość e-mail nie zawiera wszystkich wymaganych danych do rejestracji reklamacji.
- **When** Pracownik próbuje zarejestrować reklamację bez uzupełnienia brakujących danych.
- **Then** System wyświetla komunikat o brakujących danych i nie zapisuje reklamacji.

**Założenie – Do potwierdzenia:** Obecnie przyjęto ręczną rejestrację reklamacji otrzymanych e-mailem przez pracownika obsługi. Sposób rejestracji (ręczny lub automatyczny) wymaga potwierdzenia przez Zamawiającego.


#### FR-03: Automatyczne przypisanie sprawy do grupy wsparcia

- **Given** W systemie istnieje reguła przypisania odpowiadająca typowi i kategorii sprawy.
- **When** Sprawa zostaje zarejestrowana z odpowiednim typem i kategorią.
- **Then** System automatycznie przypisuje sprawę do właściwej grupy wsparcia.

*Scenariusz alternatywny:*

- **Given** Nie istnieje reguła przypisania odpowiadająca danej sprawie.
- **When** Sprawa zostaje zarejestrowana.
- **Then** System przekazuje sprawę do kolejki weryfikacji.

#### FR-04: Zmiana statusu sprawy

- **Given** W systemie znajduje się zarejestrowana sprawa.
- **When** Pracownik obsługi wybiera nowy dozwolony status i zatwierdza zmianę.
- **Then** System zapisuje nowy status, wyświetla go w szczegółach sprawy oraz zapisuje zmianę w historii sprawy.

*Scenariusz błędu:*

- **Given** Pracownik obsługi nie posiada uprawnień do zmiany statusu danej sprawy.
- **When** Pracownik próbuje zmienić jej status.
- **Then** System odrzuca operację, wyświetla komunikat o braku uprawnień i zachowuje dotychczasowy status.

#### FR-05: Kontrola terminu pierwszej odpowiedzi

- **Given** W systemie znajduje się sprawa z określonym terminem pierwszej odpowiedzi.
- **When** Pracownik obsługi otwiera szczegóły sprawy.
- **Then** System wyświetla termin pierwszej merytorycznej odpowiedzi oraz informację, czy termin SLA został przekroczony.


*Scenariusz przekroczenia terminu:*

- **Given** Termin pierwszej merytorycznej odpowiedzi upłynął, a klient nie otrzymał jeszcze takiej odpowiedzi.
- **When** Pracownik obsługi otwiera widok szczegółów sprawy.
- **Then** System wyświetla informację o przekroczeniu terminu pierwszej merytorycznej odpowiedzi.


## 2.4. Wymagania niefunkcjonalne (ISO/IEC 25010)

<!--
Charakterystyki ISO/IEC 25010: przydatność funkcjonalna, wydajność, kompatybilność, użyteczność (interaction capability),
niezawodność, bezpieczeństwo, utrzymywalność, przenaszalność (flexibility), [w wersji 2023 także: safety].
Każde NFR: wartość + jednostka + warunki + sposób weryfikacji. ZŁE: "System ma być szybki". DOBRE: poniżej.
-->

| ID | Charakterystyka ISO 25010 | Wymaganie (mierzalne) | Sposób weryfikacji (cz. 2) | Priorytet |
|---|---|---|---|---|
| NFR-01 | Wydajność — czas odpowiedzi | [95% żądań wyszukiwania terminów obsłużonych w < 500 ms przy 100 równoczesnych użytkownikach] | [test obciążeniowy] | Must |
| NFR-02 | Bezpieczeństwo — poufność | [hasła przechowywane wyłącznie jako skrót Argon2id; komunikacja wyłącznie TLS 1.2+] | [przegląd konfiguracji] | Must |
| NFR-03 | Niezawodność — dostępność | [dostępność ≥ 99,5% w miesiącu, poza oknem serwisowym nd. 2:00–4:00] | [monitoring] | Should |
| NFR-04 | Użyteczność — dostępność cyfrowa | [interfejs zgodny z WCAG 2.1 na poziomie AA] | [audyt narzędziem + test manualny] | Must |
| NFR-05 | Utrzymywalność | [ ] | [ ] | |
| NFR-06 | Przenaszalność / kompatybilność | [np. obsługa 2 ostatnich wersji Chrome, Firefox, Edge, Safari] | [ ] | |
