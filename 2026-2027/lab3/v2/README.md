---
layout: default
title: "Lab 3 — polecenia: baza 3 tabel GUS BDL w JDBC i SQLite"
---

# Lab 3. Podłączenie relacyjnej bazy 3 tabel GUS BDL przez JDBC


[Etap 2: JavaFX i FXML](../../lab2/v2/README.html) · [Wyjaśnienia JDBC (v1)](../v1/README.html) · [Interaktywny poradnik animowany](poradnik.html) · [Punkt startowy Lab 3 (ZIP)](projekt-startowy.zip) · [Etap 4: Hibernate ORM](../../lab4/v2/README.html)

Należy wykonywać zadania w podanej kolejności. Wszystkie zadania są wymagane. W tym laboratorium aplikacja JavaFX 27 z Lab 2 oraz trójencjowy model GUS BDL (`Region`, `Indicator`, `Observation`) otrzymują trwałą relacyjną bazę danych **SQLite** obsługiwaną przez standardowy interfejs **JDBC (`java.sql`)** i składającą się z **trzech powiązanych kluczami obcymi tabel**: `region`, `indicator` oraz `observation`.

**Trzy główne efekty nauki w tym laboratorium:**
1. **Relacyjny schemat danych i integralność referencyjna w SQLite:** zaprojektowanie trzech powiązanych tabel z ograniczeniami `PRIMARY KEY`, `FOREIGN KEY ... ON DELETE RESTRICT`, `UNIQUE` oraz `CHECK`, idempotentna inicjalizacja słowników ze skryptu `schema.sql` i wymuszenie `PRAGMA foreign_keys = ON` na każdym połączeniu.
2. **Bezpieczny dostęp do danych i transakcje atomowe w JDBC:** implementacja kontraktu `ObservationRepository` za pomocą `PreparedStatement` i `ResultSet` na typie `BigDecimal`, atomowa wymiana pakietu 3 plików CSV w transakcji wsadowej (`setAutoCommit(false)`, `addBatch()`, `commit()`, `rollback()`) oraz zapytanie analityczne `JOIN` po trzech tabelach.
3. **Współpraca bazy danych z interfejsem JavaFX poza wątkiem GUI:** wykonywanie operacji dyskowych SQLite w jednowątkowym `ExecutorService` z reaktywną blokadą widoku (`BooleanProperty busy` + nakładka `loadingOverlay`) oraz zachowanie pełnego stanu danych i motywu po ponownym uruchomieniu programu.

**Środowisko pracy:** **IntelliJ IDEA 2026.3** (stabilne wydanie GA, bez wersji EAP), **JDK 27 GA** (poziom języka 27 bez *preview*), **JavaFX 27**, sterownik **SQLite JDBC 3.46.1.0** oraz Maven — szczegóły w [konfiguracji środowiska](../../srodowisko.html).

<figure class="image-example" markdown="1">
  <img src="assets/ekopanel-jdbc-summary.png" alt="Widok podsumowania złączenia SQL JOIN po 3 tabelach (region, indicator, observation) z miarami BigDecimal">
  <figcaption>Podsumowanie danych połączonych zapytaniem SQL JOIN z trzech tabel (region, indicator, observation) z miarami wyznaczonymi dla typu BigDecimal.</figcaption>
</figure>

<details markdown="1">
<summary><strong>Jak działa architektura JDBC i czym baza plikowa SQLite różni się od repozytorium pamięciowego?</strong></summary>

W Lab 1 i Lab 2 klasa `MemoryObservationRepository` przechowywała obiekty w listach w pamięci RAM — zamknięcie okna bezpowrotnie kasowało wprowadzone obserwacje. **JDBC (*Java Database Connectivity*, pakiet `java.sql`)** jest standardowym interfejsem Javy pozwalającym komunikować się z relacyjnymi bazami danych za pomocą jednolitego zestawu klas, niezależnie od wybranego silnika (SQLite, PostgreSQL, H2, Oracle):

| Element architektury | Repozytorium w pamięci (Lab 1–2) | Warstwa JDBC + SQLite (Lab 3) |
|---|---|---|
| Miejsce składowania danych | Kolekcje `ArrayList` w pamięci ulotnej JVM | Pojedynczy plik binarny `./data/ekopanel_gus.db` na dysku (bez osobnego serwera) |
| Kontrola spójności relacji | Ręczne sprawdzanie w `ObservationService` | Silnik bazy danych: klucze obce `FOREIGN KEY`, więzy `UNIQUE` oraz `CHECK` |
| Wykonywanie operacji | Metody na listach (`add`, `set`, `removeIf`) | `Connection` → `PreparedStatement` (`?`) → `executeQuery()` / `executeUpdate()` → `ResultSet` |
| Zarządzanie zasobami | Odśmiecanie pamięci przez Garbage Collector | Jawne zamykanie połączeń, instrukcji i kursorów przez konstrukcję `try-with-resources` (`AutoCloseable`) |
| Odporność na błąd w połowie importu | Kopia zapasowa referencji do listy w pamięci | Transakcja bazodanowa ACID (`setAutoCommit(false)` + `commit()` / `rollback()`) |

Dzięki temu, że kontrolery JavaFX korzystają z warstwy `ObservationService` opartej na interfejsie `ObservationRepository`, cała logika persystencji SQL zostaje zamknięta w nowym pakiecie `pl.uczelnia.ekopanel.jdbc` — bez mieszania zapytań SQL z kodem kontrolek FXML.

</details>

## Zadanie 3.1. Konfiguracja sterownika SQLite i klasy połączeń `Database`

