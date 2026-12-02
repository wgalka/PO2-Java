---
layout: default
title: "Lab 6 — polecenia: czyszczenie danych, 4 tabele, JavaDoc i pakiet jpackage"
---

# Lab 6. Czyszczenie i przetwarzanie danych GUS BDL (4 tabele), JavaDoc i dystrybucja


[Etap 4: Hibernate ORM](../../lab4/v2/README.html) · [Etap 5: JSP](../../lab5/v2/README.html) · [Wyjaśnienia integracji i dystrybucji (v1)](../v1/README.html) · [Interaktywny poradnik animowany](poradnik.html) · [Punkt startowy Lab 6 (ZIP)](projekt-startowy.zip)

Należy kontynuować aplikację desktopową `ekopanel-orm` z Lab 4. Projekt semestralny należy wykonać samodzielnie na odrębnym temacie i zbiorze danych, niezależnie od tej aplikacji laboratoryjnej.

Należy wykonywać zadania w podanej kolejności. Wszystkie zadania są wymagane. W końcowym etapie aplikacja JavaFX 27 z bazą Hibernate 7.4 / H2 zostaje rozbudowana o **obsługę surowych zbiorów z brakami danych (`value == null`)**, **polimorficzną hierarchię klas czyszczenia i analizy szeregów czasowych** (`DropMissingProcessor`, `MeanImputationProcessor`, `NeighborInterpolationProcessor`), **czwartą tabelę relacyjną `processing_log`** przechowującą historię oraz migawki raportów, eksport do formatu Markdown, test wydajności dla **15 000 obserwacji**, dokumentację **JavaDoc** oraz samodzielny obraz wykonawczy **`jpackage` (`EkoPanel.exe`)**.

**Trzy główne efekty nauki w tym laboratorium:**
1. **Polimorfizm i wzorzec Metody Szablonowej w przetwarzaniu danych ekonomicznych:** implementacja klasy abstrakcyjnej `AbstractDataProcessor` i trzech strategii obsługi braków wartości na typie `BigDecimal` wraz ze średnią ważoną, zmianami rok do roku (r/r) oraz normalizacją min–max.
2. **Rozbudowa schematu ORM do 4 tabel i modularyzacja widoku FXML (`<fx:include>`):** utrwalanie historii analiz z migawką CSV w tabeli `processing_log`, eksport raportów Markdown oraz dołączenie nowego modułu widoku bez przeładowywania głównego kontrolera.
3. **Inżynieria wydania aplikacji desktopowej:** przeniesienie bazy do katalogu użytkownika (`~/EkoPanel/data`), dołączenie wbudowanych danych demonstracyjnych działających offline, wygenerowanie dokumentacji API **JavaDoc** oraz zbudowanie przenośnego obrazu Windows z własnym środowiskiem uruchomieniowym przez **Maven Shade Plugin** i **`jpackage`**.

**Środowisko pracy:** **IntelliJ IDEA 2026.3** (stabilne wydanie GA), **JDK 27 GA** (zawierające narzędzia `javadoc` oraz `jpackage`), **JavaFX 27**, **Hibernate ORM 7.4.13.Final**, **H2 2.2.224** oraz Maven — szczegóły w [konfiguracji środowiska](../../srodowisko.html) oraz [instrukcji JavaDoc i dystrybucji](../../javadoc.html).

<figure class="image-example" markdown="1">
  <img src="assets/ekopanel-final-cleaning.png" alt="Zakładka przygotowania i dynamiki danych prezentująca uzupełnione braki z 2022 roku, zmiany r/r i normalizację min–max">
  <figcaption>Zakładka przygotowania i dynamiki danych z uzupełnionymi brakami z 2022 roku, zmianami rok do roku, normalizacją min–max i zapisem do tabeli processing_log.</figcaption>
</figure>

## Zadanie 6.1. Przygotowanie aplikacji `ekopanel-final` i obsługa braków danych (`value == null`)

<details markdown="1">
<summary><strong>Dlaczego brak danych w szeregu ekonomicznym oznacza null (a nie 0,00) i jakie warstwy należy dostosować?</strong></summary>

W rzeczywistych danych statystycznych brak odczytu w wybranym roku (np. luka sprawozdawcza `2022;PL82;AVG_WAGE;;true`) **nie może być zastępowany podczas importu liczbą `0,00`**, ponieważ zero zaniżyłoby średnią płacę z `5 650,00 PLN` do `4 520,00 PLN` i zafałszowało dynamikę r/r. Brakującą wartość reprezentuje się jawnie jako `value = null` z jednoczesnym ustawieniem `included = false` (aby surowy brak nie wchodził do statystyk przed oczyszczeniem).

Aby cały stos technologiczny z Lab 4 przyjął rekordy z `value == null`, należy spójnie zaktualizować cztery miejsca:
1. **Schemat SQL (`schema-h2.sql`) i encję JPA (`ObservationEntity`):** zdjąć ograniczenie `NOT NULL` z kolumny `val` (`nullable = true`).
2. **Walidator i serwis (`ObservationValidator`, `ObservationService`):** dodać parametr `boolean allowMissing` przepuszczający `value == null` podczas importu surowego zbioru (przy zachowaniu wymogu podania liczby w ręcznym formularzu `Zapisz`).
3. **Czytnik CSV (`GusCsvPackageReader`):** w trybie `allowMissing = true` zamieniać pustą kolumnę `value` na `null` i `included = false` (oraz dodać przeciążenia czytające z `InputStream`, wykorzystywane w Zadaniu 6.4 dla wbudowanych zasobów wewnątrz JAR-a).
4. **Komórkę tabeli (`MainController`):** dla niepustego wiersza posiadającego `item == null` wyświetlać czytelne oznaczenie **`"BRAK"`**.

</details>

Przygotowanie projektu i importu zbioru z brakami należy wykonać w trzech krokach.

1. **Kopiowanie projektu z Lab 4 (lub pobranie punktu startowego) i aktualizacja `pom.xml`**
   - W Eksploratorze plików utworzyć folder `PO2-EkoPanel/ekopanel-final` i skopiować do niego z własnego projektu `ekopanel-orm` plik `pom.xml` oraz katalogi `src` i `data` (**pominąć** `target`, `.idea` oraz pliki bazy `.mv.db`). Utworzyć katalog `PO2-EkoPanel/ekopanel-final/docs`.
   - **Dla osób, którym projekt z Lab 4 nie uruchamia się lub ma braki:** pobrać archiwum [projekt-startowy.zip](projekt-startowy.zip) (zawierające kompletny, działający projekt po Lab 4 wraz ze wszystkimi plikami CSV w `data/`, w tym `observations-braki.csv`), rozpakować je bezpośrednio do `PO2-EkoPanel/ekopanel-final` i otworzyć `pom.xml` w IntelliJ IDEA (**Open as Project**).
   - **Plik:** `ekopanel-final/pom.xml` → ustawić `<artifactId>ekopanel-final</artifactId>`, `<version>1.0.0</version>`, a wewnątrz sekcji `<build>` (bezpośrednio nad `<plugins>`) **dopisać** `<finalName>ekopanel-final-1.0.0</finalName>` i kliknąć **Reload All Maven Projects**.
   - Upewnić się, że w katalogu `data/` znajduje się plik [observations-braki.csv](../../dane/observations-braki.csv) zawierający **3 puste wartości** w roku `2022`:
     - wiersz 32: `2022;PL82;UNEMP_RATE;;true`
     - wiersz 33: `2022;PL82;AVG_WAGE;;true`
     - wiersz 37: `2022;PL21;INV_PER_CAPITA;;true`
   - Utworzyć plik `docs/README.md` z krótkim opisem celu aplikacji (wykrywanie i polimorficzne uzupełnianie braków w szeregach GUS BDL na typie `BigDecimal`, wyznaczanie zmian r/r, normalizacji min–max oraz historii operacji w 4-tabelowej bazie H2).

