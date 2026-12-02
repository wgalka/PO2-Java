---
layout: default
title: "Lab 4 — polecenia: mapowanie 3 encji GUS BDL w Hibernate ORM"
---

# Lab 4. Zastąpienie repozytorium JDBC przez Hibernate ORM (3 encje GUS BDL)


[Etap 3: JDBC](../../lab3/v2/README.html) · [Wyjaśnienia Hibernate (v1)](../v1/README.html) · [Interaktywny poradnik animowany](poradnik.html) · [Punkt startowy Lab 4 (ZIP)](projekt-startowy.zip) · [Etap 5: JSP i Servlet API](../../lab5/v2/README.html)

Należy wykonywać zadania w podanej kolejności. Wszystkie zadania są wymagane. W tym laboratorium trzy relacyjne tabele GUS BDL (`region`, `indicator`, `observation`) zostają odwzorowane na trzy powiązane klasy encji **Jakarta Persistence 3.2 / Hibernate ORM 7.4** (`RegionEntity`, `IndicatorEntity`, `ObservationEntity`) utrwalane w lokalnej bazie **H2**, a warstwa `HibernateObservationRepository` zastępuje repozytorium JDBC pod tym samym interfejsem domenowym.

**Trzy główne efekty nauki w tym laboratorium:**
1. **Mapowanie obiektowo-relacyjne i walidacja schematu (`hbm2ddl.auto=validate`):** odwzorowanie trzech tabel i ich relacji (`@ManyToOne` / `@OneToMany`) na encje JPA z blokowaniem optymistycznym (`@Version`) oraz oddzielenie mutowalnych encji bazodanowych od niezmiennych rekordów DTO (`Region`, `Indicator`, `Observation`).
2. **Cykl życia encji i optymalizacja zapytań HQL:** praktyczne zbadanie stanów `Transient`, `Managed` (*dirty checking*), `Detached` i `Removed`, pomiar problemu `N+1` zapytań za pomocą statystyk `SessionFactory`, eliminacja `N+1` i wyjątku `LazyInitializationException` przez `JOIN FETCH` oraz projekcja konstruktorowa `select new RegionIndicatorSummary(...)`.
3. **Integracja fabryki sesji `SessionFactory` z aplikacją JavaFX 27:** inicjalizacja silnika Hibernate w zadaniu startowym poza wątkiem GUI oraz uporządkowane zamykanie wykonawcy wątków i fabryki sesji w metodzie `FxApp.stop()`.

**Środowisko pracy:** **IntelliJ IDEA 2026.3** (stabilne wydanie GA, bez wersji EAP), **JDK 27 GA** (poziom języka 27 bez *preview*), **JavaFX 27**, **Hibernate ORM 7.4.13.Final**, **Jakarta Persistence API 3.2.0**, **H2 2.2.224** oraz Maven — szczegóły w [konfiguracji środowiska](../../srodowisko.html).

<figure class="image-example" markdown="1">
  <img src="assets/ekopanel-orm-dto.png" alt="Widok projekcji DTO (RegionIndicatorSummary) oraz miar statystycznych BigDecimal w Hibernate ORM">
  <figcaption>Zestawienie regionalnych wskaźników GUS BDL zasilane projekcją konstruktorową DTO w języku HQL oraz relacjami pobieranymi przez JOIN FETCH.</figcaption>
</figure>

<details markdown="1">
<summary><strong>Czym mapowanie obiektowo-relacyjne (JPA / Hibernate ORM) różni się od czystego JDBC?</strong></summary>

W Lab 3 każda metoda `JdbcObservationRepository` wymagała ręcznego pisania zapytań SQL, ustawiania parametrów pozycyjnych `?` i kopiowania kolumn z `ResultSet` do obiektów Javy. **Mapowanie obiektowo-relacyjne (*Object-Relational Mapping*, ORM)** przenosi tę pracę na deklaratywne adnotacje standardu **Jakarta Persistence (JPA)** realizowane przez silnik **Hibernate ORM**:

| Zagadnienie | Warstwa JDBC (Lab 3) | Jakarta Persistence / Hibernate 7.4 (Lab 4) |
|---|---|---|
| Reprezentacja wiersza tabeli | Bezpośrednie mapowanie kolumn `ResultSet` na rekord | Klasa oznaczona `@Entity` zarządzana w kontekście sesji `Session` |
| Powiązania między tabelami | Ręczne porównywanie kodów `region_code` i `indicator_code` | Obiektowe referencje `@ManyToOne` oraz kolekcje `@OneToMany` |
| Aktualizacja rekordu | Jawne ułożenie i wywołanie `UPDATE observation SET ... WHERE id=?` | Modyfikacja pola zarządzanej encji (*dirty checking*) + automatyczna kontrola wersji `@Version` |
| Język zapytań | Dialekt SQL konkretnej bazy danych (nazwy tabel i kolumn) | Obiektowy język **HQL / JPQL** operujący na nazwach klas encji i ich pól |
| Zarządzanie połączeniami | Krótkotrwały obiekt `java.sql.Connection` | Jedna ciężka fabryka `SessionFactory` na aplikację → lekkie sesje `Session` na pojedynczą operację |

Ponieważ kontroler `MainController` komunikuje się wyłącznie z interfejsem `ObservationRepository` i operuje na rekordach DTO (`Region`, `Indicator`, `Observation`, `RegionIndicatorSummary`), wymiana całej technologii bazodanowej z JDBC/SQLite na Hibernate/H2 nie wymaga **ani jednej zmiany** w plikach FXML ani w kontrolerach okien!

</details>

## Zadanie 4.1. Przygotowanie projektu ORM i schematu H2 dla 3 tabel

