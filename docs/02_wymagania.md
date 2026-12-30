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

Macierz przedstawia proponowany podział uprawnień aktorów systemu SerwisDesk na podstawie zakresu projektu, wymagań funkcjonalnych oraz procesów PROC-01 i PROC-02.

| Operacja / funkcjonalność | Gość ACT-01 | Klient ACT-02 | Pracownik ACT-03 | Administrator ACT-04 | Serwis ACT-05 | Kierownik ACT-06 |
|---|---|---|---|---|---|---|
| MOD-01 – Złożenie zgłoszenia przez WWW (FR-01) | DP | ✔ | ✖ | ✖ | ✖ | ✖ |
| MOD-01 – Złożenie reklamacji e-mailem (FR-02) | ✖ | ✔ | ✖ | ✖ | ✖ | ✖ |
| MOD-02 – Podgląd własnej sprawy w aplikacji | ✖ | DP | ✖ | ✖ | ✖ | ✖ |
| MOD-02 – Podgląd spraw w zakresie służbowym | ✖ | ✖ | Z1 | ✖ | ✖ | Z2 |
| MOD-02 – Zmiana statusu sprawy (FR-04) | ✖ | ✖ | Z1 | ✖ | ✖ | DP |
| MOD-02 – Zamknięcie zgłoszenia serwisowego (FR-08) | ✖ | ✖ | DP | ✖ | ✖ | DP |
| MOD-02 – Rozstrzygnięcie i zamknięcie reklamacji (FR-08) | ✖ | ✖ | DP | ✖ | ✖ | DP |
| MOD-02 – Ponowne otwarcie sprawy | ✖ | DP | DP | ✖ | ✖ | DP |
| MOD-03 – Ustalenie typu i kategorii sprawy (FR-02) | ✖ | ✖ | Z1 | ✖ | ✖ | DP |
| MOD-03 – Dostęp do kolejki weryfikacji (FR-03) | ✖ | ✖ | DP | ✖ | ✖ | DP |
| MOD-03 – Ręczne przypisanie sprawy do grupy wsparcia (FR-03) | ✖ | ✖ | DP | ✖ | ✖ | DP |
| MOD-03 – Korekta przypisania sprawy z podaniem powodu (FR-11) | ✖ | ✖ | DP | ✖ | ✖ | DP |
| MOD-04 - Monitorowanie terminu pierwszej odpowiedzi (FR-05) | ✖ | ✖ | Z1 | ✖ | ✖ | Z2 |
| MOD-04 - Monitorowanie terminu rozwiązania sprawy (FR-10) | ✖ | ✖ | ✖ | ✖ | ✖ | Z2 |
| MOD-04 - Generowanie i podgląd raportów (FR-13) | ✖ | ✖ | ✖ | ✖ | ✖ | Z2 |
| MOD-04 - Eksport raportów (FR-13) | ✖ | ✖ | ✖ | ✖ | ✖ | DP |
| MOD-04 - Nadzór nad eskalacjami (FR-12) | ✖ | ✖ | ✖ | ✖ | ✖ | Z2 |
| MOD-04 - Inicjowanie eskalacji (FR-12) | ✖ | ✖ | ✖ | ✖ | ✖ | Z2 |
| MOD-05 – Uzupełnianie informacji dotyczących sprawy przez e-mail | ✖ | Własne | ✖ | ✖ | ✖ | ✖ |
| MOD-05 – Komunikacja z klientem (FR-06) | ✖ | ✖ | Z1 | ✖ | ✖ | DP |
| MOD-05 – Podgląd historii sprawy | ✖ | DP | Z1 | ✖ | ✖ | Z2 |
| MOD-05 – Przekazywanie wyników diagnozy lub naprawy e-mailem | ✖ | ✖ | ✖ | ✖ | DP | ✖ |
| MOD-06 – Zarządzanie kontami użytkowników | ✖ | ✖ | ✖ | ✔ | ✖ | ✖ |
| MOD-06 – Nadawanie i odbieranie ról (FR-07) | ✖ | ✖ | ✖ | ✔ | ✖ | ✖ |
| MOD-06 – Konfiguracja kategorii i grup wsparcia (FR-09) | ✖ | ✖ | ✖ | ✔ | ✖ | ✖ |
| MOD-06 – Konfiguracja reguł przydziału | ✖ | ✖ | ✖ | ✔ | ✖ | ✖ |
| MOD-06 – Konfiguracja parametrów SLA (FR-09) | ✖ | ✖ | ✖ | ✔ | ✖ | ✖ |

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
**Powiązane wymagania:** FR-01, FR-02, FR-03, FR-06 (częściowo).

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
**Powiązane wymagania:** FR-05, FR-06, FR-12 (częściowo).