2. **Dopuszczenie `value == null` w schemacie H2, encji `ObservationEntity`, walidatorze, serwisie i czytniku CSV**
   - **Plik:** `src/main/resources/hibernate.properties` → zmienić nazwę pliku bazy na `hibernate.connection.url=jdbc:h2:./data/ekopanel_final` (aby utworzyć świeżą bazę z nowym schematem).
   - **Plik:** `src/main/resources/db/schema-h2.sql` → w tabeli `observation` zmienić definicję kolumny `val NUMERIC(14, 2) NOT NULL` na `val NUMERIC(14, 2)` (bez `NOT NULL`).
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/orm/entity/ObservationEntity.java` → w adnotacji pola `value` zmienić `nullable = false` na `nullable = true`, a w metodach `apply(...)`, `setValue(...)` oraz `toDto()` obsłużyć `null`:
     `this.value = value == null ? null : value.setScale(2, RoundingMode.HALF_UP);` (oraz analogicznie w `toDto()`).
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/orm/HibernateObservationRepository.java` → w zapytaniu HQL metody `findSummariesByRegion(...)` w warunku `left join ObservationEntity o` dopisać `and o.value is not null` (po `and o.included = true`).
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/service/ObservationValidator.java` → **zastąpić** zawartość pliku wersją z przeciążoną metodą przyjmującą `boolean allowMissing` (oraz wzorcem kodu regionu dopuszczającym kody testowe 15k w Zadaniu 6.4):

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/service/ObservationValidator.java (pełna zawartość)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.service;

     import java.math.BigDecimal;
     import pl.uczelnia.ekopanel.model.Indicator;

     /**
      * Walidator dziedzinowy obserwacji wskaźników GUS BDL operujący na typie {@link BigDecimal}.
      */
     public final class ObservationValidator {
         private ObservationValidator() {
         }

         public static void validate(int year, String regionCode, String indicatorCode,
                                     BigDecimal value, Indicator indicator) {
             validate(year, regionCode, indicatorCode, value, indicator, false);
         }

         public static void validate(int year, String regionCode, String indicatorCode,
                                     BigDecimal value, Indicator indicator, boolean allowMissing) {
             if (year < 1990 || year > 2035) {
                 throw new IllegalArgumentException("Rok musi być z zakresu 1990–2035.");
             }
             if (regionCode == null || !regionCode.strip().matches("[A-Z]{1,2}\\d{2,3}")) {
                 throw new IllegalArgumentException("Kod regionu musi mieć format np. PL82.");
             }
             if (indicatorCode == null || !indicatorCode.strip().matches("[A-Z][A-Z0-9_]{1,29}")) {
                 throw new IllegalArgumentException("Kod wskaźnika musi składać się z wielkich liter, cyfr i podkreśleń.");
             }
             if (value == null) {
                 if (allowMissing) {
                     return;
                 }
                 throw new IllegalArgumentException("Wartość nie może być pusta.");
             }
             if (indicator != null && "%".equals(indicator.unit())
                     && (value.compareTo(BigDecimal.ZERO) < 0 || value.compareTo(new BigDecimal("100")) > 0)) {
                 throw new IllegalArgumentException("Stopa procentowa musi być z zakresu 0–100.");
             }
             if (indicator != null && "PLN".equals(indicator.unit()) && value.compareTo(BigDecimal.ZERO) < 0) {
                 throw new IllegalArgumentException("Wartość kwotowa w PLN nie może być ujemna.");
             }
         }
     }
     ```

     </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/service/ObservationService.java` → przeciążyć metodę `replaceDataset`: dotychczasowe `replaceDataset(regions, indicators, observations)` deleguje do `replaceDataset(regions, indicators, observations, false)`, a w nowej metodzie 4-argumentowej `replaceDataset(..., boolean allowMissing)` przekazać `allowMissing` do `ObservationValidator.validate(obs.year(), reg.code(), ind.code(), obs.value(), ind, allowMissing)`.
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/io/GusCsvPackageReader.java` → **zastąpić** zawartość pliku wersją obsługującą `allowMissing` oraz strumienie `InputStream`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/io/GusCsvPackageReader.java (z trybem allowMissing)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.io;

     import java.io.BufferedReader;
     import java.io.IOException;
     import java.io.InputStream;
     import java.io.InputStreamReader;
     import java.math.BigDecimal;
     import java.nio.charset.StandardCharsets;
     import java.nio.file.Files;
     import java.nio.file.Path;
     import java.util.*;
     import pl.uczelnia.ekopanel.model.*;
     import pl.uczelnia.ekopanel.service.*;

     /**
      * Czytnik pakietu CSV GUS BDL z obsługą braków danych oraz odczytu ze strumieni zasobów.
      */
     public class GusCsvPackageReader {
         public List<Region> readRegions(Path path) throws IOException {
             try (InputStream in = Files.newInputStream(path)) { return readRegions(in); }
         }

         public List<Region> readRegions(InputStream in) throws IOException {
             List<String> lines = readLines(in);
             if (lines.isEmpty() || !lines.getFirst().strip().equals("code;name;macroregion")) {
                 throw new IOException("Nieprawidłowy nagłówek regions.csv");
             }
             List<Region> list = new ArrayList<>();
             for (int i = 1; i < lines.size(); i++) {
                 if (lines.get(i).isBlank()) continue;
                 String[] p = lines.get(i).split(";", -1);
                 list.add(new Region(p[0].strip(), p[1].strip(), p[2].strip()));
             }
             return list;
         }

         public List<Indicator> readIndicators(Path path) throws IOException {
             try (InputStream in = Files.newInputStream(path)) { return readIndicators(in); }
         }

         public List<Indicator> readIndicators(InputStream in) throws IOException {
             List<String> lines = readLines(in);
             if (lines.isEmpty() || !lines.getFirst().strip().equals("code;name;unit;category")) {
                 throw new IOException("Nieprawidłowy nagłówek indicators.csv");
             }
             List<Indicator> list = new ArrayList<>();
             for (int i = 1; i < lines.size(); i++) {
                 if (lines.get(i).isBlank()) continue;
                 String[] p = lines.get(i).split(";", -1);
                 list.add(new Indicator(p[0].strip(), p[1].strip(), p[2].strip(), p[3].strip()));
             }
             return list;
         }

         public List<Observation> readObservations(Path path, Map<String, Region> regs,
                                                   Map<String, Indicator> inds) throws IOException {
             return readObservations(path, regs, inds, false);
         }

         public List<Observation> readObservations(Path path, Map<String, Region> regs,
                                                   Map<String, Indicator> inds, boolean allowMissing) throws IOException {
             try (InputStream in = Files.newInputStream(path)) {
                 return readObservations(in, regs, inds, allowMissing);
             }
         }

         public List<Observation> readObservations(InputStream in, Map<String, Region> regs,
                                                   Map<String, Indicator> inds, boolean allowMissing) throws IOException {
             List<String> lines = readLines(in);
             if (lines.isEmpty() || !lines.getFirst().strip().equals("year;region_code;indicator_code;value;included")) {
                 throw new IOException("Nieprawidłowy nagłówek observations.csv");
             }
             List<Observation> list = new ArrayList<>();
             Set<String> seen = new HashSet<>();
             for (int i = 1; i < lines.size(); i++) {
                 String line = lines.get(i);
                 if (line.isBlank()) continue;
                 int lineNo = i + 1;
                 try {
                     String[] p = line.split(";", -1);
                     int year = Integer.parseInt(p[0].strip());
                     String regCode = p[1].strip();
                     String indCode = p[2].strip();
                     if (!regs.containsKey(regCode)) {
                         throw new IllegalArgumentException("Nieznany kod regionu: " + regCode + ".");
                     }
                     Indicator ind = inds.get(indCode);
                     if (ind == null) {
                         throw new IllegalArgumentException("Nieznany kod wskaźnika: " + indCode + ".");
                     }
                     String rawVal = p[3].strip();
                     BigDecimal val;
                     boolean inc;
                     if (rawVal.isEmpty() && allowMissing) {
                         val = null;
                         inc = false;
                     } else {
                         val = Numbers.parseDecimal(rawVal);
                         inc = Boolean.parseBoolean(p[4].strip());
                     }
                     ObservationValidator.validate(year, regCode, indCode, val, ind, allowMissing);
                     String key = year + "|" + regCode + "|" + indCode;
                     if (!seen.add(key)) {
                         throw new IllegalArgumentException("Duplikat obserwacji: " + key);
                     }
                     list.add(new Observation(null, year, regCode, indCode, val, inc));
                 } catch (RuntimeException ex) {
                     throw new IOException("Wiersz " + lineNo + ": " + ex.getMessage(), ex);
                 }
             }
             return list;
         }

         private static List<String> readLines(InputStream in) throws IOException {
             try (BufferedReader br = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8))) {
                 return br.lines().toList();
             }
         }
     }
     ```

     </figure>

3. **Wyświetlanie oznaczenia `"BRAK"` w `TableView` i próbny import `observations-braki.csv`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/fx/MainController.java` → wprowadzić dwie poprawki:
     - w `valueCol.setCellFactory(...)` w metodzie `updateItem(BigDecimal item, boolean empty)` zastąpić warunek `if (empty || item == null)` rozróżnieniem pustego wiersza od braku wartości:
       ```java
       if (empty) { setText(null); setGraphic(null); }
       else if (isEditing()) { editor.setText(formatForEdit(item)); setText(null); setGraphic(editor); }
       else { setGraphic(null); setText(item == null ? "BRAK" : nf.format(item)); }
       ```
     - w metodzie `onImport()` przekazać flagę `true` do czytnika i serwisu:
       `List<Observation> obs = reader.readObservations(obsPath, regMap, indMap, true);`
       oraz `service.replaceDataset(regs, inds, obs, true);`.
   - **Sprawdzenie:** uruchomić `javafx:run`, kliknąć `Import CSV` (`Ctrl+O`) i wybrać `data/observations-braki.csv` — import kończy się sukcesem (`75 obserwacji`), dla filtra `UNEMP_RATE` widocznych jest `25` wierszy, lecz karta `countCard` pokazuje **`N = 24`**, a w wierszu **`2022 / PL82 / UNEMP_RATE`** kolumna `Wartość` wyświetla napis **`BRAK`** z odznaczonym polem `Analiza`. Natomiast próba zaimportowania `data/observations-bledne.csv` (zawierającego błędny napis tekstowy w kolumnie wartości zamiast pustego braku) nadal jest prawidłowo odrzucana błędem w wierszu 77.

**Wynik:** aplikacja wczytuje zbiory z brakującymi odczytami i wyraźnie oznacza niekompletne rekordy w tabeli jako `BRAK`.

## Zadanie 6.2. Polimorficzna hierarchia czyszczenia i przetwarzania danych na `BigDecimal` (`AbstractDataProcessor`)

