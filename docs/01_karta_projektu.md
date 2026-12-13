# 1. Karta Projektu i Uzasadnienie Biznesowe

**Nazwa robocza systemu:** SerwisDesk  
**Temat nr 5:** System Obsługi Zgłoszeń Serwisowych i Reklamacji (Helpdesk / Service Desk)  
**Zespół:** `suzumeyu` (PM), `Arecki-ship-it`, `malwlukasi`
**Wersja karty:** v0.1

## 1.1. Cel wdrożenia i korzyści biznesowe klienta

**Klient / odbiorca:** Dystrybutor elektroniki użytkowej, w szczególności dział obsługi posprzedażowej. Proponowanym sponsorem po stronie klienta jest dyrektor operacyjny. W projekcie akademickim rolę Zamawiającego pełni prowadzący.

**Problem (stan obecny, założenie do potwierdzenia).** Zgłoszenia serwisowe i reklamacje wpływają przez formularz WWW oraz e-mail, a pracownicy ręcznie przypisują sprawy do grup wsparcia. Informacje o statusie i ustaleniach są rozproszone między skrzynką pocztową a rejestrem spraw. Pracownik przejmujący zgłoszenie musi odtworzyć jego historię, a kierownikowi trudno wskazać sprawy zagrożone przekroczeniem terminu. Skutkiem mogą być opóźnione odpowiedzi i dodatkowe zapytania klientów o stan sprawy.

**Cel biznesowy.** Wdrożenie SerwisDesk ma skrócić średni czas pierwszej merytorycznej odpowiedzi z 16 do maksymalnie 8 godzin roboczych oraz ograniczyć przekazywanie spraw z powodu błędnego przypisania. W ciągu trzech miesięcy od wdrożenia dział obsługi ma odpowiadać w terminie SLA na co najmniej 90% spraw objętych tym terminem. Wartości są założeniami zespołu do potwierdzenia z Zamawiającym.

**Mierniki sukcesu:**

| ID     | Miernik                                                                 | Wartość obecna                  | Wartość docelowa                 | Sposób pomiaru                                                                                                                         |
| ------ | ----------------------------------------------------------------------- | ------------------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| CEL-01 | Średni czas do pierwszej merytorycznej odpowiedzi                       | 16 godzin roboczych (założenie) | ≤ 8 godzin roboczych (założenie) | Czas od wpływu zgłoszenia do pierwszej odpowiedzi pracownika. Automatyczne potwierdzenie przyjęcia pomija się w pomiarze.              |
| CEL-02 | Odsetek spraw z pierwszą odpowiedzią w terminie SLA                     | 70% (założenie)                 | ≥ 90% (założenie)                | Udział spraw obsłużonych w terminie wśród spraw objętych SLA pierwszej odpowiedzi, dla których odpowiedź wysłano lub termin już minął. |
| CEL-03 | Odsetek spraw przekazanych do innej grupy z powodu błędnego przypisania | 20% (założenie)                 | ≤ 10% (założenie)                | Udział spraw z co najmniej jednym przekazaniem oznaczonym jako korekta błędnego przypisania wśród wszystkich przypisanych spraw.       |

Weryfikacja wartości bazowych wymaga danych z obecnego procesu. Wyniki należy porównać po trzech miesiącach od wdrożenia, osobno dla zgłoszeń serwisowych i reklamacji.

## 1.2. Identyfikacja interesariuszy

| ID     | Interesariusz                    | Typ   | Rola wobec systemu                                             | Potrzeby / oczekiwania                                                 | Wpływ | Zainteresowanie |
| ------ | -------------------------------- | ----- | -------------------------------------------------------------- | ---------------------------------------------------------------------- | :---: | :-------------: |
| INT-01 | Dyrektor operacyjny dystrybutora | wewn. | Sponsor biznesowy, zatwierdza cele i odbiór                    | Krótszy czas obsługi i mierzalne wyniki                                |   W   |        Ś        |
| INT-02 | Klient dystrybutora              | zewn. | Zgłasza usterkę lub reklamację i otrzymuje odpowiedzi          | Proste zgłoszenie sprawy, numer referencyjny i terminowa odpowiedź     |   Ś   |        W        |
| INT-03 | Pracownik obsługi posprzedażowej | wewn. | Rejestruje i prowadzi sprawy                                   | Wspólna kolejka, historia kontaktu i widoczne terminy                  |   Ś   |        W        |
| INT-04 | Administrator systemu            | wewn. | Utrzymuje konfigurację kont, ról i parametrów                  | Przejrzysta konfiguracja i możliwość ustalenia, kto zmienił ustawienia |   Ś   |        Ś        |
| INT-05 | Autoryzowany serwis zewnętrzny   | zewn. | Przekazuje wynik diagnozy lub naprawy w uzasadnionych sprawach | Komplet informacji potrzebnych do obsługi przekazanej sprawy           |   Ś   |        Ś        |
| INT-06 | Kierownik obsługi posprzedażowej | wewn. | Nadzoruje kolejki, terminy i eskalacje                         | Widok obciążenia grup i spraw zagrożonych przekroczeniem SLA           |   W   |        W        |

