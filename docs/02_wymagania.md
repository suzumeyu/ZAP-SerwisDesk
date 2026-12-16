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



### PROC-01: Przyjęcie, rejestracja i przydział zgłoszenia

**Wyzwalacz:** Zgłoszenie sprawy przez formularz WWW lub e-mail.
**Aktorzy:** ACT-02, ACT-03.
**Powiązane wymagania:** FR-01, FR-02, FR-03.

```mermaid
flowchart TD
    S([Start]) --> A{Kanał zgłoszenia}

    subgraph K["Klient (ACT-02)"]
        K1[Wybiera kategorię i wypełnia formularz WWW]
        K2{Wysłać formularz?}
        K3{Poprawić dane?}
        K4[Wysyła reklamację e-mailem]
        K5[Uzupełnia brakujące informacje]
    end

    subgraph P["Pracownik obsługi (ACT-03)"]
        P1[Analizuje zarejestrowaną sprawę]
        P2{Informacje wystarczające?}
        P3[Kontaktuje się z klientem]
        P4[Ustala typ i kategorię sprawy]
        P5[Przegląda sprawę w kolejce weryfikacji]
        P6[Wybiera właściwą grupę wsparcia]
    end

    subgraph SYS["System SerwisDesk"]
        B1[Sprawdza wymagane pola formularza]
        B2{Dane kompletne?}
        B3[Blokuje wysłanie i wskazuje brakujące pola]
        B4[Rejestruje zgłoszenie wraz z kategorią i nadaje numer]
        B5[Wyświetla potwierdzenie i numer zgłoszenia]
        B6[Automatycznie rejestruje reklamację i nadaje numer]
        B7[Wysyła potwierdzenie i numer reklamacji e-mailem]
        B8[Sprawa pozostaje otwarta i oczekuje na dane]
        B9[Zapisuje typ i kategorię sprawy]
        B10{Typ i kategoria znane?}
        B11[Sprawdza reguły przydziału]
        B12{Pasująca reguła przydziału?}
        B13[Automatycznie przypisuje sprawę do grupy wsparcia]
        B14["Przekazuje do kolejki weryfikacji - organizacja do potwierdzenia"]
        B15[Przypisuje sprawę do wybranej grupy i usuwa ją z kolejki]
    end

    A -->|WWW| K1
    K1 --> K2
    K2 -->|Tak| B1
    K2 -->|Nie| X([Rezygnacja - brak rejestracji])

    B1 --> B2
    B2 -->|Nie| B3
    B3 --> K3
    K3 -->|Tak| K1
    K3 -->|Nie| X
    B2 -->|Tak| B4
    B4 --> B5
    B5 --> B10

    A -->|E-mail| K4
    K4 --> B6
    B6 --> B7
    B7 --> P1

    P1 --> P2
    P2 -->|Nie| P3
    P3 --> B8
    B8 --> K5
    K5 --> P1
    P2 -->|Tak| P4
    P4 --> B9
    B9 --> B10

    B10 -->|Nie| P1
    B10 -->|Tak| B11
    B11 --> B12

    B12 -->|Tak| B13
    B12 -->|Nie| B14
    B14 --> P5
    P5 --> P6
    P6 --> B15

    B13 --> E([Koniec - sprawa przydzielona])
    B15 --> E
```

**Opis:** Proces przedstawia przyjęcie i rejestrację zgłoszenia
przez formularz WWW lub automatyczną rejestrację reklamacji
otrzymanej e-mailem. W przypadku brakujących danych klient
może poprawić formularz lub zrezygnować, natomiast
zarejestrowana reklamacja pozostaje otwarta i oczekuje
na uzupełnienie informacji. Proces kończy się automatycznym
lub ręcznym przydzieleniem sprawy do grupy wsparcia albo
rezygnacją klienta przed rejestracją zgłoszenia
(FR-01, FR-02, FR-03).

**Założenia – Do potwierdzenia:**

- Sposób ustalania typu sprawy w przypadku zgłoszeń
  przesyłanych przez formularz WWW (FR-01).
  W przypadku braku określonego typu przyjęto
  weryfikację sprawy przez pracownika obsługi.
- Sposób organizacji kolejki weryfikacji w przypadku
  braku pasującej reguły przydziału – jedna wspólna
  kolejka lub osobne kolejki zależne od rodzaju sprawy
  (FR-03, pytanie P-02 w Issue #8).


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
| FR-01 | [ ] | Jako [aktor] chcę [akcja], aby [wartość]. | ACT-02 | Must | PROC-01 | MOD-01 |
| FR-02 | [ ] | Jako … chcę … aby … | | Must | | |
| FR-03 | [ ] | | | Must | | |
| FR-04 | [ ] | | | Must | | |
| FR-05 | [ ] | | | Must | | |
| FR-06 | [ ] | | | Should | | |
| FR-07 | [ ] | | | Should | | |
| FR-08 | [ ] | | | Should | | |
| FR-09 | [ ] | | | Could | | |
| FR-10 | [ ] | | | Won't (v1.0) | | |

### Kryteria akceptacji

#### FR-01: [Tytuł]

- **Given** [stan początkowy, np. klient jest zalogowany i termin 12.03 10:00 ma wolne miejsca]
- **When** [akcja, np. klient wybiera termin i klika „Rezerwuj”]
- **Then** [oczekiwany wynik, np. system zapisuje rezerwację ze statusem NOWA i wysyła e-mail z numerem rezerwacji]

*Scenariusz błędu:*

- **Given** [ ]
- **When** [ ]
- **Then** [ ]

#### FR-02: [Tytuł]

- **Given** [ ]
- **When** [ ]
- **Then** [ ]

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