🎬 **[Otwórz animowaną miniinstrukcję: Polimorficzne czyszczenie braków danych — Usuwanie, Średnia, Sąsiednie lata](poradnik.html#cleaning)**

<details markdown="1">
<summary><strong>Wzorzec Metody Szablonowej (Template Method), polimorfizm oraz wzory imputacji i dynamiki</strong></summary>

Zamiast pisać rozbudowane instrukcje `if / switch` rozróżniające sposoby naprawy braków danych, w programowaniu obiektowym definiuje się abstrakcyjną klasę bazową `AbstractDataProcessor`:
- **Metoda szablonowa (`public final ProcessingResult process(...)`):** Słowo kluczowe `final` blokuje zmianę ogólnej kolejności kroków w podklasach (walidacja wejścia → skopiowanie listy → wykrycie kluczy brakujących wartości → wywołanie polimorficznego `handleMissing(...)` → posortowanie grup `(region, wskaźnik)` po latach i wyznaczenie zmian r/r, normalizacji min–max oraz średnich).
- **Polimorficzny krok abstrakcyjny (`protected abstract List<Observation> handleMissing(...)`):** Każda konkretna podklasa dostarcza wyłącznie własną regułę traktowania rekordów z `value() == null`. Dzięki temu kontroler GUI przechowuje wszystkie strategie jako `ComboBox<AbstractDataProcessor>` i wywołuje na wybranym obiekcie tę samą metodę `processor.process(subset)`.

Wszystkie obliczenia w klasach analizy wykonuje się w pętlach `for` na `BigDecimal` (`RoundingMode.HALF_UP`):

1. **Uzupełnianie braku średnią grupową (`MeanImputationProcessor`)** dla województwa $r$ i wskaźnika $k$ po zbiorze niepustych lat $T_{r,k}$:

   $$\hat{x}_{r,k} = \frac{1}{\lvert T_{r,k} \rvert} \sum_{t \in T_{r,k}} x_{r,k,t}$$

2. **Interpolacja liniowa z sąsiednich lat (`NeighborInterpolationProcessor`)** dla brakującego roku $t$ (z najbliższego wcześniejszego niepustego roku $t_{-}$ i późniejszego $t_{+}$; na krańcu szeregu, gdy istnieje tylko jeden z sąsiadów, przyjmuje się jego wartość):

   $$\hat{x}_{r,k,t} = \frac{x_{r,k,t_{-}} + x_{r,k,t_{+}}}{2}$$

3. **Średnia ważona** dla dodatnich wag $w_1, w_2, \dots, w_n$ (dla 5-letnich szeregów 2020–2024 domyślnie $w = (1, 1, 2, 2, 3)$, nadając większą wagę latom najnowszym):

   $$\bar{x}_w = \frac{\sum_{i=1}^{n} w_i \cdot x_i}{\sum_{i=1}^{n} w_i}$$

4. **Przyrost rok do roku, dynamika względna oraz normalizacja min–max** (gdy $x_{\max} = x_{\min}$, przyjmuje się $z_i = 0{,}0000$ bez dzielenia przez zero):

   $$\Delta_t = x_t - x_{t-1}, \qquad r_t = \frac{x_t - x_{t-1}}{x_{t-1}} \cdot 100\%, \qquad z_i = \frac{x_i - x_{\min}}{x_{\max} - x_{\min}}$$

</details>

Hierarchię procesorów danych należy zbudować w czterech krokach.

1. **Rekordy wynikowe `SeriesRow` oraz `ProcessingResult` w pakiecie `analysis`**
   - Utworzyć pakiet `pl.uczelnia.ekopanel.analysis` i dodać w nim dwa rekordy opatrzone komentarzami JavaDoc:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/analysis/SeriesRow.java oraz ProcessingResult.java (dwa nowe pliki)</figcaption>

     ```java
     // Plik 1: src/main/java/pl/uczelnia/ekopanel/analysis/SeriesRow.java
     package pl.uczelnia.ekopanel.analysis;

     import java.math.BigDecimal;

     /**
      * Wiersz oczyszczonego szeregu czasowego ze zmianami rok do roku i normalizacją min–max.
      *
      * @param year             rok obserwacji
      * @param regionCode       kod województwa
      * @param indicatorCode    kod wskaźnika GUS
      * @param value            oczyszczona wartość {@link BigDecimal} (skala 2)
      * @param yoyDiff          przyrost bezwzględny r/r ({@code null} dla pierwszego roku)
      * @param yoyPercent       dynamika względna r/r w % ({@code null} dla pierwszego roku lub dzielnika 0)
      * @param normalizedMinMax znormalizowana wartość w przedziale {@code [0.0000, 1.0000]} (skala 4)
      * @param imputed          {@code true}, gdy wartość powstała przez uzupełnienie braku danych
      */
     public record SeriesRow(
             int year,
             String regionCode,
             String indicatorCode,
             BigDecimal value,
             BigDecimal yoyDiff,
             BigDecimal yoyPercent,
             BigDecimal normalizedMinMax,
             boolean imputed
     ) {}
     ```

     ```java
     // Plik 2: src/main/java/pl/uczelnia/ekopanel/analysis/ProcessingResult.java
     package pl.uczelnia.ekopanel.analysis;

     import java.math.BigDecimal;
     import java.util.List;
     import pl.uczelnia.ekopanel.model.Observation;

     /**
      * Zbiorczy wynik polimorficznego czyszczenia braków danych oraz analizy dynamiki szeregu.
      *
      * @param strategyName        nazwa użytej strategii czyszczenia
      * @param inputCount          liczba obserwacji na wejściu
      * @param missingCount        liczba wykrytych braków ({@code value == null})
      * @param outputCount         liczba kompletnych obserwacji na wyjściu
      * @param arithmeticMean      średnia arytmetyczna po czyszczeniu (skala 2)
      * @param weightedMean        średnia ważona po czyszczeniu (skala 2)
      * @param cleanedObservations lista oczyszczonych obserwacji gotowych do zapisu w bazie
      * @param seriesRows          wiersze szeregu ze zmianami r/r i normalizacją min–max
      * @param summaryText         podsumowanie tekstowe przebiegu
      */
     public record ProcessingResult(
             String strategyName,
             int inputCount,
             int missingCount,
             int outputCount,
             BigDecimal arithmeticMean,
             BigDecimal weightedMean,
             List<Observation> cleanedObservations,
             List<SeriesRow> seriesRows,
             String summaryText
     ) {}
     ```

     </figure>

2. **Abstrakcyjna klasa bazowa `AbstractDataProcessor`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/analysis/AbstractDataProcessor.java` — utworzyć klasę bazową realizującą metodę szablonową `process(...)`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/analysis/AbstractDataProcessor.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.analysis;

     import java.math.BigDecimal;
     import java.math.RoundingMode;
     import java.util.ArrayList;
     import java.util.Comparator;
     import java.util.LinkedHashMap;
     import java.util.List;
     import java.util.Map;
     import java.util.Set;
     import java.util.stream.Collectors;
     import pl.uczelnia.ekopanel.model.Observation;

     /**
      * Abstrakcyjna klasa bazowa realizująca wzorzec Metody Szablonowej dla czyszczenia braków danych
      * oraz wyznaczania zmian rok do roku i normalizacji min–max na typie {@link BigDecimal}.
      */
     public abstract class AbstractDataProcessor {
         private static final List<BigDecimal> DEFAULT_FIVE_YEAR_WEIGHTS = List.of(
                 BigDecimal.ONE, BigDecimal.ONE, BigDecimal.TWO, BigDecimal.TWO, new BigDecimal("3")
         );

         /** Konstruktor chroniony dla podklas strategii. */
         protected AbstractDataProcessor() {
         }

         /**
          * Zwraca czytelną nazwę strategii prezentowaną w interfejsie i w tabeli {@code processing_log}.
          *
          * @return nazwa strategii
          */
         public abstract String strategyName();

         /**
          * Przetwarza listę obserwacji zgodnie ze strategią podklasy.
          *
          * @param input niepusta lista obserwacji wejściowych
          * @return wynik czyszczenia i obliczeń szeregu czasowego
          * @throws IllegalArgumentException gdy wejście jest puste lub nie ma wartości odniesienia
          */
         public final ProcessingResult process(List<Observation> input) {
             return process(input, null);
         }

         /**
          * Przetwarza listę obserwacji z podanym wektorem wag średniej ważonej.
          *
          * @param input   niepusta lista obserwacji wejściowych
          * @param weights opcjonalna lista wag dodatnich; gdy {@code null}, dla 5 lat stosuje {@code (1,1,2,2,3)}
          * @return wynik czyszczenia i obliczeń szeregu czasowego
          */
         public final ProcessingResult process(List<Observation> input, List<BigDecimal> weights) {
             if (input == null || input.isEmpty()) {
                 throw new IllegalArgumentException("Brak danych wejściowych do przetworzenia.");
             }
             List<Observation> snapshot = List.copyOf(input);
             Set<String> missingKeys = snapshot.stream()
                     .filter(r -> r.value() == null)
                     .map(AbstractDataProcessor::rowKey)
                     .collect(Collectors.toSet());
             int missingCount = missingKeys.size();

             List<Observation> cleaned = List.copyOf(handleMissing(snapshot));
             List<SeriesRow> seriesRows = buildSeriesRows(cleaned, missingKeys);

             BigDecimal mean = computeArithmeticMean(cleaned);
             BigDecimal weighted = computeWeightedMean(cleaned, weights);
             String summary = strategyName() + ": wejście=" + snapshot.size()
                     + ", braki=" + missingCount + ", wyjście=" + cleaned.size()
                     + ", średnia=" + (mean == null ? "—" : mean.toPlainString())
                     + ", średnia ważona=" + (weighted == null ? "—" : weighted.toPlainString());

             return new ProcessingResult(
                     strategyName(), snapshot.size(), missingCount, cleaned.size(),
                     mean, weighted, cleaned, seriesRows, summary);
         }

         /**
          * Polimorficzny krok obsługi rekordów posiadających {@code value() == null}.
          *
          * @param rows niemodyfikowalna lista obserwacji wejściowych
          * @return lista kompletnych obserwacji z niepustymi wartościami
          */
         protected abstract List<Observation> handleMissing(List<Observation> rows);

         private static List<SeriesRow> buildSeriesRows(List<Observation> cleaned, Set<String> missingKeys) {
             if (cleaned.isEmpty()) return List.of();
             Map<String, List<Observation>> groups = new LinkedHashMap<>();
             cleaned.stream()
                     .sorted(Comparator.comparing(Observation::regionCode)
                             .thenComparing(Observation::indicatorCode)
                             .thenComparingInt(Observation::year))
                     .forEach(o -> groups.computeIfAbsent(
                             o.regionCode() + "|" + o.indicatorCode(), k -> new ArrayList<>()).add(o));

             List<SeriesRow> out = new ArrayList<>();
             BigDecimal hundred = new BigDecimal("100");

             for (List<Observation> group : groups.values()) {
                 BigDecimal min = group.getFirst().value();
                 BigDecimal max = group.getFirst().value();
                 for (Observation o : group) {
                     if (o.value().compareTo(min) < 0) min = o.value();
                     if (o.value().compareTo(max) > 0) max = o.value();
                 }
                 BigDecimal range = max.subtract(min);

                 Observation prev = null;
                 for (Observation cur : group) {
                     BigDecimal val = cur.value().setScale(2, RoundingMode.HALF_UP);
                     BigDecimal yoyDiff = null;
                     BigDecimal yoyPercent = null;
                     if (prev != null) {
                         yoyDiff = val.subtract(prev.value()).setScale(2, RoundingMode.HALF_UP);
                         if (prev.value().compareTo(BigDecimal.ZERO) != 0) {
                             yoyPercent = yoyDiff.multiply(hundred)
                                     .divide(prev.value(), 2, RoundingMode.HALF_UP);
                         }
                     }
                     BigDecimal norm = range.compareTo(BigDecimal.ZERO) == 0
                             ? BigDecimal.ZERO.setScale(4, RoundingMode.HALF_UP)
                             : val.subtract(min).divide(range, 4, RoundingMode.HALF_UP);
                     boolean imputed = missingKeys.contains(rowKey(cur));
                     out.add(new SeriesRow(cur.year(), cur.regionCode(), cur.indicatorCode(),
                             val, yoyDiff, yoyPercent, norm, imputed));
                     prev = cur;
                 }
             }
             return List.copyOf(out);
         }

         private static BigDecimal computeArithmeticMean(List<Observation> cleaned) {
             if (cleaned.isEmpty()) return null;
             BigDecimal sum = BigDecimal.ZERO;
             for (Observation o : cleaned) {
                 sum = sum.add(o.value());
             }
             return sum.divide(BigDecimal.valueOf(cleaned.size()), 2, RoundingMode.HALF_UP);
         }

         private static BigDecimal computeWeightedMean(List<Observation> cleaned, List<BigDecimal> customWeights) {
             if (cleaned.isEmpty()) return null;
             List<Observation> ordered = cleaned.stream()
                     .sorted(Comparator.comparingInt(Observation::year)
                             .thenComparing(Observation::regionCode)
                             .thenComparing(Observation::indicatorCode))
                     .toList();

             List<BigDecimal> weights;
             if (customWeights != null && customWeights.size() == ordered.size()) {
                 weights = customWeights;
             } else if (ordered.size() == 5) {
                 weights = DEFAULT_FIVE_YEAR_WEIGHTS;
             } else {
                 int minYear = ordered.getFirst().year();
                 weights = ordered.stream()
                         .map(o -> BigDecimal.valueOf(o.year() - minYear + 1L))
                         .toList();
             }

             BigDecimal weightedSum = BigDecimal.ZERO;
             BigDecimal weightTotal = BigDecimal.ZERO;
             for (int i = 0; i < ordered.size(); i++) {
                 BigDecimal w = weights.get(i);
                 weightedSum = weightedSum.add(ordered.get(i).value().multiply(w));
                 weightTotal = weightTotal.add(w);
             }
             return weightedSum.divide(weightTotal, 2, RoundingMode.HALF_UP);
         }

         private static String rowKey(Observation o) {
             return o.year() + "|" + o.regionCode() + "|" + o.indicatorCode();
         }

         @Override
         public String toString() {
             return strategyName();
         }
     }
     ```

     </figure>

3. **Trzy polimorficzne podklasy: `DropMissingProcessor`, `MeanImputationProcessor` i `NeighborInterpolationProcessor`**
   - Utworzyć trzy klasy w pakiecie `pl.uczelnia.ekopanel.analysis`:

     <figure class="code-example" markdown="1">
     <figcaption>Trzy podklasy AbstractDataProcessor w pakiecie pl.uczelnia.ekopanel.analysis (trzy osobne pliki)</figcaption>

     ```java
     // Plik 1: DropMissingProcessor.java
     package pl.uczelnia.ekopanel.analysis;

     import java.math.RoundingMode;
     import java.util.ArrayList;
     import java.util.List;
     import pl.uczelnia.ekopanel.model.Observation;

     /** Strategia odrzucająca obserwacje z brakującą wartością ({@code value() == null}). */
     public class DropMissingProcessor extends AbstractDataProcessor {
         /** Tworzy procesor usuwający niekompletne rekordy. */
         public DropMissingProcessor() {}

         @Override
         public String strategyName() { return "Usuń braki (DropMissing)"; }

         @Override
         protected List<Observation> handleMissing(List<Observation> rows) {
             List<Observation> result = new ArrayList<>();
             for (Observation o : rows) {
                 if (o.value() != null) {
                     result.add(new Observation(o.id(), o.year(), o.regionCode(),
                             o.indicatorCode(), o.value().setScale(2, RoundingMode.HALF_UP), true));
                 }
             }
             return result;
         }
     }
     ```

     ```java
     // Plik 2: MeanImputationProcessor.java
     package pl.uczelnia.ekopanel.analysis;

     import java.math.BigDecimal;
     import java.math.RoundingMode;
     import java.util.ArrayList;
     import java.util.LinkedHashMap;
     import java.util.List;
     import java.util.Map;
     import pl.uczelnia.ekopanel.model.Observation;

     /** Strategia uzupełniająca brak średnią arytmetyczną z pozostałych lat tego samego regionu i wskaźnika. */
     public class MeanImputationProcessor extends AbstractDataProcessor {
         /** Tworzy procesor imputacji średnią grupową. */
         public MeanImputationProcessor() {}

         @Override
         public String strategyName() { return "Średnia grupowa (MeanImputation)"; }

         @Override
         protected List<Observation> handleMissing(List<Observation> rows) {
             Map<String, List<BigDecimal>> nonNullByGroup = new LinkedHashMap<>();
             for (Observation o : rows) {
                 String key = o.regionCode() + " / " + o.indicatorCode();
                 nonNullByGroup.computeIfAbsent(key, k -> new ArrayList<>());
                 if (o.value() != null) {
                     nonNullByGroup.get(key).add(o.value());
                 }
             }

             Map<String, BigDecimal> groupMeans = new LinkedHashMap<>();
             for (var entry : nonNullByGroup.entrySet()) {
                 List<BigDecimal> vals = entry.getValue();
                 if (vals.isEmpty()) {
                     throw new IllegalArgumentException("Brak wartości odniesienia dla " + entry.getKey() + ".");
                 }
                 BigDecimal sum = BigDecimal.ZERO;
                 for (BigDecimal v : vals) {
                     sum = sum.add(v);
                 }
                 groupMeans.put(entry.getKey(),
                         sum.divide(BigDecimal.valueOf(vals.size()), 2, RoundingMode.HALF_UP));
             }

             List<Observation> result = new ArrayList<>(rows.size());
             for (Observation o : rows) {
                 String key = o.regionCode() + " / " + o.indicatorCode();
                 BigDecimal val = o.value() != null
                         ? o.value().setScale(2, RoundingMode.HALF_UP)
                         : groupMeans.get(key);
                 result.add(new Observation(o.id(), o.year(), o.regionCode(),
                         o.indicatorCode(), val, true));
             }
             return result;
         }
     }
     ```

     ```java
     // Plik 3: NeighborInterpolationProcessor.java
     package pl.uczelnia.ekopanel.analysis;

     import java.math.BigDecimal;
     import java.math.RoundingMode;
     import java.util.ArrayList;
     import java.util.Comparator;
     import java.util.LinkedHashMap;
     import java.util.List;
     import java.util.Map;
     import pl.uczelnia.ekopanel.model.Observation;

     /** Strategia uzupełniająca brak średnią z sąsiednich lat (lub najbliższym sąsiadem na krańcach szeregu). */
     public class NeighborInterpolationProcessor extends AbstractDataProcessor {
         /** Tworzy procesor interpolacji liniowej z lat sąsiednich. */
         public NeighborInterpolationProcessor() {}

         @Override
         public String strategyName() { return "Interpolacja z sąsiednich lat (NeighborInterpolation)"; }

         @Override
         protected List<Observation> handleMissing(List<Observation> rows) {
             Map<String, List<Observation>> groups = new LinkedHashMap<>();
             for (Observation o : rows) {
                 String key = o.regionCode() + " / " + o.indicatorCode();
                 groups.computeIfAbsent(key, k -> new ArrayList<>()).add(o);
             }

             List<Observation> result = new ArrayList<>(rows.size());
             for (var entry : groups.entrySet()) {
                 List<Observation> sorted = entry.getValue().stream()
                         .sorted(Comparator.comparingInt(Observation::year))
                         .toList();
                 if (sorted.stream().noneMatch(o -> o.value() != null)) {
                     throw new IllegalArgumentException("Brak wartości odniesienia dla " + entry.getKey() + ".");
                 }

                 for (int i = 0; i < sorted.size(); i++) {
                     Observation cur = sorted.get(i);
                     BigDecimal resolved = cur.value();
                     if (resolved == null) {
                         BigDecimal prevVal = findPrev(sorted, i);
                         BigDecimal nextVal = findNext(sorted, i);
                         if (prevVal != null && nextVal != null) {
                             resolved = prevVal.add(nextVal).divide(BigDecimal.TWO, 2, RoundingMode.HALF_UP);
                         } else {
                             resolved = (prevVal != null ? prevVal : nextVal).setScale(2, RoundingMode.HALF_UP);
                         }
                     } else {
                         resolved = resolved.setScale(2, RoundingMode.HALF_UP);
                     }
                     result.add(new Observation(cur.id(), cur.year(), cur.regionCode(),
                             cur.indicatorCode(), resolved, true));
                 }
             }
             return result;
         }

         private static BigDecimal findPrev(List<Observation> s, int i) {
             for (int j = i - 1; j >= 0; j--) if (s.get(j).value() != null) return s.get(j).value();
             return null;
         }

         private static BigDecimal findNext(List<Observation> s, int i) {
             for (int j = i + 1; j < s.size(); j++) if (s.get(j).value() != null) return s.get(j).value();
             return null;
         }
     }
     ```

     </figure>

4. **Weryfikacja warunków brzegowych i zbioru `observations-braki.csv` w `ProcessorCheck`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/analysis/ProcessorCheck.java` — utworzyć klasę testową weryfikującą wszystkie 7 przypadków z tabeli kontrolnej:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/analysis/ProcessorCheck.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.analysis;

     import java.math.BigDecimal;
     import java.nio.file.Path;
     import java.util.HashMap;
     import java.util.List;
     import java.util.Map;
     import pl.uczelnia.ekopanel.io.GusCsvPackageReader;
     import pl.uczelnia.ekopanel.model.Indicator;
     import pl.uczelnia.ekopanel.model.Observation;
     import pl.uczelnia.ekopanel.model.Region;

     public class ProcessorCheck {
         public static void main(String[] args) throws Exception {
             AbstractDataProcessor drop = new DropMissingProcessor();
             AbstractDataProcessor mean = new MeanImputationProcessor();
             AbstractDataProcessor interp = new NeighborInterpolationProcessor();

             try {
                 drop.process(List.of());
             } catch (IllegalArgumentException ex) {
                 System.out.println("1. Pusta lista: " + ex.getMessage());
             }

             try {
                 mean.process(List.of(
                         new Observation(1L, 2020, "PL82", "UNEMP_RATE", null, false),
                         new Observation(2L, 2021, "PL82", "UNEMP_RATE", null, false)));
             } catch (IllegalArgumentException ex) {
                 System.out.println("2. Same braki: " + ex.getMessage());
             }

             ProcessingResult edgeRes = interp.process(List.of(
                     new Observation(1L, 2020, "PL82", "UNEMP_RATE", null, false),
                     new Observation(2L, 2021, "PL82", "UNEMP_RATE", new BigDecimal("8.20"), true)));
             System.out.println("3. Brak na początku szeregu (2020) -> " + edgeRes.seriesRows().getFirst().value());

             ProcessingResult constRes = interp.process(List.of(
                     new Observation(1L, 2020, "PL82", "UNEMP_RATE", new BigDecimal("5.00"), true),
                     new Observation(2L, 2021, "PL82", "UNEMP_RATE", new BigDecimal("5.00"), true),
                     new Observation(3L, 2022, "PL82", "UNEMP_RATE", new BigDecimal("5.00"), true)));
             SeriesRow cRow = constRes.seriesRows().get(1);
             System.out.println("4. Szereg stały: minMax=" + cRow.normalizedMinMax()
                     + ", yoyDiff=" + cRow.yoyDiff() + ", yoyPct=" + cRow.yoyPercent());

             GusCsvPackageReader reader = new GusCsvPackageReader();
             List<Region> regs = reader.readRegions(Path.of("data/regions.csv"));
             List<Indicator> inds = reader.readIndicators(Path.of("data/indicators.csv"));
             Map<String, Region> regMap = new HashMap<>();
             regs.forEach(r -> regMap.put(r.code(), r));
             Map<String, Indicator> indMap = new HashMap<>();
             inds.forEach(i -> indMap.put(i.code(), i));

             List<Observation> missingData = reader.readObservations(
                     Path.of("data/observations-braki.csv"), regMap, indMap, true);

             ProcessingResult dropRes = drop.process(missingData);
             System.out.println("5. DropMissing: input=" + dropRes.inputCount()
                     + ", missing=" + dropRes.missingCount() + ", output=" + dropRes.outputCount());

             ProcessingResult meanRes = mean.process(missingData);
             System.out.println("6. MeanImputation (rok 2022):");
             meanRes.seriesRows().stream().filter(SeriesRow::imputed).forEach(r ->
                     System.out.println("   " + r.regionCode() + " / " + r.indicatorCode() + " = " + r.value()));

             ProcessingResult interpRes = interp.process(missingData);
             System.out.println("7. NeighborInterpolation (rok 2022):");
             interpRes.seriesRows().stream().filter(SeriesRow::imputed).forEach(r ->
                     System.out.println("   " + r.regionCode() + " / " + r.indicatorCode() + " = " + r.value()));

             List<Observation> fullData = reader.readObservations(
                     Path.of("data/observations.csv"), regMap, indMap, false);
             List<Observation> pl82Wage = fullData.stream()
                     .filter(o -> "PL82".equals(o.regionCode()) && "AVG_WAGE".equals(o.indicatorCode()))
                     .toList();
             System.out.println("   Średnia ważona PL82 / AVG_WAGE (wagi 1,1,2,2,3) = "
                     + interp.process(pl82Wage).weightedMean());
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `ProcessorCheck.main()` i porównać wydruk ze wszystkimi wierszami tabeli:

     | Przypadek testowy / Warunek brzegowy | Oczekiwane zachowanie / wynik (`BigDecimal`, `HALF_UP`) |
     |---|---|
     | Wejście `null` lub pusta lista `List.of()` | `Brak danych wejściowych do przetworzenia.` |
     | Wszystkie obserwacje danej pary mają `value == null` | `Brak wartości odniesienia dla PL82 / UNEMP_RATE.` |
     | Brak na początku szeregu (`2020 = null`, `2021 = 8.20`) | Uzupełnienie wartością najbliższego sąsiada **`8.20`** |
     | Szereg stały (`5.00, 5.00, 5.00`) przy normalizacji min–max | `minMax = 0.0000` (brak dzielenia przez zero), `yoyDiff = 0.00`, `yoyPct = 0.00` |
     | `DropMissingProcessor` na `observations-braki.csv` | `input = 75`, `missing = 3`, `output = 72` |
     | `MeanImputationProcessor` na `observations-braki.csv` | Rok 2022: `PL82 / UNEMP_RATE` = **`7.55`**, `PL82 / AVG_WAGE` = **`5650.00`**, `PL21 / INV_PER_CAPITA` = **`8162.50`** |
     | `NeighborInterpolationProcessor` na `observations-braki.csv` | Rok 2022: `PL82 / UNEMP_RATE` = **`7.50`**, `PL82 / AVG_WAGE` = **`5550.00`**, `PL21 / INV_PER_CAPITA` = **`8125.00`**; średnia ważona `PL82 / AVG_WAGE` przy pełnych danych = **`5966.67`** |

**Wynik:** hierarchia procesorów działa bez udziału GUI i realizuje pełny zestaw reguł imputacji oraz wskaźników dynamiki na typie `BigDecimal`.

## Zadanie 6.3. Rozbudowa bazy H2 do 4 tabel (`processing_log`), widok `<fx:include>` i eksport raportów

<details markdown="1">
<summary><strong>Schemat ERD 4 tabel, rola migawki snapshot_csv oraz modularyzacja FXML za pomocą fx:include</strong></summary>

- **Czwarta tabela `processing_log` i odtwarzalność analizy:** W systemach analitycznych samo zapisanie nazwy metody i średniej nie wystarcza — jeśli użytkownik tydzień później zmodyfikuje obserwacje w tabeli `observation`, dawny wynik przestałby odpowiadać bieżącym danym. Dlatego tabela `processing_log` przechowuje nie tylko klucze obce do `region` i `indicator` oraz statystyki wejścia/braków/wyjścia, lecz także kolumnę `snapshot_csv CLOB` z zamrożoną migawką oczyszczonego szeregu:

```mermaid
erDiagram
    REGION ||--o{ OBSERVATION : "region_code"
    INDICATOR ||--o{ OBSERVATION : "indicator_code"
    REGION ||--o{ PROCESSING_LOG : "region_code (nullable)"
    INDICATOR ||--o{ PROCESSING_LOG : "indicator_code"
    PROCESSING_LOG {
        BIGINT id PK
        VARCHAR created_at
        VARCHAR strategy_name
        VARCHAR region_code FK
        VARCHAR indicator_code FK
        INTEGER input_count
        INTEGER missing_count
        INTEGER output_count
        CLOB summary_text
        CLOB snapshot_csv
    }
```

- **Modularyzacja dużego okna przez `<fx:include>`:** Zamiast dopisywać kilkanaście kolejnych pól `@FXML` do `MainController`, nową zakładkę czyszczenia i historii wydziela się do osobnego pliku `/fxml/cleaning-view.fxml` z własnym kontrolerem `CleaningController`. W `main-view.fxml` wstawia się jedną linijkę `<fx:include fx:id="cleaningView" source="cleaning-view.fxml"/>` — `FXMLLoader` automatycznie ładuje podwidok i wstrzykuje jego kontroler do pola `@FXML private CleaningController cleaningViewController;` w `MainController` (konwencja `fx:id` + przyrostek `Controller`).

</details>

1. **Czwarta tabela `processing_log`, encja `ProcessingLogEntity`, repozytorium oraz eksporter `ReportExporter`**
   - **Plik:** `src/main/resources/db/schema-h2.sql` → na końcu pliku **dopisać** definicję czwartej tabeli:

     <figure class="code-example" markdown="1">
     <figcaption>Tabela processing_log dopisywana na końcu src/main/resources/db/schema-h2.sql</figcaption>

     ```sql
     CREATE TABLE IF NOT EXISTS processing_log (
         id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
         created_at VARCHAR(40) NOT NULL,
         strategy_name VARCHAR(60) NOT NULL,
         region_code VARCHAR(4) REFERENCES region(code) ON DELETE RESTRICT,
         indicator_code VARCHAR(30) NOT NULL REFERENCES indicator(code) ON DELETE RESTRICT,
         input_count INTEGER NOT NULL,
         missing_count INTEGER NOT NULL,
         output_count INTEGER NOT NULL,
         summary_text CLOB NOT NULL,
         snapshot_csv CLOB NOT NULL
     );
     ```

     </figure>

   - Utworzyć rekord DTO `model/ProcessingLogEntry.java`, klasę encji `orm/entity/ProcessingLogEntity.java` oraz repozytorium `orm/ProcessingLogRepository.java`:

     <figure class="code-example" markdown="1">
     <figcaption>Rekord ProcessingLogEntry, encja ProcessingLogEntity i repozytorium ProcessingLogRepository (trzy nowe pliki)</figcaption>

     ```java
     // Plik 1: src/main/java/pl/uczelnia/ekopanel/model/ProcessingLogEntry.java
     package pl.uczelnia.ekopanel.model;

     /** Rekord DTO wpisu historii z tabeli {@code processing_log}. */
     public record ProcessingLogEntry(
             Long id, String createdAt, String strategyName,
             String regionCode, String indicatorCode,
             int inputCount, int missingCount, int outputCount,
             String summaryText, String snapshotCsv
     ) {}
     ```

     ```java
     // Plik 2: src/main/java/pl/uczelnia/ekopanel/orm/entity/ProcessingLogEntity.java
     package pl.uczelnia.ekopanel.orm.entity;

     import jakarta.persistence.*;
     import java.util.Objects;
     import pl.uczelnia.ekopanel.model.ProcessingLogEntry;

     @Entity
     @Table(name = "processing_log")
     public class ProcessingLogEntity {
         @Id
         @GeneratedValue(strategy = GenerationType.IDENTITY)
         private Long id;

         @Column(name = "created_at", nullable = false, length = 40)
         private String createdAt;

         @Column(name = "strategy_name", nullable = false, length = 60)
         private String strategyName;

         @ManyToOne(fetch = FetchType.LAZY)
         @JoinColumn(name = "region_code")
         private RegionEntity region;

         @ManyToOne(fetch = FetchType.LAZY, optional = false)
         @JoinColumn(name = "indicator_code", nullable = false)
         private IndicatorEntity indicator;

         @Column(name = "input_count", nullable = false)
         private int inputCount;

         @Column(name = "missing_count", nullable = false)
         private int missingCount;

         @Column(name = "output_count", nullable = false)
         private int outputCount;

         @Lob
         @Column(name = "summary_text", nullable = false)
         private String summaryText;

         @Lob
         @Column(name = "snapshot_csv", nullable = false)
         private String snapshotCsv;

         protected ProcessingLogEntity() {}

         public ProcessingLogEntity(String createdAt, String strategyName, RegionEntity region,
                                    IndicatorEntity indicator, int inputCount, int missingCount,
                                    int outputCount, String summaryText, String snapshotCsv) {
             this.createdAt = Objects.requireNonNull(createdAt);
             this.strategyName = Objects.requireNonNull(strategyName);
             this.region = region;
             this.indicator = Objects.requireNonNull(indicator);
             this.inputCount = inputCount;
             this.missingCount = missingCount;
             this.outputCount = outputCount;
             this.summaryText = Objects.requireNonNull(summaryText);
             this.snapshotCsv = Objects.requireNonNull(snapshotCsv);
         }

         public ProcessingLogEntry toDto() {
             return new ProcessingLogEntry(
                     id, createdAt, strategyName,
                     region != null ? region.getCode() : null,
                     indicator.getCode(),
                     inputCount, missingCount, outputCount,
                     summaryText, snapshotCsv);
         }
     }
     ```

     ```java
     // Plik 3: src/main/java/pl/uczelnia/ekopanel/orm/ProcessingLogRepository.java
     package pl.uczelnia.ekopanel.orm;

     import java.time.LocalDateTime;
     import java.time.format.DateTimeFormatter;
     import java.util.List;
     import java.util.Objects;
     import org.hibernate.Session;
     import org.hibernate.SessionFactory;
     import org.hibernate.Transaction;
     import pl.uczelnia.ekopanel.analysis.ProcessingResult;
     import pl.uczelnia.ekopanel.analysis.SeriesRow;
     import pl.uczelnia.ekopanel.model.ProcessingLogEntry;
     import pl.uczelnia.ekopanel.orm.entity.*;
     import pl.uczelnia.ekopanel.repository.DataAccessException;

     public class ProcessingLogRepository {
         private static final DateTimeFormatter TS = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
         private final SessionFactory sessionFactory;

         public ProcessingLogRepository(SessionFactory sessionFactory) {
             this.sessionFactory = Objects.requireNonNull(sessionFactory);
         }

         public ProcessingLogEntry saveLog(String regionCode, String indicatorCode, ProcessingResult result) {
             String csv = buildSnapshotCsv(result.seriesRows());
             String now = LocalDateTime.now().format(TS);
             try (Session session = sessionFactory.openSession()) {
                 Transaction tx = session.beginTransaction();
                 try {
                     RegionEntity reg = (regionCode == null || regionCode.isBlank())
                             ? null : session.find(RegionEntity.class, regionCode);
                     IndicatorEntity ind = session.find(IndicatorEntity.class, indicatorCode);
                     if (ind == null) throw new IllegalArgumentException("Nieznany wskaźnik: " + indicatorCode);
                     ProcessingLogEntity entity = new ProcessingLogEntity(
                             now, result.strategyName(), reg, ind,
                             result.inputCount(), result.missingCount(), result.outputCount(),
                             result.summaryText(), csv);
                     session.persist(entity);
                     tx.commit();
                     return entity.toDto();
                 } catch (RuntimeException ex) {
                     if (tx.isActive()) tx.rollback();
                     throw new DataAccessException("Błąd zapisu do tabeli processing_log.", ex);
                 }
             }
         }

         public List<ProcessingLogEntry> findAll() {
             String hql = """
                     select l from ProcessingLogEntity l
                     left join fetch l.region
                     join fetch l.indicator
                     order by l.id desc
                     """;
             try (Session session = sessionFactory.openSession()) {
                 return session.createQuery(hql, ProcessingLogEntity.class)
                         .getResultList().stream().map(ProcessingLogEntity::toDto).toList();
             } catch (RuntimeException ex) {
                 throw new DataAccessException("Błąd odczytu tabeli processing_log.", ex);
             }
         }

         public static String buildSnapshotCsv(List<SeriesRow> rows) {
             StringBuilder sb = new StringBuilder("year;region_code;indicator_code;value;yoy_diff;yoy_pct;min_max;imputed\n");
             for (SeriesRow r : rows) {
                 sb.append(r.year()).append(';').append(r.regionCode()).append(';').append(r.indicatorCode()).append(';')
                   .append(r.value()).append(';').append(r.yoyDiff() == null ? "" : r.yoyDiff()).append(';')
                   .append(r.yoyPercent() == null ? "" : r.yoyPercent()).append(';')
                   .append(r.normalizedMinMax()).append(';').append(r.imputed()).append('\n');
             }
             return sb.toString();
         }
     }
     ```

     </figure>

   - **Plik:** `HibernateBootstrap.java` → w metodzie `buildSessionFactory(String customJdbcUrl)` zarejestrować czwartą encję: `cfg.addAnnotatedClass(ProcessingLogEntity.class);` (import `pl.uczelnia.ekopanel.orm.entity.ProcessingLogEntity`).
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/io/ReportExporter.java` — utworzyć eksporter zapisujący wynik czyszczenia i tabelę zmian r/r do pliku Markdown:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/io/ReportExporter.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.io;

     import java.io.IOException;
     import java.nio.charset.StandardCharsets;
     import java.nio.file.Files;
     import java.nio.file.Path;
     import java.text.NumberFormat;
     import java.time.LocalDateTime;
     import java.time.format.DateTimeFormatter;
     import java.util.Locale;
     import pl.uczelnia.ekopanel.analysis.ProcessingResult;
     import pl.uczelnia.ekopanel.analysis.SeriesRow;

     /** Eksporter raportów z czyszczenia braków i analizy dynamiki do formatu Markdown. */
     public final class ReportExporter {
         private static final DateTimeFormatter TS = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
         private ReportExporter() {}

         /**
          * Eksportuje wynik {@link ProcessingResult} do pliku Markdown pod wskazaną ścieżką.
          *
          * @param targetPath  ścieżka docelowa pliku {@code .md}
          * @param regionTitle etykieta wybranego województwa
          * @param indTitle    etykieta wybranego wskaźnika GUS
          * @param result      wynik przetwarzania szeregu czasowego
          * @throws IOException gdy zapis pliku nie powiedzie się
          */
         public static void exportMarkdown(Path targetPath, String regionTitle,
                                           String indTitle, ProcessingResult result) throws IOException {
             NumberFormat nf2 = NumberFormat.getNumberInstance(Locale.of("pl", "PL"));
             nf2.setMinimumFractionDigits(2);
             nf2.setMaximumFractionDigits(2);
             NumberFormat nf4 = NumberFormat.getNumberInstance(Locale.of("pl", "PL"));
             nf4.setMinimumFractionDigits(4);
             nf4.setMaximumFractionDigits(4);

             StringBuilder md = new StringBuilder();
             md.append("# Raport przygotowania danych i dynamiki — EkoPanel GUS BDL\n\n")
               .append("- **Data wygenerowania:** ").append(LocalDateTime.now().format(TS)).append('\n')
               .append("- **Województwo:** ").append(regionTitle).append('\n')
               .append("- **Wskaźnik GUS:** ").append(indTitle).append('\n')
               .append("- **Strategia czyszczenia:** ").append(result.strategyName()).append('\n')
               .append("- **Obserwacje (wejście / braki / wyjście):** ")
               .append(result.inputCount()).append(" / ").append(result.missingCount())
               .append(" / ").append(result.outputCount()).append('\n')
               .append("- **Średnia zwykła / ważona:** ")
               .append(result.arithmeticMean() == null ? "—" : nf2.format(result.arithmeticMean()))
               .append(" / ")
               .append(result.weightedMean() == null ? "—" : nf2.format(result.weightedMean())).append("\n\n")
               .append("| Rok | Region | Wskaźnik | Wartość | Zmiana r/r | Dynamika r/r [%] | Min–Max [0..1] | Uzupełniono? |\n")
               .append("|---:|---|---|---:|---:|---:|---:|---|\n");

             for (SeriesRow r : result.seriesRows()) {
                 md.append("| ").append(r.year())
                   .append(" | ").append(r.regionCode())
                   .append(" | ").append(r.indicatorCode())
                   .append(" | ").append(nf2.format(r.value()))
                   .append(" | ").append(r.yoyDiff() == null ? "—" : nf2.format(r.yoyDiff()))
                   .append(" | ").append(r.yoyPercent() == null ? "—" : nf2.format(r.yoyPercent()))
                   .append(" | ").append(nf4.format(r.normalizedMinMax()))
                   .append(" | ").append(r.imputed() ? "TAK" : "NIE").append(" |\n");
             }
             Files.writeString(targetPath, md.toString(), StandardCharsets.UTF_8);
         }
     }
     ```

     </figure>

2. **Moduł widoku `/fxml/cleaning-view.fxml` oraz kontroler `CleaningController`**
   - **Plik:** `src/main/resources/fxml/cleaning-view.fxml` — utworzyć podwidok zawierający zakładki `Przygotowanie i dynamika r/r` (z 4 kartami `<MetricCard>`, tabelą `SeriesRow` i wykresem zaznaczającym uzupełnione punkty) oraz `Historia operacji (processing_log)`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/resources/fxml/cleaning-view.fxml (nowy plik)</figcaption>

     ```xml
     <?xml version="1.0" encoding="UTF-8"?>
     <?import javafx.geometry.Insets?>
     <?import javafx.scene.chart.*?>
     <?import javafx.scene.control.*?>
     <?import javafx.scene.layout.*?>
     <?import pl.uczelnia.ekopanel.fx.MetricCard?>

     <TabPane xmlns="http://javafx.com/javafx/27" xmlns:fx="http://javafx.com/fxml/1"
              fx:controller="pl.uczelnia.ekopanel.fx.CleaningController"
              tabClosingPolicy="UNAVAILABLE">
         <tabs>
             <Tab text="Przygotowanie i dynamika r/r">
                 <content>
                     <VBox spacing="10">
                         <padding><Insets top="10" right="12" bottom="10" left="12"/></padding>
                         <FlowPane hgap="8" vgap="8" alignment="CENTER_LEFT">
                             <Label text="Strategia:"/>
                             <ComboBox fx:id="strategyCombo"/>
                             <Label text="Województwo:"/>
                             <ComboBox fx:id="cleanRegionCombo"/>
                             <Label text="Wskaźnik GUS:"/>
                             <ComboBox fx:id="cleanIndicatorCombo"/>
                             <Button text="Przetwórz i oblicz dynamikę r/r" onAction="#onProcess"/>
                             <Button fx:id="applyToDbButton" text="Zastosuj w bazie H2" onAction="#onApplyToDatabase" disable="true"/>
                             <Button fx:id="saveLogButton" text="Zapisz do historii" onAction="#onSaveLog" disable="true"/>
                             <Button fx:id="exportMdButton" text="Eksportuj raport (.md)" onAction="#onExportMarkdown" disable="true"/>
                         </FlowPane>

                         <TilePane hgap="10" vgap="10" prefColumns="4" tileAlignment="TOP_LEFT">
                             <MetricCard fx:id="inCountCard" title="Wiersze wejściowe"/>
                             <MetricCard fx:id="missingCard" title="Wykryte braki"/>
                             <MetricCard fx:id="cleanMeanCard" title="Średnia po czyszczeniu"/>
                             <MetricCard fx:id="changeSpanCard" title="Zmiana skrajna"/>
                         </TilePane>

                         <SplitPane dividerPositions="0.56" VBox.vgrow="ALWAYS">
                             <items>
                                 <TableView fx:id="seriesTable">
                                     <columns>
                                         <TableColumn fx:id="sYearCol" text="Rok" prefWidth="65"/>
                                         <TableColumn fx:id="sValCol" text="Wartość" prefWidth="100"/>
                                         <TableColumn fx:id="sDiffCol" text="Zmiana r/r" prefWidth="95"/>
                                         <TableColumn fx:id="sPctCol" text="Dynamika r/r [%]" prefWidth="115"/>
                                         <TableColumn fx:id="sNormCol" text="Min–Max [0..1]" prefWidth="110"/>
                                         <TableColumn fx:id="sImputedCol" text="Uzupełniono?" prefWidth="105"/>
                                     </columns>
                                 </TableView>
                                 <LineChart fx:id="cleanedChart" animated="false">
                                     <xAxis>
                                         <NumberAxis fx:id="cleanYearAxis" label="Rok" autoRanging="false" lowerBound="2020" upperBound="2024" tickUnit="1"/>
                                     </xAxis>
                                     <yAxis>
                                         <NumberAxis fx:id="cleanValAxis" label="Wartość"/>
                                     </yAxis>
                                 </LineChart>
                             </items>
                         </SplitPane>
                     </VBox>
                 </content>
             </Tab>
             <Tab text="Historia operacji (processing_log)">
                 <content>
                     <SplitPane orientation="VERTICAL" dividerPositions="0.52">
                         <items>
                             <TableView fx:id="logTable">
                                 <columns>
                                     <TableColumn fx:id="logIdCol" text="ID" prefWidth="55"/>
                                     <TableColumn fx:id="logTimeCol" text="Data i czas" prefWidth="145"/>
                                     <TableColumn fx:id="logStratCol" text="Strategia" prefWidth="210"/>
                                     <TableColumn fx:id="logRegCol" text="Region" prefWidth="80"/>
                                     <TableColumn fx:id="logIndCol" text="Wskaźnik" prefWidth="120"/>
                                     <TableColumn fx:id="logMissingCol" text="Braki" prefWidth="70"/>
                                     <TableColumn fx:id="logOutCol" text="Wyjście" prefWidth="75"/>
                                 </columns>
                             </TableView>
                             <TextArea fx:id="logPreviewArea" editable="false" wrapText="false"
                                       promptText="Zaznacz wpis w tabeli powyżej, aby obejrzeć podsumowanie i migawkę CSV."/>
                         </items>
                     </SplitPane>
                 </content>
             </Tab>
         </tabs>
     </TabPane>
     ```

     </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/fx/CleaningController.java` — utworzyć kontroler obsługujący polimorficzne czyszczenie wybranej serii, zapis do bazy, dziennik `processing_log` i eksport `.md`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/fx/CleaningController.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.fx;

     import java.io.File;
     import java.math.BigDecimal;
     import java.nio.file.Path;
     import java.text.NumberFormat;
     import java.util.ArrayList;
     import java.util.List;
     import java.util.Locale;
     import java.util.function.Consumer;
     import javafx.beans.property.ReadOnlyObjectWrapper;
     import javafx.beans.property.SimpleStringProperty;
     import javafx.collections.FXCollections;
     import javafx.fxml.FXML;
     import javafx.scene.chart.LineChart;
     import javafx.scene.chart.NumberAxis;
     import javafx.scene.chart.XYChart;
     import javafx.scene.control.*;
     import javafx.stage.FileChooser;
     import pl.uczelnia.ekopanel.analysis.*;
     import pl.uczelnia.ekopanel.io.ReportExporter;
     import pl.uczelnia.ekopanel.model.*;
     import pl.uczelnia.ekopanel.orm.ProcessingLogRepository;
     import pl.uczelnia.ekopanel.service.ObservationService;

     public class CleaningController {
         @FXML private ComboBox<AbstractDataProcessor> strategyCombo;
         @FXML private ComboBox<Region> cleanRegionCombo;
         @FXML private ComboBox<Indicator> cleanIndicatorCombo;
         @FXML private Button applyToDbButton;
         @FXML private Button saveLogButton;
         @FXML private Button exportMdButton;

         @FXML private MetricCard inCountCard;
         @FXML private MetricCard missingCard;
         @FXML private MetricCard cleanMeanCard;
         @FXML private MetricCard changeSpanCard;

         @FXML private TableView<SeriesRow> seriesTable;
         @FXML private TableColumn<SeriesRow, Integer> sYearCol;
         @FXML private TableColumn<SeriesRow, String> sValCol;
         @FXML private TableColumn<SeriesRow, String> sDiffCol;
         @FXML private TableColumn<SeriesRow, String> sPctCol;
         @FXML private TableColumn<SeriesRow, String> sNormCol;
         @FXML private TableColumn<SeriesRow, String> sImputedCol;

         @FXML private LineChart<Number, Number> cleanedChart;
         @FXML private NumberAxis cleanYearAxis;
         @FXML private NumberAxis cleanValAxis;

         @FXML private TableView<ProcessingLogEntry> logTable;
         @FXML private TableColumn<ProcessingLogEntry, Long> logIdCol;
         @FXML private TableColumn<ProcessingLogEntry, String> logTimeCol;
         @FXML private TableColumn<ProcessingLogEntry, String> logStratCol;
         @FXML private TableColumn<ProcessingLogEntry, String> logRegCol;
         @FXML private TableColumn<ProcessingLogEntry, String> logIndCol;
         @FXML private TableColumn<ProcessingLogEntry, Integer> logMissingCol;
         @FXML private TableColumn<ProcessingLogEntry, Integer> logOutCol;
         @FXML private TextArea logPreviewArea;

         private ObservationService service;
         private ProcessingLogRepository logRepository;
         private Consumer<String> statusUpdater = s -> {};
         private Runnable onDatabaseUpdated = () -> {};
         private ProcessingResult lastResult;

         private final NumberFormat nf2 = createFmt(2);
         private final NumberFormat nf4 = createFmt(4);

         private static NumberFormat createFmt(int digits) {
             NumberFormat f = NumberFormat.getNumberInstance(Locale.of("pl", "PL"));
             f.setMinimumFractionDigits(digits);
             f.setMaximumFractionDigits(digits);
             return f;
         }

         @FXML
         private void initialize() {
             strategyCombo.getItems().setAll(
                     new NeighborInterpolationProcessor(),
                     new MeanImputationProcessor(),
                     new DropMissingProcessor());
             strategyCombo.getSelectionModel().selectFirst();

             inCountCard.setMetric("—", "Wybierz serię");
             missingCard.setMetric("—", "Brak przebiegu");
             cleanMeanCard.setMetric("—", "Brak przebiegu");
             changeSpanCard.setMetric("—", "Brak przebiegu");

             sYearCol.setCellValueFactory(c -> new ReadOnlyObjectWrapper<>(c.getValue().year()));
             sValCol.setCellValueFactory(c -> new SimpleStringProperty(nf2.format(c.getValue().value())));
             sDiffCol.setCellValueFactory(c -> new SimpleStringProperty(
                     c.getValue().yoyDiff() == null ? "—" : nf2.format(c.getValue().yoyDiff())));
             sPctCol.setCellValueFactory(c -> new SimpleStringProperty(
                     c.getValue().yoyPercent() == null ? "—" : nf2.format(c.getValue().yoyPercent()) + " %"));
             sNormCol.setCellValueFactory(c -> new SimpleStringProperty(nf4.format(c.getValue().normalizedMinMax())));
             sImputedCol.setCellValueFactory(c -> new SimpleStringProperty(
                     c.getValue().imputed() ? "TAK (uzupełniono)" : "Oryginalny"));

             logIdCol.setCellValueFactory(c -> new ReadOnlyObjectWrapper<>(c.getValue().id()));
             logTimeCol.setCellValueFactory(c -> new SimpleStringProperty(c.getValue().createdAt()));
             logStratCol.setCellValueFactory(c -> new SimpleStringProperty(c.getValue().strategyName()));
             logRegCol.setCellValueFactory(c -> new SimpleStringProperty(
                     c.getValue().regionCode() == null ? "WSZYSTKIE" : c.getValue().regionCode()));
             logIndCol.setCellValueFactory(c -> new SimpleStringProperty(c.getValue().indicatorCode()));
             logMissingCol.setCellValueFactory(c -> new ReadOnlyObjectWrapper<>(c.getValue().missingCount()));
             logOutCol.setCellValueFactory(c -> new ReadOnlyObjectWrapper<>(c.getValue().outputCount()));

             logTable.getSelectionModel().selectedItemProperty().addListener((obs, oldV, entry) -> {
                 if (entry != null) {
                     logPreviewArea.setText(entry.summaryText() + "\n\n--- Migawka CSV ---\n" + entry.snapshotCsv());
                 }
             });
         }

         public void bindContext(ObservationService service, ProcessingLogRepository logRepository,
                                 Consumer<String> statusUpdater, Runnable onDatabaseUpdated) {
             this.service = service;
             this.logRepository = logRepository;
             this.statusUpdater = statusUpdater;
             this.onDatabaseUpdated = onDatabaseUpdated;
             reloadHistory();
         }

         public void updateDictionaries(List<Region> regions, List<Indicator> indicators) {
             cleanRegionCombo.getItems().setAll(regions);
             regions.stream().filter(r -> "PL82".equals(r.code())).findFirst()
                     .ifPresentOrElse(cleanRegionCombo::setValue, () -> cleanRegionCombo.getSelectionModel().selectFirst());

             cleanIndicatorCombo.getItems().setAll(indicators);
             indicators.stream().filter(i -> "AVG_WAGE".equals(i.code())).findFirst()
                     .ifPresentOrElse(cleanIndicatorCombo::setValue, () -> cleanIndicatorCombo.getSelectionModel().selectFirst());
         }

         public void reloadHistory() {
             if (logRepository != null) {
                 logTable.setItems(FXCollections.observableArrayList(logRepository.findAll()));
             }
         }

         @FXML
         private void onProcess() {
             if (service == null) return;
             AbstractDataProcessor processor = strategyCombo.getValue();
             Region region = cleanRegionCombo.getValue();
             Indicator ind = cleanIndicatorCombo.getValue();
             if (processor == null || region == null || ind == null) return;

             try {
                 List<Observation> subset = service.findAllObservations().stream()
                         .filter(o -> region.code().equals(o.regionCode()) && ind.code().equals(o.indicatorCode()))
                         .toList();
                 lastResult = processor.process(subset);

                 inCountCard.setMetric(String.valueOf(lastResult.inputCount()), "Wyjście: " + lastResult.outputCount());
                 missingCard.setMetric(String.valueOf(lastResult.missingCount()), processor.strategyName());
                 String meanTxt = lastResult.arithmeticMean() == null ? "—"
                         : nf2.format(lastResult.arithmeticMean()) + " " + ind.unit();
                 String wMeanTxt = lastResult.weightedMean() == null ? "—"
                         : "Śr. ważona: " + nf2.format(lastResult.weightedMean()) + " " + ind.unit();
                 cleanMeanCard.setMetric(meanTxt, wMeanTxt);

                 List<SeriesRow> rows = lastResult.seriesRows();
                 if (rows.size() >= 2) {
                     BigDecimal span = rows.getLast().value().subtract(rows.getFirst().value());
                     String sign = span.signum() > 0 ? "+" : "";
                     changeSpanCard.setMetric(sign + nf2.format(span) + " " + ind.unit(),
                             rows.getFirst().year() + " → " + rows.getLast().year());
                 } else {
                     changeSpanCard.setMetric("—", "Za mało punktów");
                 }

                 seriesTable.setItems(FXCollections.observableArrayList(rows));
                 renderChart(region, ind, rows);

                 boolean hasRows = !rows.isEmpty();
                 applyToDbButton.setDisable(!hasRows);
                 saveLogButton.setDisable(!hasRows);
                 exportMdButton.setDisable(!hasRows);
                 statusUpdater.accept("Przetworzono serię " + region.code() + " / " + ind.code()
                         + " (braki: " + lastResult.missingCount() + ").");
             } catch (IllegalArgumentException ex) {
                 Alert alert = new Alert(Alert.AlertType.ERROR, ex.getMessage());
                 alert.initOwner(seriesTable.getScene().getWindow());
                 alert.showAndWait();
             }
         }

         private void renderChart(Region region, Indicator ind, List<SeriesRow> rows) {
             cleanValAxis.setLabel("Wartość [" + ind.unit() + "]");
             if (!rows.isEmpty()) {
                 cleanYearAxis.setLowerBound(rows.getFirst().year());
                 cleanYearAxis.setUpperBound(Math.max(rows.getLast().year(), rows.getFirst().year() + 1));
             }
             XYChart.Series<Number, Number> allSeries = new XYChart.Series<>();
             allSeries.setName(region.code() + " — po czyszczeniu");
             XYChart.Series<Number, Number> imputedSeries = new XYChart.Series<>();
             imputedSeries.setName("Punkty uzupełnione");

             for (SeriesRow r : rows) {
                 allSeries.getData().add(new XYChart.Data<>(r.year(), r.value()));
                 if (r.imputed()) {
                     imputedSeries.getData().add(new XYChart.Data<>(r.year(), r.value()));
                 }
             }
             List<XYChart.Series<Number, Number>> list = new ArrayList<>();
             list.add(allSeries);
             if (!imputedSeries.getData().isEmpty()) {
                 list.add(imputedSeries);
             }
             cleanedChart.getData().setAll(list);
         }

         @FXML
         private void onApplyToDatabase() {
             if (lastResult == null || service == null) return;
             for (Observation cleaned : lastResult.cleanedObservations()) {
                 service.save(cleaned);
             }
             onDatabaseUpdated.run();
             statusUpdater.accept("Zapisano oczyszczone wartości w bazie H2.");
         }

         @FXML
         private void onSaveLog() {
             if (lastResult == null || logRepository == null) return;
             Region reg = cleanRegionCombo.getValue();
             Indicator ind = cleanIndicatorCombo.getValue();
             ProcessingLogEntry entry = logRepository.saveLog(reg.code(), ind.code(), lastResult);
             reloadHistory();
             statusUpdater.accept("Zapisano wpis #" + entry.id() + " w tabeli processing_log.");
         }

         @FXML
         private void onExportMarkdown() {
             if (lastResult == null) return;
             FileChooser chooser = new FileChooser();
             chooser.setTitle("Zapisz raport Markdown");
             chooser.getExtensionFilters().add(new FileChooser.ExtensionFilter("Markdown (*.md)", "*.md"));
             chooser.setInitialFileName("raport-czyszczenia.md");
             File file = chooser.showSaveDialog(seriesTable.getScene().getWindow());
             if (file == null) return;
             try {
                 Region reg = cleanRegionCombo.getValue();
                 Indicator ind = cleanIndicatorCombo.getValue();
                 ReportExporter.exportMarkdown(Path.of(file.toURI()), reg.toString(), ind.toString(), lastResult);
                 statusUpdater.accept("Wyeksportowano raport Markdown: " + file.getName());
             } catch (Exception ex) {
                 Alert alert = new Alert(Alert.AlertType.ERROR, ex.getMessage());
                 alert.initOwner(seriesTable.getScene().getWindow());
                 alert.showAndWait();
             }
         }
     }
     ```

     </figure>

3. **Dołączenie `<fx:include>` w `main-view.fxml` oraz spięcie repozytorium historii w `MainController` i `FxApp`**
   - **Plik:** `src/main/resources/fxml/main-view.fxml` → wewnątrz `<TabPane fx:id="tabs">` (pod zamknięciem `</Tab>` zakładki `Kalkulator`, przed `</tabs>`) **dopisać** czwartą zakładkę ładującą moduł czyszczenia:

     <figure class="code-example" markdown="1">
     <figcaption>Czwarta zakładka z fx:include dopisywana w main-view.fxml</figcaption>

     ```xml
     <Tab text="Czyszczenie i historia">
         <content>
             <fx:include fx:id="cleaningView" source="cleaning-view.fxml"/>
         </content>
     </Tab>
     ```

     </figure>

   - **Plik:** `MainController.java` → **dopisać** pole `@FXML private CleaningController cleaningViewController;`, pole `private ProcessingLogRepository logRepository;` (import `pl.uczelnia.ekopanel.orm.ProcessingLogRepository`), w metodzie `applySnapshot(...)` przy odświeżaniu słowników dodać `if (cleaningViewController != null) cleaningViewController.updateDictionaries(snap.regions(), snap.indicators());`, a przy `setService(...)` dodać metodę łączącą kontekst:

     <figure class="code-example" markdown="1">
     <figcaption>Podłączenie CleaningController w MainController.java</figcaption>

     ```java
     @FXML private CleaningController cleaningViewController;
     private ProcessingLogRepository logRepository;

     public void setLogRepository(ProcessingLogRepository logRepository) {
         this.logRepository = logRepository;
         bindCleaningContextIfReady();
     }

     private void bindCleaningContextIfReady() {
         if (cleaningViewController != null && service != null && logRepository != null) {
             cleaningViewController.bindContext(service, logRepository,
                     msg -> statusLabel.setText(msg),
                     () -> runDb("Odświeżanie tabeli głównej…", this::loadSnapshot,
                             snap -> applySnapshot(snap, false, "Zastosowano oczyszczone dane w bazie H2.")));
         }
     }
     ```

     </figure>

     *(Wywołanie `bindCleaningContextIfReady();` dopisać również na pierwszej linii metody `setService(...)`).*
   - **Plik:** `FxApp.java` → w `initTask.setOnSucceeded(...)` przed `controller.setService(service);` **dopisać**:
     `controller.setLogRepository(new ProcessingLogRepository(sf));` (import `pl.uczelnia.ekopanel.orm.ProcessingLogRepository`).
   - **Sprawdzenie:** uruchomić `javafx:run`, zaimportować `data/observations-braki.csv`, przejść na zakładkę `Czyszczenie i historia`, dla `PL82` i `AVG_WAGE` wybrać strategię `Interpolacja z sąsiednich lat` i kliknąć `Przetwórz i oblicz dynamikę r/r` — w wierszu roku `2022` pojawia się uzupełniona kwota **`5 550,00`** (`TAK (uzupełniono)`), a na wykresie wyróżniony jest punkt uzupełniony. Kliknąć `Zapisz do historii` (wpis pojawia się w zakładce `Historia operacji` z migawką CSV i zostaje w bazie H2 po restarcie aplikacji), kliknąć `Eksportuj raport (.md)` i otworzyć zapisany plik Markdown, a następnie kliknąć `Zastosuj w bazie H2` — w głównej tabeli napis `BRAK` dla `2022 / PL82 / AVG_WAGE` zmienia się na `5 550,00`.

**Wynik:** baza H2 składa się z 4 powiązanych tabel, a moduł analityczny pozwala oczyścić braki, utrwalić migawkę w `processing_log` i wyeksportować raport Markdown.

## Zadanie 6.4. Test wydajności dla 15 000 obserwacji, katalog użytkownika, JavaDoc i obraz `jpackage`

🎬 **[Otwórz animowaną miniinstrukcję: Od kodu i JavaDoc do obrazu aplikacji jpackage](poradnik.html#packaging)** · 📚 [Instrukcja JavaDoc i dystrybucji](../../javadoc.html)

<details markdown="1">
<summary><strong>Ścieżka bazy w profilu użytkownika, klasa Launcher, ServicesResourceTransformer oraz obraz app-image</strong></summary>

- **Dlaczego w dystrybucji produkcyjnej bazę zapisuje się w `System.getProperty("user.home")`?** Gdy aplikacja Windows zostanie spakowana do katalogu wykonywalnego `EkoPanel` (lub zainstalowana w `Program Files`), jej folder instalacyjny może być tylko do odczytu, a katalog roboczy procesu zależy od miejsca wywołania skrótu. Zapis bazy H2 pod ścieżką `~/EkoPanel/data/ekopanel_final` oraz umieszczenie pakietu startowego CSV wewnątrz zasobów JAR (`/demo/*.csv` odczytywanych przez `getResourceAsStream`) sprawiają, że `EkoPanel.exe` działa od razu na czystym komputerze bez JDK i bez Internetu.
- **Dlaczego niemodularny JAR z JavaFX wymaga klasy `Launcher`?** Jeżeli klasa wskazana w `Main-Class` manifestu JAR dziedziczy bezpośrednio po `javafx.application.Application`, program ładujący JVM sprawdza obecność `javafx.graphics` na ścieżce modułów (*module path*) jeszcze przed startem `main()` i przerywa uruchomienie błędem. Prosta klasa pośrednicząca `Launcher` (nie dziedzicząca po `Application`) wywołuje `Application.launch(FxApp.class, args)` już po załadowaniu ścieżki klas (*classpath*).
- **Rola `ServicesResourceTransformer` i filtrów podpisów w `maven-shade-plugin`:** Biblioteki Hibernate i sterowniki JDBC rejestrują swoje usługi w plikach `META-INF/services/*` — `ServicesResourceTransformer` łączy te wpisy podczas scalania zależności w jeden wykonywalny JAR, a wykluczenie `META-INF/*.SF` / `*.DSA` / `*.RSA` zapobiega błędowi `SecurityException` podpisywanych archiwów składowych.

</details>

1. **Generator i pomiar wydajności dla 15 000 obserwacji (`LargeGusGenerator`)**
   - **Plik:** `HibernateObservationRepository.java` → upewnić się, że w metodzie `replaceDataset(...)` podczas pętli wstawiania obserwacji co `100` rekordów wykonywane jest opróżnienie kontekstu pierwszopoziomowego:
     `if (++index % 100 == 0) { session.flush(); session.clear(); }` (oraz pobieranie referencji kluczy obcych przez `session.getReference(...)`, aby przy 15 000 wierszach sesja nie gromadziła tysięcy obiektów w pamięci RAM).
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/io/LargeGusGenerator.java` — utworzyć generator zapisujący `data/observations-15k.csv` (`1000` jednostek `G000..G999` × `5` lat `2020..2024` × `3` wskaźniki = **15 000 obserwacji**, w tym braki w roku 2022):

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/io/LargeGusGenerator.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.io;

     import java.io.BufferedWriter;
     import java.io.IOException;
     import java.math.BigDecimal;
     import java.math.RoundingMode;
     import java.nio.charset.StandardCharsets;
     import java.nio.file.Files;
     import java.nio.file.Path;
     import java.util.ArrayList;
     import java.util.List;
     import java.util.Locale;
     import pl.uczelnia.ekopanel.model.Region;

     /** Generator pakietu 15 000 obserwacji GUS BDL do testów wydajnościowych. */
     public final class LargeGusGenerator {
         private LargeGusGenerator() {}

         /**
          * Zapisuje plik CSV z 15 000 obserwacjami (1000 jednostek × 5 lat × 3 wskaźniki) i zwraca słownik jednostek.
          *
          * @param outputCsv ścieżka docelowego pliku CSV
          * @return lista 1000 wygenerowanych jednostek {@link Region}
          * @throws IOException w razie błędu zapisu pliku
          */
         public static List<Region> generate15kDataset(Path outputCsv) throws IOException {
             if (outputCsv.getParent() != null) Files.createDirectories(outputCsv.getParent());
             List<Region> regions = new ArrayList<>(1000);
             for (int g = 0; g < 1000; g++) {
                 String code = String.format(Locale.ROOT, "G%03d", g);
                 regions.add(new Region(code, "Jednostka statystyczna " + code, "Makroregion testowy"));
             }
             String[] indCodes = {"UNEMP_RATE", "AVG_WAGE", "INV_PER_CAPITA"};
             int rowIndex = 0;

             try (BufferedWriter bw = Files.newBufferedWriter(outputCsv, StandardCharsets.UTF_8)) {
                 bw.write("year;region_code;indicator_code;value;included\n");
                 for (int year = 2020; year <= 2024; year++) {
                     int offset = year - 2020;
                     for (int g = 0; g < 1000; g++) {
                         String regCode = regions.get(g).code();
                         for (int k = 0; k < indCodes.length; k++) {
                             rowIndex++;
                             boolean missing = (rowIndex % 100 == 0) && (year == 2022);
                             String valStr = "";
                             if (!missing) {
                                 BigDecimal val = switch (k) {
                                     case 0 -> BigDecimal.valueOf(350 + (g % 60) - offset * 20L)
                                             .divide(BigDecimal.valueOf(100), 2, RoundingMode.HALF_UP);
                                     case 1 -> BigDecimal.valueOf(4800 + (g % 250) * 10L + offset * 520L)
                                             .setScale(2, RoundingMode.HALF_UP);
                                     default -> BigDecimal.valueOf(5500 + (g % 300) * 12L + offset * 610L)
                                             .setScale(2, RoundingMode.HALF_UP);
                                 };
                                 valStr = val.toPlainString().replace('.', ',');
                             }
                             bw.write(year + ";" + regCode + ";" + indCodes[k] + ";" + valStr + ";true\n");
                         }
                     }
                 }
             }
             return regions;
         }
     }
     ```

     </figure>

   - **Sprawdzenie wydajności:** na końcu `ProcessorCheck.main()` wywołać `LargeGusGenerator.generate15kDataset(Path.of("data/observations-15k.csv"))`, zmierzyć za pomocą `System.nanoTime()` czas odczytu CSV, czyszczenia w `NeighborInterpolationProcessor` oraz zapisu do H2 (na czas pomiaru zapisu 15k ustawić w `hibernate.properties` `hibernate.show_sql=false`, aby konsola nie spowalniała operacji drukowaniem 15 000 instrukcji `INSERT`) i zapisać zmierzone czasy w milisekundach w pliku `docs/sprawdzenie.md`.

2. **Ścieżka bazy w katalogu domowym użytkownika i wbudowany pakiet danych demonstracyjnych (`/demo/`)**
   - Skopiować trzy pliki z `data/` (`regions.csv`, `indicators.csv`, `observations-braki.csv`) do nowego katalogu zasobów `src/main/resources/demo/`.
   - **Plik:** `HibernateBootstrap.java` → zaktualizować `buildSessionFactory()`, aby domyślnie zapisywał bazę produkcyjną pod ścieżką `Path.of(System.getProperty("user.home"), "EkoPanel", "data", "ekopanel_final")`:

     <figure class="code-example" markdown="1">
     <figcaption>Domyślny adres bazy w katalogu użytkownika w HibernateBootstrap.java</figcaption>

     ```java
     public static String defaultUserHomeJdbcUrl() {
         Path dbBase = Path.of(System.getProperty("user.home"), "EkoPanel", "data", "ekopanel_final");
         try {
             Files.createDirectories(dbBase.getParent());
         } catch (IOException ex) {
             throw new IllegalStateException("Nie można utworzyć katalogu danych użytkownika.", ex);
         }
         return "jdbc:h2:" + dbBase.toAbsolutePath().toString().replace('\\', '/');
     }

     // W buildSessionFactory(String customJdbcUrl) przed initializeSchemaAndDictionaries(props) ustawić:
     // props.setProperty("hibernate.connection.url",
     //         (customJdbcUrl != null && !customJdbcUrl.isBlank()) ? customJdbcUrl : defaultUserHomeJdbcUrl());
     ```

     </figure>

   - **Plik:** `main-view.fxml` → w menu `_Plik` (pod pozycją `Importuj pakiet GUS CSV…`) **dopisać**:
     `<MenuItem text="Wczytaj wbudowane dane GUS BDL (z brakami)" onAction="#onLoadBundledDemo"/>`.
   - **Plik:** `MainController.java` → **dopisać** metodę `onLoadBundledDemo()` wczytującą 3 pliki z `/demo/` przez `getClass().getResourceAsStream(...)` (import `java.io.InputStream`):

     <figure class="code-example" markdown="1">
     <figcaption>Metoda onLoadBundledDemo() dopisywana w MainController.java</figcaption>

     ```java
     @FXML
     private void onLoadBundledDemo() {
         runDb("Wczytywanie wbudowanych danych GUS BDL (z brakami)…", () -> {
             GusCsvPackageReader reader = new GusCsvPackageReader();
             List<Region> regs;
             List<Indicator> inds;
             try (InputStream rIn = getClass().getResourceAsStream("/demo/regions.csv");
                  InputStream iIn = getClass().getResourceAsStream("/demo/indicators.csv")) {
                 regs = reader.readRegions(Objects.requireNonNull(rIn));
                 inds = reader.readIndicators(Objects.requireNonNull(iIn));
             }
             Map<String, Region> regMap = new HashMap<>();
             regs.forEach(r -> regMap.put(r.code(), r));
             Map<String, Indicator> indMap = new HashMap<>();
             inds.forEach(i -> indMap.put(i.code(), i));

             List<Observation> obs;
             try (InputStream oIn = getClass().getResourceAsStream("/demo/observations-braki.csv")) {
                 obs = reader.readObservations(Objects.requireNonNull(oIn), regMap, indMap, true);
             }
             service.replaceDataset(regs, inds, obs, true);
             return loadSnapshot();
         }, snap -> {
             onNew();
             applySnapshot(snap, true, "Wczytano wbudowany pakiet demo: "
                     + snap.observations().size() + " obserwacji (w tym 3 braki z 2022 r.).");
         });
     }
     ```

     </figure>

3. **Dokumentacja API JavaDoc w katalogu `docs/javadoc/`**
   - Uzupełnić komentarze dokumentacyjne `/** ... */` (`@param`, `@return`, `@throws`) nad publicznymi i chronionymi klasami, rekordami oraz metodami w pakietach `model`, `repository`, `service`, `analysis` i `io` (zgodnie z [instrukcją JavaDoc](../../javadoc.html)).
   - W IntelliJ IDEA wybrać z górnego menu **Tools → Generate JavaDoc…**:
     - w **Custom scope** zaznaczyć katalog `src/main/java` (pakiety projektu),
     - w **Output directory** wskazać `PO2-EkoPanel/ekopanel-final/docs/javadoc`,
     - ustawić poziom widoczności **Protected** (aby udokumentować także `AbstractDataProcessor.handleMissing`),
     - w polu **Command line arguments** wpisać:
       `-encoding UTF-8 -docencoding UTF-8 -charset UTF-8`
     - kliknąć **Generate** i otworzyć w przeglądarce `docs/javadoc/index.html` — sprawdzić poprawność polskich znaków oraz opisów metod i parametrów.

4. **Klasa `Launcher`, `maven-shade-plugin:3.6.2` i budowa samodzielnego obrazu `jpackage`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/fx/Launcher.java` — utworzyć klasę startową nie dziedziczącą po `Application`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/fx/Launcher.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.fx;

     import javafx.application.Application;

     public final class Launcher {
         private Launcher() {
         }

         public static void main(String[] args) {
             Application.launch(FxApp.class, args);
         }
     }
     ```

     </figure>

   - **Plik:** `ekopanel-final/pom.xml` → wewnątrz istniejącego `<build><plugins>` **dopisać** konfigurację `maven-shade-plugin:3.6.2`:

     <figure class="code-example" markdown="1">
     <figcaption>Konfiguracja maven-shade-plugin dopisywana w ekopanel-final/pom.xml</figcaption>

     ```xml
     <plugin>
         <groupId>org.apache.maven.plugins</groupId>
         <artifactId>maven-shade-plugin</artifactId>
         <version>3.6.2</version>
         <executions>
             <execution>
                 <phase>package</phase>
                 <goals><goal>shade</goal></goals>
                 <configuration>
                     <filters>
                         <filter>
                             <artifact>*:*</artifact>
                             <excludes>
                                 <exclude>META-INF/*.SF</exclude>
                                 <exclude>META-INF/*.DSA</exclude>
                                 <exclude>META-INF/*.RSA</exclude>
                             </excludes>
                         </filter>
                     </filters>
                     <transformers>
                         <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                             <mainClass>pl.uczelnia.ekopanel.fx.Launcher</mainClass>
                         </transformer>
                         <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                     </transformers>
                 </configuration>
             </execution>
         </executions>
     </plugin>
     ```

     </figure>

   - Przeładować Maven i uruchomić **`ekopanel-final` → Lifecycle → `clean`**, a następnie **`package`** (`BUILD SUCCESS` — powstaje scalony plik `target/ekopanel-final-1.0.0.jar`).
   - W terminalu **PowerShell** otwartym w głównym katalogu `PO2-EkoPanel/ekopanel-final` przygotować katalog wejściowy i zbudować przenośny obraz aplikacji Windows z narzędziem `jpackage` z **JDK 27 GA**:

     <figure class="code-example" markdown="1">
     <figcaption>Budowa samodzielnego obrazu aplikacji Windows (app-image) narzędziem jpackage z JDK 27</figcaption>

     ```powershell
     New-Item -ItemType Directory -Force target/package-input | Out-Null
     Copy-Item target/ekopanel-final-1.0.0.jar target/package-input/ -Force

     jpackage --type app-image --name EkoPanel --app-version 1.0.0 `
       --input target/package-input `
       --main-jar ekopanel-final-1.0.0.jar `
       --main-class pl.uczelnia.ekopanel.fx.Launcher `
       --java-options "--enable-native-access=ALL-UNNAMED" `
       --dest target/dist
     ```

     </figure>

   - **Sprawdzenie obrazu `EkoPanel.exe` i raport końcowy w `docs/sprawdzenie.md`:**
     1. Uruchomić dwukrotnie plik **`target/dist/EkoPanel/EkoPanel.exe`** bezpośrednio z Eksploratora Windows (poza IntelliJ IDEA!).
     2. Z menu wybrać `Plik → Wczytaj wbudowane dane GUS BDL (z brakami)` — aplikacja działa w pełni offline i ładuje 75 obserwacji z zasobów `/demo/` do bazy w katalogu domowym `~/EkoPanel/data/ekopanel_final.mv.db`.
     3. W zakładce `Czyszczenie i historia` oczyścić braki z roku 2022, zapisać wpis w `processing_log`, wyeksportować raport `.md`, zamknąć `EkoPanel.exe` i uruchomić go ponownie — potwierdzić zachowanie danych, historii i wybranego motywu.
     4. Wykonać [macierz 12 prób jakości GUI](../../jakosc-gui.html) (skale 100%, 150%, 200%, motywy `SYSTEM`/`LIGHT`/`DARK`, okno wąskie i szerokie) i uzupełnić w `docs/sprawdzenie.md` zmierzone czasy dla 15 000 obserwacji, diagram ERD 4 tabel oraz wyniki macierzy GUI.

## Sprawdzenie końcowe przed oddaniem

Przed spakowaniem materiałów (bez katalogów `target/` i `.idea/` w archiwum kodu źródłowego; obraz `EkoPanel` przekazywany jest jako osobne archiwum ZIP całego folderu `target/dist/EkoPanel/`) należy potwierdzić:

1. Projekt `ekopanel-final` buduje się czysto przez `Maven → clean → package` na JDK 27 GA.
2. `ProcessorCheck.main()` przechodzi wszystkie 7 warunków brzegowych dla `DropMissingProcessor`, `MeanImputationProcessor` i `NeighborInterpolationProcessor` na `BigDecimal`.
3. Katalog `docs/javadoc/` zawiera kompletną dokumentację HTML API wygenerowaną z kodowaniem `UTF-8` (`index.html`), a `docs/README.md` oraz `docs/sprawdzenie.md` zawierają ERD 4 tabel, czasy testu 15 000 obserwacji i macierz GUI.
4. Samodzielny obraz `EkoPanel/EkoPanel.exe` uruchamia się bez IntelliJ IDEA i bez dostępu do Internetu, wczytuje wbudowane dane z brakami, zapisuje bazę 4 tabel w profilu użytkownika i eksportuje raport Markdown.

**Do oddania:** projekt źródłowy `ekopanel-final` (bez `target` i `.idea`), dokumentacja w `docs/` wraz z wygenerowanym `docs/javadoc/`, przykładowy wyeksportowany raport `.md` oraz spakowany do osobnego archiwum ZIP cały katalog obrazu `EkoPanel` z `jpackage`.
