# ZAP-SerwisDesk — SerwisDesk

> Projekt systemu informatycznego realizowany w ramach przedmiotu **Zaawansowany projekt zespołowy cz. 1**.
> Produktem semestru jest **Zwarty Dokument Projektowy** (bez implementacji).

# SerwisDesk

SerwisDesk to projekt systemu do przyjmowania i obsługi zgłoszeń serwisowych oraz reklamacji. Sprawy mogą wpływać przez formularz WWW lub dedykowaną skrzynkę e-mail.

| Informacja           | Wartość                                                                                                                                               |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Temat nr 5           | System Obsługi Zgłoszeń Serwisowych i Reklamacji (Helpdesk / Service Desk)                                                                            |
| Klient (zamawiający) | Dystrybutor elektroniki użytkowej, w szczególności dział obsługi posprzedażowej. W projekcie akademickim rolę zamawiającego pełni prowadzący zajęcia. |
| Grupa zajęciowa      | **G2**                                                                                                                                                |
| Wydania              | [Releases](https://github.com/suzumeyu/ZAP-SerwisDesk/releases)                                                                                       |
| Status               | W opracowaniu                                                                                                                                         |

## Zespół

| Imię i nazwisko     | Rola                                 | Login GitHub                                               |
| ------------------- | ------------------------------------ | ---------------------------------------------------------- |
| Magdalena Wawryniuk | Project Manager                      | [@suzumeyu](https://github.com/suzumeyu)                   |
| Maciej Wasilewski   | Analityk Biznesowy                   | [@maciej-wasilewski](https://github.com/maciej-wasilewski) |
| Arkadiusz Połaski   | Architekt Systemu                    | [@Arecki-ship-it](https://github.com/Arecki-ship-it)       |
| Malwina Łukasiewicz | Projektantka Danych i Bezpieczeństwa | [@malwlukasi](https://github.com/malwlukasi)               |
| Jan Fabisiak        | QA / Tech Writer                     | [@jfabis](https://github.com/jfabis)                       |

## Cel systemu (2–3 zdania)

[Dla kogo powstaje system, jaki problem rozwiązuje i jaka jest najważniejsza korzyść biznesowa.]

## Zwarty Dokument Projektowy

| Rozdz. | Plik                                                                                    | Właściciel                         | Status |
| ------ | --------------------------------------------------------------------------------------- | ---------------------------------- | ------ |
| —      | [Strona tytułowa, historia zmian, spis treści](docs/00_zwarty_dokument.md)              | QA / Tech Writer                   | ☐      |
| 1      | [Karta Projektu i Uzasadnienie Biznesowe](docs/01_karta_projektu.md)                    | PM                                 | ☑      |
| 2      | [Specyfikacja Wymagań Systemowych](docs/02_wymagania.md)                                | Analityk + QA                      | ☐      |
| 3      | [Architektura Systemu i Decyzje Technologiczne](docs/03_architektura.md)                | Architekt                          | ☐      |
| 4      | [Szczegółowy Projekt Danych i Logiki](docs/04_dane_i_logika.md)                         | Projektant Danych + Architekt      | ☐      |
| 5      | [Bezpieczeństwo, Infrastruktura i Eksploatacja](docs/05_bezpieczenstwo_eksploatacja.md) | Projektant Danych i Bezpieczeństwa | ☐      |
| 6      | [Matryca Śledzenia Wymagań](docs/06_macierz_sledzenia.md)                               | QA / Tech Writer                   | ☐      |
| —      | [Rejestr decyzji architektonicznych (ADR)](docs/adr/README.md)                          | Architekt                          | ☐      |

Statusy: ☐ nie rozpoczęto · ◐ w opracowaniu · ☑ zrecenzowane i scalone.

## Struktura repozytorium

```text
/
├── README.md                 ← ten plik
├── CONTRIBUTING.md           ← zasady pracy zespołu (gałęzie, PR, recenzje)
├── CHANGELOG.md              ← historia wersji (tagów)
├── .github/                  ← szablony PR i Issues
└── docs/
    ├── 00_zwarty_dokument.md ← scalenie rozdziałów do PDF
    ├── 01_karta_projektu.md … 06_macierz_sledzenia.md
    ├── adr/                  ← ADR-001, ADR-002 …
    ├── diagramy/             ← źródła diagramów spoza Mermaid (.drawio, .puml, .bpmn)
    ├── img/                  ← eksporty diagramów (SVG/PNG)
    └── zalaczniki/           ← prezentacja i protokół odbioru; makiety (opcjonalnie)
```

## Pierwsze 15 minut (Zjazd 1) — instrukcja dla zespołu

1. **PM:** _Use this template → Create a new repository_, nazwa `ZAP-[NazwaZespolu]`, widoczność **Public** (zalecane).
2. **PM:** _Settings → Collaborators_: dodaj wszystkich członków zespołu oraz prowadzącego `@wmwspa`. Każdy przyjmuje zaproszenie.
3. **PM:** _Settings → Branches_: ochrona `main` (wymagany PR + 1 zatwierdzenie). Szczegóły: G03, rozdz. 1.3.
4. **PM:** utwórz etykiety (`rozdz-1` … `rozdz-6`, `adr`, `recenzja`, `uwaga-prowadzacego`, `uwaga-odbioru`, `blokada`, `pytanie-do-klienta`) i kamienie milowe (`v0.5 – Zjazd 2`, `v0.9 – Zjazd 3`, `v1.0 – Odbiór` — termin 48 h przed sesją odbiorczą).
5. **Każdy:** otwórz repozytorium w przeglądarce, naciśnij **`.`** (github.dev) lub sklonuj je lokalnie, utwórz gałąź `feature/rozgrzewka-<login>`, uzupełnij swój wiersz w tabeli **Zespół** powyżej i zgłoś PR.
6. **Każdy:** zrecenzuj PR kolejnej osoby z listy i zatwierdź go (_Approve_).
7. **Zespół:** uzupełnij w `docs/01_karta_projektu.md` cel, zakres (In/Out-of-Scope) i w `docs/02_wymagania.md` ≥ 5 User Stories (Must) → PR → merge → **tag `v0.1`**.

Pełny opis zasad: [CONTRIBUTING.md](CONTRIBUTING.md).

---

<sub>Wszystkie dane w projekcie (osoby, organizacje, liczby) są fikcyjne i służą wyłącznie celom dydaktycznym.</sub>