```mermaid
flowchart TD
    S([Start - zarejestrowano sprawę objętą SLA]) --> K1

    subgraph SYS["System SerwisDesk"]
        K1[Rozpoczyna i zapisuje naliczanie SLA - Do potwierdzenia]
        K2[Wylicza termin pierwszej merytorycznej odpowiedzi]
        K3{Czy sprawa oczekuje na dane klienta i obowiązuje reguła wstrzymania SLA?}
        K4[Wstrzymuje naliczanie SLA - Do potwierdzenia]
        K5[Wznawia naliczanie SLA po otrzymaniu danych - Do potwierdzenia]
        K6{Czy termin pierwszej odpowiedzi minął?}
        K7[Oznacza przekroczenie terminu pierwszej odpowiedzi]
        K8[Powiadamia kierownika o przekroczeniu terminu - FR-12]
        K9{Czy pierwsza merytoryczna odpowiedź została wysłana w terminie SLA?}
        K10[Rejestruje pierwszą odpowiedź i kończy naliczanie SLA]
        K11[Oznacza pierwszą odpowiedź jako terminową]
        K12[Rejestruje odpowiedź po terminie SLA i kończy naliczanie SLA]
        K13{Czy osiągnięto próg ostrzeżenia?}
        K14[Powiadamia kierownika o zagrożeniu przekroczenia SLA - FR-12]
        K15{Czy obowiązują reguły powiadamiania FR-12?}
        K16{Czy wysłano już odpowiednie powiadomienie?}
    end

    subgraph P["Pracownik obsługi (ACT-03)"]
        P1[Przygotowuje pierwszą merytoryczną odpowiedź]
        P2[Skutecznie wysyła odpowiedź do klienta]
    end

    subgraph PR["Kierownik obsługi (ACT-06)"]
        PR1[Sprawdza sprawę zagrożoną lub przekraczającą termin]
        PR3{Czy należy eskalować sprawę?}
        PR2[Inicjuje eskalację zgodnie z uprawnieniami i regułami - Do potwierdzenia]
    end

    K1 --> K2
    K2 --> K3
    K3 -->|Tak| K4
    K4 -->|Otrzymano dane klienta| K5
    K5 --> K2
    K3 -->|Nie| K6

    K6 -->|Tak - termin przekroczony| K7
    K7 --> K15
    K15 -->|Nie| P1
    K15 -->|Tak| K16
    K16 -->|Tak| P1
    K16 -->|Nie| K8
    K8 --> PR1

    K6 -->|Nie - termin nie minął| K13
    K13 -->|Nie| P1
    K13 -->|Tak - FR-12 aktywne i nie wysłano ostrzeżenia| K14
    K13 -->|Tak - brak reguły lub już ostrzeżono| P1
    K14 --> PR1

    PR1 --> PR3
    PR3 -->|Tak| PR2
    PR3 -->|Nie| P1
    PR2 --> P1

    P1 -.->|Monitorowanie w trakcie pracy| K3
    P1 --> P2
    P2 --> K9
    K9 -->|Tak - brak przekroczenia| K10
    K10 --> K11
    K11 --> E([Koniec - odpowiedź w terminie])
    K9 -->|Nie - przekroczono SLA| K12
    K12 --> E2([Koniec - pierwsza odpowiedź po terminie SLA])
```

**Opis:** System rozpoczyna monitorowanie terminu pierwszej merytorycznej odpowiedzi po zarejestrowaniu sprawy objętej SLA, zgodnie z regułami oznaczonymi jako „Do potwierdzenia” (FR-05, ZAL-02). Termin jest monitorowany również w trakcie przygotowywania odpowiedzi przez pracownika obsługi (ACT-03).

