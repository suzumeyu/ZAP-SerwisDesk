# 6. Matryca Śledzenia Wymagań (Traceability Matrix)

<!--
Właściciel wiodący: QA / Tech Writer. Aktualizuje ją autor każdego PR zmieniającego wymagania lub elementy projektu.
Minimum: 100% FR "Must" i 100% NFR ma powiązanie z co najmniej jednym elementem architektury/danych/sekwencji.
Typowe błędy: macierz uzupełniana w ostatniej chwili i niezgodna z treścią; ID nieistniejące w rozdziałach;
"osierocone" wymagania (brak realizacji) lub "osierocone" elementy projektu (brak wymagania, które uzasadnia ich istnienie).
-->

## 6.1. Wymagania funkcjonalne

| ID Wymagania | Opis skrócony | Priorytet | Proces | Element Architektury (C4/API) | Tabela w ERD | Diagram Sekwencji | Cel (CEL) |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| FR-01 | [Utworzenie rezerwacji] | Must | PROC-01 | API aplikacji / API-02 | REZERWACJA, TERMIN | SEQ-01 | CEL-01 |
| FR-02 | [ ] | Must | | | | | |
| FR-03 | [ ] | Must | | | | | |
| … | | | | | | | |

## 6.2. Wymagania niefunkcjonalne

| ID Wymagania | Opis skrócony | Element architektury / rozwiązanie | Rozdział / ADR | Sposób weryfikacji |
| :--- | :--- | :--- | :--- | :--- |
| NFR-01 | czas odpowiedzi listy i szczegółów spraw: 95% żądań ≤ 2,0 s | indeksy na kolumnach filtrów (status, grupa wsparcia, termin) i stronicowanie listy spraw; szczegóły rozwiązania w rozdz. 4 | 2.4, rozdz. 4 | test wydajnościowy (50 osób, 50 000 spraw), pomiar percentyli z monitoringu |
| NFR-02 | automatyczna rejestracja zgłoszeń: 99% wiadomości ≤ 5 min, szczyt 200 zgłoszeń/h | kolektor wiadomości ze skrzynki z ponawianiem prób i kolejka zgłoszeń; szczegóły w rozdz. 3–4 | 2.4, rozdz. 3 | test obciążeniowy skrzynki, porównanie liczby wiadomości i spraw |
| NFR-03 | dostępność ≥ 99,0% w oknie 6:00–22:00, RPO ≤ 24 h, RTO ≤ 4 h | kopie zapasowe bazy i procedura odtworzenia; rozdzielenie usługi WWW, bazy i poczty | 2.4, rozdz. 5 | monitoring dostępności, test odtworzenia kopii, test odcięcia poczty |
| NFR-04 | poufność danych osobowych: TLS 1.2+, hasła jako skrót z solą, sesja 30 min | szyfrowanie transmisji, skrót haseł z solą, ograniczony czas sesji, log dostępu do danych osobowych | 2.4, rozdz. 5 | przegląd konfiguracji, test wygaśnięcia sesji, przegląd logów |
| NFR-05 | kontrola dostępu (0 operacji bez uprawnień) i rozliczalność zmian | egzekwowanie macierzy uprawnień w warstwie aplikacji; historia zmian sprawy i operacji administracyjnych | 2.1, 2.4, rozdz. 5 | testy negatywne do macierzy uprawnień, przegląd historii sprawy |
| NFR-06 | WCAG 2.1 AA; pierwsza samodzielna obsługa sprawy ≤ 5 min | spójne formularze i komunikaty, obsługa klawiaturą, kontrast, etykiety pól | 2.4 | audyt automatyczny, test manualny z 5 osobami |
| NFR-07 | konfiguracja bez zmian w kodzie, wdrożenie ≤ 30 min, testy ≥ 60% | parametry konfiguracyjne poza kodem, procedura wdrożenia w repozytorium, testy automatyczne | 2.4, rozdz. 5 | przegląd repozytorium, próbne wdrożenie przez inną osobę |
| NFR-08 | 2 ostatnie wersje Chrome, Firefox, Edge, Safari; ekran od 360 px; eksport CSV i XLSX | interfejs responsywny; eksport zestawień z warstwy raportowej (MOD-04) | 2.4, rozdz. 4 | macierz przeglądarek i rozdzielczości, otwarcie eksportu w arkuszu |

## 6.3. Kontrola pokrycia

| Miara | Wartość |
|---|---|
| Liczba FR Must / pokrytych | 5 Must (FR-01…FR-05); powiązania w tabeli 6.1 uzupełniane w zadaniu #13 |
| Liczba NFR / pokrytych | 8 / 8 |
| Elementy architektury bez powiązanego wymagania | jeszcze nie dotyczy — rozdziały 3–4 powstaną po wydaniu v0.5 |
| Tabele ERD bez powiązanego wymagania | jeszcze nie dotyczy — ERD powstanie po wydaniu v0.5 |
