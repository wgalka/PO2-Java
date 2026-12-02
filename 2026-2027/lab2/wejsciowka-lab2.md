---
layout: default
title: "Wejściówka praktyczna — Lab 2 (JavaFX)"
---

# Kartkówka praktyczna — JavaFX (15 minut)

1. **Nowy projekt i okno**  
   Utworzyć w IntelliJ IDEA nowy projekt Maven z **JDK 27** i **JavaFX 27** oparty na FXML (główny kontener `BorderPane`). W `pom.xml` ustawić `<maven.compiler.release>27</maven.compiler.release>`, kliknąć **Load Maven Changes** (`Ctrl+Shift+O`) i **odczekać na zakończenie indeksowania na dolnym pasku IDE** przed uruchomieniem (w razie błędu `--source 8` nie wybierać `Switch to 9`, tylko przeładować projekt w panelu Maven). Ustawić tytuł okna na `Sprawdzian JavaFX — GUS` oraz rozmiar `680 × 440` i uruchomić aplikację.

2. **Przycisk z licznikiem kliknięć**  
   W początkowym widoku środkowym umieścić etykietę z własnym imieniem i nazwiskiem oraz przycisk z napisem `Kliknięto: 0 razy`. Podpiąć akcję w kontrolerze, która po każdym kliknięciu zwiększa licznik o `1` i zmienia napis na przycisku (`Kliknięto: 1 razy`, `Kliknięto: 2 razy`, …).

3. **Programowa zmiana tła**  
   Dodać obok przycisk `Zmień tło`, który z poziomu kodu Javy przełącza kolor tła okna między jasnym (`#F7F9FC`) a ciemnym (`#1B2430`) wraz z dopasowaniem koloru tekstu etykiety.

4. **Pasek menu podmieniający zawartość okna**  
   Umieścić na górze okna pasek `MenuBar` z menu `Widok` zawierającym dwie opcje: **`Licznik kliknięć`** oraz **`Tabela`**. Po wybraniu danej opcji podmienić programowo zawartość środkowej części bieżącego okna (`setCenter(...)` lub przełączenie widoku) — **nie otwierać nowego okna**.

5. **Tabela z 4 kolumnami i dodawaniem wiersza**  
   W widoku **`Tabela`** wyświetlić kontrolkę `TableView` z **4 kolumnami** (`Rok`, `Województwo`, `Wskaźnik`, `Wartość`) z dwoma wierszami początkowymi:

   | Rok | Województwo | Wskaźnik | Wartość |
   |---|---|---|---|
   | `2024` | `Podkarpackie` | `Stopa bezrobocia` | `6,10` |
   | `2024` | `Małopolskie` | `Stopa bezrobocia` | `3,80` |

   Dodać pole `TextField` oraz przycisk `Dodaj`, który dopisuje do tabeli nowy wiersz dla roku `2025` z wpisaną wartością.