📚 [Dokumentacja Hibernate ORM 7.4](https://docs.hibernate.org/orm/7.4/introduction/html_single/) · [Jakarta Persistence 3.2 API](https://jakarta.ee/specifications/persistence/3.2/apidocs/)

<details markdown="1">
<summary><strong>Baza plikowa H2, znaczenie hbm2ddl.auto=validate oraz kolumna version w tabeli observation</strong></summary>

- **Adres bazy H2 (`jdbc:h2:./data/ekopanel_orm`):** Podobnie jak SQLite, silnik **H2** może działać w trybie wbudowanym (*embedded*) bez zewnętrznego serwera. Wskazany adres tworzy w katalogu projektu plik `./data/ekopanel_orm.mv.db` — rozszerzenia `.mv.db` **nie dopisuje się** w adresie URL.
- **Dlaczego ustawia się `hibernate.hbm2ddl.auto=validate` zamiast `update` lub `create-drop`?** Automatyczne generowanie tabel przez ORM (`update`) nie odtwarza wszystkich precyzyjnych więzów dziedzinowych (np. `CHECK(unit IN ('%', 'PLN'))` ani `CHECK(observed_year BETWEEN 1990 AND 2035)`). W trybie `validate` schemat tworzy jawny skrypt `schema-h2.sql`, a Hibernate podczas budowania `SessionFactory` porównuje każdą tabelę, kolumnę i typ SQL z adnotacjami klas `@Entity` — w razie jakiejkolwiek rozbieżności natychmiast przerywa start czytelnym wyjątkiem `SchemaManagementException`.
- **Kolumna `version BIGINT NOT NULL DEFAULT 0`:** Nowa kolumna w tabeli `observation` współpracuje z adnotacją `@Version` w encji i realizuje **blokowanie optymistyczne** (*optimistic locking*) — przy każdym `UPDATE` Hibernate sprawdza `WHERE id = ? AND version = ?` oraz zwiększa numer wersji o `1`, chroniąc rekord przed cichym nadpisaniem przez równoległą transakcję.

</details>

Przygotowanie projektu i schematu bazy H2 należy wykonać w czterech krokach.

1. **Kopiowanie projektu z Lab 3 (lub pobranie gotowego punktu startowego)**
   - W Eksploratorze plików utworzyć folder `PO2-EkoPanel/ekopanel-orm` i skopiować do niego z własnego projektu `ekopanel-jdbc` plik `pom.xml` oraz katalogi `src` i `data` (**pominąć** foldery `target`, `.idea` oraz plik bazy `data/ekopanel_gus.db` z poprzedniego laboratorium). Utworzyć pusty podkatalog `PO2-EkoPanel/ekopanel-orm/docs`.
   - **Dla osób, którym projekt z Lab 3 nie uruchamia się lub ma braki:** pobrać gotowe archiwum [projekt-startowy.zip](projekt-startowy.zip) (zawierające kompletny projekt po Lab 3 z asynchronicznym kontrolerem JavaFX 27, modelem DTO, serwisem, widokami FXML, arkuszami CSS i plikami CSV w `data/`), rozpakować jego zawartość bezpośrednio do `PO2-EkoPanel/ekopanel-orm` i otworzyć `pom.xml` poniżej.
   - Otworzyć w IntelliJ IDEA plik `PO2-EkoPanel/ekopanel-orm/pom.xml` jako osobny projekt (**File → Open… → wskazać `ekopanel-orm/pom.xml` → Open as Project**).

2. **Dodanie zależności Hibernate ORM 7.4, Jakarta Persistence 3.2 i bazy H2 w `pom.xml`**
   - **Plik:** `ekopanel-orm/pom.xml` → znacznik `<artifactId>`: **zastąpić** wartość `ekopanel-jdbc` wartością `ekopanel-orm` (zachowując `<maven.compiler.release>27</maven.compiler.release>` oraz konfigurację `javafx-maven-plugin`).
   - **Plik:** `ekopanel-orm/pom.xml` → wewnątrz istniejącej sekcji `<dependencies>` (przed `</dependencies>`): **dopisać** trzy zależności:

     <figure class="code-example" markdown="1">
     <figcaption>ekopanel-orm/pom.xml — zależności dopisywane wewnątrz istniejącego &lt;dependencies&gt;</figcaption>

     ```xml
     <dependency>
         <groupId>org.hibernate.orm</groupId>
         <artifactId>hibernate-core</artifactId>
         <version>7.4.13.Final</version>
     </dependency>
     <dependency>
         <groupId>jakarta.persistence</groupId>
         <artifactId>jakarta.persistence-api</artifactId>
         <version>3.2.0</version>
     </dependency>
     <dependency>
         <groupId>com.h2database</groupId>
         <artifactId>h2</artifactId>
         <version>2.2.224</version>
     </dependency>
     ```

     </figure>

   - **Sprawdzenie:** kliknąć **Reload All Maven Projects** w prawym panelu **Maven**, a następnie uruchomić **`ekopanel-orm` → Lifecycle → `compile`** — w konsoli musi pojawić się **`BUILD SUCCESS`**, a w **External Libraries** pakiety `hibernate-core:7.4.13.Final`, `jakarta.persistence-api:3.2.0` oraz `h2:2.2.224`.

3. **Utworzenie pakietów `orm` i `orm.entity`, konfiguracji `hibernate.properties` oraz skryptu `schema-h2.sql`**
   - W `src/main/java/pl/uczelnia/ekopanel` utworzyć pakiet `orm` oraz podpakiet `orm.entity`:

     <figure class="code-example" markdown="1">
     <figcaption>Docelowe drzewo katalogów projektu PO2-EkoPanel/ekopanel-orm</figcaption>

     ```text
     PO2-EkoPanel/ekopanel-orm/
     ├── pom.xml
     ├── data/
     │   ├── ekopanel_orm.mv.db      ← plik bazy aplikacji (tworzony przy starcie FxApp)
     │   ├── ekopanel_orm_test.mv.db ← osobna baza testowa klasy OrmCheck
     │   └── *.csv                   ← pliki pakietu GUS BDL
     ├── docs/
     └── src/main/
         ├── java/pl/uczelnia/ekopanel/
         │   ├── fx/
         │   ├── io/
         │   ├── jdbc/              ← zachowany pakiet z Lab 3
         │   ├── model/             ← rekordy DTO (Region, Indicator, Observation, ...)
         │   ├── orm/               ← HibernateBootstrap, HibernateObservationRepository, OrmCheck
         │   │   └── entity/        ← RegionEntity, IndicatorEntity, ObservationEntity
         │   ├── repository/
         │   └── service/
         └── resources/
             ├── hibernate.properties   ← konfiguracja połączenia H2, logowania SQL i statystyk
             ├── css/
             ├── db/
             │   ├── schema.sql
             │   └── schema-h2.sql      ← schemat 3 tabel H2 weryfikowany przez Hibernate
             └── fxml/
     ```

     </figure>

   - **Plik:** `src/main/resources/hibernate.properties` — utworzyć plik właściwości automatycznie wczytywany przez Hibernate:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/resources/hibernate.properties (nowy plik)</figcaption>

     ```properties
     hibernate.connection.driver_class=org.h2.Driver
     hibernate.connection.url=jdbc:h2:./data/ekopanel_orm
     hibernate.connection.username=sa
     hibernate.connection.password=
     hibernate.hbm2ddl.auto=validate
     hibernate.show_sql=true
     hibernate.format_sql=true
     hibernate.generate_statistics=true
     ```

     </figure>

   - **Plik:** `src/main/resources/db/schema-h2.sql` — utworzyć skrypt DDL trzech tabel dla silnika H2:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/resources/db/schema-h2.sql (nowy plik)</figcaption>

     ```sql
     CREATE TABLE IF NOT EXISTS region (
         code VARCHAR(4) PRIMARY KEY,
         name VARCHAR(80) NOT NULL UNIQUE,
         macroregion VARCHAR(80) NOT NULL
     );

     CREATE TABLE IF NOT EXISTS indicator (
         code VARCHAR(30) PRIMARY KEY,
         name VARCHAR(120) NOT NULL UNIQUE,
         unit VARCHAR(10) NOT NULL CHECK(unit IN ('%', 'PLN')),
         category VARCHAR(60) NOT NULL
     );

     CREATE TABLE IF NOT EXISTS observation (
         id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
         region_code VARCHAR(4) NOT NULL REFERENCES region(code) ON DELETE RESTRICT,
         indicator_code VARCHAR(30) NOT NULL REFERENCES indicator(code) ON DELETE RESTRICT,
         observed_year INTEGER NOT NULL CHECK(observed_year BETWEEN 1990 AND 2035),
         val NUMERIC(14, 2) NOT NULL,
         included BOOLEAN NOT NULL,
         version BIGINT NOT NULL DEFAULT 0,
         CONSTRAINT uq_observation UNIQUE(region_code, indicator_code, observed_year)
     );

     CREATE INDEX IF NOT EXISTS ix_observation_lookup
         ON observation(indicator_code, region_code, observed_year);
     ```

     </figure>

4. **Klasa inicjalizująca `HibernateBootstrap` i weryfikacja bazy H2 w `OrmCheck`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/orm/HibernateBootstrap.java` — utworzyć klasę wykonującą skrypt `schema-h2.sql`, zasiewającą słowniki za pomocą instrukcji `MERGE INTO ... KEY(code)` oraz przygotowującą metodę `buildSessionFactory()` (rejestracja 3 klas encji zostanie dopisana w Zadaniu 4.2):

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/orm/HibernateBootstrap.java (nowy plik — krok 1)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.orm;

     import java.io.IOException;
     import java.io.InputStream;
     import java.nio.charset.StandardCharsets;
     import java.nio.file.Files;
     import java.nio.file.Path;
     import java.sql.Connection;
     import java.sql.DriverManager;
     import java.sql.PreparedStatement;
     import java.sql.SQLException;
     import java.sql.Statement;
     import java.util.Properties;
     import org.hibernate.SessionFactory;
     import org.hibernate.cfg.Configuration;
     import pl.uczelnia.ekopanel.repository.DataAccessException;

     public final class HibernateBootstrap {
         private HibernateBootstrap() {
         }

         public static Properties loadProperties() {
             Properties props = new Properties();
             try (InputStream in = HibernateBootstrap.class.getResourceAsStream("/hibernate.properties")) {
                 if (in == null) {
                     throw new IllegalStateException("Brak pliku /hibernate.properties w src/main/resources.");
                 }
                 props.load(in);
                 return props;
             } catch (IOException ex) {
                 throw new IllegalStateException("Nie udało się odczytać /hibernate.properties.", ex);
             }
         }

         public static void initializeSchemaAndDictionaries(Properties props) {
             try {
                 Files.createDirectories(Path.of("data"));
             } catch (IOException ex) {
                 throw new IllegalStateException("Nie można utworzyć katalogu data/.", ex);
             }

             String script;
             try (InputStream in = HibernateBootstrap.class.getResourceAsStream("/db/schema-h2.sql")) {
                 if (in == null) {
                     throw new IllegalStateException("Brak pliku /db/schema-h2.sql w src/main/resources.");
                 }
                 script = new String(in.readAllBytes(), StandardCharsets.UTF_8);
             } catch (IOException ex) {
                 throw new IllegalStateException("Nie udało się odczytać /db/schema-h2.sql.", ex);
             }

             String url = props.getProperty("hibernate.connection.url");
             String user = props.getProperty("hibernate.connection.username", "sa");
             String pass = props.getProperty("hibernate.connection.password", "");

             try (Connection conn = DriverManager.getConnection(url, user, pass)) {
                 conn.setAutoCommit(false);
                 try (Statement stmt = conn.createStatement()) {
                     for (String part : script.split(";")) {
                         String sql = part.strip();
                         if (!sql.isEmpty()) {
                             stmt.execute(sql);
                         }
                     }
                     seedDefaults(conn);
                     conn.commit();
                 } catch (SQLException ex) {
                     conn.rollback();
                     throw ex;
                 }
             } catch (SQLException ex) {
                 throw new DataAccessException("Błąd inicjalizacji schematu H2 dla Hibernate.", ex);
             }
         }

         private static void seedDefaults(Connection conn) throws SQLException {
             String[][] regions = {
                 {"PL82", "Podkarpackie", "Wschodni"},
                 {"PL21", "Małopolskie", "Południowy"},
                 {"PL22", "Śląskie", "Południowy"},
                 {"PL91", "Mazowieckie", "Województwo mazowieckie"},
                 {"PL41", "Wielkopolskie", "Północno-zachodni"}
             };
             try (PreparedStatement ps = conn.prepareStatement(
                     "MERGE INTO region(code, name, macroregion) KEY(code) VALUES (?, ?, ?)")) {
                 for (String[] r : regions) {
                     ps.setString(1, r[0]);
                     ps.setString(2, r[1]);
                     ps.setString(3, r[2]);
                     ps.addBatch();
                 }
                 ps.executeBatch();
             }

             String[][] indicators = {
                 {"UNEMP_RATE", "Stopa bezrobocia rejestrowanego", "%", "Rynek pracy"},
                 {"AVG_WAGE", "Przeciętne miesięczne wynagrodzenie brutto", "PLN", "Wynagrodzenia"},
                 {"INV_PER_CAPITA", "Nakłady inwestycyjne na 1 mieszkańca", "PLN", "Inwestycje"}
             };
             try (PreparedStatement ps = conn.prepareStatement(
                     "MERGE INTO indicator(code, name, unit, category) KEY(code) VALUES (?, ?, ?, ?)")) {
                 for (String[] ind : indicators) {
                     ps.setString(1, ind[0]);
                     ps.setString(2, ind[1]);
                     ps.setString(3, ind[2]);
                     ps.setString(4, ind[3]);
                     ps.addBatch();
                 }
                 ps.executeBatch();
             }
         }

         public static SessionFactory buildSessionFactory() {
             return buildSessionFactory(null);
         }

         public static SessionFactory buildSessionFactory(String customJdbcUrl) {
             Properties props = loadProperties();
             if (customJdbcUrl != null && !customJdbcUrl.isBlank()) {
                 props.setProperty("hibernate.connection.url", customJdbcUrl);
             }
             initializeSchemaAndDictionaries(props);

             Configuration cfg = new Configuration();
             cfg.setProperties(props);
             // W Zadaniu 4.2 zostaną tu zarejestrowane 3 klasy encji.
             return cfg.buildSessionFactory();
         }
     }
     ```

     </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/orm/OrmCheck.java` — utworzyć klasę kontrolną operującą na **osobnej bazie testowej** `jdbc:h2:./data/ekopanel_orm_test` (dzięki czemu późniejsze czyszczenie tabeli w `OrmCheck` nie skasuje danych w bazie produkcyjnej aplikacji `./data/ekopanel_orm.mv.db`):

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/orm/OrmCheck.java (nowy plik — krok 1)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.orm;

     import org.hibernate.SessionFactory;

     public class OrmCheck {
         public static void main(String[] args) throws Exception {
             try (SessionFactory factory = HibernateBootstrap.buildSessionFactory("jdbc:h2:./data/ekopanel_orm_test")) {
                 System.out.println("1. SessionFactory zbudowane pomyślnie: " + !factory.isClosed());
             }
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `OrmCheck.main()` zieloną strzałką (upewniając się, że **Working directory** wskazuje folder `ekopanel-orm`). W konsoli pojawia się informacja `Hibernate ORM core version 7.4.13.Final`, `Database driver: H2 JDBC Driver` oraz linia `1. SessionFactory zbudowane pomyślnie: true`, a w folderze `data/` powstaje testowy plik `ekopanel_orm_test.mv.db`.

**Wynik:** klasa `HibernateBootstrap` inicjalizuje trzy tabele H2 ze słownikami GUS BDL i uruchamia fabrykę `SessionFactory`.

## Zadanie 4.2. Mapowanie 3 encji (`RegionEntity`, `IndicatorEntity`, `ObservationEntity`) i relacji

🎬 **[Otwórz animowaną miniinstrukcję: Cykl życia encji i mapowanie 3 encji GUS](poradnik.html#lifecycle)**

<details markdown="1">
<summary><strong>Dlaczego encje JPA są klasami mutowalnymi (a nie rekordami) oraz jak działają @ManyToOne i @OneToMany?</strong></summary>

- **Klasa `@Entity` vs rekord DTO (`record`):** Specyfikacja Jakarta Persistence wymaga, aby klasa encji posiadała bezargumentowy konstruktor (`protected` lub `public`), nie była klasą `final` i udostępniała modyfikowalne pola. Dzięki temu Hibernate może generować dynamiczne podklasy pośredniczące (*proxy* przez ByteBuddy) do leniwego dociągania relacji oraz wstrzykiwać wartości z bazy przez refleksję. Niezmienne rekordy z pakietu `model` (`Region`, `Indicator`, `Observation`) pozostają w projekcie w roli czystych obiektów transportowych **DTO (*Data Transfer Object*)**, tworzonych metodą `entity.toDto()` wewnątrz otwartej sesji.
- **Strona właścicielska relacji (`@ManyToOne` + `@JoinColumn`) i strona odwrotna (`@OneToMany`):**
  - Klasa `ObservationEntity` odpowiada tabeli posiadającej fizyczne kolumny kluczy obcych `region_code` oraz `indicator_code` — jest więc **stroną właścicielską** dwóch relacji `@ManyToOne(fetch = FetchType.LAZY, optional = false)`. To o jej referencjach decyduje zapis do bazy danych.
  - Klasy `RegionEntity` i `IndicatorEntity` definiują drugą, odczytową stronę relacji przez `@OneToMany(mappedBy = "region")` oraz `@OneToMany(mappedBy = "indicator")` (atrybut `mappedBy` wskazuje nazwę pola Javy w `ObservationEntity`, informując Hibernate, aby nie tworzył dodatkowej tabeli łączącej).
- **Leniwe ładowanie (`FetchType.LAZY`):** W JPA domyślny tryb pobierania dla `@ManyToOne` to `EAGER` (natychmiastowe dociąganie przy każdym zapytaniu). Jawne ustawienie `fetch = FetchType.LAZY` zapobiega zbędnym złączeniom wtedy, gdy potrzebne są wyłącznie pola samej obserwacji, a powiązane encje pobiera się świadomie przez `join fetch` w HQL.

</details>

Mapowanie i walidację trzech encji należy wykonać w trzech krokach.

1. **Encje słownikowe `RegionEntity` oraz `IndicatorEntity`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/orm/entity/RegionEntity.java` — utworzyć klasę encji odwzorowującą tabelę `region`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/orm/entity/RegionEntity.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.orm.entity;

     import jakarta.persistence.Column;
     import jakarta.persistence.Entity;
     import jakarta.persistence.Id;
     import jakarta.persistence.OneToMany;
     import jakarta.persistence.Table;
     import java.util.ArrayList;
     import java.util.List;
     import pl.uczelnia.ekopanel.model.Region;

     @Entity
     @Table(name = "region")
     public class RegionEntity {
         @Id
         @Column(length = 4)
         private String code;

         @Column(nullable = false, unique = true, length = 80)
         private String name;

         @Column(nullable = false, length = 80)
         private String macroregion;

         @OneToMany(mappedBy = "region")
         private List<ObservationEntity> observations = new ArrayList<>();

         protected RegionEntity() {
         }

         public RegionEntity(String code, String name, String macroregion) {
             this.code = code;
             this.name = name;
             this.macroregion = macroregion;
         }

         public String getCode() { return code; }
         public String getName() { return name; }
         public void setName(String name) { this.name = name; }
         public String getMacroregion() { return macroregion; }
         public void setMacroregion(String macroregion) { this.macroregion = macroregion; }
         public List<ObservationEntity> getObservations() { return observations; }

         public Region toDto() {
             return new Region(code, name, macroregion);
         }
     }
     ```

     </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/orm/entity/IndicatorEntity.java` — utworzyć klasę encji odwzorowującą tabelę `indicator`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/orm/entity/IndicatorEntity.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.orm.entity;

     import jakarta.persistence.Column;
     import jakarta.persistence.Entity;
     import jakarta.persistence.Id;
     import jakarta.persistence.OneToMany;
     import jakarta.persistence.Table;
     import java.util.ArrayList;
     import java.util.List;
     import pl.uczelnia.ekopanel.model.Indicator;

     @Entity
     @Table(name = "indicator")
     public class IndicatorEntity {
         @Id
         @Column(length = 30)
         private String code;

         @Column(nullable = false, unique = true, length = 120)
         private String name;

         @Column(nullable = false, length = 10)
         private String unit;

         @Column(nullable = false, length = 60)
         private String category;

         @OneToMany(mappedBy = "indicator")
         private List<ObservationEntity> observations = new ArrayList<>();

         protected IndicatorEntity() {
         }

         public IndicatorEntity(String code, String name, String unit, String category) {
             this.code = code;
             this.name = name;
             this.unit = unit;
             this.category = category;
         }

         public String getCode() { return code; }
         public String getName() { return name; }
         public void setName(String name) { this.name = name; }
         public String getUnit() { return unit; }
         public void setUnit(String unit) { this.unit = unit; }
         public String getCategory() { return category; }
         public void setCategory(String category) { this.category = category; }
         public List<ObservationEntity> getObservations() { return observations; }

         public Indicator toDto() {
             return new Indicator(code, name, unit, category);
         }
     }
     ```

     </figure>

2. **Encja faktów `ObservationEntity` z relacjami `@ManyToOne` i polem `@Version`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/orm/entity/ObservationEntity.java` — utworzyć klasę encji odwzorowującą tabelę `observation`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/orm/entity/ObservationEntity.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.orm.entity;

     import jakarta.persistence.Column;
     import jakarta.persistence.Entity;
     import jakarta.persistence.FetchType;
     import jakarta.persistence.GeneratedValue;
     import jakarta.persistence.GenerationType;
     import jakarta.persistence.Id;
     import jakarta.persistence.JoinColumn;
     import jakarta.persistence.ManyToOne;
     import jakarta.persistence.Table;
     import jakarta.persistence.UniqueConstraint;
     import jakarta.persistence.Version;
     import java.math.BigDecimal;
     import java.math.RoundingMode;
     import java.util.Objects;
     import pl.uczelnia.ekopanel.model.Observation;

     @Entity
     @Table(
         name = "observation",
         uniqueConstraints = @UniqueConstraint(
             name = "uq_observation",
             columnNames = {"region_code", "indicator_code", "observed_year"}
         )
     )
     public class ObservationEntity {
         @Id
         @GeneratedValue(strategy = GenerationType.IDENTITY)
         private Long id;

         @ManyToOne(fetch = FetchType.LAZY, optional = false)
         @JoinColumn(name = "region_code", nullable = false)
         private RegionEntity region;

         @ManyToOne(fetch = FetchType.LAZY, optional = false)
         @JoinColumn(name = "indicator_code", nullable = false)
         private IndicatorEntity indicator;

         @Column(name = "observed_year", nullable = false)
         private int year;

         @Column(name = "val", nullable = false, precision = 14, scale = 2)
         private BigDecimal value;

         @Column(nullable = false)
         private boolean included;

         @Version
         private long version;

         protected ObservationEntity() {
         }

         public ObservationEntity(RegionEntity region, IndicatorEntity indicator,
                                  int year, BigDecimal value, boolean included) {
             apply(region, indicator, year, value, included);
         }

         public void apply(RegionEntity region, IndicatorEntity indicator,
                           int year, BigDecimal value, boolean included) {
             this.region = Objects.requireNonNull(region);
             this.indicator = Objects.requireNonNull(indicator);
             this.year = year;
             this.value = Objects.requireNonNull(value).setScale(2, RoundingMode.HALF_UP);
             this.included = included;
         }

         public Long getId() { return id; }
         public RegionEntity getRegion() { return region; }
         public IndicatorEntity getIndicator() { return indicator; }
         public int getYear() { return year; }
         public BigDecimal getValue() { return value; }
         public void setValue(BigDecimal value) {
             this.value = Objects.requireNonNull(value).setScale(2, RoundingMode.HALF_UP);
         }
         public boolean isIncluded() { return included; }
         public void setIncluded(boolean included) { this.included = included; }
         public long getVersion() { return version; }

         public Observation toDto() {
             return new Observation(
                     id,
                     year,
                     region.getCode(),
                     indicator.getCode(),
                     value.setScale(2, RoundingMode.HALF_UP),
                     included);
         }
     }
     ```

     </figure>

3. **Rejestracja encji w `HibernateBootstrap` i próba walidacji schematu (`validate`)**
   - **Plik:** `HibernateBootstrap.java` → w metodzie `buildSessionFactory(String customJdbcUrl)` (przed `return cfg.buildSessionFactory();`) **dopisać** rejestrację trzech klas encji (oraz importy `pl.uczelnia.ekopanel.orm.entity.*`):

     <figure class="code-example" markdown="1">
     <figcaption>Rejestracja 3 encji w metodzie HibernateBootstrap.buildSessionFactory()</figcaption>

     ```java
     cfg.addAnnotatedClass(RegionEntity.class);
     cfg.addAnnotatedClass(IndicatorEntity.class);
     cfg.addAnnotatedClass(ObservationEntity.class);
     ```

     </figure>

   - **Ćwiczenie z walidacją schematu:** najpierw uruchomić `OrmCheck.main()` — `SessionFactory` buduje się bez błędów. Następnie tymczasowo zmienić w `ObservationEntity.java` nazwę kolumny z `@Column(name = "val", ...)` na `@Column(name = "wartosc", ...)` i uruchomić `OrmCheck.main()` — Hibernate przerywa start wyjątkiem `SchemaManagementException: Schema-validation: missing column [wartosc] in table [observation]`. Przywrócić nazwę `"val"` i ponownie potwierdzić pomyślny start `OrmCheck.main()`.

**Wynik:** trzy encje JPA dokładnie odwzorowują tabele bazy H2 i przechodzą automatyczną walidację schematu przy starcie.

## Zadanie 4.3. Badanie cyklu życia encji (`Transient`, `Managed`, `Detached`, `Removed`)

<details markdown="1">
<summary><strong>Cztery stany encji, proxy getReference(...) oraz automatyczne wykrywanie zmian (dirty checking)</strong></summary>

Każdy obiekt klasy `@Entity` znajduje się względem sesji Hibernate (`Session`) w jednym z czterech stanów:

```mermaid
stateDiagram-v2
    [*] --> Transient : "new ObservationEntity(...)"
    Transient --> Managed : "session.persist(entity)"
    Managed --> Detached : "session.close() / session.clear()"
    Detached --> Managed : "session.merge(entity)"
    Managed --> Removed : "session.remove(entity)"
    Removed --> [*] : "tx.commit() -> DELETE"
```

- **`session.getReference(RegionEntity.class, "PL82")` vs `session.find(...)`:** Przy tworzeniu nowej obserwacji dla znanego kodu `"PL82"` nie trzeba wykonywać zapytania `SELECT` do tabeli `region` — `getReference(...)` tworzy lekki obiekt pośredniczący (*proxy*) zawierający sam klucz główny `"PL82"` wystarczający do wypełnienia kolumny `region_code` podczas `INSERT`.
- **Automatyczne wykrywanie zmian (*dirty checking*) i `@Version`:** Obiekt pobrany przez `session.find(...)` jest w stanie `Managed` — Hibernate pamięta migawkę jego pól z chwili odczytu. Zmiana pola setterem (`managed.setValue(...)`) wewnątrz otwartej transakcji **nie wymaga** wywoływania `persist` ani `merge`: podczas `tx.commit()` Hibernate sam porównuje aktualny stan obiektu z migawką, wysyła `UPDATE observation SET ... val=?, version=? WHERE id=? AND version=?` i zwiększa `version` z `0` na `1`.
- **Stan `Detached`:** Po zamknięciu sesji (`try (Session session = ...)` kończy blok) ten sam obiekt Javy przestaje być śledzony — modyfikacja jego pól w pamięci nie wywołuje żadnych zapytań SQL.

</details>

1. **Przejścia `Transient → Managed` (`persist` i *dirty checking*) w `OrmCheck`**
   - **Plik:** `OrmCheck.java` → wewnątrz bloku `try (SessionFactory factory = ...)` w metodzie `main()` **dopisać** wyczyszczenie tabeli oraz zapis i modyfikację encji w dwóch kolejnych sesjach (importy `java.math.BigDecimal`, `org.hibernate.Session`, `org.hibernate.Transaction`, `pl.uczelnia.ekopanel.orm.entity.*`):

     <figure class="code-example" markdown="1">
     <figcaption>Zapis nowej encji i test dirty checking dopisywane w OrmCheck.main()</figcaption>

     ```java
     try (Session s = factory.openSession()) {
         Transaction tx = s.beginTransaction();
         s.createMutationQuery("delete from ObservationEntity").executeUpdate();
         tx.commit();
     }

     Long entityId;
     try (Session session = factory.openSession()) {
         Transaction tx = session.beginTransaction();
         RegionEntity regRef = session.getReference(RegionEntity.class, "PL82");
         IndicatorEntity indRef = session.getReference(IndicatorEntity.class, "UNEMP_RATE");
         ObservationEntity transientEntity = new ObservationEntity(
                 regRef, indRef, 2025, new BigDecimal("5.80"), true);
         session.persist(transientEntity);
         tx.commit();
         entityId = transientEntity.getId();
         System.out.println("Po persist(): id=" + entityId
                 + ", version=" + transientEntity.getVersion());
     }

     ObservationEntity detachedEntity;
     try (Session session = factory.openSession()) {
         Transaction tx = session.beginTransaction();
         ObservationEntity managed = session.find(ObservationEntity.class, entityId);
         managed.setValue(new BigDecimal("5.60")); // Bez wywołania persist() ani merge()!
         tx.commit();
         detachedEntity = managed;
         System.out.println("Po dirty checking: value=" + managed.getValue()
                 + ", version=" + managed.getVersion());
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `OrmCheck.main()` — w konsoli widoczne jest sformatowane polecenie `Hibernate: insert into observation ...` oraz `Po persist(): id=1, version=0`, a następnie `Hibernate: update observation set ... where id=? and version=?` oraz `Po dirty checking: value=5.60, version=1`.

2. **Przejścia `Detached` (brak synchronizacji po `close()`) oraz `Removed` (`remove`)**
   - **Plik:** `OrmCheck.java` → bezpośrednio pod drugim blokiem sesji **dopisać** modyfikację odłączonego obiektu `detachedEntity` oraz trzecią sesję weryfikującą stan bazy i usuwającą rekord:

     <figure class="code-example" markdown="1">
     <figcaption>Sprawdzenie stanu Detached oraz usunięcie encji (Removed) w OrmCheck.main()</figcaption>

     ```java
     detachedEntity.setValue(new BigDecimal("4.90")); // Sesja powyżej jest już zamknięta!

     try (Session session = factory.openSession()) {
         ObservationEntity fromDb = session.find(ObservationEntity.class, entityId);
         System.out.println("Wartość w pamięci Detached=" + detachedEntity.getValue()
                 + ", wartość w bazie H2=" + fromDb.getValue());

         Transaction tx = session.beginTransaction();
         session.remove(fromDb);
         tx.commit();
         Long remaining = session.createQuery(
                 "select count(o) from ObservationEntity o", Long.class).getSingleResult();
         System.out.println("Po remove(): pozostało rekordów = " + remaining);
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `OrmCheck.main()` — konsola wypisuje:
     - `Wartość w pamięci Detached=4.90, wartość w bazie H2=5.60` (zmiana poza sesją nie dotknęła bazy),
     - `Hibernate: delete from observation where id=? and version=?` oraz `Po remove(): pozostało rekordów = 0`.

**Wynik:** log SQL i licznik `@Version` potwierdzają działanie cyklu życia encji oraz mechanizmu *dirty checking*.

## Zadanie 4.4. Implementacja `HibernateObservationRepository` oraz problem `N+1` vs `JOIN FETCH`

🎬 **[Otwórz animowaną miniinstrukcję: Problem N+1 przy LAZY vs JOIN FETCH dla 3 encji](poradnik.html#nplus1)**

<details markdown="1">
<summary><strong>Problem N+1 zapytań, pamięć podręczna 1. poziomu (Session cache) oraz wyjątek LazyInitializationException</strong></summary>

- **Skąd bierze się problem `N+1` zapytań?** Gdy wykonamy zwykłe zapytanie `from ObservationEntity o`, Hibernate wysyła **1** zapytanie `SELECT` tylko do tabeli `observation`, a w polach `region` i `indicator` umieszcza puste obiekty *proxy* (`FetchType.LAZY`). Gdy w pętli odczytamy `o.getRegion().getName()` oraz `o.getIndicator().getUnit()`, Hibernate musi osobno dociągać brakujące wiersze słowników pojedynczymi zapytaniami `SELECT ... WHERE code=?`!
  - Dla 75 obserwacji obejmujących 5 województw i 3 wskaźniki wewnątrz jednej sesji wykonywanych jest **`1 + 5 + 3 = 9` zapytań SQL** (ponieważ pamięć podręczna pierwszego poziomu `Session` zapamiętuje już dociągnięte encje o tym samym kluczu; przy setkach różnych powiązanych rekordów liczba zapytań rośnie liniowo do setek!).
  - Dopisanie w HQL klauzul `join fetch o.region join fetch o.indicator` nakazuje pobranie obserwacji wraz z obiema encjami słownikowymi w **dokładnie `1` zapytaniu SQL `JOIN`**.
- **Skąd bierze się `LazyInitializationException`?** Jeżeli encja `ObservationEntity` została pobrana bez `join fetch`, a sesja `Session` została już zamknięta, próba wywołania `o.getRegion().getName()` np. w kontrolerze JavaFX zgłasza wyjątek `org.hibernate.LazyInitializationException: Could not initialize proxy - no Session`. Mapowanie encji na rekord DTO przez `ObservationEntity::toDto` wewnątrz otwartej sesji z `join fetch` całkowicie eliminuje to ryzyko.

</details>

Repozytorium Hibernate oraz pomiar zapytań należy zrealizować w trzech krokach.

1. **Utworzenie `HibernateObservationRepository` z `JOIN FETCH` i operacjami `save` / `delete`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/orm/HibernateObservationRepository.java` — utworzyć klasę implementującą `ObservationRepository`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/orm/HibernateObservationRepository.java (krok 1)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.orm;

     import java.util.List;
     import java.util.Objects;
     import org.hibernate.Session;
     import org.hibernate.SessionFactory;
     import org.hibernate.Transaction;
     import pl.uczelnia.ekopanel.model.Indicator;
     import pl.uczelnia.ekopanel.model.Observation;
     import pl.uczelnia.ekopanel.model.Region;
     import pl.uczelnia.ekopanel.orm.entity.IndicatorEntity;
     import pl.uczelnia.ekopanel.orm.entity.ObservationEntity;
     import pl.uczelnia.ekopanel.orm.entity.RegionEntity;
     import pl.uczelnia.ekopanel.repository.DataAccessException;
     import pl.uczelnia.ekopanel.repository.ObservationRepository;

     public class HibernateObservationRepository implements ObservationRepository {
         private final SessionFactory sessionFactory;

         public HibernateObservationRepository(SessionFactory sessionFactory) {
             this.sessionFactory = Objects.requireNonNull(sessionFactory);
         }

         @Override
         public List<Region> findAllRegions() {
             try (Session session = sessionFactory.openSession()) {
                 return session.createQuery("from RegionEntity r order by r.code", RegionEntity.class)
                         .getResultList()
                         .stream()
                         .map(RegionEntity::toDto)
                         .toList();
             } catch (RuntimeException ex) {
                 throw new DataAccessException("Błąd odczytu encji RegionEntity.", ex);
             }
         }

         @Override
         public List<Indicator> findAllIndicators() {
             try (Session session = sessionFactory.openSession()) {
                 return session.createQuery("from IndicatorEntity i order by i.code", IndicatorEntity.class)
                         .getResultList()
                         .stream()
                         .map(IndicatorEntity::toDto)
                         .toList();
             } catch (RuntimeException ex) {
                 throw new DataAccessException("Błąd odczytu encji IndicatorEntity.", ex);
             }
         }

         @Override
         public List<Observation> findAllObservations() {
             String hql = """
                     select o
                     from ObservationEntity o
                     join fetch o.region
                     join fetch o.indicator
                     order by o.year, o.region.code, o.indicator.code
                     """;
             try (Session session = sessionFactory.openSession()) {
                 return session.createQuery(hql, ObservationEntity.class)
                         .getResultList()
                         .stream()
                         .map(ObservationEntity::toDto)
                         .toList();
             } catch (RuntimeException ex) {
                 throw new DataAccessException("Błąd odczytu encji ObservationEntity z JOIN FETCH.", ex);
             }
         }

         @Override
         public Observation save(Observation obs) {
             Objects.requireNonNull(obs, "Obserwacja nie może być pusta.");
             try (Session session = sessionFactory.openSession()) {
                 Transaction tx = session.beginTransaction();
                 try {
                     RegionEntity regionRef = session.find(RegionEntity.class, obs.regionCode());
                     if (regionRef == null) {
                         throw new IllegalArgumentException("Nieznany kod regionu: " + obs.regionCode() + ".");
                     }
                     IndicatorEntity indicatorRef = session.find(IndicatorEntity.class, obs.indicatorCode());
                     if (indicatorRef == null) {
                         throw new IllegalArgumentException("Nieznany kod wskaźnika: " + obs.indicatorCode() + ".");
                     }

                     ObservationEntity entity;
                     if (obs.id() == null) {
                         entity = new ObservationEntity(regionRef, indicatorRef,
                                 obs.year(), obs.value(), obs.included());
                         session.persist(entity);
                     } else {
                         entity = session.find(ObservationEntity.class, obs.id());
                         if (entity == null) {
                             throw new IllegalArgumentException("Nie znaleziono obserwacji.");
                         }
                         entity.apply(regionRef, indicatorRef, obs.year(), obs.value(), obs.included());
                     }
                     tx.commit();
                     return entity.toDto();
                 } catch (IllegalArgumentException ex) {
                     if (tx.isActive()) tx.rollback();
                     throw ex;
                 } catch (RuntimeException ex) {
                     if (tx.isActive()) tx.rollback();
                     throw new DataAccessException("Błąd zapisu encji ObservationEntity w Hibernate.", ex);
                 }
             }
         }

         @Override
         public void delete(long id) {
             try (Session session = sessionFactory.openSession()) {
                 Transaction tx = session.beginTransaction();
                 try {
                     ObservationEntity entity = session.find(ObservationEntity.class, id);
                     if (entity == null) {
                         throw new IllegalArgumentException("Nie znaleziono obserwacji.");
                     }
                     session.remove(entity);
                     tx.commit();
                 } catch (IllegalArgumentException ex) {
                     if (tx.isActive()) tx.rollback();
                     throw ex;
                 } catch (RuntimeException ex) {
                     if (tx.isActive()) tx.rollback();
                     throw new DataAccessException("Błąd usuwania encji ObservationEntity o id=" + id + ".", ex);
                 }
             }
         }

         @Override
         public void replaceDataset(List<Region> regions, List<Indicator> indicators, List<Observation> observations) {
             throw new UnsupportedOperationException("Do uzupełnienia w kroku 2.");
         }
     }
     ```

     </figure>

2. **Transakcyjna wymiana zbioru `replaceDataset(...)` z okresowym `flush()` / `clear()`**
   - **Plik:** `HibernateObservationRepository.java` → **zastąpić** zaślepkę `replaceDataset(...)` pełną implementacją aktualizującą słowniki, czyszczącą stare obserwacje przez `createMutationQuery("delete from ObservationEntity")` i zapisującą nowe rekordy w jednej transakcji (z opróżnianiem bufora sesji co 25 encji oraz wycofaniem `tx.rollback()` w razie błędu):

     <figure class="code-example" markdown="1">
     <figcaption>Metoda replaceDataset(...) zastępowana w HibernateObservationRepository.java</figcaption>

     ```java
     @Override
     public void replaceDataset(List<Region> regions, List<Indicator> indicators, List<Observation> observations) {
         try (Session session = sessionFactory.openSession()) {
             Transaction tx = session.beginTransaction();
             try {
                 for (Region r : regions) {
                     RegionEntity existing = session.find(RegionEntity.class, r.code());
                     if (existing == null) {
                         session.persist(new RegionEntity(r.code(), r.name(), r.macroregion()));
                     } else {
                         existing.setName(r.name());
                         existing.setMacroregion(r.macroregion());
                     }
                 }
                 for (Indicator ind : indicators) {
                     IndicatorEntity existing = session.find(IndicatorEntity.class, ind.code());
                     if (existing == null) {
                         session.persist(new IndicatorEntity(ind.code(), ind.name(), ind.unit(), ind.category()));
                     } else {
                         existing.setName(ind.name());
                         existing.setUnit(ind.unit());
                         existing.setCategory(ind.category());
                     }
                 }
                 session.flush();

                 session.createMutationQuery("delete from ObservationEntity").executeUpdate();

                 int index = 0;
                 for (Observation obs : observations) {
                     RegionEntity reg = session.find(RegionEntity.class, obs.regionCode());
                     if (reg == null) {
                         throw new DataAccessException("Nieznany kod regionu w bazie H2: " + obs.regionCode(), null);
                     }
                     IndicatorEntity ind = session.find(IndicatorEntity.class, obs.indicatorCode());
                     if (ind == null) {
                         throw new DataAccessException("Nieznany kod wskaźnika w bazie H2: " + obs.indicatorCode(), null);
                     }
                     session.persist(new ObservationEntity(reg, ind, obs.year(), obs.value(), obs.included()));
                     if (++index % 25 == 0) {
                         session.flush();
                         session.clear();
                     }
                 }

                 tx.commit();
             } catch (RuntimeException ex) {
                 if (tx.isActive()) tx.rollback();
                 if (ex instanceof DataAccessException dae) {
                     throw dae;
                 }
                 throw new DataAccessException("Wycofano transakcję Hibernate podczas wymiany zbioru GUS.", ex);
             }
         }
     }
     ```

     </figure>

3. **Pomiar `N+1` vs `JOIN FETCH`, test zamkniętej sesji oraz test `rollback()` w `OrmCheck`**
   - **Plik:** `OrmCheck.java` → na końcu bloku `try (SessionFactory factory = ...)` **dopisać** import 75 obserwacji GUS, porównanie licznika `getPrepareStatementCount()` bez `join fetch` oraz z `join fetch`, sprawdzenie `LazyInitializationException` vs bezpiecznych rekordów DTO oraz próbę wycofania błędnego wsadu (importy `java.nio.file.Path`, `java.util.HashMap`, `java.util.List`, `java.util.Map`, `org.hibernate.LazyInitializationException`, `org.hibernate.stat.Statistics`, `pl.uczelnia.ekopanel.io.GusCsvPackageReader`, `pl.uczelnia.ekopanel.model.Indicator`, `pl.uczelnia.ekopanel.model.Observation`, `pl.uczelnia.ekopanel.model.Region`, `pl.uczelnia.ekopanel.repository.DataAccessException`, `pl.uczelnia.ekopanel.service.ObservationService`):

     <figure class="code-example" markdown="1">
     <figcaption>Pomiar N+1 vs JOIN FETCH, test LazyInitializationException i rollback w OrmCheck.main()</figcaption>

     ```java
     HibernateObservationRepository repository = new HibernateObservationRepository(factory);
     ObservationService service = new ObservationService(repository);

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

     Statistics stats = factory.getStatistics();
     stats.clear();
     ObservationEntity leakedLazyEntity;
     try (Session session = factory.openSession()) {
         List<ObservationEntity> lazyList = session.createQuery(
                 "from ObservationEntity o order by o.year", ObservationEntity.class).getResultList();
         leakedLazyEntity = lazyList.getFirst();
         // Odczyt od drugiego wiersza inicjalizuje wszystkie 5 regionów i 3 wskaźniki w tej sesji,
         // natomiast dla oceny zachowania poza sesją pobierzmy osobną niezainicjalizowaną encję poniżej:
         for (ObservationEntity o : lazyList) {
             String ignored = o.getRegion().getName() + ":" + o.getIndicator().getUnit();
         }
     }
     System.out.println("Liczba zapytań SQL bez JOIN FETCH (problem N+1): "
             + stats.getPrepareStatementCount());

     try (Session session = factory.openSession()) {
         leakedLazyEntity = session.createQuery(
                 "from ObservationEntity o order by o.id", ObservationEntity.class)
                 .setMaxResults(1).getSingleResult();
     }
     try {
         System.out.println(leakedLazyEntity.getRegion().getName());
     } catch (LazyInitializationException ex) {
         System.out.println("Oczekiwany wyjątek na encji bez sesji: " + ex.getClass().getSimpleName());
     }

     stats.clear();
     List<Observation> dtoList = repository.findAllObservations();
     System.out.println("Liczba zapytań SQL z JOIN FETCH: " + stats.getPrepareStatementCount()
             + " (bezpiecznych rekordów DTO po zamknięciu sesji: " + dtoList.size() + ")");

     List<Observation> invalidBatch = List.of(
             new Observation(null, 2025, "PL82", "UNEMP_RATE", new BigDecimal("5.80"), true),
             new Observation(null, 2025, "PL99", "UNEMP_RATE", new BigDecimal("6.20"), true)
     );
     try {
         repository.replaceDataset(regions, indicators, invalidBatch);
     } catch (DataAccessException ex) {
         System.out.println("Po rollback() w Hibernate pozostało obserwacji: "
                 + repository.findAllObservations().size());
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `OrmCheck.main()` i potwierdzić w konsoli:
     - `Liczba zapytań SQL bez JOIN FETCH (problem N+1): 9` (`1` zapytanie główne + `5` dociągnięć regionów + `3` dociągnięcia wskaźników),
     - `Oczekiwany wyjątek na encji bez sesji: LazyInitializationException`,
     - `Liczba zapytań SQL z JOIN FETCH: 1 (bezpiecznych rekordów DTO po zamknięciu sesji: 75)`,
     - `Po rollback() w Hibernate pozostało obserwacji: 75`.

**Wynik:** klauzula `join fetch` redukuje liczbę przygotowanych zapytań SQL z `9` do `1`, a mapowanie na rekordy DTO chroni warstwę prezentacji przed `LazyInitializationException`.

## Zadanie 4.5. Projekcje DTO w HQL i agregacja po 3 encjach

<details markdown="1">
<summary><strong>Projekcja konstruktorowa select new ...(...) w HQL oraz typ zwracany przez funkcję agregującą avg(...)</strong></summary>

Zamiast ładować do pamięci pełne grafy encji i liczyć średnie w pętli Javy, język HQL pozwala utworzyć docelowe rekordy DTO bezpośrednio w zapytaniu agregującym za pomocą wyrażenia `select new pl.uczelnia.ekopanel.model.RegionIndicatorSummary(...)`:
- **Zgodność typów konstruktora z funkcjami agregującymi JPA:** W specyfikacji Jakarta Persistence `count(...)` zwraca `Long`, `min(BigDecimal)` oraz `max(BigDecimal)` zwracają `BigDecimal`, natomiast **`avg(...)` zwraca zawsze `Double`** (lub `null`, gdy grupa z `left join` ma `0` dopasowanych obserwacji). Dodanie w rekordzie `RegionIndicatorSummary` drugiego konstruktora przyjmującego `Double mean` i konwertującego wynik na `BigDecimal` ze skalą `2` (`RoundingMode.HALF_UP`) pozwala Hibernate wywołać go bezpośrednio podczas budowania listy wynikowej.
- **Złączenie w HQL:** Wyrażenie `from RegionEntity r cross join IndicatorEntity i left join ObservationEntity o on o.region = r and o.indicator = i and o.included = true where r.code = :regionCode` stanowi obiektowy odpowiednik zapytania SQL z Zadania 3.5 — dla nieistniejącego regionu zwraca pustą listę, a dla wyłączonego wskaźnika zwraca wiersz z `count = 0` i `mean = null`.

</details>

1. **Konstruktor pomocniczy w `RegionIndicatorSummary` oraz projekcja HQL w `HibernateObservationRepository`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/model/RegionIndicatorSummary.java` → wewnątrz ciała rekordu **dopisać** przeciążony konstruktor przyjmujący `Double mean` (dodać import `java.math.RoundingMode`):

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/model/RegionIndicatorSummary.java (z konstruktorem dla avg() w HQL)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.model;

     import java.math.BigDecimal;
     import java.math.RoundingMode;

     public record RegionIndicatorSummary(
             String regionCode, String regionName,
             String indicatorCode, String indicatorName, String unit,
             long count, BigDecimal mean, BigDecimal min, BigDecimal max) {

         public RegionIndicatorSummary(
                 String regionCode, String regionName,
                 String indicatorCode, String indicatorName, String unit,
                 long count, Double mean, BigDecimal min, BigDecimal max) {
             this(regionCode, regionName, indicatorCode, indicatorName, unit, count,
                     mean == null ? null : BigDecimal.valueOf(mean).setScale(2, RoundingMode.HALF_UP),
                     min == null ? null : min.setScale(2, RoundingMode.HALF_UP),
                     max == null ? null : max.setScale(2, RoundingMode.HALF_UP));
         }
     }
     ```

     </figure>

   - **Plik:** `HibernateObservationRepository.java` → **dopisać** import `pl.uczelnia.ekopanel.model.RegionIndicatorSummary`, a na końcu klasy **dopisać** metodę `findSummariesByRegion(String regionCode)`:

     <figure class="code-example" markdown="1">
     <figcaption>Projekcja konstruktorowa HQL dopisywana w HibernateObservationRepository.java</figcaption>

     ```java
     @Override
     public List<RegionIndicatorSummary> findSummariesByRegion(String regionCode) {
         String hql = """
                 select new pl.uczelnia.ekopanel.model.RegionIndicatorSummary(
                     r.code,
                     r.name,
                     i.code,
                     i.name,
                     i.unit,
                     count(o.id),
                     avg(o.value),
                     min(o.value),
                     max(o.value)
                 )
                 from RegionEntity r
                 cross join IndicatorEntity i
                 left join ObservationEntity o
                     on o.region = r
                     and o.indicator = i
                     and o.included = true
                 where r.code = :regionCode
                 group by r.code, r.name, i.code, i.name, i.unit
                 order by i.code
                 """;
         try (Session session = sessionFactory.openSession()) {
             return session.createQuery(hql, RegionIndicatorSummary.class)
                     .setParameter("regionCode", regionCode)
                     .getResultList();
         } catch (RuntimeException ex) {
             throw new DataAccessException("Błąd projekcji DTO w HQL dla regionu " + regionCode + ".", ex);
         }
     }
     ```

     </figure>

2. **Weryfikacja projekcji DTO dla `PL82` oraz `PL00` w `OrmCheck`**
   - **Plik:** `OrmCheck.java` → na końcu bloku `try (SessionFactory factory = ...)` **dopisać** test projekcji HQL (import `pl.uczelnia.ekopanel.model.RegionIndicatorSummary`):

     <figure class="code-example" markdown="1">
     <figcaption>Test projekcji DTO w HQL dopisywany w OrmCheck.main()</figcaption>

     ```java
     stats.clear();
     List<RegionIndicatorSummary> pl82 = service.findSummariesByRegion("PL82");
     System.out.println("Projekcja DTO w HQL dla PL82 (zapytań SQL: "
             + stats.getPrepareStatementCount() + "):");
     for (RegionIndicatorSummary s : pl82) {
         System.out.println("  " + s.indicatorCode() + " (" + s.unit() + "): n=" + s.count()
                 + ", mean=" + s.mean() + ", min=" + s.min() + ", max=" + s.max());
     }
     System.out.println("Projekcja DTO dla nieistniejącego PL00: "
             + service.findSummariesByRegion("PL00").size() + " wierszy.");
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `OrmCheck.main()` i potwierdzić zgodność wyników z Lab 3 przy dokładnie **`1` zapytaniu SQL**:
     - `AVG_WAGE (PLN): n=5, mean=5616.00, min=4520.00, max=6980.00`
     - `INV_PER_CAPITA (PLN): n=5, mean=6460.00, min=5400.00, max=7650.00`
     - `UNEMP_RATE (%): n=5, mean=7.54, min=6.10, max=9.10`
     - `Projekcja DTO dla nieistniejącego PL00: 0 wierszy.`

**Wynik:** projekcja HQL bezpośrednio tworzy rekordy DTO dla okna szczegółów regionu jednym zapytaniem SQL bez ładowania kolekcji encji.

## Zadanie 4.6. Podłączenie `HibernateObservationRepository` do JavaFX i zamknięcie `SessionFactory`

<details markdown="1">
<summary><strong>Blokada akcji podczas startu SessionFactory, prezentacja błędu inicjalizacji w oknie i oczekiwanie na koniec zadań przed close()</strong></summary>

- **Dlaczego na czas startu `SessionFactory` trzeba zablokować akcje bazodanowe?** Budowa `SessionFactory` skanuje klasy `@Entity`, generuje klasy ByteBuddy, otwiera pulę połączeń H2 i waliduje schemat tabel (`validate`), co przy pierwszym uruchomieniu zajmuje około 1–2 sekund. Okno JavaFX otwiera się natychmiast, zanim pole `service` w kontrolerze zostanie podpięte. Wywołanie `controller.beginStartup(...)` przed `stage.show()` ustawia `busy = true`, pokazując nakładkę `loadingOverlay` i blokując panel roboczy (`dataSplit`), pasek menu (`menuBar`) oraz górny pasek filtrów (`filterIndicatorCombo`, `filterRegionCombo`, `detailsButton`), aż do zakończenia `setService(...)`.
- **Widoczna obsługa błędu inicjalizacji (`setOnFailed`):** Jeżeli walidacja schematu `validate` lub otwarcie pliku H2 zakończy się wyjątkiem (np. gdy plik `.mv.db` jest już zablokowany przez inny proces), samo `ex.printStackTrace()` w konsoli pozostawiłoby użytkownika z wiecznie obracającym się wskaźnikiem postępu. Metoda `controller.failStartup(ex)` chowa nakładkę ładowania, pozostawia akcje bazodanowe zablokowane, zapisuje komunikat na pasku statusu i wyświetla w oknie modalny `Alert` z treścią przyczyny.
- **Kolejność zamykania w `FxApp.stop()`:** Zamknięcie `sessionFactory.close()` w chwili, gdy wątek roboczy `dbExecutor` wykonuje jeszcze transakcję lub zapytanie HQL, przerwałoby operację wyjątkiem zamkniętej fabryki sesji. Dlatego w `FxApp.stop()` najpierw oczekuje się na zakończenie ewentualnego wątku inicjalizującego (`initThread.join(...)`), następnie zamyka `dbExecutor` z oczekiwaniem na dokończenie bieżących zadań (`awaitTermination(...)` w `controller.shutdown()`), a dopiero na końcu wywołuje `sessionFactory.close()`.

</details>

1. **Zabezpieczenie startu i zamykania w `MainController.java` oraz podmiana repozytorium w `FxApp.java`**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/fx/MainController.java` → upewnić się, że w `initialize()` znajdują się wiązania `busy` z `loadingOverlay`, `dataSplit`, `menuBar`, `filterIndicatorCombo`, `filterRegionCombo` oraz `detailsButton` (a na górze import `java.util.concurrent.TimeUnit`), **dopisać** metody cyklu życia startu `beginStartup(...)` i `failStartup(...)`, a metody `shutdown()` oraz `setService(...)` **zastąpić** poniższymi wersjami:

     <figure class="code-example" markdown="1">
     <figcaption>Obsługa blokady startowej, błędu inicjalizacji oraz oczekiwania na wątki w MainController.java</figcaption>

     ```java
     public void beginStartup(String message) {
         busy.set(true);
         statusLabel.setText(message);
     }

     public void failStartup(Throwable ex) {
         loadingOverlay.visibleProperty().unbind();
         loadingOverlay.managedProperty().unbind();
         loadingOverlay.setVisible(false);
         loadingOverlay.setManaged(false);
         dataSplit.disableProperty().unbind();
         dataSplit.setDisable(true);
         menuBar.disableProperty().unbind();
         menuBar.setDisable(true);
         filterIndicatorCombo.disableProperty().unbind();
         filterIndicatorCombo.setDisable(true);
         filterRegionCombo.disableProperty().unbind();
         filterRegionCombo.setDisable(true);
         detailsButton.disableProperty().unbind();
         detailsButton.setDisable(true);

         String details = (ex != null && ex.getMessage() != null)
                 ? ex.getMessage()
                 : "Nie udało się uruchomić SessionFactory.";
         statusLabel.setText("Błąd inicjalizacji bazy H2: " + details);
         if (root.getScene() != null) {
             Alert alert = new Alert(Alert.AlertType.ERROR, details);
             alert.initOwner(root.getScene().getWindow());
             alert.setTitle("Błąd startu bazy danych");
             alert.setHeaderText("Inicjalizacja Hibernate / H2 nie powiodła się");
             if (themeManager != null) themeManager.styleDialog(alert);
             alert.showAndWait();
         }
     }

     public void shutdown() {
         dbExecutor.shutdown();
         try {
             if (!dbExecutor.awaitTermination(5, TimeUnit.SECONDS)) {
                 dbExecutor.shutdownNow();
             }
         } catch (InterruptedException ex) {
             dbExecutor.shutdownNow();
             Thread.currentThread().interrupt();
         }
     }

     public void setService(ObservationService service) {
         this.service = service;
         runDb("Wczytywanie danych z bazy H2 (Hibernate)…", this::loadSnapshot, snap ->
                 applySnapshot(snap, true, "Połączono z bazą H2 (Hibernate). Rekordów w bazie: "
                         + snap.observations().size() + "."));
     }
     ```

     </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/fx/FxApp.java` → **zastąpić** zawartość pliku wersją blokującą akcje bazodanowe przed otwarciem okna, prezentującą błąd inicjalizacji w oknie oraz czekającą na zakończenie wątków przed `sessionFactory.close()`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/fx/FxApp.java (pełna zawartość z Hibernate ORM)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.fx;

     import javafx.application.Application;
     import javafx.concurrent.Task;
     import javafx.fxml.FXMLLoader;
     import javafx.scene.Parent;
     import javafx.scene.Scene;
     import javafx.stage.Stage;
     import org.hibernate.SessionFactory;
     import pl.uczelnia.ekopanel.orm.HibernateBootstrap;
     import pl.uczelnia.ekopanel.orm.HibernateObservationRepository;
     import pl.uczelnia.ekopanel.service.ObservationService;

     public class FxApp extends Application {
         private MainController controller;
         private volatile SessionFactory sessionFactory;
         private Thread initThread;

         @Override
         public void start(Stage stage) throws Exception {
             FXMLLoader loader = new FXMLLoader(getClass().getResource("/fxml/main-view.fxml"));
             Parent root = loader.load();
             controller = loader.getController();

             Scene scene = new Scene(root, 1240, 720);
             stage.setTitle("EkoPanel — GUS BDL (Hibernate ORM / H2)");
             stage.setMinWidth(480);
             stage.setMinHeight(360);
             stage.setScene(scene);

             ThemeManager themeManager = new ThemeManager();
             themeManager.registerScene(scene);
             controller.setThemeManager(themeManager);
             controller.beginStartup("Inicjalizacja Hibernate i walidacja schematu H2…");
             stage.show();

             Task<SessionFactory> initTask = new Task<>() {
                 @Override
                 protected SessionFactory call() {
                     SessionFactory sf = HibernateBootstrap.buildSessionFactory();
                     sessionFactory = sf;
                     return sf;
                 }
             };
             initTask.setOnSucceeded(e -> {
                 SessionFactory sf = initTask.getValue();
                 if (sf.isClosed()) {
                     return;
                 }
                 ObservationService service = new ObservationService(
                         new HibernateObservationRepository(sf));
                 controller.setService(service);
             });
             initTask.setOnFailed(e -> {
                 Throwable ex = initTask.getException();
                 if (ex != null) ex.printStackTrace();
                 controller.failStartup(ex);
             });
             initThread = new Thread(initTask, "hibernate-init");
             initThread.setDaemon(true);
             initThread.start();
         }

         @Override
         public void stop() {
             if (initThread != null && initThread.isAlive()) {
                 try {
                     initThread.join(5_000);
                 } catch (InterruptedException ex) {
                     Thread.currentThread().interrupt();
                 }
             }
             if (controller != null) {
                 controller.shutdown();
             }
             if (sessionFactory != null && !sessionFactory.isClosed()) {
                 sessionFactory.close();
             }
         }

         public static void main(String[] args) {
             launch(args);
         }
     }
     ```

     </figure>

2. **Weryfikacja startu, obsługi błędu inicjalizacji, trwałości w H2 i raport w `docs/lab4.md`**
   - Uruchomić aplikację przez **Maven → `ekopanel-orm` → Plugins → javafx → `javafx:run`** i wykonać pięć prób:
     1. **Blokada startowa i zasilenie bazy aplikacji z CSV:** podczas pierwszych sekund budowania `SessionFactory` w oknie widoczna jest nakładka `loadingOverlay`, a panel roboczy, filtry i pasek menu są nieaktywne, dopóki na pasku statusu nie pojawi się `Połączono z bazą H2 (Hibernate). Rekordów w bazie: 0.`. Następnie kliknąć `Plik → Importuj pakiet CSV…` (`Ctrl+O`) i wskazać `data/observations.csv` (`75 obserwacji`).
     2. **Próba widocznego błędu inicjalizacji w oknie:** pozostawiając otwarte pierwsze okno aplikacji (które trzyma wyłączną blokadę pliku `./data/ekopanel_orm.mv.db`), uruchomić w panelu Maven drugie wystąpienie `javafx:run` — w drugim oknie znika wskaźnik ładowania, pojawia się okno dialogowe `Inicjalizacja Hibernate / H2 nie powiodła się` z informacją o zablokowanym pliku bazy, pasek statusu pokazuje `Błąd inicjalizacji bazy H2: ...`, a menu, filtry i panel roboczy pozostają bezpiecznie zablokowane. Zamknąć drugie okno przyciskiem `×`.
     3. **Trwałość danych i zapytanie `JOIN FETCH` po restarcie:** zamknąć pierwsze okno (`Ctrl+Q` — `stop()` czeka na zakończenie `dbExecutor` i czysto zamyka `SessionFactory`) i ponownie uruchomić `javafx:run` bez klikania `Importuj pakiet CSV…` — okno automatycznie wczytuje **75 obserwacji** z `./data/ekopanel_orm.mv.db`, a w konsoli **Run** widoczne jest pojedyncze sformatowane zapytanie `select ... from observation oe1_0 join region r1_0 ... join indicator i1_0 ...`.
     4. **Operacje CRUD, `@Version` i okno szczegółów z projekcją HQL:** w formularzu po lewej dodać rekord `2025 / PL82 / UNEMP_RATE / 5,80` przyciskiem `Dodaj rekord` (`insert into observation`), dwukrotnie kliknąć komórkę wartości w tabeli i zmienić ją na `5,60` (`update observation set ... where id=? and version=?`), a po restarcie usunąć rekord `2025` przyciskiem `Usuń zaznaczony`. Wybrać region `PL82` i kliknąć `Szczegóły regionu…` (`Ctrl+D`) — trzy górne karty metryk prezentują średnie `7,54 %`, `5 616,00 PLN` i `6 460,00 PLN` wyliczone jednym zapytaniem HQL `select new RegionIndicatorSummary(...)`, a tabela poniżej zestawia obserwacje dla lat `2020–2024`. Zaimportować błędny plik `data/observations-brak-klucza.csv` — po błędzie w wierszu 77 w bazie H2 pozostaje 75 obserwacji.
     5. **Kontrola [macierzy jakości GUI](../../jakosc-gui.html) (100%, 150%, 200%, `Widok → Motyw` `Systemowy`/`Jasny`/`Ciemny`, szerokość `700 px` i `1240 px`).**
   - Utworzyć plik `docs/lab4.md` według poniższego szablonu:

     <figure class="code-example" markdown="1">
     <figcaption>Szablon raportu docs/lab4.md z przykładowo wypełnionym pierwszym wierszem</figcaption>

     ```markdown
     # Lab 4 — Raport mapowania 3 encji w Hibernate ORM 7.4, zapytań HQL i jakości GUI

     - **Środowisko:** JDK 27 GA, JavaFX 27, Hibernate ORM 7.4.13.Final, H2 2.2.224, Windows 11
     - **Pliki baz:** `./data/ekopanel_orm.mv.db` (aplikacja GUI) oraz `./data/ekopanel_orm_test.mv.db` (`OrmCheck`), `hibernate.hbm2ddl.auto=validate`

     ## 1. Wyniki badania cyklu życia encji i optymalizacji zapytań (`OrmCheck` oraz GUI)

     | Zagadnienie / próba | Zaobserwowane zapytania SQL / licznik statystyk | Wynik |
     |---|---|---|
     | Walidacja schematu `validate` | `RegionEntity`, `IndicatorEntity`, `ObservationEntity` | OK — zgodność z `db/schema-h2.sql` |
     | `persist()` + *dirty checking* (`@Version`) | `insert` (`version=0`) → `update ... where id=? and version=?` (`version=1`) | ... |
     | Modyfikacja obiektu `Detached` po `close()` | Brak `update` w logu SQL | ... |
     | Problem `N+1` vs `JOIN FETCH` (75 obserwacji) | Bez `join fetch`: `...` zapytań; z `join fetch`: `...` zapytanie | ... |
     | Odczyt relacji `LAZY` poza sesją vs rekord DTO | Encja bez `join fetch`: `LazyInitializationException`; DTO: `75` rekordów OK | ... |
     | Projekcja DTO w HQL (`PL82` oraz `PL00`) | `select new RegionIndicatorSummary(...)`: `1` zapytanie SQL | ... |
     | Blokada startu i błąd inicjalizacji H2 w GUI | Drugie okno przy zablokowanym `.mv.db` | ... |

     ## 2. Macierz 12 prób GUI (skale 100%, 150%, 200%, motywy Jasny/Ciemny, okna 700 px i 1240 px)

     | Skala | Jasny, wąskie (700 px) | Jasny, szerokie (1240 px) | Ciemny, wąskie (700 px) | Ciemny, szerokie (1240 px) |
     |---|---|---|---|---|
     | 100% | OK — blokada akcji na czas startu `SessionFactory`, układ pionowy czytelny | OK — 75 obserwacji z H2, dialog projekcji HQL dla PL82 poprawny | OK — motyw ciemny zachowany w dialogach i komunikacie błędu startu | OK — edycja w miejscu generuje `UPDATE` z `@Version` bez blokady GUI |
     | 150% | ... | ... | ... | ... |
     | 200% | ... | ... | ... | ... |
     ```

     </figure>

## Sprawdzenie końcowe przed oddaniem

Przed spakowaniem projektu należy wykonać pełny scenariusz kontrolny:

1. W panelu **Maven → `ekopanel-orm` → Lifecycle** uruchomić `clean`, a następnie `compile` (`BUILD SUCCESS`).
2. Uruchomić `OrmCheck.main()` (działający na osobnej bazie testowej `./data/ekopanel_orm_test.mv.db`) i potwierdzić w konsoli wszystkie punkty kontrolne: pomyślną walidację `hbm2ddl.auto=validate`, przejście `version=0 → version=1` w *dirty checking*, brak wpływu zmiany obiektu `Detached` na bazę H2, spadek liczby zapytań z **`9`** (problem `N+1`) do **`1`** (`JOIN FETCH`), przechwycenie `LazyInitializationException` na surowej encji bez sesji, wycofanie błędnej transakcji wsadowej (`75` zachowanych rekordów) oraz poprawne miary projekcji DTO dla `PL82` i `0` wierszy dla `PL00`.
3. Uruchomić aplikację przez **Maven → Plugins → javafx → `javafx:run`** — potwierdzić zablokowanie menu, filtrów i panelu roboczego na czas asynchronicznego budowania `SessionFactory`, załadowanie **75 obserwacji** z `./data/ekopanel_orm.mv.db` oraz poprawne wyświetlenie okna błędu inicjalizacji przy próbie otwarcia zablokowanej bazy.
4. Dodać rekord `2025 / PL82 / UNEMP_RATE / 5,80`, zmienić go na `5,60`, zrestartować aplikację (`Ctrl+Q` → oczekiwanie na `dbExecutor` przed zamknięciem `SessionFactory` → `javafx:run`), potwierdzić trwałość rekordu i usunąć go.
5. Otworzyć okno `Szczegóły regionu…` (`Ctrl+D`) dla `PL82` i potwierdzić 3 karty metryk z projekcji HQL oraz tabelę roczną `2020–2024` w motywie jasnym oraz ciemnym.

**Do oddania:** projekt `ekopanel-orm`, trzy klasy encji w pakiecie `orm.entity`, `src/main/resources/db/schema-h2.sql`, `src/main/resources/hibernate.properties`, plik bazy `data/ekopanel_orm.mv.db` z 75 obserwacjami, raport `docs/lab4.md` z wynikami pomiaru `N+1` i macierzą GUI oraz zrzuty ekranu.
