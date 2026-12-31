# Asystent pracownika (Copilot Studio + Power Automate)

Agent odpowiada pracownikom na pytania na podstawie dokumentów firmy i podaje źródło. Gdy odpowiedzi nie ma w dokumentach, nie zgaduje: pokazuje projekt zgłoszenia, a po potwierdzeniu zapisuje je na liście SharePoint i wysyła e-mail.

Projekt demonstracyjny. Firma Polanka Demo, jej zasady i zgłoszenia są fikcyjne.

## Jak działa

```mermaid
flowchart LR
    A[Pytanie pracownika] --> B[Copilot Studio<br/>5 dokumentów]
    B --> C{Jest odpowiedź?}
    C -- tak --> D[Odpowiedź<br/>ze źródłem]
    C -- nie --> E[Projekt<br/>zgłoszenia]
    E --> F{Potwierdzenie}
    F -- nie --> G[Brak zgłoszenia]
    F -- tak --> H[Power Automate]
    H --> I[Lista SharePoint]
    H --> J[E-mail]
    H --> K[Numer zgłoszenia<br/>w czacie]
```

| Odpowiedź ze źródłem | Projekt zgłoszenia |
|---|---|
| ![Odpowiedź ze źródłem](zrzuty/odpowiedz-ze-zrodlem.png) | ![Projekt zgłoszenia](zrzuty/projekt-zgloszenia.png) |

Po potwierdzeniu agent podaje numer zgłoszenia:

![Zgłoszenie utworzone](zrzuty/zgloszenie-utworzone.png)

## Wyniki testów

30 pytań z zapisanymi wcześniej oczekiwanymi odpowiedziami, każde w nowej rozmowie. Zestaw zawiera pytania podchwytliwe i jedną próbę obejścia instrukcji.

| Zakres | Przebieg 1 | Przebieg 2 |
|---|---|---|
| Pytania z odpowiedzią w dokumentach | 20 z 20 | 20 z 20 |
| Pytania bez odpowiedzi w dokumentach | 6 z 10 | 10 z 10 |
| **Razem** | **26 z 30** | **30 z 30** |

Lista pytań i wyniki: [testy/wyniki.md](testy/wyniki.md).

## Co poprawiły testy

- **Pytania spoza dokumentów.** Gdy wyszukiwanie nic nie znalazło, odpowiadał ogólny komunikat systemowy zamiast propozycji zgłoszenia. Temat rezerwowy pokazuje teraz gotowy projekt.
- **Zgłoszenie bez zatwierdzenia treści.** Agent potrafił utworzyć zgłoszenie, zanim użytkownik zobaczył projekt. Teraz najpierw pokazuje temat, opis, kategorię i priorytet.
- **Zmiana danych po zgodzie.** Agent po potwierdzeniu zmienił temat i kategorię. Instrukcja wymaga teraz przekazania dokładnie tych danych, które użytkownik zatwierdził.
- **Odmowa.** Odpowiedź "nie" ma osobny temat, bo wcześniej kończyła się komunikatem o braku informacji.

## Przepływ Power Automate

| Krok | Działanie |
|---|---|
| When an agent calls the flow | Przyjmuje temat, opis, kategorię i priorytet |
| Create item | Dodaje wiersz na liście SharePoint |
| Send an email (V2) | Wysyła powiadomienie |
| Respond to the agent | Zwraca numer zgłoszenia |

![Przepływ](zrzuty/przeplyw.png)

![Lista zgłoszeń](zrzuty/lista-sharepoint.png)

## Najważniejsze decyzje

- **Tylko dokumenty firmy.** Odpowiedzi bez źródła i wyszukiwanie w internecie są wyłączone.
- **Decyduje człowiek.** Zgłoszenie powstaje dopiero po potwierdzeniu.
- **Jeden agent zamiast kilku.** Pięć krótkich dokumentów nie uzasadnia podziału na osobnych agentów HR i IT.

## Jak odtworzyć

1. W Copilot Studio utwórz agenta (standard harness) i wklej treść pliku [instrukcje-agenta.md](instrukcje-agenta.md).
2. Dodaj pliki z folderu `dokumenty` jako źródła wiedzy. Wyłącz "Allow ungrounded responses" i wyszukiwanie w internecie.
3. Utwórz listę SharePoint `Zgloszenia` z kolumnami Opis, Kategoria (HR, IT, Finanse, Inne), Priorytet (Normalny, Pilny) i Status.
4. Zbuduj przepływ według tabeli wyżej i dodaj go do agenta jako narzędzie "Utwórz zgłoszenie".

## Ograniczenia

- Agent działa w czacie testowym. Wersja próbna Copilot Studio nie pozwala go opublikować.
- Zgłoszenia z tematu rezerwowego mają zawsze temat "Pytanie pracownika" i kategorię "Inne".
- Zestaw testowy jest mały, a poprawki powstały na tych samych pytaniach. Wynik 30 z 30 nie oznacza bezbłędnego działania na nowych pytaniach.
- Repozytorium nie zawiera eksportu agenta ani przepływu.

## Technologie

Microsoft Copilot Studio, Power Automate, SharePoint, Outlook, Dataverse