Wpływ i zainteresowanie podano w skali N (niski), Ś (średni), W (wysoki). Udział autoryzowanego serwisu zewnętrznego wymaga potwierdzenia z Zamawiającym.

## 1.3. Zakres systemu

### In-Scope (co wchodzi w skład realizowanego projektu)

| ID     | Moduł / obszar                       | Opis                                                                                                                                                                                                 |
| ------ | ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MOD-01 | Przyjmowanie zgłoszeń                | Rejestracja zgłoszenia serwisowego lub reklamacji z formularza WWW albo z dedykowanej skrzynki e-mail. Każda sprawa otrzymuje numer referencyjny i potwierdzenie przyjęcia.                          |
| MOD-02 | Obsługa cyklu życia sprawy           | Prowadzenie sprawy od rejestracji przez weryfikację i obsługę aż do rozstrzygnięcia i zamknięcia. System zapisuje historię zmian statusu, przypisania i korespondencji.                              |
| MOD-03 | Kolejki i automatyczne przypisywanie | Kierowanie sprawy do grupy wsparcia na podstawie typu i kategorii. Sprawa, której nie obejmuje żadna reguła, trafia do kolejki weryfikacji. Pracownik może skorygować przypisanie z podaniem powodu. |
| MOD-04 | SLA, eskalacje i raportowanie        | Pomiar czasu pierwszej odpowiedzi i realizacji sprawy według zatwierdzonych reguł. Widok spraw zagrożonych opóźnieniem, powiadomienia i podstawowe zestawienia wyników SLA.                          |
| MOD-05 | Komunikacja o sprawie                | Odpowiedzi i powiadomienia e-mail powiązane z numerem sprawy. Rejestrowanie korespondencji w historii zgłoszenia.                                                                                    |
| MOD-06 | Role i konfiguracja                  | Zarządzanie rolami pracownika, kierownika i administratora oraz konfiguracją kategorii, grup wsparcia i parametrów SLA.                                                                              |

### Out-of-Scope (funkcjonalności świadomie wyłączone z realizacji)

| ID     | Wyłączenie                                                                | Uzasadnienie                                                                                                                                                            |
| ------ | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OUT-01 | Przyjmowanie i obsługa przez telefon, czat, SMS lub media społecznościowe | Pierwsza wersja obejmuje formularz WWW i e-mail. Dodatkowe kanały wymagałyby osobnych integracji.                                                                       |
| OUT-02 | Automatyczne wypłaty zwrotów, korekty faktur i rozliczenia                | SerwisDesk rejestruje rozstrzygnięcie sprawy. Rozliczenia pozostają w procesie finansowym dystrybutora.                                                                 |
| OUT-03 | Logistyka zwrotów i prowadzenie napraw                                    | Zarządzanie przesyłkami, częściami i pracami naprawczymi pozostaje w procesach magazynowych, kurierskich lub serwisowych. W sprawie można odnotować wynik tych działań. |
| OUT-04 | Integracja systemowa z portalem serwisu zewnętrznego lub ERP              | Pierwsza wersja zakłada przekazanie uzgodnionych informacji e-mailem. Integracje wymagają odrębnych ustaleń dotyczących danych i odpowiedzialności.                     |

### Założenia i ograniczenia

| ID     | Rodzaj       | Treść                                                                                                                                                                       | Status                                           |
| ------ | ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| ZAL-01 | założenie    | Zamawiający wskaże grupy wsparcia, kategorie spraw, osoby uprawnione do rozstrzygania reklamacji i reguły przypisywania.                                                    | Do potwierdzenia                                 |
| ZAL-02 | założenie    | Zamawiający uzgodni progi SLA, kalendarz pracy, zasady wstrzymywania licznika i tryb eskalacji. Terminy obsługi reklamacji wymagają odrębnego potwierdzenia z Zamawiającym. | Do potwierdzenia                                 |
| ZAL-03 | założenie    | Odpowiedź e-mail można powiązać ze sprawą za pomocą numeru referencyjnego. Wiadomości bez dopasowania trafią do weryfikacji.                                                | Do potwierdzenia                                 |
| OGR-01 | ograniczenie | Kanałami wejściowymi pierwszej wersji są formularz WWW i e-mail.                                                                                                            | Przyjęte zgodnie z rekomendacją MVP dla tematu 5 |
| OGR-02 | ograniczenie | Rezultatem projektu akademickiego jest Zwarty Dokument Projektowy.                                                                                                          | Zgodne z zasadami przedmiotu                     |

