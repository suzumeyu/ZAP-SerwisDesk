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
| ACT-01 | Gość | Niezalogowany użytkownik systemu. | Dostęp do publicznego formularza zgłoszeniowego – do potwierdzenia. | INT-02 |
| ACT-02 | Klient | Klient dystrybutora zgłaszający usterkę lub reklamację. | Zgłaszanie spraw przez WWW i e-mail, uzupełnianie informacji dotyczących własnej sprawy, otrzymywanie odpowiedzi i powiadomień. | INT-02 |
| ACT-03 | Pracownik obsługi | Pracownik działu obsługi posprzedażowej odpowiedzialny za weryfikację i prowadzenie spraw. | Podgląd spraw w zakresie posiadanych uprawnień, kategoryzacja, zmiana statusu, komunikacja z klientem i monitorowanie SLA. | INT-03 |
| ACT-04 | Administrator | Użytkownik odpowiedzialny za administrację techniczną systemem. | Zarządzanie kontami, rolami, kategoriami, grupami wsparcia i parametrami SLA. | INT-04 |
| ACT-05 | Autoryzowany serwis zewnętrzny | Podmiot realizujący diagnozę lub naprawę poza systemem SerwisDesk. Udział wymaga potwierdzenia. | Przekazywanie uzgodnionych informacji e-mailem, bez bezpośredniego dostępu do aplikacji. | INT-05 |
| ACT-06 | Kierownik obsługi | Osoba odpowiedzialna za nadzór nad pracą działu obsługi posprzedażowej. | Monitorowanie kolejek, obciążenia grup wsparcia, terminów SLA, raportów i eskalacji. | INT-06 |

Dyrektor operacyjny (INT-01) pełni funkcję sponsora biznesowego. Na obecnym etapie nie przewiduje się dla niego odrębnej roli w systemie.

### Macierz uprawnień

Macierz przedstawia proponowany podział uprawnień aktorów systemu SerwisDesk na podstawie zakresu projektu, wymagań FR-01–FR-05 oraz procesu PROC-01.

| Operacja / funkcjonalność | Gość ACT-01 | Klient ACT-02 | Pracownik ACT-03 | Administrator ACT-04 | Serwis ACT-05 | Kierownik ACT-06 |
|---|---|---|---|---|---|---|
| MOD-01 – Złożenie zgłoszenia przez WWW (FR-01) | DP | ✔ | ✖ | ✖ | ✖ | ✖ |
| MOD-01 – Złożenie reklamacji e-mailem (FR-02) | ✖ | ✔ | ✖ | ✖ | ✖ | ✖ |
| MOD-02 – Podgląd własnej sprawy w aplikacji | ✖ | DP | ✖ | ✖ | ✖ | ✖ |
| MOD-02 – Podgląd spraw w zakresie służbowym | ✖ | ✖ | Z1 | ✖ | ✖ | Z2 |
| MOD-02 – Zmiana statusu sprawy (FR-04) | ✖ | ✖ | Z1 | ✖ | ✖ | DP |
| MOD-02 – Zamknięcie zgłoszenia serwisowego | ✖ | ✖ | DP | ✖ | ✖ | DP |
| MOD-02 – Rozstrzygnięcie i zamknięcie reklamacji | ✖ | ✖ | DP | ✖ | ✖ | DP |
| MOD-02 – Ponowne otwarcie sprawy | ✖ | DP | DP | ✖ | ✖ | DP |
| MOD-03 – Ustalenie typu i kategorii sprawy (FR-02) | ✖ | ✖ | Z1 | ✖ | ✖ | DP |
| MOD-03 – Dostęp do kolejki weryfikacji (FR-03) | ✖ | ✖ | DP | ✖ | ✖ | DP |
| MOD-03 – Ręczne przypisanie sprawy do grupy wsparcia (FR-03) | ✖ | ✖ | DP | ✖ | ✖ | DP |
| MOD-03 – Korekta przypisania sprawy z podaniem powodu | ✖ | ✖ | DP | ✖ | ✖ | DP |
| MOD-04 – Monitorowanie terminów SLA (FR-05) | ✖ | ✖ | Z1 | ✖ | ✖ | Z2 |
| MOD-04 – Podgląd raportów SLA | ✖ | ✖ | ✖ | ✖ | ✖ | Z2 |
| MOD-04 – Nadzór nad eskalacjami | ✖ | ✖ | ✖ | ✖ | ✖ | Z2 |
| MOD-05 – Uzupełnianie informacji dotyczących sprawy przez e-mail | ✖ | Własne | ✖ | ✖ | ✖ | ✖ |
| MOD-05 – Komunikacja z klientem | ✖ | ✖ | Z1 | ✖ | ✖ | DP |
| MOD-05 – Podgląd historii sprawy | ✖ | DP | Z1 | ✖ | ✖ | Z2 |
| MOD-05 – Przekazywanie wyników diagnozy lub naprawy e-mailem | ✖ | ✖ | ✖ | ✖ | DP | ✖ |
| MOD-06 – Zarządzanie kontami użytkowników | ✖ | ✖ | ✖ | ✔ | ✖ | ✖ |
| MOD-06 – Nadawanie i odbieranie ról | ✖ | ✖ | ✖ | ✔ | ✖ | ✖ |
| MOD-06 – Konfiguracja kategorii i grup wsparcia | ✖ | ✖ | ✖ | ✔ | ✖ | ✖ |
| MOD-06 – Konfiguracja reguł przydziału | ✖ | ✖ | ✖ | ✔ | ✖ | ✖ |
| MOD-06 – Konfiguracja parametrów SLA | ✖ | ✖ | ✖ | ✔ | ✖ | ✖ |