W przypadku osiągnięcia skonfigurowanego progu ostrzeżenia system może powiadomić kierownika (ACT-06) o zagrożeniu przekroczenia SLA zgodnie z FR-12. Po przekroczeniu terminu system oznacza sprawę jako opóźnioną i może wysłać odpowiednie powiadomienie. Kierownik może zainicjować eskalację zgodnie z posiadanymi uprawnieniami i uzgodnionymi regułami biznesowymi. Monitorowanie terminu jest kontynuowane niezależnie od wykonania eskalacji.

Po skutecznym wysłaniu pierwszej merytorycznej odpowiedzi system kończy naliczanie SLA i weryfikuje dotrzymanie terminu na podstawie rzeczywistego czasu wysłania odpowiedzi oraz obowiązującego terminu SLA. Wcześniejsza eskalacja nie wpływa na wynik pomiaru terminowości (FR-05, FR-06, P-01 w Issue #8).

Powiadamianie o zagrożeniu przekroczenia SLA i eskalacja stanowią funkcjonalności o priorytecie Should (FR-12).

**Założenia - Do potwierdzenia:**

- Moment rozpoczęcia licznika pierwszej merytorycznej odpowiedzi: od wpłynięcia zgłoszenia czy od rejestracji w systemie (FR-05, P-01 w Issue #8).
- Sytuacje i momenty wstrzymywania oraz wznawiania licznika, w szczególności podczas oczekiwania na uzupełnienie informacji przez klienta (FR-05, ZAL-02).
- Progi ostrzegania przed terminem, odbiorcy powiadomień oraz warunki, sposób i kanał eskalacji (FR-12, ZAL-02).
- Zakres uprawnień kierownika obsługi (ACT-06) do inicjowania eskalacji, ręcznego przydzielania oraz pilnego przekierowywania spraw (sekcja 2.1 - macierz uprawnień).

## 2.3. Wymagania funkcjonalne (User Stories)

<!-- Priorytet MoSCoW: Must / Should / Could / Won't. Kryteria akceptacji Given/When/Then — obowiązkowo dla każdego Must. -->

### Zestawienie

| ID | Tytuł | User Story | Aktor | Priorytet | Proces | Moduł |
|---|---|---|---|---|---|---|
| FR-01 | Rejestracja zgłoszenia przez WWW | Jako klient chcę złożyć zgłoszenie przez formularz internetowy, aby zgłosić problem z zakupionym sprzętem. | ACT-02 | Must | PROC-01 | MOD-01 |
| FR-02 | Rejestracja reklamacji z e-maila | Jako klient chcę, aby reklamacja wysłana przeze mnie e-mailem była automatycznie rejestrowana w systemie, abym otrzymał potwierdzenie jej przyjęcia wraz z numerem referencyjnym. | ACT-02 | Must | PROC-01 | MOD-01 |
| FR-03 | Automatyczne przypisanie sprawy do grupy wsparcia | Jako pracownik obsługi chcę, aby sprawy były automatycznie przypisywane do odpowiednich grup wsparcia, aby ograniczyć liczbę błędnych przypisań. | ACT-03 | Must | PROC-01 | MOD-03 |
| FR-04 | Zmiana statusu sprawy | Jako pracownik obsługi chcę zmieniać status sprawy, aby jej aktualny etap realizacji był widoczny w systemie. | ACT-03 | Must | - | MOD-02 |
| FR-05 | Kontrola terminu pierwszej odpowiedzi | Jako pracownik obsługi chcę monitorować termin pierwszej odpowiedzi na zgłoszenie, aby ograniczyć liczbę spraw obsługiwanych z opóźnieniem. | ACT-03 | Must | PROC-02 | MOD-04 |
| FR-06 | Wysłanie odpowiedzi do klienta | Jako pracownik obsługi chcę wysyłać odpowiedzi do klienta bezpośrednio z poziomu prowadzonej sprawy, aby przekazywać informacje dotyczące jej realizacji, prosić o uzupełnienie brakujących danych oraz zachować ciągłość korespondencji. | ACT-03 | Must | PROC-01, PROC-02 | MOD-05 |
| FR-07 | Zarządzanie rolami i uprawnieniami | Jako administrator chcę zarządzać przypisaniem ról i wynikającymi z nich uprawnieniami użytkowników, aby zapewnić im dostęp wyłącznie do funkcjonalności i danych niezbędnych do wykonywania obowiązków. | ACT-04 | Must | - | MOD-06 |
| FR-08 | Rozwiązanie i zamknięcie sprawy | Jako pracownik obsługi chcę rejestrować sposób rozwiązania sprawy oraz zamykać ją zgodnie z posiadanymi uprawnieniami, aby zakończyć proces obsługi i zachować informacje o jego wyniku. | ACT-03 | Must | - | MOD-02 |
| FR-09 | Konfiguracja kategorii, grup wsparcia i parametrów SLA | Jako administrator chcę konfigurować kategorie spraw, grupy wsparcia oraz parametry SLA, aby dostosować działanie systemu do zatwierdzonych reguł biznesowych i zapewnić prawidłowy przebieg obsługi zgłoszeń. | ACT-04 | Must | - | MOD-06 |
| FR-10 | Monitorowanie terminu rozwiązania sprawy | Jako kierownik obsługi chcę monitorować terminy rozwiązania spraw w nadzorowanych grupach wsparcia, aby identyfikować opóźnienia i podejmować działania ograniczające przekroczenia SLA. | ACT-06 | Should | - | MOD-04 |
| FR-11 | Ręczna korekta przydziału sprawy z uzasadnieniem | Jako pracownik obsługi chcę mieć możliwość skorygowania przydziału sprawy do grupy wsparcia wraz z podaniem uzasadnienia, aby ograniczyć liczbę błędnych przypisań i zachować historię wprowadzonych zmian. | ACT-03 | Should | - | MOD-03 |
| FR-12 | Powiadamianie o zagrożeniu przekroczenia SLA i eskalacja | Jako kierownik obsługi chcę otrzymywać powiadomienia o sprawach zagrożonych przekroczeniem SLA oraz mieć możliwość ich eskalacji, aby odpowiednio wcześnie reagować na ryzyko opóźnień. | ACT-06 | Should | PROC-02 (częściowo) | MOD-04 |
| FR-13 | Generowanie raportów dotyczących obsługi spraw | Jako kierownik obsługi chcę generować zestawienia dotyczące obsługi spraw (liczbę zgłoszeń, terminowość pierwszej odpowiedzi, czasy rozwiązania i rozstrzygnięcia w podziale na grupy wsparcia i kategorie), aby ocenić obciążenie działu i przekazać Zamawiającemu dane o jakości obsługi bez ręcznego zestawiania ich w arkuszu. | ACT-06 | Could | - | MOD-04 |
| FR-14 | Powiadamianie klienta o zmianie statusu sprawy | Jako klient chcę otrzymywać automatyczne powiadomienia o zmianie statusu mojej sprawy, aby na bieżąco śledzić postępy jej realizacji i wiedzieć, kiedy wymagane jest podjęcie przeze mnie dodatkowych działań. | ACT-02 | Could | - | MOD-05 |
| FR-15 | Automatyczna realizacja zwrotu środków | Jako klient chcę otrzymywać automatyczny zwrot środków po pozytywnym rozpatrzeniu reklamacji, aby skrócić czas oczekiwania na zwrot pieniędzy. | ACT-02 | Won't (v1.0) | - | Poza zakresem |

**Uwaga:** Znak „-” w kolumnie Proces oznacza brak bezpośredniego powiązania wymagania z procesami zamodelowanymi w sekcji 2.2. Powiązanie częściowe oznacza, że diagram przedstawia jedynie wybrane elementy danego wymagania.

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

**Do potwierdzenia:** Sposób organizacji kolejki weryfikacji – jedna wspólna kolejka lub osobne kolejki zależne od rodzaju sprawy oraz zakres uprawnień do kolejki weryfikacji i ręcznego przydzielania spraw (P-02 i P-04, Issue #8).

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

**Do potwierdzenia:** Moment rozpoczęcia naliczania czasu pierwszej merytorycznej odpowiedzi oraz zasady wstrzymywania licznika SLA podczas oczekiwania na uzupełnienie informacji przez klienta (P-01, Issue #8).

*Scenariusz przekroczenia terminu:*

- **Given** Termin pierwszej merytorycznej odpowiedzi upłynął, a klient nie otrzymał jeszcze takiej odpowiedzi.
- **When** Pracownik obsługi otwiera widok szczegółów sprawy.
- **Then** System wyświetla informację o przekroczeniu terminu pierwszej merytorycznej odpowiedzi.

#### FR-06: Wysłanie odpowiedzi do klienta

- **Given** Pracownik obsługi posiada uprawnienia do obsługi danej sprawy, a w systemie znajdują się poprawne dane kontaktowe klienta.
- **When** Pracownik wprowadza treść odpowiedzi i zatwierdza jej wysłanie.
- **Then** System wysyła wiadomość zawierającą numer referencyjny sprawy na adres e-mail klienta, zapisuje jej treść, datę i godzinę wysłania oraz autora w historii sprawy, a następnie wyświetla potwierdzenie wykonania operacji.

*Scenariusz wysłania prośby o uzupełnienie informacji:*

- **Given** Uprawniony pracownik obsługi stwierdził brak informacji niezbędnych do dalszego prowadzenia sprawy.
- **When** Pracownik przygotowuje i wysyła do klienta wiadomość z prośbą o uzupełnienie brakujących danych.
- **Then** System wysyła wiadomość zawierającą numer referencyjny sprawy oraz treść prośby i rejestruje korespondencję w historii tej sprawy.

*Scenariusz niepoprawnych danych:*

- **Given** Pracownik obsługi nie wprowadził treści wiadomości lub w sprawie brakuje poprawnego adresu e-mail klienta.
- **When** Pracownik próbuje wysłać odpowiedź.
- **Then** System blokuje wysłanie wiadomości, wskazuje brakujące lub niepoprawne dane i zachowuje dotychczas wprowadzoną treść odpowiedzi.

*Scenariusz błędu wysyłki:*

- **Given** Pracownik obsługi przygotował poprawną wiadomość, ale usługa poczty elektronicznej jest niedostępna.
- **When** Pracownik zatwierdza wysłanie odpowiedzi.
- **Then** System informuje pracownika o niepowodzeniu, rejestruje nieudaną próbę wysłania wiadomości i umożliwia ponowienie operacji bez konieczności ponownego wprowadzania jej treści. Nieudana wysyłka nie jest traktowana jako udzielenie pierwszej merytorycznej odpowiedzi na potrzeby SLA.

*Scenariusz braku uprawnień:*

- **Given** Użytkownik nie posiada uprawnień do prowadzenia korespondencji w ramach danej sprawy.
- **When** Próbuje wysłać odpowiedź do klienta.
- **Then** System odrzuca operację, wyświetla komunikat o braku uprawnień i nie wysyła wiadomości.

**Do potwierdzenia:** Możliwość dołączania załączników do odpowiedzi, zasady korzystania z szablonów wiadomości oraz wpływ wysłania prośby o uzupełnienie informacji na status sprawy i naliczanie czasu SLA (P-01, Issue #8).

#### FR-07: Zarządzanie rolami i uprawnieniami

- **Given** Administrator posiada uprawnienia do zarządzania rolami, a w systemie istnieje aktywne konto użytkownika i zdefiniowana rola.
- **When** Administrator przypisuje rolę do konta użytkownika.
- **Then** System zapisuje przypisanie, uwzględnia je podczas kontroli dostępu oraz rejestruje informację o wykonanej operacji.

*Scenariusz odebrania uprawnień:*

- **Given** Użytkownik posiada przypisaną rolę.
- **When** Uprawniony administrator odbiera użytkownikowi tę rolę.
- **Then** System usuwa przypisanie, blokuje dostęp wynikający wyłącznie z odebranej roli i zapisuje zmianę w historii operacji.

*Scenariusz błędu:*

- **Given** Użytkownik nie posiada uprawnień do zarządzania rolami.
- **When** Próbuje zmienić przypisanie ról.
- **Then** System odrzuca operację, wyświetla komunikat o braku uprawnień i zachowuje dotychczasowe przypisania.

**Do potwierdzenia:** Zasady zatwierdzania zmian uprawnień, możliwość łączenia ról oraz zasady nadawania uprawnień administracyjnych.

#### FR-08: Rozwiązanie i zamknięcie sprawy

- **Given** Pracownik obsługi posiada uprawnienia do prowadzenia sprawy i ustalono sposób jej rozwiązania.
- **When** Pracownik wprowadza opis rozwiązania i zatwierdza zapis.
- **Then** System zapisuje informacje o rozwiązaniu sprawy, datę operacji oraz dane pracownika w historii sprawy.

*Scenariusz zamknięcia sprawy:*

- **Given** Sprawa posiada zarejestrowane rozwiązanie lub rozstrzygnięcie, spełnia uzgodnione warunki zamknięcia, a użytkownik posiada odpowiednie uprawnienia.
- **When** Użytkownik zatwierdza zamknięcie sprawy.
- **Then** System zmienia status sprawy na zamknięty, zapisuje datę i godzinę zamknięcia oraz rejestruje operację w historii sprawy.

*Scenariusz niespełnienia warunków zamknięcia:*

- **Given** Sprawa nie spełnia wymaganych warunków zamknięcia.
- **When** Użytkownik próbuje ją zamknąć.
- **Then** System odrzuca operację, informuje użytkownika o niespełnionych warunkach i zachowuje dotychczasowy status sprawy.

*Scenariusz braku uprawnień:*

- **Given** Użytkownik nie posiada uprawnień do zamknięcia danej sprawy.
- **When** Próbuje ją zamknąć.
- **Then** System odrzuca operację, wyświetla komunikat o braku uprawnień i nie zmienia statusu sprawy.

**Do potwierdzenia:** Osoby uprawnione do rozstrzygania i zamykania reklamacji, konieczność uzyskania zgody kierownika, warunki ponownego otwarcia sprawy oraz możliwość zamknięcia sprawy w przypadku braku odpowiedzi klienta (P-03 i P-05, Issue #8).

#### FR-09: Konfiguracja kategorii, grup wsparcia i parametrów SLA

- **Given** Administrator posiada uprawnienia do zarządzania konfiguracją systemu.
- **When** Dodaje lub modyfikuje kategorię sprawy albo grupę wsparcia i zatwierdza poprawne dane.
- **Then** System zapisuje konfigurację, udostępnia ją w odpowiednich funkcjonalnościach i rejestruje zmianę w historii operacji.

*Scenariusz konfiguracji SLA:*

- **Given** Administrator posiada uprawnienia do konfiguracji SLA, a odpowiednie reguły biznesowe zostały zatwierdzone.
- **When** Administrator wprowadza poprawne wartości parametrów SLA i zapisuje konfigurację.
- **Then** System zapisuje nowe parametry, stosuje je zgodnie z uzgodnionymi regułami naliczania SLA i rejestruje zmianę.

*Scenariusz niepoprawnych danych:*

- **Given** Administrator wprowadził niepoprawne dane konfiguracyjne, np. ujemną wartość limitu czasu SLA.
- **When** Próbuje zapisać konfigurację.
- **Then** System odrzuca zapis, wskazuje niepoprawne dane i zachowuje poprzednią konfigurację.

*Scenariusz braku uprawnień:*

- **Given** Użytkownik nie posiada uprawnień do zarządzania konfiguracją.
- **When** Próbuje zmienić kategorię, grupę wsparcia lub parametr SLA.
- **Then** System odrzuca operację, wyświetla komunikat o braku uprawnień i nie modyfikuje konfiguracji.

**Do potwierdzenia:** Szczegółowe progi SLA, kalendarz pracy, zasady wstrzymywania licznika oraz wpływ zmian konfiguracji na wcześniej zarejestrowane sprawy (ZAL-01, ZAL-02, Issue #8).

#### FR-10: Monitorowanie terminu rozwiązania sprawy

- **Given** Kierownik obsługi posiada dostęp do spraw w zakresie Z2, a sprawy mają wyznaczone terminy rozwiązania.
- **When** Kierownik otwiera widok monitorowania terminów.
- **Then** System wyświetla sprawy z nadzorowanych grup wsparcia wraz z czasem pozostałym do terminu oraz oznacza sprawy, dla których termin został przekroczony.

**Do potwierdzenia:** Zasady naliczania i wstrzymywania terminu rozwiązania sprawy (ZAL-02, Issue #8).

#### FR-11: Ręczna korekta przydziału sprawy z uzasadnieniem

- **Given** Pracownik obsługi posiada dostęp do sprawy zgodnie z zakresem Z1 oraz odpowiednie uprawnienie do korekty przydziału, a sprawa wymaga zmiany grupy wsparcia.
- **When** Pracownik wybiera inną dostępną grupę wsparcia i podaje uzasadnienie.
- **Then** System zapisuje nowy przydział oraz rejestruje poprzednią i nową grupę wsparcia, powód korekty, datę operacji i dane pracownika w historii sprawy.

*Scenariusz braku uzasadnienia:*

- **Given** Uprawniony pracownik obsługi wybrał inną grupę wsparcia, ale nie podał uzasadnienia.
- **When** Próbuje zatwierdzić zmianę przydziału.
- **Then** System blokuje operację, informuje o konieczności podania uzasadnienia i zachowuje dotychczasowy przydział.

**Do potwierdzenia:** Zakres uprawnień do ręcznej korekty przydziału oraz sposób określania przyczyn zmiany przydziału (P-04, Issue #8).

#### FR-12: Powiadamianie o zagrożeniu przekroczenia SLA i eskalacja

- **Given** Sprawa posiada określony termin SLA oraz skonfigurowany próg ostrzeżenia.
- **When** System wykrywa osiągnięcie progu ostrzeżenia.
- **Then** System wysyła powiadomienie do uprawnionego odbiorcy zgodnie ze skonfigurowanymi regułami i rejestruje zdarzenie w historii sprawy.

*Scenariusz eskalacji sprawy:*

- **Given** Sprawa spełnia uzgodnione warunki eskalacji, a kierownik obsługi posiada dostęp do sprawy w zakresie Z2 oraz odpowiednie uprawnienie do eskalacji.
- **When** Kierownik inicjuje eskalację sprawy.
- **Then** System realizuje eskalację zgodnie ze skonfigurowanymi regułami i zapisuje informację o wykonanej operacji w historii sprawy.

**Do potwierdzenia:** Progi ostrzeżenia, odbiorcy powiadomień, warunki uruchomienia eskalacji oraz sposób jej realizacji (P-01, ZAL-02, Issue #8).

#### FR-13: Generowanie raportów dotyczących obsługi spraw

- **Given** Kierownik obsługi posiada uprawnienie do generowania zestawień w zakresie Z2, a w systemie istnieją sprawy spełniające kryteria zestawienia.
- **When** Kierownik wybiera zakres zestawienia (okres, grupy wsparcia, kategorie spraw) i zatwierdza jego wygenerowanie.
- **Then** System wylicza wskaźniki dla wybranego zakresu, wyświetla je w formie tabeli z liczbą spraw w każdej pozycji oraz pokazuje datę i godzinę wygenerowania zestawienia.

*Scenariusz eksportu zestawienia:*

- **Given** Zestawienie zostało wygenerowane, zawiera dane i dostępna jest uzgodniona funkcja eksportu.
- **When** Kierownik wybiera eksport zestawienia do pliku.
- **Then** System udostępnia plik w uzgodnionym formacie, zawierający te same wartości, które są widoczne na ekranie, wraz z informacją o zakresie zestawienia.

*Scenariusz braku danych w wybranym zakresie:*

- **Given** W wybranym okresie i zakresie nie ma spraw spełniających kryteria zestawienia.
- **When** Kierownik generuje zestawienie.
- **Then** System wyświetla informację o braku danych dla wybranego zakresu i nie tworzy pustego pliku do pobrania.

*Scenariusz braku uprawnień:*

- **Given** Użytkownik nie posiada uprawnień do generowania lub eksportowania zestawień w wybranym zakresie.
- **When** Próbuje wygenerować zestawienie lub je wyeksportować.
- **Then** System odrzuca operację, wyświetla komunikat o braku uprawnień i nie udostępnia danych spoza zakresu uprawnień użytkownika.

**Zakres wymagania:** FR-10 i FR-12 dotyczą monitorowania terminów poszczególnych spraw oraz reakcji na zagrożenie przekroczenia SLA. FR-13 dotyczy zestawień zbiorczych za wybrany okres, bez wysyłania powiadomień i bez wpływu na przebieg obsługi sprawy.

**Do potwierdzenia:** Zakres wskaźników, definicje terminowości pierwszej odpowiedzi i terminowości rozwiązania sprawy, dostępne okresy zestawień, możliwość eksportu i oczekiwany format pliku (CSV lub XLSX), odbiorcy zestawień oraz okres przechowywania wygenerowanych raportów (ZAL-02, Issue #8).

#### FR-14: Powiadamianie klienta o zmianie statusu sprawy

- **Given** W systemie istnieje zarejestrowana sprawa z poprawnym adresem e-mail klienta, a nowy status jest objęty regułami powiadamiania.
- **When** System zapisuje zmianę statusu sprawy.
- **Then** System automatycznie wysyła klientowi powiadomienie e-mail zawierające numer referencyjny sprawy, nowy status oraz datę zmiany i rejestruje wysyłkę w historii sprawy.

*Scenariusz zmiany statusu niewymagającej powiadomienia:*

- **Given** Nowy status sprawy nie jest objęty regułami powiadamiania klienta.
- **When** System zapisuje zmianę statusu sprawy.
- **Then** System rejestruje zmianę w historii sprawy i nie wysyła powiadomienia do klienta.

*Scenariusz braku zmiany statusu:*

- **Given** Sprawa posiada określony status.
- **When** Pracownik obsługi aktualizuje pozostałe dane sprawy bez zmiany jej statusu.
- **Then** System zapisuje wprowadzone zmiany i nie generuje powiadomienia o zmianie statusu.

*Scenariusz błędu wysyłki powiadomienia:*

- **Given** Zmiana statusu sprawy wymaga powiadomienia klienta, ale usługa poczty elektronicznej jest niedostępna.
- **When** System podejmuje próbę wysłania powiadomienia.
- **Then** System rejestruje nieudaną próbę wysyłki, zachowuje zmieniony status sprawy i umożliwia ponowienie wysyłki powiadomienia.

**Do potwierdzenia:** Lista statusów powodujących automatyczne wysłanie powiadomienia, zakres informacji przekazywanych klientowi oraz zasady ponawiania nieudanych prób wysyłki.

#### FR-15: Automatyczna realizacja zwrotu środków

**Uzasadnienie wyłączenia z zakresu:**

Automatyczna realizacja zwrotu środków nie jest przewidziana w zakresie wersji v1.0 systemu SerwisDesk. System wspiera obsługę i rozstrzyganie reklamacji, jednak nie realizuje bezpośrednio operacji finansowych.

Ewentualny zwrot środków będzie realizowany poza systemem SerwisDesk, zgodnie z procedurami obowiązującymi w organizacji.

Rozszerzenie systemu o automatyczne zwroty może zostać rozważone w kolejnych wersjach po uzgodnieniu zakresu z Zamawiającym.

**Kryteria akceptacji:** Nie dotyczy – wymaganie poza zakresem wersji v1.0.

#### Podsumowanie wymagań funkcjonalnych

| ID | Tytuł | Aktor | Priorytet |
|---|---|---|---|
| FR-01 | Rejestracja zgłoszenia przez WWW | ACT-02 | Must |
| FR-02 | Rejestracja reklamacji z e-maila | ACT-02 | Must |
| FR-03 | Automatyczne przypisanie sprawy do grupy wsparcia | ACT-03 | Must |
| FR-04 | Zmiana statusu sprawy | ACT-03 | Must |
| FR-05 | Kontrola terminu pierwszej odpowiedzi | ACT-03 | Must |
| FR-06 | Wysłanie odpowiedzi do klienta | ACT-03 | Must |
| FR-07 | Zarządzanie rolami i uprawnieniami | ACT-04 | Must |
| FR-08 | Rozwiązanie i zamknięcie sprawy | ACT-03 | Must |
| FR-09 | Konfiguracja kategorii, grup wsparcia i parametrów SLA | ACT-04 | Must |
| FR-10 | Monitorowanie terminu rozwiązania sprawy | ACT-06 | Should |
| FR-11 | Ręczna korekta przydziału sprawy z uzasadnieniem | ACT-03 | Should |
| FR-12 | Powiadamianie o zagrożeniu przekroczenia SLA i eskalacja | ACT-06 | Should |
| FR-13 | Generowanie raportów dotyczących obsługi spraw | ACT-06 | Could |
| FR-14 | Powiadamianie klienta o zmianie statusu sprawy | ACT-02 | Could |
| FR-15 | Automatyczna realizacja zwrotu środków | ACT-02 | Won't (v1.0) |

Łącznie zdefiniowano 15 wymagań funkcjonalnych, w tym 9 wymagań
o priorytecie Must (60%), 3 Should (20%), 2 Could (13,3%)
oraz 1 Won't (6,7%). Dla wszystkich wymagań Must opracowano
kryteria akceptacji w formacie Given/When/Then.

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