### Ryzyka projektowe

| ID   | Ryzyko                                                                      | Prawdopodobieństwo | Wpływ | Reakcja                                                                                         | Właściciel         |
| ---- | --------------------------------------------------------------------------- | :----------------: | :---: | ----------------------------------------------------------------------------------------------- | ------------------ |
| R-01 | Rozbieżne zasady naliczania SLA dla spraw serwisowych i reklamacji          |         W          |   W   | Uzgodnić oddzielne reguły na przykładach i zapisać decyzje Zamawiającego.                       | Analityk Biznesowy |
| R-02 | Błędne przypisanie sprawy przy braku kategorii lub niejednoznacznych danych |         Ś          |   W   | Przewidzieć kolejkę weryfikacji i omówić z Zamawiającym przykłady korekty przypisania.          | Architekt Systemu  |
| R-03 | Opóźnienie recenzji przy równoległej pracy trzyosobowego zespołu            |         Ś          |   W   | Ustalić recenzenta oraz zastępcę, planować recenzje przed terminem i zgłaszać blokady w Issues. | Project Manager    |

## 1.4. Skład zespołu projektowego i macierz odpowiedzialności (RACI)

**Do uzupełnienia skład zespołu po spotkaniu z zespołem**

| Imię i nazwisko     | Rola wiodąca                       | Login GitHub | Zastępstwo |
| ------------------- | ---------------------------------- | ------------ | ---------- |
| Magdalena Wawryniuk | Project Manager                    | `@suzumeyu`  | [ ]        |
| [ ]                 | Analityk Biznesowy                 | @[ ]         | [ ]        |
| [ ]                 | Architekt Systemu                  | @[ ]         | [ ]        |
| [ ]                 | Projektant Danych i Bezpieczeństwa | @[ ]         | [ ]        |
| [ ]                 | QA / Tech Writer                   | @[ ]         | [ ]        |

**Macierz RACI** — R: wykonuje · A: odpowiada (dokładnie jedno w wierszu) · C: konsultowany · I: informowany

**Do uzupełnienia macierz RACI po spotkaniu z zespołem**

| Zadanie / produkt                           | [Osoba 1] | [Osoba 2] | [Osoba 3] | [Osoba 4] | [Osoba 5] |
| ------------------------------------------- | :-------: | :-------: | :-------: | :-------: | :-------: |
| Rozdz. 1 — Karta projektu                   |    A/R    |     C     |     I     |     I     |     C     |
| Rozdz. 2 — Wymagania (FR)                   |     C     |    A/R    |     C     |     I     |     R     |
| Rozdz. 2 — Wymagania (NFR)                  |     I     |     R     |     C     |     C     |     A     |
| Rozdz. 2 — Diagramy procesów                |     I     |    A/R    |     C     |     I     |     C     |
| Rozdz. 3 — Architektura i ADR               |     I     |     C     |    A/R    |     C     |     C     |
| Rozdz. 4 — ERD i słownik danych             |     I     |     C     |     C     |    A/R    |     I     |
| Rozdz. 4 — Sekwencje i API                  |     I     |     C     |    A/R    |     R     |     C     |
| Rozdz. 5 — Bezpieczeństwo i eksploatacja    |     I     |     I     |     C     |    A/R    |     C     |
| Rozdz. 6 — Macierz śledzenia                |     I     |     C     |     C     |     C     |    A/R    |
| Integracja dokumentu i PDF                  |     C     |     I     |     I     |     I     |    A/R    |
| Harmonogram, Issues, kontakt z Zamawiającym |    A/R    |     I     |     I     |     I     |     I     |
| Prezentacja i obrona                        |     A     |     R     |     R     |     R     |     R     |

**Zasady współpracy zespołu.** Zadania zapisujemy w GitHub Issues i śledzimy na tablicy ZAP-SerwisDesk – plan prac. Zmiany w dokumentacji zgłaszamy przez Pull Request z co najmniej jedną recenzją innej osoby z zespołu. Proponowany czas na recenzję wynosi 48 godzin. Decyzje dotyczące reguł biznesowych potwierdza Zamawiający, a ustalenia zapisujemy w powiązanym Issue. Komunikujemy się przez WhatsApp na dedykowanej grupie utworzonej stricte pod projekt. Termin cyklicznego spotkania online **uzupełnimy po uzgodnieniu w zespole**.