**Legenda:**

- ✔ – operacja dozwolona w ramach danej roli.
- ✖ – brak uprawnienia.
- Własne – operacja dotycząca wyłącznie własnych spraw klienta.
- Z1 – sprawy przypisane pracownikowi, udostępnione w ramach jego grupy wsparcia lub przekazane mu do weryfikacji zgodnie z posiadanymi uprawnieniami.
- Z2 – sprawy i dane dotyczące grup nadzorowanych przez kierownika.
- DP – Do potwierdzenia z Zamawiającym.

Zakresy Z1 i Z2 stanowią propozycję projektową wymagającą potwierdzenia przez Zamawiającego. Nie zakłada się domyślnego dostępu pracownika do wszystkich spraw w systemie.

Automatyczna rejestracja reklamacji, automatyczny przydział spraw, naliczanie SLA i wysyłanie automatycznych powiadomień są operacjami wykonywanymi przez system, zgodnie ze skonfigurowanymi regułami.

Operacje wykonywane za pośrednictwem e-maila nie oznaczają przyznania nadawcy konta ani uprawnień do bezpośredniego dostępu do aplikacji.

### Zasady kontroli dostępu

Przyjęto następujące założenia projektowe dotyczące bezpieczeństwa:

- **RBAC (Role-Based Access Control)** – dostęp do funkcjonalności systemu na podstawie przypisanych ról.
- **Zasada minimalnych uprawnień (Least Privilege)** – użytkownik otrzymuje wyłącznie uprawnienia niezbędne do realizacji swoich obowiązków.
- **Domyślna odmowa dostępu (Default Deny)** – operacja jest niedozwolona, jeżeli użytkownik nie posiada wymaganego uprawnienia.
- **Kontrola dostępu do danych** – system weryfikuje uprawnienia zarówno do wykonywanej operacji, jak i do konkretnej sprawy.
- **Rozdzielenie obowiązków** – rola administratora nie przyznaje automatycznie dostępu do treści zgłoszeń i reklamacji.
- **Autoryzacja po stronie serwera** – kontrola uprawnień jest realizowana niezależnie od widoczności funkcji w interfejsie użytkownika.
- **Audyt operacji** – zmiany statusów, przypisań spraw, ról i konfiguracji podlegają rejestrowaniu.

W przypadku braku odpowiednich uprawnień system odrzuca operację, wyświetla komunikat o braku dostępu i nie modyfikuje danych sprawy, zgodnie ze scenariuszem błędu FR-04.

Szczegółowy model RBAC oraz mechanizmy bezpieczeństwa zostaną opisane w rozdziale 5.

### Reguły biznesowe – Do potwierdzenia