📚 [Javadoc `java.sql.Connection`](https://docs.oracle.com/en/java/javase/27/docs/api/java.sql/java/sql/Connection.html) · [Javadoc `DriverManager`](https://docs.oracle.com/en/java/javase/27/docs/api/java.sql/java/sql/DriverManager.html) · [Dokumentacja kluczy obcych SQLite](https://www.sqlite.org/foreignkeys.html)

<details markdown="1">
<summary><strong>Automatyczna rejestracja sterownika, ustawienie PRAGMA foreign_keys = ON oraz katalog roboczy</strong></summary>

- **Rejestracja sterownika i adres JDBC:** Od JDBC 4.0 nie wywołuje się `Class.forName(...)` — `DriverManager.getConnection("jdbc:sqlite:./data/ekopanel_gus.db")` automatycznie wykrywa sterownik z biblioteki `sqlite-jdbc` na ścieżce klas i tworzy plik bazy na dysku, jeśli jeszcze nie istnieje (pod warunkiem że istnieje sam katalog nadrzędny `data/`).
- **Dlaczego `PRAGMA foreign_keys = ON` trzeba wykonać na każdym połączeniu?** Ze względów historycznej kompatybilności silnik SQLite domyślnie uruchamia każde nowe połączenie z **wyłączoną** weryfikacją kluczy obcych (`foreign_keys = 0`). Ustawienie to nie zapisuje się na stałe w pliku `.db` — obowiązuje wyłącznie dla danego obiektu `Connection`. Dlatego aplikacja otwiera wszystkie połączenia w jednym miejscu (`Database.open()`), gdzie natychmiast wykonuje `PRAGMA foreign_keys = ON` oraz `PRAGMA busy_timeout = 5000` (5-sekundowe oczekiwanie na zwolnienie blokady zapisu pliku zamiast natychmiastowego błędu `SQLITE_BUSY`).
- **Katalog roboczy (*Working directory*):** Ścieżka względna `./data/ekopanel_gus.db` jest rozwiązywana względem katalogu roboczego procesu JVM. W konfiguracji uruchomienia IntelliJ IDEA pole **Working directory** musi wskazywać główny folder modułu `PO2-EkoPanel/ekopanel-jdbc` (zawierający `pom.xml` i folder `data/`).

</details>

Przygotowanie projektu i połączenia z bazą należy wykonać w czterech sprawdzalnych krokach.

1. **Kopiowanie projektu z Lab 2 (lub pobranie gotowego punktu startowego)**
   - W Eksploratorze plików utworzyć folder `PO2-EkoPanel/ekopanel-jdbc` i skopiować do niego z własnego projektu `ekopanel-fx` plik `pom.xml` oraz katalogi `src` i `data` (**pominąć** foldery `target` oraz `.idea`). Utworzyć pusty podkatalog `PO2-EkoPanel/ekopanel-jdbc/docs`.
   - **Dla osób, którym projekt z Lab 2 nie uruchamia się lub ma braki:** pobrać gotowe archiwum [projekt-startowy.zip](projekt-startowy.zip) (zawierające kompletny, działający interfejs JavaFX 27 z Lab 2 zgodny ze zrzutami ekranu, model 3 encji, serwis, czytnik CSV, pliki FXML, arkusze CSS oraz dane w `data/`), rozpakować jego zawartość bezpośrednio do `PO2-EkoPanel/ekopanel-jdbc` i przejść do otwarcia `pom.xml` poniżej.
   - Otworzyć w IntelliJ IDEA plik `PO2-EkoPanel/ekopanel-jdbc/pom.xml` jako osobny projekt (**File → Open… → wskazać `ekopanel-jdbc/pom.xml` → Open as Project**) i upewnić się, że projekt zawiera:
     - pakiety `model` (`Region`, `Indicator`, `Observation`, `Statistics`), `repository` (`ObservationRepository`, `MemoryObservationRepository`), `service` (`Numbers`, `ObservationValidator`, `ObservationService`, `StatisticsService`, `ChangeCalculator`), `io` (`GusCsvPackageReader`) oraz `fx` (`FxApp`, `MainController`, `MetricCard`, `RegionDetailsController`, `ThemeMode`, `ThemeManager`);
     - zasoby `src/main/resources/fxml/` (`main-view.fxml`, `metric-card.fxml`, `region-details.fxml`) oraz `src/main/resources/css/` (`base.css`, `light.css`, `dark.css`);
     - katalog `data/` z 6 plikami CSV pakietu GUS BDL.

2. **Dodanie sterownika SQLite i logowania SLF4J w `pom.xml`**
   - **Plik:** `ekopanel-jdbc/pom.xml` → znacznik `<artifactId>`: **zastąpić** wartość `ekopanel-fx` wartością `ekopanel-jdbc` (zachowując `<maven.compiler.release>27</maven.compiler.release>`).
   - **Plik:** `ekopanel-jdbc/pom.xml` → wewnątrz istniejącej sekcji `<dependencies>` (pod `javafx-fxml`, przed `</dependencies>`): **dopisać** sterownik SQLite oraz prostą implementację logowania SLF4J:

     <figure class="code-example" markdown="1">
     <figcaption>ekopanel-jdbc/pom.xml — zależności dopisywane wewnątrz istniejącego &lt;dependencies&gt;</figcaption>

     ```xml
     <dependency>
         <groupId>org.xerial</groupId>
         <artifactId>sqlite-jdbc</artifactId>
         <version>3.46.1.0</version>
     </dependency>
     <dependency>
         <groupId>org.slf4j</groupId>
         <artifactId>slf4j-simple</artifactId>
         <version>2.0.12</version>
     </dependency>
     ```

     </figure>

   - **Plik:** `ekopanel-jdbc/pom.xml` → w konfiguracji wtyczki `javafx-maven-plugin` wewnątrz istniejącego bloku `<options>` (pod `<option>--enable-native-access=javafx.graphics</option>`): **dopisać** uprawnienie natywne dla biblioteki JNI silnika SQLite:

     <figure class="code-example" markdown="1">
     <figcaption>ekopanel-jdbc/pom.xml — sekcja &lt;options&gt; wewnątrz javafx-maven-plugin</figcaption>

     ```xml
     <options>
         <option>--enable-native-access=javafx.graphics</option>
         <option>--enable-native-access=ALL-UNNAMED</option>
     </options>
     ```

     </figure>

   <details markdown="1">
   <summary><strong>Dlaczego sterownik sqlite-jdbc potrzebuje slf4j-simple oraz --enable-native-access=ALL-UNNAMED w JDK 27?</strong></summary>

   - Biblioteka `sqlite-jdbc` loguje zdarzenia przez API `slf4j-api`. Dodanie `slf4j-simple` eliminuje komunikat startowy `SLF4J: No SLF4J providers were found`.
   - Sterownik `org.xerial:sqlite-jdbc` zawiera skompilowany w języku C silnik SQLite ładowany metodą natywną `System.load(...)`. W JDK 27 wywołanie JNI z modułu nienazwanego (*unnamed module* na classpath) bez flagi `--enable-native-access=ALL-UNNAMED` wypisuje w konsoli żółte ostrzeżenie `WARNING: A restricted method in java.lang.System has been called`. Dopisanie tej opcji w `javafx-maven-plugin` wycisza ostrzeżenie podczas uruchamiania `javafx:run` (przy uruchamianiu pomocniczej klasy `DatabaseCheck` zieloną strzałką komunikat `WARNING` w konsoli jest nieszkodliwy; można go również wyciszyć w **Run → Edit Configurations → Add VM options**: `--enable-native-access=ALL-UNNAMED`).

   </details>

   - **Sprawdzenie:** kliknąć **Reload All Maven Projects** w prawym panelu **Maven**, a następnie uruchomić **`ekopanel-jdbc` → Lifecycle → `compile`** — w konsoli musi pojawić się **`BUILD SUCCESS`**, a w **External Libraries** pakiety `sqlite-jdbc:3.46.1.0` oraz `slf4j-simple:2.0.12`.

3. **Plik konfiguracyjny `application.properties`, drzewo katalogów i klasa `Database`**
   - Utworzyć nowy pakiet `pl.uczelnia.ekopanel.jdbc` w `src/main/java` oraz podkatalog `db` wewnątrz `src/main/resources`:

     <figure class="code-example" markdown="1">
     <figcaption>Docelowe drzewo katalogów projektu PO2-EkoPanel/ekopanel-jdbc</figcaption>

     ```text
     PO2-EkoPanel/ekopanel-jdbc/
     ├── pom.xml
     ├── data/
     │   ├── ekopanel_gus.db        ← plik bazy aplikacji (tworzony przy starcie FxApp)
     │   ├── ekopanel_test.db       ← osobna baza testowa klasy DatabaseCheck
     │   ├── indicators.csv
     │   ├── observations.csv
     │   ├── observations-bledne.csv
     │   ├── observations-brak-klucza.csv
     │   ├── observations-duplikat.csv
     │   └── regions.csv
     ├── docs/
     └── src/main/
         ├── java/pl/uczelnia/ekopanel/
         │   ├── fx/
         │   ├── io/
         │   ├── jdbc/              ← nowy pakiet: Database, JdbcObservationRepository, DatabaseCheck
         │   ├── model/
         │   ├── repository/        ← + DataAccessException (w Zadaniu 3.2)
         │   └── service/
         └── resources/
             ├── application.properties  ← adres połączenia db.url
             ├── css/
             ├── db/
             │   └── schema.sql          ← skrypt DDL 3 tabel i słowników (w Zadaniu 3.2)
             └── fxml/
     ```

     </figure>

   - **Plik:** `src/main/resources/application.properties` — utworzyć nowy plik z adresem lokalnej bazy SQLite:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/resources/application.properties (nowy plik)</figcaption>

     ```properties
     db.url=jdbc:sqlite:./data/ekopanel_gus.db
     ```

     </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/jdbc/Database.java` — utworzyć klasę wczytującą `/application.properties`, tworzącą katalog `data/` oraz otwierającą połączenie z włączonymi kluczami obcymi:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/jdbc/Database.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.jdbc;

     import java.io.IOException;
     import java.io.InputStream;
     import java.nio.file.Files;
     import java.nio.file.Path;
     import java.sql.Connection;
     import java.sql.DriverManager;
     import java.sql.SQLException;
     import java.sql.Statement;
     import java.util.Objects;
     import java.util.Properties;

     public class Database {
         private final String url;

         public Database() {
             Properties props = new Properties();
             try (InputStream in = Database.class.getResourceAsStream("/application.properties")) {
                 if (in == null) {
                     throw new IllegalStateException("Brak pliku /application.properties w src/main/resources.");
                 }
                 props.load(in);
             } catch (IOException ex) {
                 throw new IllegalStateException("Nie udało się odczytać /application.properties.", ex);
             }
             String configuredUrl = props.getProperty("db.url");
             if (configuredUrl == null || configuredUrl.isBlank()) {
                 throw new IllegalStateException("Brak właściwości db.url w application.properties.");
             }
             this.url = configuredUrl.strip();
             ensureDataDirectory();
         }

         public Database(String url) {
             this.url = Objects.requireNonNull(url).strip();
             ensureDataDirectory();
         }

         private void ensureDataDirectory() {
             try {
                 Files.createDirectories(Path.of("data"));
             } catch (IOException ex) {
                 throw new IllegalStateException("Nie można utworzyć katalogu data/.", ex);
             }
         }

         public String getUrl() {
             return url;
         }

         public Connection open() throws SQLException {
             Connection conn = DriverManager.getConnection(url);
             try (Statement stmt = conn.createStatement()) {
                 stmt.execute("PRAGMA foreign_keys = ON");
                 stmt.execute("PRAGMA busy_timeout = 5000");
             } catch (SQLException ex) {
                 try {
                     conn.close();
                 } catch (SQLException closeEx) {
                     ex.addSuppressed(closeEx);
                 }
                 throw ex;
             }
             return conn;
         }
     }
     ```

     </figure>

4. **Weryfikacja połączenia i aktywności kluczy obcych na osobnej bazie testowej w `DatabaseCheck`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/jdbc/DatabaseCheck.java` — utworzyć klasę pomocniczą korzystającą z **odrębnego pliku bazy testowej** `jdbc:sqlite:./data/ekopanel_test.db` (dzięki czemu późniejsze próby czyszczenia i `DELETE` w `DatabaseCheck` nie skasują danych w bazie produkcyjnej aplikacji `./data/ekopanel_gus.db`):

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/jdbc/DatabaseCheck.java (nowy plik — krok 1)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.jdbc;

     import java.sql.Connection;
     import java.sql.ResultSet;
     import java.sql.Statement;

     public class DatabaseCheck {
         public static void main(String[] args) throws Exception {
             System.out.println("Domyślny URL aplikacji: " + new Database().getUrl());
             Database db = new Database("jdbc:sqlite:./data/ekopanel_test.db");
             try (Connection conn = db.open();
                  Statement stmt = conn.createStatement();
                  ResultSet rs = stmt.executeQuery("PRAGMA foreign_keys")) {
                 int fk = rs.next() ? rs.getInt(1) : 0;
                 System.out.println("Silnik: " + conn.getMetaData().getDatabaseProductName()
                         + " " + conn.getMetaData().getDatabaseProductVersion()
                         + ", PRAGMA foreign_keys = " + fk);
             }
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** kliknąć zieloną strzałkę przy metodzie `DatabaseCheck.main` → **Run 'DatabaseCheck.main()'** (w razie potrzeby sprawdzić w **Run → Edit Configurations…**, czy **Working directory** wskazuje folder `ekopanel-jdbc`). W konsoli **Run** muszą wypisać się linie:
     `Domyślny URL aplikacji: jdbc:sqlite:./data/ekopanel_gus.db`
     oraz `Silnik: SQLite 3.46.1, PRAGMA foreign_keys = 1`,
     a w folderze `PO2-EkoPanel/ekopanel-jdbc/data/` pojawi się testowy plik `ekopanel_test.db`.

**Wynik:** każde połączenie otwierane przez `Database.open()` ma aktywną kontrolę kluczy obcych (`PRAGMA foreign_keys = 1`) i skonfigurowany czas oczekiwania na blokadę pliku.

## Zadanie 3.2. Zbudowanie schematu 3 powiązanych tabel GUS BDL (`region`, `indicator`, `observation`)

🎬 **[Otwórz animowaną miniinstrukcję: Relacje 3 tabel GUS BDL i klucze obce](poradnik.html#schema)**

<details markdown="1">
<summary><strong>Schemat ERD, więzy integralności SQL, idempotentność skryptu i wykonywanie wielu instrukcji w JDBC</strong></summary>

Tabela faktów `observation` posiada dwa klucze obce wskazujące tabele słownikowe `region` oraz `indicator` z klauzulą `ON DELETE RESTRICT` (uniemożliwiającą usunięcie województwa lub wskaźnika posiadającego powiązane obserwacje):

```mermaid
erDiagram
    REGION ||--o{ OBSERVATION : "region_code"
    INDICATOR ||--o{ OBSERVATION : "indicator_code"
    REGION {
        TEXT code PK "np. PL82"
        TEXT name UK "np. Podkarpackie"
        TEXT macroregion "np. Wschodni"
    }
    INDICATOR {
        TEXT code PK "np. UNEMP_RATE"
        TEXT name UK "np. Stopa bezrobocia"
        TEXT unit "np. % lub PLN"
        TEXT category "np. Rynek pracy"
    }
    OBSERVATION {
        INTEGER id PK "AUTOINCREMENT"
        TEXT region_code FK "NOT NULL"
        TEXT indicator_code FK "NOT NULL"
        INTEGER observed_year "1990..2035"
        NUMERIC val "NOT NULL (14, 2)"
        INTEGER included "0 lub 1"
    }
```

- **Rola więzów integralności w bazie:**
  - `PRIMARY KEY` i `UNIQUE(region_code, indicator_code, observed_year)` gwarantują, że w bazie nie pojawią się dwa odczyty tego samego wskaźnika dla tego samego województwa i roku — nawet gdyby zapis odbywał się z pominięciem walidacji w Javie.
  - `REFERENCES region(code) ON DELETE RESTRICT` oraz `REFERENCES indicator(code) ON DELETE RESTRICT` chronią bazę przed osieroconymi obserwacjami (*orphan records*).
  - `CHECK(...)` wymusza na poziomie silnika SQLite dozwolone lata (`1990..2035`), jednostki (`'%'`, `'PLN'`) oraz wartości logiczne (`0`, `1` — w SQLite brak osobnego typu składowania `BOOLEAN`, dlatego flagę `included` przechowuje się jako `INTEGER` `0`/`1`).
- **Idempotentna inicjalizacja i wykonywanie skryptu `.sql` w JDBC:**
  - Klauzule `CREATE TABLE IF NOT EXISTS`, `CREATE INDEX IF NOT EXISTS` oraz `INSERT INTO ... ON CONFLICT(code) DO NOTHING` sprawiają, że skrypt `schema.sql` jest **idempotentny** — można go bezpiecznie wykonywać przy każdym uruchomieniu aplikacji bez nadpisywania i bez duplikowania rekordów.
  - W sterowniku `sqlite-jdbc` pojedyncze wywołanie `Statement.execute(sql)` wykonuje tylko **jedną instrukcję SQL** (do pierwszego średnika `;`), ignorując dalszą część długiego łańcucha. Dlatego w metodzie `Database.initialize()` zawartość pliku `/db/schema.sql` dzieli się po znaku `;`, usuwa komentarze `--` i wykonuje kolejne niepuste polecenia w pętli w obrębie jednej transakcji.

</details>

1. **Utworzenie skryptu DDL i danych słownikowych w `src/main/resources/db/schema.sql`**
   - **Plik:** `src/main/resources/db/schema.sql` — utworzyć plik definiujący trzy tabele, indeks wyszukiwania oraz początkowe słowniki 5 województw i 3 wskaźników GUS BDL:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/resources/db/schema.sql (nowy plik)</figcaption>

     ```sql
     CREATE TABLE IF NOT EXISTS region (
         code TEXT PRIMARY KEY CHECK(length(trim(code)) = 4),
         name TEXT NOT NULL UNIQUE CHECK(length(trim(name)) BETWEEN 1 AND 80),
         macroregion TEXT NOT NULL CHECK(length(trim(macroregion)) BETWEEN 1 AND 80)
     );

     CREATE TABLE IF NOT EXISTS indicator (
         code TEXT PRIMARY KEY CHECK(length(trim(code)) BETWEEN 2 AND 30),
         name TEXT NOT NULL UNIQUE CHECK(length(trim(name)) BETWEEN 1 AND 120),
         unit TEXT NOT NULL CHECK(unit IN ('%', 'PLN')),
         category TEXT NOT NULL CHECK(length(trim(category)) BETWEEN 1 AND 60)
     );

     CREATE TABLE IF NOT EXISTS observation (
         id INTEGER PRIMARY KEY AUTOINCREMENT,
         region_code TEXT NOT NULL REFERENCES region(code) ON DELETE RESTRICT,
         indicator_code TEXT NOT NULL REFERENCES indicator(code) ON DELETE RESTRICT,
         observed_year INTEGER NOT NULL CHECK(observed_year BETWEEN 1990 AND 2035),
         val NUMERIC(14, 2) NOT NULL,
         included INTEGER NOT NULL CHECK(included IN (0, 1)),
         UNIQUE(region_code, indicator_code, observed_year)
     );

     CREATE INDEX IF NOT EXISTS ix_observation_lookup
         ON observation(indicator_code, region_code, observed_year);

     INSERT INTO region(code, name, macroregion) VALUES
         ('PL82', 'Podkarpackie', 'Wschodni'),
         ('PL21', 'Małopolskie', 'Południowy'),
         ('PL22', 'Śląskie', 'Południowy'),
         ('PL91', 'Mazowieckie', 'Województwo mazowieckie'),
         ('PL41', 'Wielkopolskie', 'Północno-zachodni')
         ON CONFLICT(code) DO NOTHING;

     INSERT INTO indicator(code, name, unit, category) VALUES
         ('UNEMP_RATE', 'Stopa bezrobocia rejestrowanego', '%', 'Rynek pracy'),
         ('AVG_WAGE', 'Przeciętne miesięczne wynagrodzenie brutto', 'PLN', 'Wynagrodzenia'),
         ('INV_PER_CAPITA', 'Nakłady inwestycyjne na 1 mieszkańca', 'PLN', 'Inwestycje')
         ON CONFLICT(code) DO NOTHING;
     ```

     </figure>

2. **Metoda `Database.initialize()` i weryfikacja idempotentności w `DatabaseCheck`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/repository/DataAccessException.java` — utworzyć klasę wyjątku warstwy dostępu do danych (wykorzystywaną w `Database` oraz w repozytorium JDBC):

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/repository/DataAccessException.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.repository;

     public class DataAccessException extends RuntimeException {
         public DataAccessException(String message, Throwable cause) {
             super(message, cause);
         }
     }
     ```

     </figure>

   - **Plik:** `Database.java` → wewnątrz klasy `Database` (pod metodą `open()`): **dopisać** metodę `initialize()` oraz pomocniczą metodę `stripSqlComments(...)` (dodać na górze pliku importy `java.nio.charset.StandardCharsets` oraz `pl.uczelnia.ekopanel.repository.DataAccessException`):

     <figure class="code-example" markdown="1">
     <figcaption>Metody initialize() i stripSqlComments(...) dopisywane w Database.java</figcaption>

     ```java
     public void initialize() {
         String script;
         try (InputStream in = Database.class.getResourceAsStream("/db/schema.sql")) {
             if (in == null) {
                 throw new IllegalStateException("Brak pliku /db/schema.sql w src/main/resources.");
             }
             script = new String(in.readAllBytes(), StandardCharsets.UTF_8);
         } catch (IOException ex) {
             throw new IllegalStateException("Nie udało się odczytać /db/schema.sql.", ex);
         }

         try (Connection conn = open()) {
             conn.setAutoCommit(false);
             try (Statement stmt = conn.createStatement()) {
                 for (String rawPart : script.split(";")) {
                     String sql = stripSqlComments(rawPart).strip();
                     if (!sql.isEmpty()) {
                         stmt.execute(sql);
                     }
                 }
                 conn.commit();
             } catch (SQLException ex) {
                 try {
                     conn.rollback();
                 } catch (SQLException rbEx) {
                     ex.addSuppressed(rbEx);
                 }
                 throw ex;
             }
         } catch (SQLException ex) {
             throw new DataAccessException("Błąd inicjalizacji schematu bazy danych SQLite.", ex);
         }
     }

     private static String stripSqlComments(String block) {
         StringBuilder sb = new StringBuilder();
         for (String line : block.lines().toList()) {
             int idx = line.indexOf("--");
             sb.append(idx >= 0 ? line.substring(0, idx) : line).append('\n');
         }
         return sb.toString();
     }
     ```

     </figure>

   - **Plik:** `DatabaseCheck.java` → na końcu metody `main()` **dopisać** dwukrotne wywołanie `db.initialize()` i sprawdzenie liczebności słowników (oraz pomocniczą metodę `countRows` wewnątrz klasy `DatabaseCheck`; dodać import `java.sql.SQLException`):

     <figure class="code-example" markdown="1">
     <figcaption>Fragment dopisywany w DatabaseCheck.java</figcaption>

     ```java
     // Dopisać na końcu main():
     db.initialize();
     db.initialize();
     try (Connection conn = db.open(); Statement stmt = conn.createStatement()) {
         int regCount = countRows(stmt, "SELECT COUNT(*) FROM region");
         int indCount = countRows(stmt, "SELECT COUNT(*) FROM indicator");
         System.out.println("Słowniki po dwukrotnym initialize(): region = "
                 + regCount + ", indicator = " + indCount);
     }

     // Dopisać metodę pomocniczą w klasie DatabaseCheck:
     private static int countRows(Statement stmt, String sql) throws SQLException {
         try (ResultSet rs = stmt.executeQuery(sql)) {
             return rs.next() ? rs.getInt(1) : 0;
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `DatabaseCheck.main()` — w konsoli pojawia się drugi wiersz:
     `Słowniki po dwukrotnym initialize(): region = 5, indicator = 3`.
     Uruchomić `DatabaseCheck.main()` jeszcze raz — wynik pozostaje równy `5` i `3` bez błędu duplikatu klucza głównego.

**Wynik:** baza `data/ekopanel_gus.db` zawiera trzy powiązane tabele z wypełnionymi słownikami województw i wskaźników GUS BDL.

## Zadanie 3.3. Implementacja `JdbcObservationRepository` (`PreparedStatement` i CRUD)

📚 [Javadoc `PreparedStatement`](https://docs.oracle.com/en/java/javase/27/docs/api/java.sql/java/sql/PreparedStatement.html) · [Javadoc `ResultSet`](https://docs.oracle.com/en/java/javase/27/docs/api/java.sql/java/sql/ResultSet.html)

<details markdown="1">
<summary><strong>Ochrona przed SQL Injection w PreparedStatement, odczyt BigDecimal, klucz główny i izolacja SQLException</strong></summary>

- **Dlaczego zawsze stosuje się `PreparedStatement` ze znakami zapytania `?`?** Sklejanie zapytań SQL operatorem `+` (np. `"WHERE region_code = '" + input + "'"`) pozwala złośliwemu lub przypadkowemu wejściu z apostrofem (np. `%' OR 1=1 --` albo `O'Brien`) zmienić strukturę polecenia SQL (*SQL Injection*) lub wywołać błąd składniowy. W `PreparedStatement` silnik bazy najpierw kompiluje stałe drzewo zapytania ze znacznikami `?`, a wartości przekazane przez `ps.setString(1, ...)` / `ps.setInt(...)` / `ps.setBigDecimal(...)` traktuje wyłącznie jako literały danych.
- **Mapowanie `BigDecimal` w SQLite:** Silnik SQLite przechowuje liczby dziesiętne o dokładnej końcówce zerowej (np. `5.80`) w postaci skróconej (`5.8`). Zapis przez `ps.setBigDecimal(4, obs.value().setScale(2, RoundingMode.HALF_UP))` i odczyt przez `new BigDecimal(rs.getString("val")).setScale(2, RoundingMode.HALF_UP)` gwarantują w Javie zawsze dokładną skalę dwóch miejsc po przecinku bez pośrednictwa binarnego typu `double`.
- **Pobieranie wygenerowanego `id` po `INSERT`:** Funkcja `SELECT last_insert_rowid()` wykonana na **tym samym otwartym obiekcie `Connection`** zwraca klucz `AUTOINCREMENT` nadany właśnie wstawionemu wierszowi w tej sesji. Nie należy używać `SELECT MAX(id) FROM observation`, które przy współbieżnych zapisach mogłoby zwrócić identyfikator cudzego rekordu.
- **Dlaczego `SQLException` opakowuje się w `DataAccessException`?** `SQLException` jest wyjątkiem kontrolowanym (*checked exception*). Gdyby metody interfejsu `ObservationRepository` deklarowały `throws SQLException`, warstwa serwisu i kontrolery JavaFX zostałyby uzależnione od `java.sql` (i nie pasowałyby do repozytorium pamięciowego ani Hibernate). Opakowanie błędu SQL w niekontrolowany `DataAccessException extends RuntimeException` zachowuje czysty kontrakt warstw.

</details>

Repozytorium JDBC należy zbudować w trzech krokach weryfikowanych za pomocą `DatabaseCheck`.

1. **Odczyt trzech tabel (`findAllRegions`, `findAllIndicators`, `findAllObservations`)**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/jdbc/JdbcObservationRepository.java` — utworzyć klasę implementującą `ObservationRepository` z metodami odczytu oraz tymczasowymi zaślepkami metod modyfikujących:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/jdbc/JdbcObservationRepository.java (krok 1)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.jdbc;

     import java.math.BigDecimal;
     import java.math.RoundingMode;
     import java.sql.Connection;
     import java.sql.PreparedStatement;
     import java.sql.ResultSet;
     import java.sql.SQLException;
     import java.sql.Statement;
     import java.util.ArrayList;
     import java.util.List;
     import java.util.Objects;
     import pl.uczelnia.ekopanel.model.Indicator;
     import pl.uczelnia.ekopanel.model.Observation;
     import pl.uczelnia.ekopanel.model.Region;
     import pl.uczelnia.ekopanel.repository.DataAccessException;
     import pl.uczelnia.ekopanel.repository.ObservationRepository;

     public class JdbcObservationRepository implements ObservationRepository {
         private final Database database;

         public JdbcObservationRepository(Database database) {
             this.database = Objects.requireNonNull(database);
         }

         @Override
         public List<Region> findAllRegions() {
             String sql = "SELECT code, name, macroregion FROM region ORDER BY code";
             List<Region> list = new ArrayList<>();
             try (Connection conn = database.open();
                  PreparedStatement ps = conn.prepareStatement(sql);
                  ResultSet rs = ps.executeQuery()) {
                 while (rs.next()) {
                     list.add(new Region(
                             rs.getString("code"),
                             rs.getString("name"),
                             rs.getString("macroregion")));
                 }
                 return List.copyOf(list);
             } catch (SQLException ex) {
                 throw new DataAccessException("Błąd odczytu tabeli region.", ex);
             }
         }

         @Override
         public List<Indicator> findAllIndicators() {
             String sql = "SELECT code, name, unit, category FROM indicator ORDER BY code";
             List<Indicator> list = new ArrayList<>();
             try (Connection conn = database.open();
                  PreparedStatement ps = conn.prepareStatement(sql);
                  ResultSet rs = ps.executeQuery()) {
                 while (rs.next()) {
                     list.add(new Indicator(
                             rs.getString("code"),
                             rs.getString("name"),
                             rs.getString("unit"),
                             rs.getString("category")));
                 }
                 return List.copyOf(list);
             } catch (SQLException ex) {
                 throw new DataAccessException("Błąd odczytu tabeli indicator.", ex);
             }
         }

         @Override
         public List<Observation> findAllObservations() {
             String sql = """
                     SELECT id, observed_year, region_code, indicator_code, val, included
                     FROM observation
                     ORDER BY observed_year, region_code, indicator_code
                     """;
             List<Observation> list = new ArrayList<>();
             try (Connection conn = database.open();
                  PreparedStatement ps = conn.prepareStatement(sql);
                  ResultSet rs = ps.executeQuery()) {
                 while (rs.next()) {
                     BigDecimal val = new BigDecimal(rs.getString("val")).setScale(2, RoundingMode.HALF_UP);
                     list.add(new Observation(
                             rs.getLong("id"),
                             rs.getInt("observed_year"),
                             rs.getString("region_code"),
                             rs.getString("indicator_code"),
                             val,
                             rs.getInt("included") == 1));
                 }
                 return List.copyOf(list);
             } catch (SQLException ex) {
                 throw new DataAccessException("Błąd odczytu tabeli observation.", ex);
             }
         }

         @Override
         public Observation save(Observation obs) {
             throw new UnsupportedOperationException("Do uzupełnienia w kroku 2.");
         }

         @Override
         public void delete(long id) {
             throw new UnsupportedOperationException("Do uzupełnienia w kroku 3.");
         }

         @Override
         public void replaceDataset(List<Region> regions, List<Indicator> indicators, List<Observation> observations) {
             throw new UnsupportedOperationException("Do uzupełnienia w Zadaniu 3.4.");
         }
     }
     ```

     </figure>

   - **Plik:** `DatabaseCheck.java` → na końcu metody `main()` **dopisać**:
     `JdbcObservationRepository repository = new JdbcObservationRepository(db);`
     oraz `System.out.println("Odczytano regionów: " + repository.findAllRegions().size() + ", pierwszy: " + repository.findAllRegions().getFirst());`.
   - **Sprawdzenie:** uruchomić `DatabaseCheck.main()` — konsola wypisuje `Odczytano regionów: 5, pierwszy: PL21 — Małopolskie`.

2. **Dodawanie i aktualizacja obserwacji w `save(Observation)` (`INSERT` oraz `UPDATE`)**
   - **Plik:** `JdbcObservationRepository.java` → **zastąpić** tymczasową metodę `save(Observation obs)` pełną implementacją:

     <figure class="code-example" markdown="1">
     <figcaption>Metoda save(Observation) zastępowana w JdbcObservationRepository.java</figcaption>

     ```java
     @Override
     public Observation save(Observation obs) {
         Objects.requireNonNull(obs, "Obserwacja nie może być pusta.");
         BigDecimal scaledVal = obs.value().setScale(2, RoundingMode.HALF_UP);

         if (obs.id() == null) {
             String insertSql = """
                     INSERT INTO observation(region_code, indicator_code, observed_year, val, included)
                     VALUES (?, ?, ?, ?, ?)
                     """;
             try (Connection conn = database.open();
                  PreparedStatement ps = conn.prepareStatement(insertSql)) {
                 ps.setString(1, obs.regionCode());
                 ps.setString(2, obs.indicatorCode());
                 ps.setInt(3, obs.year());
                 ps.setBigDecimal(4, scaledVal);
                 ps.setInt(5, obs.included() ? 1 : 0);
                 ps.executeUpdate();

                 try (Statement keyStmt = conn.createStatement();
                      ResultSet keys = keyStmt.executeQuery("SELECT last_insert_rowid()")) {
                     if (keys.next()) {
                         long newId = keys.getLong(1);
                         return new Observation(newId, obs.year(), obs.regionCode(),
                                 obs.indicatorCode(), scaledVal, obs.included());
                     }
                 }
                 throw new DataAccessException("Nie udało się odczytać wygenerowanego klucza id.", null);
             } catch (SQLException ex) {
                 throw new DataAccessException("Błąd zapisu nowej obserwacji w bazie SQLite.", ex);
             }
         } else {
             String updateSql = """
                     UPDATE observation
                     SET region_code = ?, indicator_code = ?, observed_year = ?, val = ?, included = ?
                     WHERE id = ?
                     """;
             try (Connection conn = database.open();
                  PreparedStatement ps = conn.prepareStatement(updateSql)) {
                 ps.setString(1, obs.regionCode());
                 ps.setString(2, obs.indicatorCode());
                 ps.setInt(3, obs.year());
                 ps.setBigDecimal(4, scaledVal);
                 ps.setInt(5, obs.included() ? 1 : 0);
                 ps.setLong(6, obs.id());
                 int updated = ps.executeUpdate();
                 if (updated != 1) {
                     throw new IllegalArgumentException("Nie znaleziono obserwacji.");
                 }
                 return new Observation(obs.id(), obs.year(), obs.regionCode(),
                         obs.indicatorCode(), scaledVal, obs.included());
             } catch (SQLException ex) {
                 throw new DataAccessException("Błąd aktualizacji obserwacji o id=" + obs.id() + ".", ex);
             }
         }
     }
     ```

     </figure>

3. **Usuwanie rekordu w `delete(long id)` i pełny test CRUD w `DatabaseCheck`**
   - **Plik:** `JdbcObservationRepository.java` → **zastąpić** tymczasową metodę `delete(long id)` poniższą implementacją:

     <figure class="code-example" markdown="1">
     <figcaption>Metoda delete(long id) zastępowana w JdbcObservationRepository.java</figcaption>

     ```java
     @Override
     public void delete(long id) {
         String sql = "DELETE FROM observation WHERE id = ?";
         try (Connection conn = database.open();
              PreparedStatement ps = conn.prepareStatement(sql)) {
             ps.setLong(1, id);
             int removed = ps.executeUpdate();
             if (removed != 1) {
                 throw new IllegalArgumentException("Nie znaleziono obserwacji.");
             }
         } catch (SQLException ex) {
             throw new DataAccessException("Błąd usuwania obserwacji o id=" + id + ".", ex);
         }
     }
     ```

     </figure>

   - **Plik:** `DatabaseCheck.java` → na końcu metody `main()` **dopisać** test dodania, aktualizacji, odczytu i usunięcia rekordu `2025 / PL82 / UNEMP_RATE` przez `ObservationService` (importy `java.math.BigDecimal`, `pl.uczelnia.ekopanel.model.Observation`, `pl.uczelnia.ekopanel.service.ObservationService`):

     <figure class="code-example" markdown="1">
     <figcaption>Test operacji CRUD dopisywany w DatabaseCheck.main()</figcaption>

     ```java
     try (Connection conn = db.open(); Statement stmt = conn.createStatement()) {
         stmt.executeUpdate("DELETE FROM observation");
     }
     ObservationService service = new ObservationService(repository);

     Observation created = service.save(new Observation(
             null, 2025, "PL82", "UNEMP_RATE", new BigDecimal("5.80"), true));
     System.out.println("Dodano: " + created);

     Observation updated = service.save(new Observation(
             created.id(), 2025, "PL82", "UNEMP_RATE", new BigDecimal("5.60"), true));
     Observation reloaded = service.findAllObservations().getFirst();
     System.out.println("Po aktualizacji: " + reloaded);

     service.delete(updated.id());
     System.out.println("Po usunięciu liczba obserwacji: " + service.findAllObservations().size());
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `DatabaseCheck.main()` — konsola wypisuje kolejno:
     - `Dodano: Observation[id=..., year=2025, regionCode=PL82, indicatorCode=UNEMP_RATE, value=5.80, included=true]` (z niepustym `id`),
     - `Po aktualizacji: Observation[id=..., year=2025, regionCode=PL82, indicatorCode=UNEMP_RATE, value=5.60, included=true]`,
     - `Po usunięciu liczba obserwacji: 0`.

**Wynik:** repozytorium JDBC realizuje operacje odczytu, wstawiania, aktualizacji i usuwania na trzech tabelach SQLite z zachowaniem skali `BigDecimal`.

## Zadanie 3.4. Atomowy import pakietu 3 plików CSV w transakcji i test `rollback()`

🎬 **[Otwórz animowaną miniinstrukcję: Transakcja atomowa i rollback w JDBC](poradnik.html#tx)**

<details markdown="1">
<summary><strong>Właściwości ACID, wspólne połączenie Connection, operacje wsadowe Batch oraz wycofanie zmian po DELETE</strong></summary>

Domyślnie połączenie JDBC działa w trybie `autoCommit = true`, w którym każde pojedyncze wywołanie `executeUpdate()` jest natychmiast trwale zatwierdzane na dysku. Przy imporcie pakietu 3 plików CSV takie zachowanie jest niebezpieczne: gdyby aplikacja najpierw zatwierdziła `DELETE FROM observation`, a chwilę później napotkała błędny 76. wiersz podczas `INSERT`, baza pozostałaby częściowo nadpisana lub pusta.

Wyłączenie automatycznego zatwierdzania przez `conn.setAutoCommit(false)` grupuje wszystkie operacje wykonane na **tym samym obiekcie `Connection`** w jedną niepodzielną transakcję **ACID**:

```mermaid
sequenceDiagram
    participant R as JdbcObservationRepository
    participant C as Jedno Connection (SQLite)
    R->>C: setAutoCommit(false)
    R->>C: UPSERT region (addBatch + executeBatch)
    R->>C: UPSERT indicator (addBatch + executeBatch)
    R->>C: DELETE FROM observation
    R->>C: INSERT observation (addBatch + executeBatch)
    alt Wszystkie wiersze spełniają FK, UNIQUE i CHECK
        R->>C: commit()
    else Błąd w którymkolwiek wierszu wsadu
        R->>C: rollback() — odzyskuje też usunięte obserwacje!
    end
```

- **Aktualizacja słowników bez łamania kluczy obcych (`UPSERT`):** Zamiast kasować tabele słownikowe `region` i `indicator`, stosuje się `INSERT INTO ... ON CONFLICT(code) DO UPDATE SET name = excluded.name, ...` (gdzie pseudotabela `excluded` w SQLite zawiera wartości z bieżącego polecenia `INSERT`).
- **Grupowanie wsadowe (`addBatch()` / `executeBatch()`):** Zamiast wysyłać 75 oddzielnych wywołań pojedynczo, parametry kolejnych rekordów dodaje się do bufora instrukcji przez `ps.addBatch()` i wykonuje łącznie przez `ps.executeBatch()`.
- **Dlaczego próbę `rollback()` wywołujemy bezpośrednio na `repository.replaceDataset(...)`?** Metoda `ObservationService.replaceDataset(...)` odrzuca niepoprawne rekordy jeszcze w pamięci Javy przed otwarciem transakcji SQL. Wywołanie bezpośrednio `repository.replaceDataset(...)` z drugim rekordem naruszającym klucz obcy (`PL99`) pozwala udowodnić, że silnik SQLite po wykonaniu prawdziwego `DELETE FROM observation` i wstawieniu pierwszego rekordu rzeczywiście wycofuje całą transakcję na dysku i przywraca wszystkie 75 wcześniej usuniętych wierszy.

</details>

1. **Implementacja transakcyjnej metody `replaceDataset(...)` i import 75 obserwacji GUS**
   - **Plik:** `JdbcObservationRepository.java` → **zastąpić** tymczasową metodę `replaceDataset(...)` pełną implementacją transakcyjną:

     <figure class="code-example" markdown="1">
     <figcaption>Metoda replaceDataset(...) zastępowana w JdbcObservationRepository.java</figcaption>

     ```java
     @Override
     public void replaceDataset(List<Region> regions, List<Indicator> indicators, List<Observation> observations) {
         String upsertRegion = """
                 INSERT INTO region(code, name, macroregion) VALUES (?, ?, ?)
                 ON CONFLICT(code) DO UPDATE SET
                     name = excluded.name,
                     macroregion = excluded.macroregion
                 """;
         String upsertIndicator = """
                 INSERT INTO indicator(code, name, unit, category) VALUES (?, ?, ?, ?)
                 ON CONFLICT(code) DO UPDATE SET
                     name = excluded.name,
                     unit = excluded.unit,
                     category = excluded.category
                 """;
         String insertObs = """
                 INSERT INTO observation(region_code, indicator_code, observed_year, val, included)
                 VALUES (?, ?, ?, ?, ?)
                 """;

         try (Connection conn = database.open()) {
             conn.setAutoCommit(false);
             try {
                 try (PreparedStatement psReg = conn.prepareStatement(upsertRegion)) {
                     for (Region r : regions) {
                         psReg.setString(1, r.code());
                         psReg.setString(2, r.name());
                         psReg.setString(3, r.macroregion());
                         psReg.addBatch();
                     }
                     psReg.executeBatch();
                 }

                 try (PreparedStatement psInd = conn.prepareStatement(upsertIndicator)) {
                     for (Indicator ind : indicators) {
                         psInd.setString(1, ind.code());
                         psInd.setString(2, ind.name());
                         psInd.setString(3, ind.unit());
                         psInd.setString(4, ind.category());
                         psInd.addBatch();
                     }
                     psInd.executeBatch();
                 }

                 try (Statement delStmt = conn.createStatement()) {
                     delStmt.executeUpdate("DELETE FROM observation");
                 }

                 try (PreparedStatement psObs = conn.prepareStatement(insertObs)) {
                     for (Observation obs : observations) {
                         psObs.setString(1, obs.regionCode());
                         psObs.setString(2, obs.indicatorCode());
                         psObs.setInt(3, obs.year());
                         psObs.setBigDecimal(4, obs.value().setScale(2, RoundingMode.HALF_UP));
                         psObs.setInt(5, obs.included() ? 1 : 0);
                         psObs.addBatch();
                     }
                     psObs.executeBatch();
                 }

                 conn.commit();
             } catch (Exception ex) {
                 try {
                     conn.rollback();
                 } catch (SQLException rollbackEx) {
                     ex.addSuppressed(rollbackEx);
                 }
                 if (ex instanceof DataAccessException dae) {
                     throw dae;
                 }
                 throw new DataAccessException("Wycofano transakcję importu pakietu GUS BDL.", ex);
             }
         } catch (SQLException ex) {
             throw new DataAccessException("Błąd otwarcia połączenia podczas importu pakietu.", ex);
         }
     }
     ```

     </figure>

   - **Plik:** `DatabaseCheck.java` → na końcu metody `main()` **dopisać** wczytanie pakietu 3 plików z katalogu `data/` przez `GusCsvPackageReader` i zapisanie ich w bazie (importy `java.nio.file.Path`, `java.util.HashMap`, `java.util.List`, `java.util.Map`, `pl.uczelnia.ekopanel.io.GusCsvPackageReader`, `pl.uczelnia.ekopanel.model.Indicator`, `pl.uczelnia.ekopanel.model.Region`, `pl.uczelnia.ekopanel.repository.DataAccessException`):

     <figure class="code-example" markdown="1">
     <figcaption>Import pakietu 75 obserwacji GUS dopisywany w DatabaseCheck.main()</figcaption>

     ```java
     GusCsvPackageReader reader = new GusCsvPackageReader();
     List<Region> regions = reader.readRegions(Path.of("data/regions.csv"));
     List<Indicator> indicators = reader.readIndicators(Path.of("data/indicators.csv"));
     Map<String, Region> regMap = new HashMap<>();
     regions.forEach(r -> regMap.put(r.code(), r));
     Map<String, Indicator> indMap = new HashMap<>();
     indicators.forEach(i -> indMap.put(i.code(), i));
     List<Observation> observations = reader.readObservations(
             Path.of("data/observations.csv"), regMap, indMap);

     service.replaceDataset(regions, indicators, observations);
     List<Observation> before = repository.findAllObservations();
     System.out.println("Zaimportowano obserwacji: " + before.size());
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `DatabaseCheck.main()` — konsola wypisuje `Zaimportowano obserwacji: 75`.

2. **Próba rzeczywistego wycofania transakcji (`rollback()`) po błędzie w drugim rekordzie wsadu**
   - **Plik:** `DatabaseCheck.java` → bezpośrednio pod linią `System.out.println("Zaimportowano obserwacji: " + before.size());` **dopisać** próbę nadpisania bazy dwuelementowym wsadem, w którym drugi rekord wskazuje nieistniejący kod regionu `PL99`:

     <figure class="code-example" markdown="1">
     <figcaption>Próba rollback() dopisywana w DatabaseCheck.main()</figcaption>

     ```java
     List<Observation> invalidBatch = List.of(
             new Observation(null, 2025, "PL82", "UNEMP_RATE", new BigDecimal("5.80"), true),
             new Observation(null, 2025, "PL99", "UNEMP_RATE", new BigDecimal("6.20"), true)
     );
     try {
         repository.replaceDataset(regions, indicators, invalidBatch);
         throw new IllegalStateException("Oczekiwano wyjątku DataAccessException dla PL99!");
     } catch (DataAccessException ex) {
         System.out.println("Przechwycono oczekiwany błąd wsadu (rollback): " + ex.getCause().getMessage());
     }
     List<Observation> after = repository.findAllObservations();
     System.out.println("Spójność po rollback() — before.equals(after): "
             + before.equals(after) + " (rekordów: " + after.size() + ")");
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `DatabaseCheck.main()` — konsola wypisuje:
     - `Przechwycono oczekiwany błąd wsadu (rollback): [SQLITE_CONSTRAINT_FOREIGNKEY] A foreign key constraint failed (FOREIGN KEY constraint failed)`
     - `Spójność po rollback() — before.equals(after): true (rekordów: 75)`.

**Wynik:** `before.equals(after)` zwraca `true` — po błędzie klucza obcego lub `CHECK` w trakcie wsadu baza wycofuje również wcześniejszy `DELETE FROM observation` i zachowuje wszystkie 75 obserwacji z oryginalnymi identyfikatorami.

## Zadanie 3.5. Zapytania analityczne `JOIN` łączące wszystkie 3 tabele

<details markdown="1">
<summary><strong>Złączenie 3 tabel (CROSS JOIN + LEFT JOIN), warunek included = 1 w klauzuli ON oraz obsługa SQL NULL przez wasNull()</strong></summary>

Okno szczegółów województwa (`RegionDetailsController`) potrzebuje dla wskazanego kodu regionu (np. `PL82`) zestawienia wszystkich **3 wskaźników GUS** ze słownika `indicator` wraz z liczbą lat oraz średnią, minimum i maksimum obliczonymi po uwzględnionych obserwacjach (`included = 1`), przy jednoczesnym spełnieniu dwóch warunków brzegowych:
1. Jeśli podany kod regionu nie istnieje w tabeli `region` (np. `PL99`), zapytanie ma zwrócić **pustą listę** (`0` wierszy).
2. Jeśli region istnieje (`PL82`), ale wszystkie obserwacje danego wskaźnika mają odznaczoną flagę analizy (`included = 0`), wiersz tego wskaźnika **nadal musi pojawić się w tabeli podsumowania** z liczbą lat `0` oraz miarami równymi `null` (wyświetlanymi w GUI jako `"—"`).

Oba wymagania spełnia jednoczesne zestawienie wiersza regionu ze słownikiem wskaźników (`FROM region r CROSS JOIN indicator i WHERE r.code = ?`) połączone lewostronnie z tabelą obserwacji (`LEFT JOIN observation o ON ...`):
- **Dlaczego `AND o.included = 1` musi znaleźć się w klauzuli `ON`, a nie w `WHERE`?** Umieszczenie warunku `o.included = 1` w `WHERE` odfiltrowałoby wiersze, dla których lewostronne złączenie dało `o.id IS NULL`, zamieniając w praktyce `LEFT JOIN` w zwykły `INNER JOIN` i ukrywając wyłączony wskaźnik. Wpisanie `AND o.included = 1` bezpośrednio do warunku `ON` złączenia `LEFT JOIN` zachowuje wiersz słownikowy wskaźnika i wypełnia kolumny `o.*` wartością `NULL`.
- **Dlaczego sprawdzamy `rs.wasNull()` po `rs.getDouble(...)`?** Metoda `ResultSet.getDouble(column)` dla wartości SQL `NULL` zwraca w Javie prymitywne `0.0`! Gdyby nie wywołano tuż po niej `rs.wasNull()`, brak danych zostałby błędnie zaprezentowany jako średnia `0,00 %` zamiast `null` (`"—"`).

</details>

1. **Rekord `RegionIndicatorSummary`, rozszerzenie `ObservationRepository` i implementacja SQL `JOIN` w `JdbcObservationRepository`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/model/RegionIndicatorSummary.java` — utworzyć rekord DTO przechowujący wynik zapytania analitycznego `JOIN` (po jednym wierszu na wskaźnik GUS w wybranym województwie):

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/model/RegionIndicatorSummary.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.model;

     import java.math.BigDecimal;

     public record RegionIndicatorSummary(
             String regionCode, String regionName,
             String indicatorCode, String indicatorName, String unit,
             long count, BigDecimal mean, BigDecimal min, BigDecimal max) {}
     ```

     </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/repository/ObservationRepository.java` → wewnątrz interfejsu (pod `replaceDataset(...)`) **dopisać** metodę `findSummariesByRegion(String regionCode)` z domyślną implementacją `default` (dzięki słowu `default` pozostawiona w projekcie klasa `MemoryObservationRepository` z Lab 1–2 nadal kompiluje się bez zmian, natomiast `JdbcObservationRepository` nadpisuje tę metodę zapytaniem SQL; wymagane importy: `java.util.ArrayList`, `java.util.Comparator`, `pl.uczelnia.ekopanel.model.RegionIndicatorSummary`, `pl.uczelnia.ekopanel.service.StatisticsService`):

     <figure class="code-example" markdown="1">
     <figcaption>Metoda dopisywana w interfejsie ObservationRepository.java</figcaption>

     ```java
     default List<RegionIndicatorSummary> findSummariesByRegion(String regionCode) {
         Region region = findAllRegions().stream()
                 .filter(r -> r.code().equals(regionCode))
                 .findFirst()
                 .orElse(null);
         if (region == null) {
             return List.of();
         }
         StatisticsService statsService = new StatisticsService();
         List<Observation> allObs = findAllObservations();
         List<RegionIndicatorSummary> result = new ArrayList<>();
         for (Indicator ind : findAllIndicators().stream().sorted(Comparator.comparing(Indicator::code)).toList()) {
             List<Observation> rows = allObs.stream()
                     .filter(o -> region.code().equals(o.regionCode()) && ind.code().equals(o.indicatorCode()))
                     .toList();
             Statistics st = statsService.calculate(rows);
             result.add(new RegionIndicatorSummary(
                     region.code(), region.name(), ind.code(), ind.name(), ind.unit(),
                     st.count(), st.mean(), st.min(), st.max()));
         }
         return List.copyOf(result);
     }
     ```

     </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/service/ObservationService.java` → pod metodą `findAllObservations()` **dopisać** delegację:
     `public List<RegionIndicatorSummary> findSummariesByRegion(String regionCode) { return repo.findSummariesByRegion(regionCode); }`.
   - **Plik:** `JdbcObservationRepository.java` → **dopisać** import `pl.uczelnia.ekopanel.model.RegionIndicatorSummary`, a na końcu klasy **dopisać** metodę `findSummariesByRegion(String regionCode)` oraz pomocniczą `readNullableDecimal(...)`:

     <figure class="code-example" markdown="1">
     <figcaption>Zapytanie SQL JOIN po 3 tabelach dopisywane w JdbcObservationRepository.java</figcaption>

     ```java
     @Override
     public List<RegionIndicatorSummary> findSummariesByRegion(String regionCode) {
         String sql = """
                 SELECT r.code AS region_code,
                        r.name AS region_name,
                        i.code AS indicator_code,
                        i.name AS indicator_name,
                        i.unit AS unit,
                        COUNT(o.id) AS cnt,
                        AVG(o.val) AS avg_val,
                        MIN(o.val) AS min_val,
                        MAX(o.val) AS max_val
                 FROM region r
                 CROSS JOIN indicator i
                 LEFT JOIN observation o
                        ON o.region_code = r.code
                       AND o.indicator_code = i.code
                       AND o.included = 1
                 WHERE r.code = ?
                 GROUP BY r.code, r.name, i.code, i.name, i.unit
                 ORDER BY i.code
                 """;
         List<RegionIndicatorSummary> list = new ArrayList<>();
         try (Connection conn = database.open();
              PreparedStatement ps = conn.prepareStatement(sql)) {
             ps.setString(1, regionCode);
             try (ResultSet rs = ps.executeQuery()) {
                 while (rs.next()) {
                     long count = rs.getLong("cnt");
                     BigDecimal mean = readNullableDecimal(rs, "avg_val");
                     BigDecimal min = readNullableDecimal(rs, "min_val");
                     BigDecimal max = readNullableDecimal(rs, "max_val");
                     list.add(new RegionIndicatorSummary(
                             rs.getString("region_code"),
                             rs.getString("region_name"),
                             rs.getString("indicator_code"),
                             rs.getString("indicator_name"),
                             rs.getString("unit"),
                             count, mean, min, max));
                 }
             }
             return List.copyOf(list);
         } catch (SQLException ex) {
             throw new DataAccessException("Błąd zapytania analitycznego JOIN dla regionu " + regionCode + ".", ex);
         }
     }

     private static BigDecimal readNullableDecimal(ResultSet rs, String column) throws SQLException {
         double raw = rs.getDouble(column);
         if (rs.wasNull()) {
             return null;
         }
         return BigDecimal.valueOf(raw).setScale(2, RoundingMode.HALF_UP);
     }
     ```

     </figure>

2. **Testy weryfikacyjne złączenia 3 tabel, warunków brzegowych i klucza obcego `ON DELETE RESTRICT`**
   - **Plik:** `DatabaseCheck.java` → na końcu metody `main()` **dopisać** cztery próby weryfikacyjne (import `pl.uczelnia.ekopanel.model.RegionIndicatorSummary`):

     <figure class="code-example" markdown="1">
     <figcaption>Próby analityczne JOIN i ON DELETE RESTRICT dopisywane w DatabaseCheck.main()</figcaption>

     ```java
     List<RegionIndicatorSummary> pl82 = service.findSummariesByRegion("PL82");
     System.out.println("Podsumowanie SQL JOIN dla PL82:");
     for (RegionIndicatorSummary s : pl82) {
         System.out.println("  " + s.indicatorCode() + " (" + s.unit() + "): n=" + s.count()
                 + ", mean=" + s.mean() + ", min=" + s.min() + ", max=" + s.max());
     }

     System.out.println("Dla nieistniejącego regionu PL99 liczba wierszy: "
             + service.findSummariesByRegion("PL99").size());
     System.out.println("Próba SQL Injection (%' OR 1=1 --) liczba wierszy: "
             + service.findSummariesByRegion("%' OR 1=1 --").size());

     List<Observation> pl82Unemp = repository.findAllObservations().stream()
             .filter(o -> "PL82".equals(o.regionCode()) && "UNEMP_RATE".equals(o.indicatorCode()))
             .toList();
     for (Observation o : pl82Unemp) {
         repository.save(new Observation(o.id(), o.year(), o.regionCode(),
                 o.indicatorCode(), o.value(), false));
     }
     RegionIndicatorSummary disabledSummary = service.findSummariesByRegion("PL82").stream()
             .filter(s -> "UNEMP_RATE".equals(s.indicatorCode()))
             .findFirst().orElseThrow();
     System.out.println("Po wyłączeniu UNEMP_RATE (LEFT JOIN): n=" + disabledSummary.count()
             + ", mean=" + disabledSummary.mean() + ", min=" + disabledSummary.min()
             + ", max=" + disabledSummary.max());
     for (Observation o : pl82Unemp) {
         repository.save(new Observation(o.id(), o.year(), o.regionCode(),
                 o.indicatorCode(), o.value(), true));
     }

     try (Connection conn = db.open(); Statement stmt = conn.createStatement()) {
         stmt.executeUpdate("DELETE FROM region WHERE code = 'PL82'");
         throw new IllegalStateException("Oczekiwano blokady ON DELETE RESTRICT!");
     } catch (SQLException ex) {
         System.out.println("Ochrona ON DELETE RESTRICT zadziałała: " + ex.getMessage());
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `DatabaseCheck.main()` i potwierdzić w konsoli wszystkie cztery wyniki:
     1. Złączenie 3 tabel dla `PL82`:
        - `AVG_WAGE (PLN): n=5, mean=5616.00, min=4520.00, max=6980.00`
        - `INV_PER_CAPITA (PLN): n=5, mean=6460.00, min=5400.00, max=7650.00`
        - `UNEMP_RATE (%): n=5, mean=7.54, min=6.10, max=9.10`
     2. Dla nieistniejącego regionu `PL99`: `liczba wierszy: 0` (bez wyjątku SQL).
     3. Po tymczasowym wyłączeniu `included = false` dla `PL82 / UNEMP_RATE`: `n=0, mean=null, min=null, max=null` (po czym wszystkie 5 rekordów wraca do `included = true`).
     4. Próba `DELETE FROM region WHERE code = 'PL82'` kończy się oczekiwaną blokadą klucza obcego (`FOREIGN KEY constraint failed`).

**Wynik:** pojedyncze parametryzowane zapytanie SQL `JOIN` po trzech tabelach wyznacza kompletne zestawienie przekrojowe dla okna szczegółów regionu.

## Zadanie 3.6. Integracja repozytorium JDBC z oknem JavaFX poza wątkiem GUI

<details markdown="1">
<summary><strong>Jednowątkowy ExecutorService dla SQLite, właściwość BooleanProperty busy i zamknięcie puli w FxApp.stop()</strong></summary>

Po zamianie `MemoryObservationRepository` na `JdbcObservationRepository` każde wywołanie `service.save(...)`, `service.delete(...)`, `service.replaceDataset(...)` oraz `service.findSummariesByRegion(...)` wykonuje fizyczne operacje wejścia-wyjścia na pliku `./data/ekopanel_gus.db`:

```mermaid
flowchart LR
    UI["JavaFX Application Thread (MainController + FXML)"] -->|"runDb(opis, dbWork, onSuccess)"| EX["ExecutorService (1 wątek ekopanel-db)"]
    EX -->|"call() w tle"| SV["ObservationService"]
    SV --> RP["JdbcObservationRepository"]
    RP --> DB[("SQLite: data/ekopanel_gus.db")]
    EX -->|"setOnSucceeded / setOnFailed"| UI
```

- **Dlaczego `Executors.newSingleThreadExecutor(...)` jest najlepszym wyborem dla SQLite?**
  1. Wątek **JavaFX Application Thread** odświeża widok i animuje kontrolkę `ProgressIndicator` — przeniesienie zapytań SQL do wątku roboczego zapobiega zamrażaniu okna.
  2. Plikowa baza **SQLite** dopuszcza w danej chwili tylko jedną transakcję zapisującą. Jednowątkowa kolejka wykonawcza `dbExecutor` serializuje wszystkie operacje bazodanowe w kolejności zgłoszeń (FIFO), eliminując wyścigi wątków.
- **Reaktywna blokada interfejsu (`BooleanProperty busy`):** Powiązanie `loadingOverlay.visibleProperty().bind(busy)`, `loadingOverlay.managedProperty().bind(busy)`, `dataSplit.disableProperty().bind(busy)`, `menuBar.disableProperty().bind(busy)` oraz kontrolek górnego paska filtrów (`filterIndicatorCombo`, `filterRegionCombo`, `detailsButton`) w jednym miejscu w `initialize()` automatycznie pokazuje nakładkę w `StackPane` i chroni formularz, tabelę, filtry oraz menu przed podwójnym kliknięciem podczas każdej operacji `runDb(...)`.
- **Zamykanie puli wątków:** W metodzie cyklu życia `FxApp.stop()` wywołuje się `controller.shutdown()` (`dbExecutor.shutdown()` oraz `awaitTermination(...)`), aby bieżący zapis dokończył pracę przed zamknięciem procesu JVM.

</details>

Integrację repozytorium JDBC z oknami JavaFX należy przeprowadzić w czterech krótkich krokach, uruchamiając aplikację już po pierwszym odczycie słowników z bazy.

1. **Podmiana repozytorium w `FxApp`, kolejka `dbExecutor` i pierwszy odczyt słowników na starcie (`setService`)**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/fx/MainController.java` → dodać na górze importy `java.util.concurrent.Callable`, `java.util.concurrent.ExecutorService`, `java.util.concurrent.Executors`, `java.util.concurrent.TimeUnit`, `java.util.function.Consumer` oraz `pl.uczelnia.ekopanel.model.RegionIndicatorSummary`, a następnie wykonać trzy zmiany przygotowujące asynchroniczny odczyt z SQLite:
     - na poziomie pól klasy **dopisać** wykonawcę `dbExecutor`, właściwość `busy`, rekord `DbSnapshot` oraz metody `shutdown()`, `runDb(...)`, `loadSnapshot()`, `applySnapshot(...)` i `applyDictionaries(...)`, natomiast dotychczasową metodę `reloadDictionaries()` skrócić do wywołania `applyDictionaries(service.findAllRegions(), service.findAllIndicators())`:

       <figure class="code-example" markdown="1">
       <figcaption>Kolejka dbExecutor, metoda runDb(...) i obsługa słowników w MainController.java</figcaption>

       ```java
       private final ExecutorService dbExecutor = Executors.newSingleThreadExecutor(r -> {
           Thread t = new Thread(r, "ekopanel-db");
           t.setDaemon(true);
           return t;
       });
       private final BooleanProperty busy = new SimpleBooleanProperty(false);

       private record DbSnapshot(List<Region> regions, List<Indicator> indicators, List<Observation> observations) {}

       public void shutdown() {
           dbExecutor.shutdown();
           try {
               dbExecutor.awaitTermination(5, TimeUnit.SECONDS);
           } catch (InterruptedException ex) {
               Thread.currentThread().interrupt();
           }
       }

       private <T> void runDb(String busyText, Callable<T> dbWork, Consumer<T> onSuccess) {
           Task<T> task = new Task<>() {
               @Override
               protected T call() throws Exception {
                   return dbWork.call();
               }
           };
           task.setOnRunning(e -> {
               busy.set(true);
               statusLabel.setText(busyText);
           });
           task.setOnSucceeded(e -> {
               busy.set(false);
               onSuccess.accept(task.getValue());
           });
           task.setOnFailed(e -> {
               busy.set(false);
               Throwable ex = task.getException();
               showError(ex != null ? ex.getMessage() : "Błąd operacji bazodanowej.");
               table.refresh();
           });
           dbExecutor.submit(task);
       }

       private DbSnapshot loadSnapshot() {
           return new DbSnapshot(
                   service.findAllRegions(),
                   service.findAllIndicators(),
                   service.findAllObservations());
       }

       private void applySnapshot(DbSnapshot snap, boolean refreshCombos, String statusText) {
           if (refreshCombos || regionsByCode.isEmpty()) {
               applyDictionaries(snap.regions(), snap.indicators());
           }
           masterRows.setAll(snap.observations());
           updateFilter();
           statusLabel.setText(statusText);
       }

       private void reloadDictionaries() {
           applyDictionaries(service.findAllRegions(), service.findAllIndicators());
       }

       private void applyDictionaries(List<Region> regions, List<Indicator> indicators) {
           regionsByCode.clear();
           regions.forEach(r -> regionsByCode.put(r.code(), r));
           indicatorsByCode.clear();
           indicators.forEach(i -> indicatorsByCode.put(i.code(), i));

           regionCombo.getItems().setAll(regions);
           regions.stream().filter(r -> "PL82".equals(r.code())).findFirst()
                   .ifPresentOrElse(regionCombo::setValue, () -> regionCombo.getSelectionModel().selectFirst());

           indicatorCombo.getItems().setAll(indicators);
           indicators.stream().filter(i -> "UNEMP_RATE".equals(i.code())).findFirst()
                   .ifPresentOrElse(indicatorCombo::setValue, () -> indicatorCombo.getSelectionModel().selectFirst());

           List<Indicator> filterOptions = new ArrayList<>();
           filterOptions.add(null);
           filterOptions.addAll(indicators);
           filterIndicatorCombo.getItems().setAll(filterOptions);
           filterIndicatorCombo.setButtonCell(new ListCell<>() {
               @Override protected void updateItem(Indicator item, boolean empty) {
                   super.updateItem(item, empty);
                   setText(empty ? null : (item == null ? "Wszystkie wskaźniki"
                           : item.code() + " — " + item.name() + " (" + item.unit() + ")"));
               }
           });
           filterIndicatorCombo.setCellFactory(cb -> new ListCell<>() {
               @Override protected void updateItem(Indicator item, boolean empty) {
                   super.updateItem(item, empty);
                   setText(empty ? null : (item == null ? "Wszystkie wskaźniki"
                           : item.code() + " — " + item.name() + " (" + item.unit() + ")"));
               }
           });
           indicators.stream().filter(i -> "UNEMP_RATE".equals(i.code())).findFirst()
                   .ifPresent(filterIndicatorCombo::setValue);

           filterRegionCombo.getItems().setAll(new Region("ALL", "Wszystkie województwa (" + regions.size() + ")", ""));
           filterRegionCombo.getItems().addAll(regions);
           filterRegionCombo.getSelectionModel().selectFirst();

           chartIndicatorCombo.getItems().setAll(indicators);
           chartIndicatorCombo.setValue(filterIndicatorCombo.getValue());
       }
       ```

       </figure>

     - na początku metody `initialize()` (pod inicjalizacją 4 kart `MetricCard`) **dopisać** wiązania właściwości `busy`, a metodę `setService(ObservationService service)` **zastąpić** wersją wczytującą słowniki i obserwacje z SQLite w tle:

       <figure class="code-example" markdown="1">
       <figcaption>Wiązanie busy oraz asynchroniczna metoda setService(...) w MainController.java</figcaption>

       ```java
       // 1. Dopisać na początku initialize() (pod inicjalizacją 4 kart MetricCard):
       loadingOverlay.visibleProperty().bind(busy);
       loadingOverlay.managedProperty().bind(busy);
       dataSplit.disableProperty().bind(busy);
       menuBar.disableProperty().bind(busy);
       filterIndicatorCombo.disableProperty().bind(busy);
       filterRegionCombo.disableProperty().bind(busy);
       detailsButton.disableProperty().bind(busy);

       // 2. Zastąpić metodę setService(ObservationService service):
       public void setService(ObservationService service) {
           this.service = service;
           runDb("Wczytywanie danych z bazy SQLite…", this::loadSnapshot, snap ->
                   applySnapshot(snap, true, "Połączono z SQLite. Rekordów w bazie: "
                           + snap.observations().size() + "."));
       }
       ```

       </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/fx/FxApp.java` → **zastąpić** zawartość pliku wersją inicjalizującą `Database` (`./data/ekopanel_gus.db`), przekazującą `JdbcObservationRepository` oraz zamykającą wykonawcę w `stop()`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/fx/FxApp.java (pełna zawartość)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.fx;

     import javafx.application.Application;
     import javafx.fxml.FXMLLoader;
     import javafx.scene.Parent;
     import javafx.scene.Scene;
     import javafx.stage.Stage;
     import pl.uczelnia.ekopanel.jdbc.Database;
     import pl.uczelnia.ekopanel.jdbc.JdbcObservationRepository;
     import pl.uczelnia.ekopanel.service.ObservationService;

     public class FxApp extends Application {
         private MainController controller;

         @Override
         public void start(Stage stage) throws Exception {
             Database database = new Database();
             database.initialize();

             FXMLLoader loader = new FXMLLoader(getClass().getResource("/fxml/main-view.fxml"));
             Parent root = loader.load();

             ObservationService service = new ObservationService(new JdbcObservationRepository(database));
             controller = loader.getController();
             controller.setService(service);

             Scene scene = new Scene(root, 1240, 720);
             stage.setTitle("EkoPanel GUS BDL — etap 3 (SQLite / JDBC)");
             stage.setMinWidth(480);
             stage.setMinHeight(360);
             stage.setScene(scene);

             ThemeManager themeManager = new ThemeManager();
             themeManager.registerScene(scene);
             controller.setThemeManager(themeManager);

             stage.show();
         }

         @Override
         public void stop() {
             if (controller != null) {
                 controller.shutdown();
             }
         }

         public static void main(String[] args) {
             launch(args);
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić **Maven → `ekopanel-jdbc` → Plugins → javafx → `javafx:run`**. Otwiera się okno aplikacji w układzie z Lab 2. Aplikacja tworzy świeży plik `./data/ekopanel_gus.db` (niezależny od używanej wcześniej bazy testowej `ekopanel_test.db`), ładuje ze skryptu `schema.sql` 5 województw (`ALL — Wszystkie województwa (5)` + 5 regionów) i 3 wskaźniki (`UNEMP_RATE — Stopa bezrobocia rejestrowanego (%)`), a na pasku statusu wyświetla `Połączono z SQLite. Rekordów w bazie: 0.`. Zamknąć okno (`Ctrl+Q`).

2. **Zapis, edycja komórek i usuwanie obserwacji w SQLite oraz próba trwałości pojedynczego rekordu**
   - **Plik:** `MainController.java` → w metodzie `initialize()` **zastąpić** obsługę `checkBox.setOnAction(...)` (w `includedCol`) oraz `valueCol.setOnEditCommit(...)`, a niżej **zastąpić** metody `onSave()` i `onDelete()` wersjami zapisującymi zmiany w tle przez `runDb(...)`:

     <figure class="code-example" markdown="1">
     <figcaption>Asynchroniczny zapis, edycja w miejscu i usuwanie w MainController.java</figcaption>

     ```java
     // 1. W includedCol.setCellFactory(...) wewnątrz initialize() zastąpić checkBox.setOnAction(...):
     checkBox.setOnAction(e -> {
         if (getIndex() < 0 || getIndex() >= getTableView().getItems().size()) return;
         Observation old = getTableView().getItems().get(getIndex());
         boolean newState = checkBox.isSelected();
         runDb("Aktualizacja weryfikacji…", () -> {
             service.save(new Observation(old.id(), old.year(), old.regionCode(),
                     old.indicatorCode(), old.value(), newState));
             return loadSnapshot();
         }, snap -> applySnapshot(snap, false, "Zaktualizowano weryfikację w bazie."));
     });

     // 2. W initialize() zastąpić valueCol.setOnEditCommit(...):
     valueCol.setOnEditCommit(event -> {
         Observation old = event.getRowValue();
         BigDecimal newVal = event.getNewValue();
         runDb("Zapisywanie zmienionej wartości…", () -> {
             service.save(new Observation(old.id(), old.year(), old.regionCode(),
                     old.indicatorCode(), newVal, old.included()));
             return loadSnapshot();
         }, snap -> applySnapshot(snap, false, "Zaktualizowano wartość w bazie SQLite."));
     });

     // 3. Zastąpić metody onSave() oraz onDelete():
     @FXML
     private void onSave() {
         try {
             int year;
             try {
                 year = Integer.parseInt(yearField.getText().strip());
             } catch (NumberFormatException ex) {
                 throw new IllegalArgumentException("Rok musi być liczbą całkowitą.");
             }
             Region region = regionCombo.getValue();
             Indicator indicator = indicatorCombo.getValue();
             if (region == null || indicator == null) {
                 throw new IllegalArgumentException("Należy wybrać województwo oraz wskaźnik GUS.");
             }
             BigDecimal value = Numbers.parseDecimal(valueField.getText());
             Long idToSave = editedId;
             boolean inc = includedBox.isSelected();

             runDb("Zapisywanie obserwacji w SQLite…", () -> {
                 service.save(new Observation(idToSave, year, region.code(), indicator.code(), value, inc));
                 return loadSnapshot();
             }, snap -> {
                 editedId = null;
                 saveButton.setText("Dodaj rekord");
                 table.getSelectionModel().clearSelection();
                 applySnapshot(snap, false, "Zapisano obserwację w bazie SQLite.");
             });
         } catch (IllegalArgumentException ex) {
             showError(ex.getMessage());
         }
     }

     @FXML
     private void onDelete() {
         Observation selected = table.getSelectionModel().getSelectedItem();
         if (selected == null) return;

         Alert confirm = new Alert(Alert.AlertType.CONFIRMATION,
                 "Usunąć obserwację " + selected.year() + " / "
                         + selected.regionCode() + " / " + selected.indicatorCode() + "?");
         confirm.initOwner(root.getScene().getWindow());
         confirm.setTitle("Potwierdzenie usunięcia");
         confirm.setHeaderText(null);
         if (themeManager != null) themeManager.styleDialog(confirm);
         if (confirm.showAndWait().orElse(ButtonType.CANCEL) == ButtonType.OK) {
             long idToDelete = selected.id();
             runDb("Usuwanie obserwacji z SQLite…", () -> {
                 service.delete(idToDelete);
                 return loadSnapshot();
             }, snap -> {
                 onNew();
                 applySnapshot(snap, false, "Usunięto obserwację z bazy SQLite.");
             });
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `javafx:run` i sprawdzić trwałość pojedynczego rekordu:
     1. Nacisnąć `Ctrl+N` (`2025 / PL82 / UNEMP_RATE / 5,80`) i kliknąć `Dodaj rekord` (`Ctrl+S`) — w `Tabela obserwacji (1)` pojawia się wiersz `PL82 | Podkarpackie | UNEMP_RATE | 2025 | 5,80`, a pasek statusu pokazuje `Zapisano obserwację w bazie SQLite.`.
     2. Zamknąć aplikację (`Ctrl+Q`) i ponownie uruchomić `javafx:run` — wiersz `2025` z wartością `5,80` wczytuje się automatycznie z pliku `./data/ekopanel_gus.db` (`Połączono z SQLite. Rekordów w bazie: 1.`).
     3. Kliknąć dwukrotnie komórkę `Wartość` (`5,80`), wpisać `5,60` i nacisnąć `Enter` (`Zaktualizowano wartość w bazie SQLite.`), a następnie zaznaczyć wiersz i kliknąć `Usuń zaznaczony` (`OK`). Zamknąć okno (`Ctrl+Q`).

3. **Jawny import pakietu CSV do bazy aplikacji (`onImport`) i zasilenie kart w `RegionDetailsController` wynikiem SQL `JOIN`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/fx/RegionDetailsController.java` → usunąć niepotrzebne już pole `private final StatisticsService statisticsService = ...;` (oraz import `StatisticsService`), a dotychczasową metodę `setRegionData(Region region, List<Indicator> indicators, List<Observation> regionObservations)` **zastąpić** wersją przyjmującą bezpośrednio wynik zapytania SQL `JOIN` (`List<RegionIndicatorSummary> summaries` — tabela roczna `2020–2024` pozostaje bez zmian, natomiast 3 górne karty `MetricCard` prezentują średnią, minimum i maksimum obliczone po stronie bazy SQLite):

     <figure class="code-example" markdown="1">
     <figcaption>Metoda setRegionData(...) zastępowana w RegionDetailsController.java</figcaption>

     ```java
     public void setRegionData(Region region, List<Observation> regionObservations,
                               List<RegionIndicatorSummary> summaries) {
         headerLabel.setText("Przekrój makroekonomiczny województwa: " + region.name()
                 + " (kod NUTS: " + region.code() + ")");
         byYear.clear();
         for (Observation row : regionObservations) {
             if (row.included()) {
                 byYear.computeIfAbsent(row.year(), year -> new HashMap<>()).put(row.indicatorCode(), row.value());
             }
         }
         summaryTable.getItems().setAll(byYear.keySet());
         var years = summaryTable.getItems();
         periodLabel.setText(years.isEmpty() ? "Brak zatwierdzonych obserwacji"
                 : "Modalne okno szczegółów · wartości zagregowane SQL JOIN za lata " + years.getFirst()
                 + "–" + years.getLast() + " w arytmetyce BigDecimal");

         for (RegionIndicatorSummary s : summaries) {
             MetricCard card = switch (s.indicatorCode()) {
                 case "UNEMP_RATE" -> unempCard;
                 case "AVG_WAGE" -> wageCard;
                 case "INV_PER_CAPITA" -> invCard;
                 default -> null;
             };
             if (card == null) continue;
             String unit = " " + s.unit();
             if (s.count() == 0 || s.mean() == null) {
                 card.setMetric("—", "Brak danych (n = 0)");
             } else {
                 card.setMetric(nf.format(s.mean()) + unit,
                         "Min: " + nf.format(s.min()) + unit + " · Max: " + nf.format(s.max()) + unit
                                 + " · n = " + s.count());
             }
         }
     }
     ```

     </figure>

     *(Dotychczasową metodę należy **zastąpić**, a nie przeciążać — po wymazaniu typów generycznych obie sygnatury miałyby w Javie identyczną postać `(Region, List, List)`).*

   - **Plik:** `MainController.java` → usunąć nieużywany rekord `LoadedBatch` z Lab 2, a metody `onShowRegionDetails()` oraz `onImport()` **zastąpić** wersjami działającymi na wątku `dbExecutor` (wraz z rekordem pomocniczym `RegionDialogData` i metodą `openRegionDialog(...)`):

     <figure class="code-example" markdown="1">
     <figcaption>Okno szczegółów SQL JOIN oraz transakcyjny import CSV w MainController.java</figcaption>

     ```java
     private record RegionDialogData(List<Observation> regionObservations, List<RegionIndicatorSummary> summaries) {}

     @FXML
     private void onShowRegionDetails() {
         Observation selectedRow = table.getSelectionModel().getSelectedItem();
         Region region = selectedRow != null
                 ? regionsByCode.get(selectedRow.regionCode())
                 : (filterRegionCombo.getValue() != null && !"ALL".equals(filterRegionCombo.getValue().code())
                         ? filterRegionCombo.getValue() : regionCombo.getValue());
         if (region == null) {
             showError("Brak wybranego województwa.");
             return;
         }
         List<Observation> regionObs = masterRows.stream()
                 .filter(o -> region.code().equals(o.regionCode()))
                 .toList();

         runDb("Wykonywanie zapytania SQL JOIN dla " + region.code() + "…", () ->
                 new RegionDialogData(regionObs, service.findSummariesByRegion(region.code())),
                 data -> openRegionDialog(region, data));
     }

     private void openRegionDialog(Region region, RegionDialogData data) {
         try {
             FXMLLoader loader = new FXMLLoader(getClass().getResource("/fxml/region-details.fxml"));
             Parent dialogRoot = loader.load();
             RegionDetailsController controller = loader.getController();
             controller.setRegionData(region, data.regionObservations(), data.summaries());

             Stage dialog = new Stage();
             dialog.setTitle("Szczegóły regionu: " + region.name() + " (" + region.code() + ") — SQL JOIN");
             dialog.initOwner(root.getScene().getWindow());
             dialog.initModality(Modality.WINDOW_MODAL);
             Scene dialogScene = new Scene(dialogRoot, 940, 470);
             if (themeManager != null) {
                 themeManager.registerScene(dialogScene);
                 dialog.setOnHidden(ev -> themeManager.unregisterScene(dialogScene));
             } else {
                 dialogScene.getStylesheets().setAll(root.getScene().getStylesheets());
             }
             dialog.setScene(dialogScene);
             statusLabel.setText("Załadowano podsumowanie SQL JOIN dla " + region.code() + ".");
             dialog.showAndWait();
         } catch (IOException ex) {
             showError("Nie udało się otworzyć okna szczegółów: " + ex.getMessage());
         }
     }

     @FXML
     private void onImport() {
         FileChooser chooser = new FileChooser();
         chooser.setTitle("Wybierz plik obserwacji GUS BDL (CSV)");
         chooser.getExtensionFilters().add(new FileChooser.ExtensionFilter("Pliki CSV", "*.csv"));
         Path dataDir = Path.of("data");
         if (Files.isDirectory(dataDir)) {
             chooser.setInitialDirectory(dataDir.toFile());
         }
         File selectedFile = chooser.showOpenDialog(root.getScene().getWindow());
         if (selectedFile == null) {
             return;
         }
         Path obsPath = selectedFile.toPath();

         runDb("Import pakietu GUS w transakcji SQLite…", () -> {
             GusCsvPackageReader reader = new GusCsvPackageReader();
             Path parent = obsPath.getParent();
             List<Region> regs = (parent != null && Files.exists(parent.resolve("regions.csv")))
                     ? reader.readRegions(parent.resolve("regions.csv"))
                     : service.findAllRegions();
             List<Indicator> inds = (parent != null && Files.exists(parent.resolve("indicators.csv")))
                     ? reader.readIndicators(parent.resolve("indicators.csv"))
                     : service.findAllIndicators();

             Map<String, Region> regMap = new HashMap<>();
             regs.forEach(r -> regMap.put(r.code(), r));
             Map<String, Indicator> indMap = new HashMap<>();
             inds.forEach(i -> indMap.put(i.code(), i));

             List<Observation> obs = reader.readObservations(obsPath, regMap, indMap);
             service.replaceDataset(regs, inds, obs);
             return loadSnapshot();
         }, snap -> {
             onNew();
             yearField.setText("2024");
             valueField.setText("6,10");
             applySnapshot(snap, true, "Zatwierdzono transakcję: " + snap.observations().size()
                     + " obserwacji (" + snap.regions().size() + " regionów, "
                     + snap.indicators().size() + " wskaźniki).");
         });
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `javafx:run`, zasilić bazę produkcyjną aplikacji z pliku CSV i potwierdzić jej trwałość po restarcie:
     1. Wybrać `Plik → Importuj pakiet GUS CSV…` (`Ctrl+O`) i wskazać `data/observations.csv` — pasek statusu pokazuje `Zatwierdzono transakcję: 75 obserwacji (5 regionów, 3 wskaźniki).`, zakładka pokazuje `Tabela obserwacji (25)`, a cztery karty prezentują `25`, `4,73 % / 4,30 %`, `2,70 % – 9,10 %` oraz `s = 1,66 % · d = 1,23 %`.
     2. Zamknąć aplikację (`Ctrl+Q`) i ponownie uruchomić `javafx:run` **bez ponownego importowania pliku CSV** — aplikacja automatycznie wczytuje z `./data/ekopanel_gus.db` komplet **75 obserwacji** (`Połączono z SQLite. Rekordów w bazie: 75.`).
     3. Kliknąć `Szczegóły regionu (Ctrl+D)…` dla `PL82` — 3 karty prezentują wartości z zapytania SQL `JOIN`: **`7,54 %`** (`Min: 6,10 % · Max: 9,10 % · n = 5`), **`5 616,00 PLN`** oraz **`6 460,00 PLN`**, a tabela roczna prezentuje lata `2020–2024`. Zamknąć dialog (`Esc`).

4. **Próba błędnego importu, [macierzy jakości GUI](../../jakosc-gui.html) oraz raport w `docs/lab3.md`**
   - W otwartym oknie wykonać dwie próby końcowe:
     1. **Ochrona bazy przy błędnym pliku CSV:** nacisnąć `Ctrl+O` i wybrać `data/observations-brak-klucza.csv` — wyświetla się okno błędu dla nieznanego kodu `PL99` (wiersz 77), a w bazie `./data/ekopanel_gus.db` pozostaje nienaruszone **75 obserwacji**.
     2. **Kontrola [macierzy jakości GUI](../../jakosc-gui.html) (100%, 150%, 200%, `Widok → Motyw → Systemowy/Jasny/Ciemny`, szerokość `700 px` i `1240 px`):** potwierdzić, że integracja z SQLite zachowała wygląd z Lab 2, adaptacyjny `SplitPane`, blokadę `dataSplit`, filtrów i `menuBar` podczas zapytań oraz ostrość i kontrast w obu motywach.
   - Utworzyć dokumentację w pliku `docs/lab3.md` według poniższego szablonu:

     <figure class="code-example" markdown="1">
     <figcaption>Szablon raportu docs/lab3.md z przykładowo wypełnionym pierwszym wierszem</figcaption>

     ```markdown
     # Lab 3 — Raport relacyjnej bazy 3 tabel SQLite, transakcji JDBC i jakości GUI

     - **Środowisko:** JDK 27 GA, JavaFX 27, SQLite JDBC 3.46.1.0, system Windows 11
     - **Pliki baz:** `./data/ekopanel_gus.db` (aplikacja GUI) oraz `./data/ekopanel_test.db` (`DatabaseCheck`), `PRAGMA foreign_keys = 1`

     ## 1. Schemat ERD trzech tabel GUS BDL
     (wkleić diagram `erDiagram` dla `region`, `indicator`, `observation` oraz krótki opis kluczy obcych `ON DELETE RESTRICT` i unikalności `UNIQUE(region_code, indicator_code, observed_year)`)

     ## 2. Wyniki prób transakcyjnych i integralnościowych (`DatabaseCheck` oraz GUI)

     | Próba testowa | Dane wejściowe | Wynik w aplikacji / konsoli |
     |---|---|---|
     | Idempotentny start `initialize()` (2×) | `db/schema.sql` (`ekopanel_test.db`) | OK — `region = 5`, `indicator = 3`, brak duplikatów słowników |
     | Wsad błędny (`rollback()`) | 2 rekordy: `PL82` + nieistniejący `PL99` | ... |
     | Zapytanie `JOIN` po 3 tabelach (`PL82`) | 75 obserwacji w bazie | ... |
     | Próba SQL Injection (`PreparedStatement`) | `findSummariesByRegion("%' OR 1=1 --")` | ... |
     | `LEFT JOIN` przy wyłączonym wskaźniku | `PL82 / UNEMP_RATE` z `included = 0` | ... |
     | Ochrona `ON DELETE RESTRICT` | `DELETE FROM region WHERE code = 'PL82'` | ... |
     | Trwałość w `ekopanel_gus.db` po restarcie | Import `data/observations.csv` (`Ctrl+O`), zamknięcie i restart `javafx:run` | ... |

     ## 3. Macierz 12 prób GUI (skale 100%, 150%, 200%, motywy Jasny/Ciemny, okna 700 px i 1240 px)

     | Skala | Jasny, wąskie (700 px) | Jasny, szerokie (1240 px) | Ciemny, wąskie (700 px) | Ciemny, szerokie (1240 px) |
     |---|---|---|---|---|
     | 100% | OK — układ pionowy, nakładka `loadingOverlay` wyśrodkowana, kwoty czytelne | OK — układ poziomy, dialog SQL JOIN dla PL82 czytelny | OK — ciemny motyw w oknie głównym, dialogu szczegółów i Alert | OK — pełna tabela 75 rekordów z SQLite i wykres 5 województw |
     | 150% | ... | ... | ... | ... |
     | 200% | ... | ... | ... | ... |
     ```

     </figure>

## Sprawdzenie końcowe przed oddaniem

Przed spakowaniem projektu należy przejść pełny scenariusz weryfikacyjny:

1. W panelu **Maven → `ekopanel-jdbc` → Lifecycle** uruchomić `clean`, a następnie `compile` (`BUILD SUCCESS`).
2. Uruchomić `DatabaseCheck.main()` (działający na osobnej bazie testowej `./data/ekopanel_test.db`) i potwierdzić w konsoli komplet wyników: `PRAGMA foreign_keys = 1`, `region = 5, indicator = 3`, pełny cykl CRUD, `before.equals(after): true` po wycofaniu transakcji `rollback()`, wyniki złączenia `JOIN` dla `PL82`, `0` wierszy dla `PL99` i `%' OR 1=1 --`, wynik `n=0, mean=null` dla wyłączonego `UNEMP_RATE` oraz blokadę `ON DELETE RESTRICT`.
3. Uruchomić aplikację przez **Maven → Plugins → javafx → `javafx:run`**, zaimportować plik `data/observations.csv` (`Ctrl+O`), zamknąć okno (`Ctrl+Q`) i ponownie uruchomić `javafx:run` — potwierdzić automatyczne wczytanie **75 obserwacji** z pliku `./data/ekopanel_gus.db` bez ponownego importu oraz brak ostrzeżeń dostępu natywnego w konsoli.
4. Zaimportować błędny plik `data/observations-brak-klucza.csv` (`Ctrl+O`) — wyświetla się okno błędu dla wiersza 77, a w bazie `./data/ekopanel_gus.db` pozostaje nienaruszone **75 obserwacji** (również po uruchomieniu `DatabaseCheck.main()`, który operuje na oddzielnym pliku `ekopanel_test.db`).
5. Nacisnąć `Ctrl+N`, dodać obserwację `2025 / PL82 / UNEMP_RATE / 5,80`, zmienić jej wartość w miejscu w tabeli na `5,60`, zamknąć aplikację (`Ctrl+Q`) i ponownie uruchomić `javafx:run` — potwierdzić, że rekord `2025` z wartością `5,60` został trwale odczytany z bazy, po czym go usunąć.
6. Otworzyć okno `Szczegóły regionu (Ctrl+D)…` dla `PL82` i potwierdzić średnie z zapytania SQL `JOIN` na trzech kartach (`7,54 %`, `5 616,00 PLN`, `6 460,00 PLN`) oraz tabelę roczną `2020–2024` zarówno w motywie jasnym, jak i ciemnym.

**Do oddania:** projekt `ekopanel-jdbc`, plik `src/main/resources/db/schema.sql` z 3 tabelami, plik bazy `data/ekopanel_gus.db` z 75 obserwacjami, raport `docs/lab3.md` z diagramem ERD, wynikami `rollback()` i macierzą GUI oraz zrzuty ekranu.