- Możliwość składania zgłoszeń przez formularz WWW bez logowania oraz sposób identyfikacji klienta (FR-01).
- Możliwość podglądu własnych spraw przez klienta bezpośrednio w aplikacji oraz sposób weryfikacji jego tożsamości.
- Zakres dostępu pracowników i kierowników do poszczególnych spraw oraz grup wsparcia (ZAL-01).
- Organizacja kolejki weryfikacji oraz zakres uprawnień do ręcznego przydzielania i korygowania przypisań spraw (FR-03, PROC-01, P-02 w Issue #8).
- Osoby uprawnione do rozstrzygania i zamykania reklamacji oraz zasady ponownego otwierania spraw przez klienta (FR-04, P-03 w Issue #8, ZAL-01).
- Zasady naliczania i wstrzymywania SLA oraz obsługi eskalacji (FR-05, P-01 w Issue #8, ZAL-02).
- Maksymalny czas oczekiwania na uzupełnienie informacji przez klienta i dalsze postępowanie w przypadku braku odpowiedzi (FR-02, PROC-01).
- Udział autoryzowanego serwisu zewnętrznego oraz zakres przekazywanych mu informacji.

Do czasu potwierdzenia powyższych reguł nie należy przyznawać nieuzgodnionych uprawnień.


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
- Zakres uprawnień do kolejki weryfikacji oraz
  ręcznego przydzielania spraw do grup wsparcia (FR-03).
- Maksymalny czas oczekiwania na uzupełnienie danych
  przez klienta oraz sposób dalszego postępowania
  w przypadku braku odpowiedzi (FR-02).


### PROC-02: Monitorowanie terminu pierwszej odpowiedzi i eskalacja

**Wyzwalacz:** Zarejestrowanie sprawy objętej terminem pierwszej odpowiedzi.
**Aktorzy:** ACT-03, ACT-06.
**Powiązane wymagania:** FR-05.

```mermaid
flowchart TD
    S([Start - zarejestrowano sprawę objętą SLA]) --> K1

    subgraph SYS["System SerwisDesk"]
        K1[Rozpoczyna i zapisuje naliczanie SLA - Do potwierdzenia]
        K2[Wylicza termin pierwszej merytorycznej odpowiedzi]
        K3{Czy sprawa oczekuje na dane klienta?}
        K4[Wstrzymuje naliczanie SLA - Do potwierdzenia]
        K5[Wznawia naliczanie SLA po otrzymaniu danych - Do potwierdzenia]
        K6{Czy termin pierwszej odpowiedzi minął?}
        K7[Oznacza sprawę jako przekraczającą termin SLA]
        K8[Powiadamia kierownika o przekroczeniu terminu]
        K9{Czy rzeczywisty czas wysłania mieści się w terminie SLA?}
        K10[Rejestruje pierwszą odpowiedź i kończy naliczanie SLA]
        K11[Oznacza sprawę jako obsłużoną w terminie]
        K12[Rejestruje odpowiedź po terminie SLA i kończy naliczanie SLA]
    end

    subgraph P["Pracownik obsługi (ACT-03)"]
        P1[Przygotowuje pierwszą merytoryczną odpowiedź]
        P2[Wysyła odpowiedź do klienta]
    end

    subgraph PR["Kierownik obsługi (ACT-06)"]
        PR1[Sprawdza sprawę przekraczającą termin]
        PR2[Przydziela lub pilnie przekierowuje sprawę do pracownika - Do potwierdzenia]
    end

    K1 --> K2
    K2 --> K3
    K3 -->|Tak - oczekiwanie na dane klienta| K4
    K4 --> K5
    K5 --> K6
    K3 -->|Nie| K6

    K6 -->|Nie - termin nie minął| P1
    P1 -.->|Monitorowanie w trakcie pracy| K6
    K6 -->|Tak - termin przekroczony| K7
    K7 --> K8
    K8 --> PR1
    PR1 --> PR2
    PR2 --> P1

    P1 --> P2
    P2 --> K9
    K9 -->|Tak - brak przekroczenia| K10
    K10 --> K11
    K11 --> E([Koniec - odpowiedź w terminie])
    K9 -->|Nie - przekroczono SLA lub była eskalacja| K12
    K12 --> E2([Koniec - obsługa zakończona po terminie SLA])
```

**Opis:** System rozpoczyna monitorowanie terminu pierwszej merytorycznej odpowiedzi po zarejestrowaniu sprawy objętej SLA, zgodnie z regułami oznaczonymi jako „Do potwierdzenia” (FR-05, ZAL-02). Termin jest monitorowany również w trakcie przygotowywania odpowiedzi przez pracownika obsługi (ACT-03). W przypadku odpowiedzi wysłanej w terminie system rejestruje zakończenie licznika i oznacza sprawę jako obsłużoną w terminie. Po przekroczeniu terminu system oznacza sprawę jako opóźnioną i przekazuje ją do kierownika (ACT-06), który podejmuje eskalację oraz – w zakresie uprawnień oznaczonym jako „Do potwierdzenia” (sekcja 2.1) – przydziela lub pilnie przekierowuje sprawę do pracownika. Po wysłaniu pierwszej odpowiedzi system kończy naliczanie SLA i weryfikuje dotrzymanie terminu na podstawie rzeczywistego czasu wysłania oraz wcześniejszego oznaczenia eskalacji (FR-05, P-01 w Issue #8).

**Założenia – Do potwierdzenia:**

- Moment rozpoczęcia licznika pierwszej merytorycznej odpowiedzi: od wpłynięcia zgłoszenia czy od rejestracji w systemie (FR-05, P-01 w Issue #8).
- Sytuacje i momenty wstrzymywania oraz wznawiania licznika, w szczególności podczas oczekiwania na uzupełnienie informacji przez klienta (FR-05, ZAL-02).
- Progi ostrzegania przed terminem oraz sposób i kanał eskalacji przekraczania terminu (FR-05, ZAL-02).
- Zakres uprawnień kierownika obsługi (ACT-06) do ręcznego przydzielania oraz pilnego przekierowywania spraw (sekcja 2.1 – macierz uprawnień).

## 2.3. Wymagania funkcjonalne (User Stories)

<!-- Priorytet MoSCoW: Must / Should / Could / Won't. Kryteria akceptacji Given/When/Then — obowiązkowo dla każdego Must. -->

### Zestawienie

| ID | Tytuł | User Story | Aktor | Priorytet | Proces | Moduł |
|---|---|---|---|---|---|---|
| FR-01 | Rejestracja zgłoszenia przez WWW | Jako klient chcę złożyć zgłoszenie przez formularz internetowy, aby zgłosić problem z zakupionym sprzętem. | ACT-02 | Must | PROC-01 | MOD-01 |
| FR-02 | Rejestracja reklamacji z e-maila | Jako klient chcę, aby reklamacja wysłana przeze mnie e-mailem była automatycznie rejestrowana w systemie, abym otrzymał potwierdzenie jej przyjęcia wraz z numerem referencyjnym. | ACT-02 | Must | PROC-01 | MOD-01 |
| FR-03 | Automatyczne przypisanie sprawy do grupy wsparcia | Jako pracownik obsługi chcę, aby sprawy były automatycznie przypisywane do odpowiednich grup wsparcia, aby ograniczyć liczbę błędnych przypisań. | ACT-03 | Must | PROC-01 | MOD-03 |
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
- **When** Klient wybiera kategorię zgłoszenia, uzupełnia wymagane pola i wysyła formularz.
- **Then** System zapisuje zgłoszenie wraz z wybraną kategorią, wyświetla jego unikalny numer referencyjny oraz potwierdzenie przyjęcia.

*Scenariusz błędu:*

- **Given** Klient nie uzupełnił wszystkich wymaganych pól formularza.
- **When** Klient próbuje wysłać formularz.
- **Then** System blokuje wysłanie formularza i wskazuje pola wymagające uzupełnienia. Klient może wrócić do edycji formularza lub zrezygnować ze zgłoszenia.

*Scenariusz rezygnacji:*

- **Given** Klient wypełnia formularz zgłoszeniowy.
- **When** Klient rezygnuje przed wysłaniem formularza.
- **Then** System nie rejestruje zgłoszenia.

**Do potwierdzenia:** Sposób ustalania typu sprawy w przypadku zgłoszeń przesyłanych przez formularz WWW.

#### FR-02: Rejestracja reklamacji z e-maila

- **Given** System odbiera wiadomości e-mail z dedykowanej skrzynki pocztowej.
- **When** Wpływa nowa reklamacja klienta.
- **Then** System automatycznie rejestruje reklamację, nadaje jej unikalny numer, wyświetla ją na liście spraw oraz wysyła klientowi potwierdzenie przyjęcia wraz z numerem reklamacji.

*Scenariusz kategoryzacji:*

- **Given** Reklamacja została automatycznie zarejestrowana i zawiera informacje potrzebne do ustalenia typu i kategorii.
- **When** Pracownik obsługi analizuje reklamację i określa jej typ oraz kategorię.
- **Then** System zapisuje typ i kategorię reklamacji.

*Scenariusz brakujących informacji:*

- **Given** Zarejestrowana reklamacja nie zawiera wszystkich informacji potrzebnych do jej dalszej obsługi.
- **When** Pracownik obsługi kontaktuje się z klientem w celu uzupełnienia brakujących informacji.
- **Then** Reklamacja pozostaje otwarta w systemie i oczekuje na uzupełnienie danych.

**Ustalenie:** Przyjęto automatyczną rejestrację reklamacji otrzymanych e-mailem. Pracownik obsługi odpowiada za ustalenie typu i kategorii zarejestrowanej sprawy.

#### FR-03: Automatyczne przypisanie sprawy do grupy wsparcia

- **Given** W systemie znajduje się zarejestrowana sprawa o określonym typie i kategorii, dla których istnieje pasująca reguła przydziału.
- **When** System sprawdza reguły przydziału po ustaleniu typu i kategorii sprawy.
- **Then** System automatycznie przypisuje sprawę do odpowiedniej grupy wsparcia.

*Scenariusz alternatywny:*

- **Given** Typ i kategoria sprawy są znane, ale w systemie nie istnieje pasująca reguła przydziału.
- **When** System sprawdza reguły przydziału.
- **Then** System przekazuje sprawę do kolejki weryfikacji.

*Scenariusz ręcznego przydziału:*

- **Given** Sprawa znajduje się w kolejce weryfikacji.
- **When** Pracownik obsługi analizuje sprawę i wybiera właściwą grupę wsparcia.
- **Then** System przypisuje sprawę do wybranej grupy i usuwa ją z kolejki weryfikacji.

**Uwaga:** W przypadku zgłoszeń przez WWW sprawdzenie reguł przydziału może nastąpić bezpośrednio po rejestracji, jeśli typ i kategoria są już znane. W przypadku reklamacji otrzymanych e-mailem następuje ono po kategoryzacji przez pracownika.

**Do potwierdzenia:** Sposób organizacji kolejki weryfikacji – jedna wspólna kolejka lub osobne kolejki zależne od rodzaju sprawy (P-02, Issue #8).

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

Sekcja zawiera osiem wymagań niefunkcjonalnych (NFR-01…NFR-08) obejmujących sześć charakterystyk ISO/IEC 25010: wydajność, niezawodność, bezpieczeństwo, użyteczność, utrzymywalność i kompatybilność. Wymagania opisują sposób działania całego systemu, a odwołania do modułów (MOD-xx), aktorów (ACT-xx) i założeń (ZAL-xx) wskazują, gdzie dane wymaganie ma zastosowanie.

Wartości liczbowe są propozycją zespołu. Pozycje wymagające decyzji Zamawiającego oznaczono jako **Do potwierdzenia** i zebrano w zestawieniu na końcu sekcji. Każde wymaganie można sprawdzić na środowisku testowym, bez zaglądania do wnętrza systemu, i każde ma jeden dominujący sposób weryfikacji.

### Zestawienie

| ID | Charakterystyka ISO/IEC 25010 | Wartość docelowa (skrót) | Sposób weryfikacji | Priorytet |
|---|---|---|---|---|
| NFR-01 | Wydajność — czas odpowiedzi | 95% żądań ≤ 2,0 s przy 50 równoczesnych pracownikach i 50 000 spraw | test wydajnościowy, pomiar percentyli z monitoringu | Must |
| NFR-02 | Wydajność — przepustowość przyjęcia zgłoszeń | 99% wiadomości zarejestrowanych ≤ 5 min; szczyt 200 zgłoszeń na godzinę bez utraty | test obciążeniowy skrzynki, porównanie liczby wiadomości i spraw | Must |
| NFR-03 | Niezawodność — dostępność i ciągłość działania | dostępność ≥ 99,0% w oknie 6:00–22:00; odporność na awarię pojedynczego elementu; RPO ≤ 24 h i RTO ≤ 4 h | test odporności (wyłączenie węzła i poczty), próbne odtworzenie kopii, monitoring | Should |
| NFR-04 | Bezpieczeństwo — poufność danych osobowych | TLS 1.2+; szyfrowanie danych w spoczynku (AES-256); klucze poza repozytorium; hasła jako skrót z solą; sesja 30 min; log 12 mies. | przegląd konfiguracji i miejsca kluczy, test uprawnień ACT-02/ACT-05, test sesji, przegląd logów | Must |
| NFR-05 | Bezpieczeństwo — kontrola dostępu i rozliczalność | 0 udanych operacji bez uprawnień; 100% zmian statusu i przypisania z wpisem w historii | testy negatywne do macierzy uprawnień, przegląd historii sprawy | Must |
| NFR-06 | Użyteczność — dostępność cyfrowa i nauka obsługi | 0 naruszeń kryteriów WCAG 2.1 AA w audycie i teście manualnym; pierwsza samodzielna obsługa sprawy ≤ 5 min | audyt automatyczny wszystkich widoków, protokół testu manualnego z 5 osobami | Should |
| NFR-07 | Utrzymywalność — konfiguracja i wdrożenie | wdrożenie ≤ 30 min przez jedną osobę; pokrycie ≥ 60% linii kodu aplikacji (raport CI) | przegląd repozytorium, raport pokrycia z CI, próbne wdrożenie | Should |
| NFR-08 | Kompatybilność — przeglądarki i wymiana danych | 2 ostatnie wersje Chrome, Firefox, Edge, Safari; ekran od 360 px; eksport CSV i XLSX | test na macierzy przeglądarek, otwarcie eksportu w arkuszu | Should |

### Wymagania szczegółowe

#### NFR-01: Czas odpowiedzi widoków roboczych

- **Charakterystyka ISO/IEC 25010:** wydajność (zachowanie czasowe).
- **Treść wymagania:** listy i szczegóły spraw muszą otwierać się bez oczekiwania ze strony pracownika obsługi, również wtedy, gdy w systemie jest wiele spraw, a z listy korzysta jednocześnie cała grupa wsparcia (MOD-02).
- **Miara:** 95. percentyl czasu odpowiedzi żądania dla widoku listy spraw (strona do 50 spraw, filtry: status, grupa wsparcia, termin) oraz dla widoku szczegółów sprawy.
- **Wartość docelowa i warunki:** ≤ 2,0 s dla 95% żądań i ≤ 5,0 s dla 99% żądań, przy 50 jednocześnie zalogowanych pracownikach obsługi i 50 000 spraw w bazie. *(Do potwierdzenia — skala danych i liczba jednocześnie pracujących osób.)*
- **Sposób weryfikacji:** test wydajnościowy na środowisku testowym z danymi o zadanej skali (generator danych) oraz pomiar percentyli czasu odpowiedzi z monitoringu po wdrożeniu.
- **Priorytet:** Must.

#### NFR-02: Przepustowość przyjęcia zgłoszeń

- **Charakterystyka ISO/IEC 25010:** wydajność (wykorzystanie zasobów, przepustowość).
- **Treść wymagania:** sprawy przychodzące oboma kanałami wejściowymi (formularz WWW — FR-01, skrzynka e-mail — FR-02; MOD-01, PROC-01) muszą być rejestrowane automatycznie, bez ręcznego działania pracownika, także w szczycie zgłoszeń.
- **Miara:** czas od odebrania wiadomości e-mail do pojawienia się sprawy na liście spraw; liczba zgłoszeń przyjętych bez błędu w ciągu godziny.
- **Wartość docelowa i warunki:** ≤ 5 min dla 99% wiadomości; brak utraty zgłoszeń przy szczycie 200 zgłoszeń na godzinę i skrzynce z 10 000 wiadomości. *(Do potwierdzenia — oczekiwana liczba zgłoszeń w szczycie.)*
- **Sposób weryfikacji:** test z wygenerowanym obciążeniem (200 zgłoszeń na godzinę przez godzinę) oraz kontrola kompletności: liczba wiadomości na skrzynce testowej równa liczbie spraw utworzonych w systemie.
- **Priorytet:** Must.

#### NFR-03: Dostępność i ciągłość działania

- **Charakterystyka ISO/IEC 25010:** niezawodność (dostępność, odporność na błędy, odtwarzalność).
- **Treść wymagania:** system musi być dostępny dla pracowników obsługi w godzinach pracy działu. Wymaganie obejmuje dwie odrębne sytuacje: **odporność na awarie** — awaria pojedynczego elementu infrastruktury (węzeł aplikacji, węzeł bazy danych, serwer pocztowy) nie może zatrzymać przyjmowania i obsługi spraw, system działa wtedy dalej w trybie ograniczonym — oraz **odzyskanie po awarii całkowitej**, prowadzone według opisanej procedury (MOD-01, MOD-02, MOD-05).
- **Miara:** procent dostępności systemu w miesiącu w oknie pracy działu; liczba spraw utraconych przy wyłączeniu pojedynczego elementu; RPO (maksymalna dopuszczalna utrata danych); RTO (czas przywrócenia działania po pełnej awarii).
- **Wartość docelowa i warunki:** dostępność ≥ 99,0% miesięcznie w oknie 6:00–22:00 w dni robocze. *Odporność na awarie:* wyłączenie węzła aplikacji, węzła bazy danych lub serwera pocztowego nie zatrzymuje przyjmowania i obsługi spraw — przy niedostępnej skrzynce e-mail system nadal przyjmuje zgłoszenia z formularza WWW i pozwala pracować na sprawach już zarejestrowanych, a żadna zgłoszona sprawa nie jest tracona. *Odzyskanie po awarii całkowitej:* RPO ≤ 24 h i RTO ≤ 4 h. Progi RTO i RPO odnoszą się wyłącznie do pełnej niedostępności systemu i nie są miarą odporności na awarię pojedynczego elementu. *(Do potwierdzenia — okno pracy działu, progi RPO i RTO oraz zakres działania w trybie ograniczonym, ZAL-02.)*
- **Sposób weryfikacji:** *odporność na awarie* — test na środowisku testowym z wyłączonym węzłem aplikacji i węzłem bazy danych (sprawy są przyjmowane i obsługiwane) oraz test z wyłączoną usługą pocztową (zgłoszenia z formularza WWW są rejestrowane, powiadomienia trafiają do ponowienia); *odzyskanie po awarii* — próbne odtworzenie kopii zapasowej na środowisku testowym z pomiarem czasu przywrócenia (RTO ≤ 4 h) i zakresu utraconych danych (RPO ≤ 24 h); *dostępność* — monitoring i raport miesięczny.
- **Priorytet:** Should.

#### NFR-04: Poufność danych osobowych

- **Charakterystyka ISO/IEC 25010:** bezpieczeństwo (poufność, rozliczalność).
- **Treść wymagania:** dane klientów (dane kontaktowe oraz treść zgłoszeń) mogą być dostępne wyłącznie dla osób uprawnionych w macierzy uprawnień (punkt 2.1): pracownicy obsługi, administracja i kierownik obsługi (ACT-03, ACT-04, ACT-06) — w zakresie swoich zadań; klient (ACT-02) — wyłącznie w zakresie własnych spraw i danych; serwis zewnętrzny (ACT-05) — wyłącznie w formie i zakresie uzgodnionym dla realizowanego zadania. Dane nie mogą być przesyłane ani przechowywane w postaci jawnej: wymaganie obejmuje zarówno transmisję, jak i dane w spoczynku (MOD-02, MOD-05).
- **Miara:** sposób szyfrowania transmisji; sposób szyfrowania danych w spoczynku (baza danych, kopie zapasowe, pliki załączników); sposób przechowywania i rotacji kluczy; sposób przechowywania haseł; zakres wglądu danych dla ACT-02 i ACT-05; czas wygaśnięcia nieaktywnej sesji; zakres i okres przechowywania logów dostępu do danych osobowych.
- **Wartość docelowa i warunki:** transmisja wyłącznie szyfrowana (TLS 1.2+); dane osobowe w spoczynku — baza danych, kopie zapasowe i pliki załączników — szyfrowane algorytmem AES-256 lub równoważnym; klucze przechowywane poza repozytorium i poza kodem aplikacji (menedżer sekretów, dostęp wyłącznie dla administratorów) oraz rotowane co 12 miesięcy; hasła wyłącznie jako skrót z solą (Argon2id lub bcrypt); klient widzi wyłącznie własne sprawy i dane, a serwis zewnętrzny otrzymuje dane tylko w uzgodnionym zakresie; sesja wygasa po 30 min bezczynności; każde wejście w dane osobowe klienta rejestrowane z identyfikatorem osoby i czasem; logi przechowywane 12 miesięcy. *(Do potwierdzenia — okres przechowywania danych i logów, tryb usuwania danych klienta oraz zakres danych przekazywanych serwisowi zewnętrznemu.)*
- **Sposób weryfikacji:** przegląd konfiguracji (TLS, szyfrowanie bazy danych i kopii zapasowych, miejsce i sposób przechowywania kluczy, skróty haseł, czas sesji); kontrola, że klucze i dane dostępowe nie występują w repozytorium ani w historii zmian; test uprawnień: klient (ACT-02) nie widzi spraw innych klientów, a konto serwisu zewnętrznego (ACT-05) ma dostęp wyłącznie do uzgodnionego zakresu; test praktyczny (wygaśnięcie sesji, brak dostępu po wylogowaniu); przegląd próbki logów dostępu; wykaz danych osobowych przetwarzanych w systemie.
- **Priorytet:** Must.

#### NFR-05: Kontrola dostępu i rozliczalność zmian

- **Charakterystyka ISO/IEC 25010:** bezpieczeństwo (kontrola dostępu, rozliczalność).
- **Treść wymagania:** system musi egzekwować uprawnienia zgodnie z macierzą uprawnień (punkt 2.1) — operacja bez wymaganych uprawnień nie może zmienić stanu sprawy ani konfiguracji; zmiany statusu, przypisania i konfiguracji muszą być zapisane w historii z identyfikatorem wykonującej osoby (MOD-02, MOD-03, MOD-06).
- **Miara:** liczba udanych operacji wykonanych bez wymaganych uprawnień; kompletność wpisów historii zmian.
- **Wartość docelowa i warunki:** 0 udanych operacji bez uprawnień w zestawie testów negatywnych obejmującym wszystkich aktorów i wszystkie wiersze macierzy uprawnień; 100% zmian statusu, przypisania i konfiguracji ma wpis z autorem i czasem wykonania.
- **Sposób weryfikacji:** testy negatywne — po jednym przypadku na każdy wiersz macierzy uprawnień; przegląd historii sprawy oraz historii operacji administracyjnych po wykonaniu testów.
- **Priorytet:** Must.

#### NFR-06: Dostępność cyfrowa i czas nauki obsługi

- **Charakterystyka ISO/IEC 25010:** użyteczność (dostępność cyfrowa, możliwość nauki, spójność).
- **Treść wymagania:** interfejs musi być obsługiwalny przy użyciu klawiatury i czytelny dla osób ze słabszym wzrokiem, a nowy pracownik obsługi musi wykonać podstawowe czynności bez dodatkowego szkolenia (MOD-01, MOD-02).
- **Miara:** liczba naruszeń kryteriów WCAG 2.1 AA w audycie i w teście manualnym; czas wykonania zadania „zarejestruj sprawę i zmień jej status” przez osobę korzystającą z systemu po raz pierwszy.
- **Wartość docelowa i warunki:** zgodność z WCAG 2.1 na poziomie AA w zakresie formularzy, komunikatów i nawigacji: brak naruszeń kryteriów WCAG 2.1 AA wskazanych przez audyt oraz potwierdzonych w teście manualnym (wynik audytu i testu: 0 naruszeń); ocena obejmuje kontrast, etykiety pól, obsługę klawiaturą i komunikaty o błędach; wykonanie zadania w ≤ 5 min bez instrukcji przez 4 z 5 osób testujących. *(Do potwierdzenia — zakres i termin testu z użytkownikami.)*
- **Sposób weryfikacji:** audyt automatyczny (narzędzie do sprawdzania dostępności) na wszystkich widokach systemu oraz test manualny z 5 osobami spoza zespołu (obserwacja i pomiar czasu); podstawą odbioru są raport z audytu oraz protokół testu manualnego.
- **Priorytet:** Should.

#### NFR-07: Konfiguracja i wdrożenie bez zmian w kodzie

- **Charakterystyka ISO/IEC 25010:** utrzymywalność (modułowość, łatwość zmian, testowalność).
- **Treść wymagania:** parametry pracy systemu (kategorie spraw, grupy wsparcia, progi SLA, dane dostępowe do skrzynki pocztowej) muszą być zmieniane przez konfigurację, bez modyfikacji kodu i bez ponownego wdrożenia (MOD-06), a nowa wersja musi dać się wdrożyć według opisanej procedury.
- **Miara:** liczba parametrów wymagających zmiany w kodzie; czas wdrożenia nowej wersji; udział linii kodu aplikacji objętych testami automatycznymi, odczytany z raportu pokrycia generowanego w potoku CI.
- **Wartość docelowa i warunki:** 0 parametrów zmienianych w kodzie; wdrożenie nowej wersji w ≤ 30 min przez jedną osobę na podstawie dokumentacji w repozytorium; testy automatyczne pokrywają ≥ 60% linii kodu aplikacji — miarą jest pokrycie linii (ang. line coverage) odczytane z raportu narzędzia użytego w potoku CI (np. pytest-cov dla Pythona lub JaCoCo dla Javy), bez kodu testów, plików konfiguracyjnych i migracji; dodatkowo testy scenariuszowe obejmują pełne przebiegi PROC-01 i PROC-02.
- **Sposób weryfikacji:** przegląd repozytorium (parametry konfiguracyjne poza kodem, dokumentacja wdrożenia, testy, konfiguracja potoku CI) oraz odczyt raportu pokrycia z ostatniego przebiegu CI i uruchomienie testów scenariuszowych PROC-01 i PROC-02; próbne wdrożenie nowej wersji na środowisku testowym przez osobę inną niż autor zmiany.
- **Priorytet:** Should.

#### NFR-08: Kompatybilność przeglądarek i wymiana danych

- **Charakterystyka ISO/IEC 25010:** kompatybilność (współistnienie, wymienialność danych).
- **Treść wymagania:** system ma działać w typowych przeglądarkach bez instalowania dodatków, również na mniejszych ekranach, a zestawienia mają być przekazywane Zamawiającemu w formacie otwieranym w arkuszu kalkulacyjnym (MOD-04).
- **Miara:** liczba obsługiwanych przeglądarek i ich wersji; minimalna szerokość ekranu; liczba formatów eksportu zestawień.
- **Wartość docelowa i warunki:** dwie ostatnie wersje Chrome, Firefox, Edge i Safari; poprawne działanie od 360 px szerokości ekranu; eksport zestawień do CSV i XLSX otwierany w Microsoft Excel i LibreOffice Calc. *(Do potwierdzenia — lista przeglądarek używanych u Zamawiającego i oczekiwany format raportów.)*
- **Sposób weryfikacji:** test na macierzy przeglądarek i rozdzielczości (lista przypadków) oraz otwarcie wyeksportowanego pliku w obu arkuszach i porównanie wartości z widokiem w systemie.
- **Priorytet:** Should.

### Do potwierdzenia z Zamawiającym

- **NFR-01** — skala danych i liczba jednocześnie pracujących osób, od których zależą wartości docelowe czasu odpowiedzi.
- **NFR-02** — oczekiwana liczba zgłoszeń w szczycie (kanał e-mail i formularz WWW).
- **NFR-03** — okno pracy działu obsługi, progi RPO i RTO, dopuszczalny zakres działania w trybie ograniczonym przy awarii pojedynczego elementu (ZAL-02).
- **NFR-04** — okres przechowywania danych i logów, tryb realizacji usunięcia danych klienta oraz zakres danych przekazywanych serwisowi zewnętrznemu.
- **NFR-06** — zakres i termin testu z użytkownikami.
- **NFR-08** — lista przeglądarek używanych u Zamawiającego i oczekiwany format zestawień.
