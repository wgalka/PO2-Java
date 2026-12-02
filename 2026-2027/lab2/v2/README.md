---
layout: default
title: "Lab 2 — polecenia: EkoPanel GUS BDL w JavaFX i FXML"
---

# Lab 2. Przeniesienie aplikacji GUS BDL do JavaFX 27 i FXML


[Etap 1: Swing](../../lab1/v2/README.html) · [Wyjaśnienia JavaFX (v1)](../v1/README.html) · [Interaktywny poradnik animowany](poradnik.html) · [Punkt startowy Lab 2 (ZIP)](projekt-startowy.zip) · [Etap 3: JDBC](../../lab3/v2/README.html)

Należy wykonywać zadania w podanej kolejności. Wszystkie zadania są wymagane. W tym laboratorium model trzech encji GUS BDL (`Region`, `Indicator`, `Observation`), serwis i czytnik pakietu CSV z Lab 1 otrzymują nowoczesny interfejs **JavaFX 27 + FXML + CSS** z reużywalnym komponentem `MetricCard` (`fx:root`), paskiem `MenuBar`, menu kontekstowym oraz modalnym oknem szczegółów województwa ładowanym z osobnego pliku FXML.

**Trzy główne efekty nauki w tym laboratorium:**
1. **Deklaratywna budowa widoków w FXML:** tworzenie układu głównego okna (`main-view.fxml`), reużywalnego komponentu karty wskaźnika (`metric-card.fxml` z `fx:root`) oraz drugiego modalnego okna (`region-details.fxml`).
2. **Powiązanie interfejsu JavaFX z modelem danych z Lab 1:** obsługa tabeli `TableView`, łańcucha `ObservableList` → `FilteredList` → `SortedList`, operacji CRUD, miar statystycznych na `BigDecimal`, wykresu `LineChart` oraz wielowątkowego importu CSV w klasie `Task`.
3. **Adaptacyjny układ, motywy CSS i skalowanie HiDPI:** dynamiczne przełączanie orientacji `SplitPane` przy zmianie szerokości okna, stylizacja arkuszami CSS oraz obsługa trzech trybów motywu (`SYSTEM`, `LIGHT`, `DARK`) z zapisem preferencji.

**Środowisko pracy:** **IntelliJ IDEA 2026.3** (stabilne wydanie GA, bez wersji EAP), **JDK 27 GA** (poziom języka 27 bez *preview*), **JavaFX 27** oraz Maven — szczegóły w [konfiguracji środowiska](../../srodowisko.html).

<figure class="image-example" markdown="1">
  <img src="assets/ekopanel-fx-main.png" alt="Docelowy wygląd głównego okna aplikacji EkoPanel w JavaFX 27 (motyw jasny) z 4 komponentami MetricCard, formularzem i tabelą">
  <figcaption>Widok po imporcie observations.csv w zadaniu 2.7 i włączeniu jasnego motywu w zadaniu 2.8. Filtry ustawiono na UNEMP_RATE oraz wszystkie pięć województw. W projekcie startowym walidator dopuszcza lata 1990–2035. Taki zakres należy podać przy polu roku.</figcaption>
</figure>

<details markdown="1">
<summary><strong>Czym różni się architektura JavaFX od biblioteki Swing?</strong></summary>

Biblioteka Swing jest wbudowana w standardowe JDK (`javax.swing`), buduje widoki imperatywnie w kodzie Javy i deleguje rozmieszczanie komponentów do osobnych obiektów `LayoutManager`. **JavaFX** (rozwijane w projekcie OpenJFX) stanowi odrębną platformę graficzną dołączaną jako zależność Maven i wprowadza cztery zmiany architektoniczne:

| Zagadnienie | Swing (Lab 1) | JavaFX 27 (Lab 2) |
|---|---|---|
| Hierarchia okna | `JFrame` → `contentPane` (`JPanel`) → komponenty `JComponent` | `Application` → `Stage` (okno) → `Scene` (scena) → drzewo węzłów `Node` (*graf sceny*) |
| Budowa widoku | Imperatywnie w konstruktorze klasy Javy | Deklaratywnie w plikach XML (**FXML**) powiązanych z klasą kontrolera (`@FXML`) |
| Odświeżanie stanu | Ręczne wywołania setterów, `AbstractTableModel.fireTableDataChanged()`, `repaint()` | Właściwości obserwowalne (*JavaFX Properties*), wiązania `bind(...)` oraz kolekcje `ObservableList` |
| Stylizacja i wątek GUI | Klasy `UIManager` / FlatLaf; wątek **EDT** (`SwingUtilities.invokeLater` + `SwingWorker`) | Kaskadowe arkusze stylów **JavaFX CSS** (`.css`); **JavaFX Application Thread** (`Platform.runLater` + `Task`) |

Dzięki rozdzieleniu warstwy modelu (`model`, `repository`, `service`, `io`) od warstwy widoku wszystkie rekordy domenowe operujące na `BigDecimal`, walidator, serwis statystyczny oraz czytnik plików CSV z Lab 1 pozostają bez zmian i są bezpośrednio wykorzystywane przez kontrolery JavaFX.

</details>

## Zadanie 2.1. Przygotowanie projektu JavaFX 27

1. **Kopiowanie projektu z Lab 1 (lub pobranie gotowego punktu startowego):**
   - W Eksploratorze plików utworzyć folder `PO2-EkoPanel/ekopanel-fx` i skopiować do niego z własnego projektu `ekopanel-swing` plik `pom.xml` oraz katalogi `src` i `data` (**pominąć** foldery `target` oraz `.idea`). Utworzyć pusty podkatalog `PO2-EkoPanel/ekopanel-fx/docs` (jeśli jeszcze nie istnieje).
   - **Dla osób, którym projekt z Lab 1 nie uruchamia się lub ma zaległości:** pobrać gotowe archiwum [projekt-startowy.zip](projekt-startowy.zip) (zawierające kompletny, działający model 3 encji, repozytorium pamięciowe, walidator, serwis statystyczny, kalkulator dynamiki, czytnik pakietu CSV, `pom.xml` oraz dane w `data/`), rozpakować jego zawartość bezpośrednio do `PO2-EkoPanel/ekopanel-fx` i przejść od razu do otwarcia `pom.xml` poniżej.
   - Otworzyć w IntelliJ IDEA plik `PO2-EkoPanel/ekopanel-fx/pom.xml` jako osobny projekt (**File → Open… → wskazać `ekopanel-fx/pom.xml` → Open as Project**) i upewnić się, że w projekcie znajdują się następujące klasy i pliki:
     - `pl.uczelnia.ekopanel.model`: `Region.java`, `Indicator.java`, `Observation.java`, `Statistics.java`;
     - `pl.uczelnia.ekopanel.repository`: `ObservationRepository.java`, `MemoryObservationRepository.java`;
     - `pl.uczelnia.ekopanel.service`: `Numbers.java`, `ObservationValidator.java`, `ObservationService.java`, `StatisticsService.java`, `ChangeCalculator.java`;
     - `pl.uczelnia.ekopanel.io`: `GusCsvPackageReader.java`;
     - katalog `data/`: 6 plików CSV (`regions.csv`, `indicators.csv`, `observations.csv`, `observations-bledne.csv`, `observations-duplikat.csv`, `observations-brak-klucza.csv`).

   <details markdown="1">
   <summary><strong>Rola pomijanych folderów target oraz .idea i obsługa pakietu swing z własnej kopii</strong></summary>

   - **Dlaczego pomija się `target` oraz `.idea`?** Katalog `target` zawiera skompilowane pliki `.class` poprzedniego etapu, natomiast ukryty katalog `.idea` przechowuje konfigurację IDE powiązaną ze ścieżką `ekopanel-swing`.
   - **Co z pakietem `swing` przy kopiowaniu własnego projektu?** Nowy interfejs JavaFX nie wywołuje żadnej klasy z pakietu `swing`. Jeżeli we własnym `ekopanel-swing` klasy okienkowe kompilują się poprawnie, można je zachować wraz z zależnościami `flatlaf` i `jSystemThemeDetector` w `pom.xml`; jeżeli w pakiecie `swing` występują błędy kompilacji, zawartość pakietu `swing` w `ekopanel-fx` można usunąć lub skorzystać z gotowego [projekt-startowy.zip](projekt-startowy.zip).

   </details>

2. **Dodanie bibliotek JavaFX 27 w `pom.xml`:**
   - **Plik:** `ekopanel-fx/pom.xml` → znacznik `<artifactId>`: **zastąpić** dotychczasową nazwę wartością `ekopanel-fx` (zachowując `<maven.compiler.release>27</maven.compiler.release>`).
   - **Plik:** `ekopanel-fx/pom.xml` → wewnątrz istniejącej sekcji `<dependencies>` (pod dotychczasowymi zależnościami, przed `</dependencies>`): **dopisać** dwa moduły **JavaFX 27** ([dokumentacja JavaFX 27](https://openjfx.io/javadoc/27/)):

     <figure class="code-example" markdown="1">
     <figcaption>ekopanel-fx/pom.xml — fragment dopisywany wewnątrz istniejącego &lt;dependencies&gt;</figcaption>

     ```xml
     <dependency>
         <groupId>org.openjfx</groupId>
         <artifactId>javafx-controls</artifactId>
         <version>27</version>
     </dependency>
     <dependency>
         <groupId>org.openjfx</groupId>
         <artifactId>javafx-fxml</artifactId>
         <version>27</version>
     </dependency>
     ```

     </figure>

   <details markdown="1">
   <summary><strong>Moduły JavaFX w Mavenie i zakaz tworzenia module-info.java</strong></summary>

   Artefakt `javafx-controls` dostarcza kontrolki i wykresy (oraz automatycznie dociąga `javafx-base` i `javafx-graphics`), natomiast `javafx-fxml` udostępnia `FXMLLoader` i `@FXML`. W projekcie **nie należy tworzyć pliku `module-info.java`** — praca na ścieżce klas (*classpath*) z wtyczką `javafx-maven-plugin` pozwala `FXMLLoader` wstrzykiwać prywatne pola kontrolerów bez dodatkowych deklaracji `opens`.

   </details>

3. **Konfiguracja wtyczki `javafx-maven-plugin` w `pom.xml`:**
   - **Plik:** `ekopanel-fx/pom.xml` → wewnątrz **istniejącej** sekcji `<build><plugins>` (bezpośrednio pod istniejącym wpisem `<plugin>` dla `maven-compiler-plugin`, przed `</plugins>` — nie tworzyć drugiego znacznika `<build>`!): **dopisać** blok `<plugin>`:

     <figure class="code-example" markdown="1">
     <figcaption>ekopanel-fx/pom.xml — blok dopisywany wewnątrz istniejącego &lt;build&gt;&lt;plugins&gt;</figcaption>

     ```xml
     <plugin>
         <groupId>org.openjfx</groupId>
         <artifactId>javafx-maven-plugin</artifactId>
         <version>0.0.8</version>
         <configuration>
             <mainClass>pl.uczelnia.ekopanel.fx.FxApp</mainClass>
             <options>
                 <option>--enable-native-access=javafx.graphics</option>
             </options>
         </configuration>
     </plugin>
     ```

     </figure>

   <details markdown="1">
   <summary><strong>Dlaczego aplikację JavaFX uruchamia się przez javafx:run zamiast zielonej strzałki przy main()?</strong></summary>

   Opcja `--enable-native-access=javafx.graphics` nadaje silnikowi graficznemu JavaFX uprawnienia do wywołań natywnych wymagane w JDK 27. Uruchomienie klasy `Application` zieloną strzałką przy `main()` pomija konfigurację modułów wtyczki i kończy się błędem `Error: JavaFX runtime components are missing, and are required to run this application`. Dlatego od Zadania 2.2 aplikację należy uruchamiać wyłącznie z panelu **Maven → Plugins → javafx → `javafx:run`**.

   </details>

4. **Utworzenie pakietu `fx`, katalogów zasobów i sprawdzenie kompilacji Maven:**
   - W `src/main/java/pl/uczelnia/ekopanel` utworzyć nowy pakiet `fx` (**New → Package** → `pl.uczelnia.ekopanel.fx`).
   - Utworzyć katalogi zasobów `src/main/resources/fxml` oraz `src/main/resources/css` (jeśli w `src/main` brakuje katalogu `resources`: prawy przycisk myszy na `src/main` → **New → Directory** → wybrać `resources`, a wewnątrz utworzyć podkatalogi `fxml` i `css`).

     <figure class="code-example" markdown="1">
     <figcaption>Oczekiwane drzewo katalogów projektu PO2-EkoPanel/ekopanel-fx po Zadaniu 2.1</figcaption>

     ```text
     PO2-EkoPanel/ekopanel-fx/
     ├── pom.xml
     ├── data/
     │   ├── indicators.csv
     │   ├── observations.csv
     │   ├── observations-bledne.csv
     │   ├── observations-brak-klucza.csv
     │   ├── observations-duplikat.csv
     │   └── regions.csv
     ├── docs/
     └── src/main/
         ├── java/pl/uczelnia/ekopanel/
         │   ├── fx/          ← nowy pakiet na klasy JavaFX i kontrolery
         │   ├── io/
         │   ├── model/
         │   ├── repository/
         │   ├── service/
         │   └── swing/       ← opcjonalnie zachowany pakiet z Lab 1
         └── resources/
             ├── css/         ← arkusze stylów (.css)
             └── fxml/        ← deklaratywne widoki (.fxml)
     ```

     </figure>

   <details markdown="1">
   <summary><strong>Znaczenie wiodącego ukośnika / przy ładowaniu plików z src/main/resources</strong></summary>

   Maven kopiuje zawartość `src/main/resources` bezpośrednio do głównego katalogu klas `target/classes`. Ścieżka z wiodącym ukośnikiem w `getClass().getResource("/fxml/main-view.fxml")` oznacza wyszukiwanie od korzenia `src/main/resources`. Pominięcie ukośnika (`"fxml/main-view.fxml"`) szukałoby pliku wewnątrz pakietu `pl/uczelnia/ekopanel/fx/` i zgłosiło wyjątek `IllegalStateException: Location is not set`.

   </details>

   - **Sprawdzenie Zadania 2.1:** kliknąć ikonę **Reload All Maven Projects** (`Ctrl+Shift+O`) w prawym panelu **Maven**, **odczekać, aż na dolnym pasku stanu IntelliJ IDEA całkowicie zniknie pasek postępu (`Resolving Maven dependencies…` oraz `Indexing…`)**, a następnie rozwinąć **`ekopanel-fx` → Lifecycle** i kliknąć dwukrotnie **`compile`** (nie uruchamiać jeszcze `javafx:run`, ponieważ klasa `FxApp` powstanie w Zadaniu 2.2). W dolnym oknie **Run** musi pojawić się komunikat **`BUILD SUCCESS`**, a w drzewie **External Libraries** muszą być widoczne pakiety `org.openjfx:javafx-controls:27` oraz `org.openjfx:javafx-fxml:27`. *(Jeżeli pojawi się komunikat `Source option 8 is no longer supported` i podpowiedź `Switch to 9`, nie należy klikać `Switch to 9` — należy sprawdzić obecność `<maven.compiler.release>27</maven.compiler.release>` w `pom.xml`, odczekać na koniec indeksowania i ponownie kliknąć **Reload All Maven Projects**).*

**Wynik:** projekt buduje się z JavaFX 27 (`BUILD SUCCESS`) i współdzieli trójencjowy model GUS BDL z etapem z Lab 1.

## Zadanie 2.2. Ćwiczenie pośrednie z kontenerami JavaFX i główny widok `main-view.fxml`

🎬 **[Otwórz animowaną miniinstrukcję: HBox/VBox (hgrow), FlowPane vs TilePane oraz StackPane](poradnik.html#panes)** · 📚 [Javadoc `javafx.scene.layout`](https://openjfx.io/javadoc/27/javafx.graphics/javafx/scene/layout/package-summary.html)

<details markdown="1">
<summary><strong>Dobór kontenerów układu, cykl życia Application i działanie FXMLLoader</strong></summary>

W JavaFX okno systemowe (`Stage`) oraz jego zawartość (`Scene`) są rozdzielone, a kontenery układu (`BorderPane`, `VBox`, `HBox`, `TilePane`, `StackPane`, `TabPane`) dziedziczą po `javafx.scene.Node` i tworzą drzewo zwane **grafem sceny**:

```mermaid
flowchart LR
    M["FxApp.main(args)"] --> L["Application.launch(args)"]
    L --> S["start(Stage) — JavaFX Application Thread"]
    S --> F["FXMLLoader.load('/fxml/main-view.fxml')"]
    F --> C["controller.setService(service) + new Scene(root, 1240, 720)"]
    C --> W["stage.setScene(scene) + stage.show()"]
```

- **Rola głównych kontenerów układu:**
  - `BorderPane` dzieli okno na strefy `top` (menu, pasek filtrów i karty KPI), `center` (obszar roboczy z formularzem po lewej i zakładkami po prawej) oraz `bottom` (pasek statusu).
  - `HBox` i `VBox` układają dzieci w wierszu lub kolumnie; dopiero dodanie atrybutu `HBox.hgrow="ALWAYS"` (lub `VBox.vgrow="ALWAYS"`) przekazuje wybranemu dziecku wolną przestrzeń przy powiększaniu okna (dla kontrolek takich jak `ComboBox` należy dodatkowo ustawić `maxWidth="Infinity"`).
  - `FlowPane` zawija elementy o różnych szerokościach, natomiast `TilePane` nadaje wszystkim komórkom jednakowy rozmiar kafelka.
  - `StackPane` układa warstwy jedna na drugiej — pozwala nałożyć `ProgressIndicator` nad obszarem roboczym bez przesuwania kontrolek, gdy nieaktywna nakładka ma `visible="false" managed="false"`.
- **Składnia FXML i kolejność inicjalizacji kontrolera:**
  - Znaczniki z **wielkiej litery** tworzą obiekty klas zaimportowanych przez `<?import ...?>` (`<BorderPane>`, `<VBox>`, `<Label>`), natomiast znaczniki z **małej litery** wskazują właściwości rodzica (`<top>`, `<center>`, `<bottom>`, `<tabs>`, `<content>`).
  - Atrybut `fx:controller` wskazuje klasę kontrolera, `fx:id="statusLabel"` wstrzykuje utworzoną kontrolkę do pola `@FXML private Label statusLabel;`, a `onAction="#metoda"` podpina zdarzenie kliknięcia do metody `@FXML`.
  - Podczas `loader.load()` najpierw wykonywany jest konstruktor kontrolera (pola `@FXML` mają w nim jeszcze wartość `null`), następnie wstrzykiwane są pola `@FXML` i wywoływana jest metoda `@FXML private void initialize()`. Serwis domenowy przekazuje się z `FxApp` **dopiero po `loader.load()`** przez `controller.setService(service)`.

</details>

Widok główny należy zbudować w czterech małych etapach, uruchamiając aplikację po każdym z nich.

1. **Minimalne okno startowe i przekazanie serwisu (`MainController`, `main-view.fxml`, `FxApp`)**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/fx/MainController.java` — utworzyć nową klasę kontrolera z pierwszymi polami widoku i metodą odbierającą `ObservationService`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/fx/MainController.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.fx;

     import javafx.fxml.FXML;
     import javafx.scene.control.Label;
     import javafx.scene.layout.BorderPane;
     import pl.uczelnia.ekopanel.service.ObservationService;

     public class MainController {
         @FXML private BorderPane root;
         @FXML private Label statusLabel;

         private ObservationService service;

         public void setService(ObservationService service) {
             this.service = service;
             statusLabel.setText("Gotowe. Słowniki: " + service.findAllRegions().size()
                     + " regionów, " + service.findAllIndicators().size() + " wskaźniki.");
         }
     }
     ```

     </figure>

   - **Plik:** `src/main/resources/fxml/main-view.fxml` — utworzyć nowy plik XML ze szkieletem `BorderPane` i dwuczęściowym paskiem statusu u dołu:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/resources/fxml/main-view.fxml (nowy plik)</figcaption>

     ```xml
     <?xml version="1.0" encoding="UTF-8"?>
     <?import javafx.geometry.Insets?>
     <?import javafx.scene.control.*?>
     <?import javafx.scene.layout.*?>

     <BorderPane fx:id="root" xmlns="http://javafx.com/javafx/27"
                 xmlns:fx="http://javafx.com/fxml/1"
                 fx:controller="pl.uczelnia.ekopanel.fx.MainController"
                 styleClass="app-root">
         <top>
             <VBox spacing="8">
                 <padding><Insets top="12" right="14" bottom="8" left="14"/></padding>
                 <Label text="EkoPanel — GUS BDL (Rynek pracy, wynagrodzenia i inwestycje)"
                        styleClass="page-title"/>
             </VBox>
         </top>
         <bottom>
             <HBox styleClass="status-bar" alignment="CENTER_LEFT" spacing="12">
                 <Label fx:id="statusLabel" text="Gotowe." wrapText="true"/>
                 <Label fx:id="themeLabel" HBox.hgrow="ALWAYS" minWidth="-Infinity" maxWidth="Infinity"/>
                 <Label text="BigDecimal scale=2, RoundingMode.HALF_UP" minWidth="-Infinity" styleClass="status-accent"/>
             </HBox>
         </bottom>
     </BorderPane>
     ```

     </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/fx/FxApp.java` — utworzyć klasę startową dziedziczącą po `Application`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/fx/FxApp.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.fx;

     import javafx.application.Application;
     import javafx.fxml.FXMLLoader;
     import javafx.scene.Parent;
     import javafx.scene.Scene;
     import javafx.stage.Stage;
     import pl.uczelnia.ekopanel.repository.MemoryObservationRepository;
     import pl.uczelnia.ekopanel.service.ObservationService;

     public class FxApp extends Application {
         @Override
         public void start(Stage stage) throws Exception {
             FXMLLoader loader = new FXMLLoader(getClass().getResource("/fxml/main-view.fxml"));
             Parent root = loader.load();

             ObservationService service = new ObservationService(new MemoryObservationRepository());
             MainController controller = loader.getController();
             controller.setService(service);

             Scene scene = new Scene(root, 1240, 720);
             stage.setTitle("EkoPanel — GUS BDL");
             stage.setMinWidth(480);
             stage.setMinHeight(360);
             stage.setScene(scene);
             stage.show();
         }

         public static void main(String[] args) {
             launch(args);
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** w prawym panelu **Maven** rozwinąć **`ekopanel-fx` → Plugins → javafx** i kliknąć dwukrotnie **`javafx:run`**. Otwiera się okno o rozmiarze `1240 × 720` z tytułem `EkoPanel — GUS BDL`, nagłówkiem u góry, pustym środkiem oraz napisem `Gotowe. Słowniki: 5 regionów, 3 wskaźniki.` na dolnym pasku statusu.

2. **Ćwiczenie łączące FXML z Javą (`fx:id`, `@FXML`, `onAction`), pasek filtrów (`hgrow`) i porównanie `FlowPane` z `TilePane`**
   - **Ćwiczenie z `onAction`:**
     - **Plik:** `src/main/resources/fxml/main-view.fxml` → wewnątrz `<VBox spacing="8">` w `<top>`: zmienić tymczasowo tekst etykiety tytułu na `"EkoPanel — test FXML"`, a bezpośrednio pod nią **dopisać** przycisk `<Button text="Sprawdź połączenie FXML" onAction="#onTestFxml"/>`.
     - **Plik:** `MainController.java` → wewnątrz klasy `MainController`: **dopisać** metodę `@FXML private void onTestFxml() { statusLabel.setText("FXML działa"); }`.
     - Uruchomić `javafx:run`: w nagłówku widoczny jest zmieniony tekst `"EkoPanel — test FXML"`, a kliknięcie przycisku zmienia tekst dolnego paska statusu na **`FXML działa`**.
   - **Docelowa sekcja górna (`MenuBar`, pasek filtrów z `HBox.hgrow` oraz siatka `TilePane`):**
     - **Plik:** `MainController.java` → **usunąć** próbną metodę `onTestFxml()`, a pod polem `statusLabel` **dopisać** pola górnego paska (importy `javafx.scene.control.*`, `javafx.scene.layout.TilePane` oraz `pl.uczelnia.ekopanel.model.Indicator`):
       `@FXML private MenuBar menuBar;`, `@FXML private TilePane kpiPane;`, `@FXML private ComboBox<Indicator> filterIndicatorCombo;`, `@FXML private ComboBox<Region> filterRegionCombo;` oraz `@FXML private Button detailsButton;`. Zaimportować `pl.uczelnia.ekopanel.model.Region`.
     - **Plik:** `src/main/resources/fxml/main-view.fxml` → **zastąpić** całą sekcję `<top>...</top>` układem zawierającym `MenuBar`, pasek filtrów `FlowPane` oraz siatkę czterech kafelków próbnych:

       <figure class="code-example" markdown="1">
       <figcaption>Sekcja &lt;top&gt; w src/main/resources/fxml/main-view.fxml (zastąpić dotychczasowe &lt;top&gt;)</figcaption>

       ```xml
       <top>
           <VBox spacing="8">
               <MenuBar fx:id="menuBar"/>
               <VBox spacing="10">
                   <padding><Insets top="2" right="12" bottom="8" left="12"/></padding>

                   <FlowPane hgap="24" vgap="6" alignment="CENTER_LEFT" styleClass="filter-toolbar">
                       <HBox fx:id="indicatorFilterGroup" spacing="8" alignment="CENTER_LEFT" prefWidth="505">
                           <Label text="Wskaźnik GUS:" styleClass="toolbar-label"/>
                           <ComboBox fx:id="filterIndicatorCombo" prefWidth="220" maxWidth="Infinity"
                                     HBox.hgrow="ALWAYS" promptText="Wybierz wskaźnik GUS"/>
                       </HBox>
                       <HBox spacing="8" alignment="CENTER_LEFT">
                           <Label text="Województwo:" styleClass="toolbar-label"/>
                           <ComboBox fx:id="filterRegionCombo" prefWidth="265" promptText="Wszystkie województwa"/>
                       </HBox>
                       <Button fx:id="detailsButton" text="Szczegóły regionu (Ctrl+D)…" styleClass="btn-primary"/>
                   </FlowPane>

                   <TilePane fx:id="kpiPane" hgap="12" vgap="10" prefColumns="4" tileAlignment="TOP_LEFT">
                       <Label text="LICZBA OBSERWACJI: 25"/>
                       <Label text="ŚREDNIA I MEDIANA: 4,73 % / 4,30 %"/>
                       <Label text="MIN – MAX: 2,70 % – 9,10 %"/>
                       <Label text="ODCHYLENIE S / D: s = 1,66 % · d = 1,23 %"/>
                   </TilePane>
               </VBox>
           </VBox>
       </top>
       ```

       </figure>

     - **Dwa szybkie sprawdzenia układu:**
       1. Usunąć `HBox.hgrow="ALWAYS"` z listy `filterIndicatorCombo` i uruchomić aplikację. Lista ma teraz szerokość `220`. Przywrócić atrybut i uruchomić ponownie. Lista wypełnia wolne miejsce obok etykiety `Wskaźnik GUS:`.
       2. Tymczasowo zamienić `<TilePane fx:id="kpiPane" ...>` na `<FlowPane hgap="12" vgap="10">` i zwęzić okno do `520 px` (kafelki mają nierówne szerokości zależne od długości napisu), po czym przywrócić `<TilePane fx:id="kpiPane" ...>` z listingu powyżej.
   - **Sprawdzenie:** na szerokim pasku widać dwie listy wyboru i przycisk szczegółów. Po zwężeniu okna druga grupa kontrolek przechodzi do następnego wiersza.

3. **Część centralna `StackPane`: `SplitPane` (lewy panel formularza + prawy `TabPane`) i nakładka `loadingOverlay`**
   - **Plik:** `src/main/resources/fxml/main-view.fxml` → pomiędzy `</top>` a `<bottom>`: **dopisać** sekcję `<center>` dzielącą obszar roboczy za pomocą `SplitPane` na lewy panel formularza i prawy zespół zakładek `TabPane`:

     <figure class="code-example" markdown="1">
     <figcaption>Sekcja &lt;center&gt; dopisywana w src/main/resources/fxml/main-view.fxml</figcaption>

     ```xml
     <center>
         <StackPane>
             <SplitPane fx:id="dataSplit" dividerPositions="0.29" styleClass="workspace-split">
                 <items>
                     <ScrollPane fx:id="formScroll" fitToWidth="true" styleClass="card-panel">
                         <content>
                             <VBox spacing="12">
                                 <padding><Insets top="12" right="12" bottom="12" left="12"/></padding>
                                 <Label text="Dodaj / edytuj obserwację GUS BDL" styleClass="section-title"/>
                             </VBox>
                         </content>
                     </ScrollPane>

                     <TabPane fx:id="tabs" tabClosingPolicy="ALL_TABS">
                         <tabs>
                             <Tab fx:id="dataTab" closable="false" text="Tabela obserwacji (0)">
                                 <content>
                                     <VBox/>
                                 </content>
                             </Tab>
                             <Tab closable="false" text="Wykres szeregu czasowego">
                                 <content>
                                     <VBox fx:id="chartBox" spacing="10">
                                         <padding><Insets top="12" right="12" bottom="12" left="12"/></padding>
                                     </VBox>
                                 </content>
                             </Tab>
                         </tabs>
                         <fx:define>
                             <Tab fx:id="calculatorTab" closable="true" text="Kalkulator dynamiki">
                                 <content>
                                     <VBox fx:id="calculatorBox" spacing="12">
                                         <padding><Insets top="16" right="16" bottom="16" left="16"/></padding>
                                     </VBox>
                                 </content>
                             </Tab>
                         </fx:define>
                     </TabPane>
                 </items>
             </SplitPane>

             <VBox fx:id="loadingOverlay" alignment="CENTER" spacing="8"
                   visible="false" managed="false" styleClass="loading-overlay">
                 <ProgressIndicator maxWidth="48" maxHeight="48"/>
                 <Label text="Przetwarzanie danych GUS BDL…" style="-fx-text-fill: white; -fx-font-weight: bold;"/>
             </VBox>
         </StackPane>
     </center>
     ```

     </figure>

   - **Plik:** `MainController.java` → pod istniejącymi polami `@FXML`: **dopisać** pola `@FXML private TabPane tabs;`, `@FXML private Tab dataTab;`, `@FXML private Tab calculatorTab;`, `@FXML private SplitPane dataSplit;`, `@FXML private VBox chartBox;`, `@FXML private VBox calculatorBox;` oraz `@FXML private VBox loadingOverlay;` (import `javafx.scene.layout.VBox` — nie stosować importu z gwiazdką `javafx.scene.layout.*`, aby w dalszych krokach uniknąć kolizji nazwy `javafx.scene.layout.Region` z rekordem domenowym `Region`).
   - **Sprawdzenie:** po lewej widać nagłówek formularza, po prawej dwie zakładki `Tabela obserwacji (0)` i `Wykres szeregu czasowego`. `fx:define` przygotowuje kalkulator do otwarcia z menu w zadaniu 2.4.

4. **Równomierne rozciąganie kafelków `kpiPane` na całą szerokość okna**
   - Domyślny `TilePane` dobiera szerokość kafelka wyłącznie do jego zawartości i pozostawia pustą przestrzeń po prawej stronie szerokiego okna. Aby 4 karty wypełniały 100% szerokości okna przy dużym rozmiarze, a przy zwężaniu zawijały się do 2 lub 1 kolumny, w `MainController.java` **dopisać** metodę pomocniczą `updateKpiTileWidth(double paneWidth)`:

     <figure class="code-example" markdown="1">
     <figcaption>Dopasowanie szerokości kafelków TilePane dopisywane w MainController.java</figcaption>

     ```java
     private void updateKpiTileWidth(double paneWidth) {
         if (paneWidth <= 40) return;
         double hgap = kpiPane.getHgap();
         int cols = paneWidth >= 990 ? 4 : (paneWidth >= 540 ? 2 : 1);
         kpiPane.setPrefColumns(cols);
         double tileW = Math.floor((paneWidth - (cols - 1) * hgap - 2) / cols);
         kpiPane.setPrefTileWidth(Math.max(160, tileW));
     }
     ```

     </figure>

     *(Nasłuchiwacz `kpiPane.widthProperty()` zostanie podpięty w metodzie `initialize()` w Zadaniu 2.3).*

**Wynik:** okno uruchamia się przez `javafx:run`, a dwukolumnowa struktura obszaru roboczego pochodzi w całości z pliku FXML.

## Zadanie 2.3. Reużywalny komponent `MetricCard` (`fx:root` + `/fxml/metric-card.fxml`)

🎬 **[Otwórz animowaną miniinstrukcję: Wzorzec fx:root dla komponentu MetricCard](poradnik.html#fxroot)** · 📚 [Wprowadzenie do FXML (`fx:root`)](https://openjfx.io/javadoc/27/javafx.fxml/javafx/fxml/doc-files/introduction_to_fxml.html)

<details markdown="1">
<summary><strong>Jak działa konstrukcja fx:root i właściwość StringProperty w JavaFX?</strong></summary>

Wzorzec `<fx:root type="javafx.scene.layout.VBox">` pozwala zdefiniować własny komponent JavaFX (`MetricCard extends VBox`), który ładuje swój układ z `/fxml/metric-card.fxml`, ustawiając w konstruktorze `loader.setRoot(this)` oraz `loader.setController(this)`.

- **Brak `fx:controller` w szablonie:** W pliku `metric-card.fxml` nie umieszcza się atrybutu `fx:controller`, ponieważ kontrolerem jest sama instancja `this` przekazywana w kodzie Javy (jednoczesne podanie obu zgłasza `LoadException: Controller value already specified`).
- **Właściwość `StringProperty` i konwencja JavaFX Beans:** Powiązanie `titleLabel.textProperty().bind(title)` automatycznie aktualizuje tekst etykiety przy każdej zmianie właściwości. Udostępnienie publicznego konstruktora bezargumentowego (bez `throws`) oraz metod `getTitle()`, `setTitle(String)` i `titleProperty()` sprawia, że w `main-view.fxml` można ustawiać tytuł bezpośrednio atrybutem XML: `<MetricCard fx:id="meanCard" title="ŚREDNIA I MEDIANA"/>`.

</details>

1. **Utworzenie szablonu widoku karty (`metric-card.fxml`)**
   - **Plik:** `src/main/resources/fxml/metric-card.fxml` — utworzyć nowy plik XML z korzeniem `<fx:root>` i trzema etykietami:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/resources/fxml/metric-card.fxml (nowy plik)</figcaption>

     ```xml
     <?xml version="1.0" encoding="UTF-8"?>
     <?import javafx.geometry.Insets?>
     <?import javafx.scene.control.Label?>
     <?import javafx.scene.layout.VBox?>

     <fx:root type="javafx.scene.layout.VBox" xmlns="http://javafx.com/javafx/27"
              xmlns:fx="http://javafx.com/fxml/1"
              styleClass="metric-card" spacing="4">
         <padding>
             <Insets top="10" right="14" bottom="10" left="14"/>
         </padding>
         <Label fx:id="titleLabel" styleClass="metric-title"/>
         <Label fx:id="valueLabel" text="—" wrapText="true" styleClass="metric-value"/>
         <Label fx:id="subtitleLabel" text="Brak danych" wrapText="true" styleClass="metric-subtitle"/>
     </fx:root>
     ```

     </figure>

2. **Utworzenie klasy komponentu (`MetricCard.java`)**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/fx/MetricCard.java` — utworzyć klasę komponentu łączącą szablon FXML z właściwością `title` oraz metodą `setMetric`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/fx/MetricCard.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.fx;

     import java.io.IOException;
     import java.io.UncheckedIOException;
     import javafx.beans.property.SimpleStringProperty;
     import javafx.beans.property.StringProperty;
     import javafx.fxml.FXML;
     import javafx.fxml.FXMLLoader;
     import javafx.scene.control.Label;
     import javafx.scene.layout.VBox;

     public class MetricCard extends VBox {
         @FXML private Label titleLabel;
         @FXML private Label valueLabel;
         @FXML private Label subtitleLabel;

         private final StringProperty title = new SimpleStringProperty(this, "title", "");

         public MetricCard() {
             FXMLLoader loader = new FXMLLoader(getClass().getResource("/fxml/metric-card.fxml"));
             loader.setRoot(this);
             loader.setController(this);
             try {
                 loader.load();
             } catch (IOException ex) {
                 throw new UncheckedIOException("Nie udało się wczytać metric-card.fxml", ex);
             }
             setMaxWidth(Double.MAX_VALUE);
             titleLabel.textProperty().bind(title);
         }

         public String getTitle() { return title.get(); }
         public void setTitle(String value) { title.set(value); }
         public StringProperty titleProperty() { return title; }

         public void setMetric(String valueText, String subtitleText) {
             valueLabel.setText(valueText);
             subtitleLabel.setText(subtitleText);
         }
     }
     ```

     </figure>

3. **Osadzenie czterech instancji w `main-view.fxml` i sprawdzenie niezależności właściwości `title`**
   - **Plik:** `src/main/resources/fxml/main-view.fxml` → pod istniejącymi instrukcjami `<?import ...?>` na początku pliku: **dopisać** `<?import pl.uczelnia.ekopanel.fx.MetricCard?>`.
   - **Plik:** `src/main/resources/fxml/main-view.fxml` → wewnątrz `<TilePane fx:id="kpiPane" ...>`: **zastąpić** cztery tymczasowe etykiety `<Label>` czterema instancjami komponentu `<MetricCard>`:

     <figure class="code-example" markdown="1">
     <figcaption>Karty KPI wewnątrz TilePane w main-view.fxml (zastąpić zawartość kpiPane)</figcaption>

     ```xml
     <TilePane fx:id="kpiPane" hgap="12" vgap="10" prefColumns="4" tileAlignment="TOP_LEFT">
         <MetricCard fx:id="countCard" title="LICZBA OBSERWACJI" maxWidth="Infinity"/>
         <MetricCard fx:id="meanCard" title="ŚREDNIA I MEDIANA" maxWidth="Infinity"/>
         <MetricCard fx:id="medianCard" title="MIN – MAX" maxWidth="Infinity"/>
         <MetricCard fx:id="sdCard" title="ODCHYLENIE S / D" maxWidth="Infinity"/>
     </TilePane>
     ```

     </figure>

   - **Plik:** `MainController.java` → **dopisać** cztery pola `@FXML private MetricCard countCard, meanCard, medianCard, sdCard;` oraz metodę inicjalizującą z nasłuchiwaczem szerokości `kpiPane`:

     <figure class="code-example" markdown="1">
     <figcaption>Pola kart i metoda initialize() dopisywane w MainController.java</figcaption>

     ```java
     @FXML private MetricCard countCard;
     @FXML private javafx.scene.layout.HBox indicatorFilterGroup;
     @FXML private MetricCard meanCard;
     @FXML private MetricCard medianCard;
     @FXML private MetricCard sdCard;

     @FXML
     private void initialize() {
         countCard.setMetric("—", "Brak danych");
         meanCard.setMetric("—", "Brak danych");
         medianCard.setMetric("—", "Brak danych");
         sdCard.setMetric("—", "Brak danych");
         indicatorFilterGroup.prefWidthProperty().bind(javafx.beans.binding.Bindings.min(505,
                 root.widthProperty().subtract(66)));
         kpiPane.widthProperty().addListener((obs, oldW, newW) -> updateKpiTileWidth(newW.doubleValue()));
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `javafx:run` — pod paskiem filtrów pojawiają się cztery równe karty rozciągnięte na całą szerokość okna z tytułami z pliku FXML i wartością `"—"`. Następnie w `main-view.fxml` zmienić tymczasowo atrybut `title` wyłącznie na drugiej karcie (`meanCard`) na `title="ŚREDNIA ARYTMETYCZNA"`, ponownie uruchomić `javafx:run` i potwierdzić, że zmienił się tytuł **tylko tej jednej instancji**; po sprawdzeniu przywrócić `title="ŚREDNIA I MEDIANA"`.

4. **Sprawdzenie komponentu przy pustym stanie i zwężeniu okna**
   - W `MainController.initialize()` zmienić tymczasowo wywołanie dla drugiej karty na `meanCard.setMetric("6 562,80 PLN / 6 490,00 PLN", "AVG_WAGE")`, pozostawiając `countCard.setMetric("—", "Brak danych")`.
   - **Sprawdzenie:** uruchomić `javafx:run` i zwęzić okno z `1240 px` do `480 px` — karty w `TilePane` zawijają się z 4 kolumn do 2, a następnie 1 kolumny, natomiast kwota `6 562,80 PLN` pozostaje w pełni czytelna bez ucinania cyfr. Po sprawdzeniu przywrócić `meanCard.setMetric("—", "Brak danych")`.

**Wynik:** cztery karty KPI w nagłówku są niezależnymi instancjami jednego reużywalnego komponentu FXML wypełniającymi równomiernie szerokość okna.

## Zadanie 2.4. Formularz `GridPane`, `TableView` oraz rozbudowane `MenuBar` i `ContextMenu`

📚 [Javadoc `MenuBar`](https://openjfx.io/javadoc/27/javafx.controls/javafx/scene/control/MenuBar.html) · [Javadoc `TableView`](https://openjfx.io/javadoc/27/javafx.controls/javafx/scene/control/TableView.html) · [Rozwiązywanie odwołań `$` w FXML](https://openjfx.io/javadoc/27/javafx.fxml/javafx/fxml/doc-files/introduction_to_fxml.html#variable_resolution)

<details markdown="1">
<summary><strong>Mnemoniki (<code>_</code>), skróty <code>Shortcut+</code>, kolejność odwołań <code>$id</code> oraz siatka <code>GridPane</code> w FXML</strong></summary>

- **Mnemoniki i skróty klawiszowe:** Przy `mnemonicParsing="true"` znak `_` przed literą wyznacza mnemonik otwierany z klawiszem `Alt` (`_Plik` → `Alt+P`, `P_omoc` → `Alt+O`). W atrybucie `accelerator="Shortcut+O"` słowo `Shortcut` automatycznie oznacza `Ctrl` w Windows/Linux i `Cmd` w macOS, a cyfry zapisuje się jako `Shortcut+1`, `Shortcut+2` i `Shortcut+3`.
- **Jednoprzebiegowe rozwiązywanie zmiennych `$nazwa` w FXML:** Znak `$` (w `toggleGroup="$themeGroup"` oraz `labelFor="$yearField"`) wskazuje istniejący w przestrzeni nazw obiekt o danym `fx:id`. Ponieważ `FXMLLoader` czyta plik XML z góry na dół w jednym przebiegu, element posiadający `fx:id="yearField"` **musi być zadeklarowany w pliku XML wcześniej** niż odwołująca się do niego etykieta z `labelFor="$yearField"`. W `GridPane` kolejność znaczników w XML nie wpływa na układ na ekranie, ponieważ o położeniu wizualnym decydują atrybuty `GridPane.rowIndex` oraz `GridPane.columnIndex`.
- **Ograniczenia kolumn w `GridPane`:** W sekcji `<columnConstraints>` pierwsza `<ColumnConstraints hgrow="NEVER"/>` utrzymuje stałą szerokość etykiet, a druga `<ColumnConstraints hgrow="ALWAYS"/>` rozciąga kolumnę pól wejściowych (`ComboBox` wymaga dodatkowo `maxWidth="Infinity"`).

</details>

Rozbudowę paska menu, formularza i tabeli należy wykonać w czterech małych uruchomieniach.

1. **Pierwsza działająca akcja w `MenuBar` (`Pomoc → O programie EkoPanel`)**
   - **Plik:** `src/main/resources/fxml/main-view.fxml` → w sekcji `<top>`: **zastąpić** pusty znacznik `<MenuBar fx:id="menuBar"/>` paskiem z jednym menu `P_omoc`:

     <figure class="code-example" markdown="1">
     <figcaption>Pierwsze menu w main-view.fxml (zastąpić &lt;MenuBar fx:id="menuBar"/&gt;)</figcaption>

     ```xml
     <MenuBar fx:id="menuBar">
         <menus>
             <Menu text="P_omoc" mnemonicParsing="true">
                 <items>
                     <MenuItem text="O programie EkoPanel" onAction="#onAbout"/>
                 </items>
             </Menu>
         </menus>
     </MenuBar>
     ```

     </figure>

   - **Plik:** `MainController.java` → wewnątrz klasy: **dopisać** metodę `onAbout()` (import `javafx.scene.control.Alert`):

     <figure class="code-example" markdown="1">
     <figcaption>Metoda onAbout() dopisywana w MainController.java</figcaption>

     ```java
     @FXML
     private void onAbout() {
         Alert info = new Alert(Alert.AlertType.INFORMATION);
         info.initOwner(root.getScene().getWindow());
         info.setTitle("O programie EkoPanel");
         info.setHeaderText("EkoPanel — Bank Danych Lokalnych GUS");
         info.setContentText("Trzy encje: Region, Indicator, Observation.\nŚrodowisko: JDK "
                 + System.getProperty("java.version") + ", JavaFX 27.");
         info.showAndWait();
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `javafx:run`, nacisnąć `Alt+O` i wybrać `O programie EkoPanel` — otwiera się okno dialogowe z opisem zbioru i wersją JDK 27.

2. **Pełny pasek czterech menu (`_Plik`, `_Dane GUS`, `_Widok`, `P_omoc`) i przełączanie zakładek**
   - **Plik:** `src/main/resources/fxml/main-view.fxml` → **zastąpić** blok `<MenuBar fx:id="menuBar">...</MenuBar>` pełną definicją czterech menu:

     <figure class="code-example" markdown="1">
     <figcaption>Pełny pasek MenuBar w src/main/resources/fxml/main-view.fxml</figcaption>

     ```xml
     <MenuBar fx:id="menuBar">
         <menus>
             <Menu text="_Plik" mnemonicParsing="true">
                 <MenuItem text="Importuj pakiet GUS CSV…" accelerator="Shortcut+O" onAction="#onImport"/>
                 <MenuItem text="Zakończ" accelerator="Shortcut+Q" onAction="#onExit"/>
             </Menu>
             <Menu text="_Dane GUS" mnemonicParsing="true">
                 <MenuItem text="Nowa obserwacja" accelerator="Shortcut+N" onAction="#onNew"/>
                 <MenuItem text="Zapisz" accelerator="Shortcut+S" onAction="#onSave"/>
                 <MenuItem text="Szczegóły regionu…" accelerator="Shortcut+D" onAction="#onShowRegionDetails"/>
             </Menu>
             <Menu text="_Widok" mnemonicParsing="true">
                 <MenuItem text="Tabela obserwacji" accelerator="Shortcut+1" onAction="#onShowDataTab"/>
                 <MenuItem text="Wykres szeregu czasowego" accelerator="Shortcut+2" onAction="#onShowChartTab"/>
                 <MenuItem text="Kalkulator dynamiki" accelerator="Shortcut+3" onAction="#onShowCalculatorTab"/>
                 <Menu text="Motyw">
                     <fx:define><ToggleGroup fx:id="themeGroup"/></fx:define>
                     <RadioMenuItem fx:id="systemThemeItem" text="Systemowy" toggleGroup="$themeGroup" selected="true" onAction="#onThemeChange"/>
                     <RadioMenuItem fx:id="lightThemeItem" text="Jasny" toggleGroup="$themeGroup" onAction="#onThemeChange"/>
                     <RadioMenuItem fx:id="darkThemeItem" text="Ciemny" toggleGroup="$themeGroup" onAction="#onThemeChange"/>
                 </Menu>
             </Menu>
             <Menu text="P_omoc" mnemonicParsing="true">
                 <items>
                     <MenuItem text="O programie EkoPanel" onAction="#onAbout"/>
                 </items>
             </Menu>
         </menus>
     </MenuBar>
     ```

     </figure>

   - **Plik:** `MainController.java` → **dopisać** pola przełączników motywu oraz metody obsługi pozostałych pozycji menu (metody dla dalszych zadań mają jawne komunikaty tymczasowe na pasku statusu):

     <figure class="code-example" markdown="1">
     <figcaption>Pola i metody obsługi MenuBar dopisywane w MainController.java</figcaption>

     ```java
     @FXML private RadioMenuItem systemThemeItem;
     @FXML private RadioMenuItem lightThemeItem;
     @FXML private RadioMenuItem darkThemeItem;

     @FXML private void onShowDataTab() { tabs.getSelectionModel().select(0); }
     @FXML private void onShowChartTab() { tabs.getSelectionModel().select(1); }
     @FXML private void onShowCalculatorTab() {
         if (!tabs.getTabs().contains(calculatorTab)) tabs.getTabs().add(calculatorTab);
         tabs.getSelectionModel().select(calculatorTab);
     }
     @FXML private void onExit() { javafx.application.Platform.exit(); }

     @FXML private void onNew() { statusLabel.setText("Akcja Nowa — obsługa zostanie dodana w Zadaniu 2.5."); }
     @FXML private void onSave() { statusLabel.setText("Akcja Zapisz — obsługa zostanie dodana w Zadaniu 2.5."); }
     @FXML private void onShowRegionDetails() { statusLabel.setText("Szczegóły regionu — okno zostanie dodane w Zadaniu 2.6."); }
     @FXML private void onImport() { statusLabel.setText("Import CSV — zadanie w tle zostanie dodane w Zadaniu 2.7."); }
     @FXML private void onThemeChange() { statusLabel.setText("Zmiana motywu — obsługa zostanie dodana w Zadaniu 2.8."); }
     ```

     </figure>

   - **Sprawdzenie:** na przycisku `detailsButton` w `main-view.fxml` dopisać `onAction="#onShowRegionDetails"`. Uruchomić `javafx:run`, nacisnąć kolejno `Ctrl+2`, `Ctrl+3` i `Ctrl+1` (zakładki przełączają się), a następnie `Ctrl+S` — na pasku statusu pojawia się komunikat `Akcja Zapisz — obsługa zostanie dodana w Zadaniu 2.5.`.

3. **Formularz `GridPane` w lewej części `dataSplit` i wybór `PL82` oraz `UNEMP_RATE` po kodzie**
   - W `main-view.fxml` odszukać `<ScrollPane fx:id="formScroll" ...>` z zadania 2.2 i **zastąpić cały ten element** poniższym formularzem. W `dataSplit` pozostają dokładnie dwa elementy, `formScroll` oraz `tabs`.

     <figure class="code-example" markdown="1">
     <figcaption>Lewy panel formularza zastępujący istniejący formScroll w main-view.fxml</figcaption>

     ```xml
     <ScrollPane fx:id="formScroll" styleClass="card-panel" fitToWidth="true">
         <content>
             <VBox spacing="10">
                 <padding><Insets top="8" right="8" bottom="8" left="8"/></padding>
                 <Label text="Dodaj / edytuj obserwację GUS BDL" styleClass="section-title"/>
                 <GridPane hgap="8" vgap="8">
                     <columnConstraints>
                         <ColumnConstraints hgrow="NEVER" minWidth="140" halignment="RIGHT"/>
                         <ColumnConstraints hgrow="ALWAYS"/>
                     </columnConstraints>

                     <ComboBox fx:id="regionCombo" minWidth="40" maxWidth="Infinity" GridPane.rowIndex="0" GridPane.columnIndex="1"/>
                     <Label text="_Województwo:" mnemonicParsing="true" labelFor="$regionCombo"/>
                     <ComboBox fx:id="indicatorCombo" minWidth="40" maxWidth="Infinity" GridPane.rowIndex="1" GridPane.columnIndex="1"/>
                     <Label text="W_skaźnik:" mnemonicParsing="true" labelFor="$indicatorCombo" GridPane.rowIndex="1"/>
                     <TextField fx:id="yearField" text="2024" GridPane.rowIndex="2" GridPane.columnIndex="1"/>
                     <Label text="_Rok (1990–2035):" mnemonicParsing="true" labelFor="$yearField" GridPane.rowIndex="2"/>
                     <TextField fx:id="valueField" text="6,10" GridPane.rowIndex="3" GridPane.columnIndex="1"/>
                     <Label text="W_artość (BigDecimal):" mnemonicParsing="true" labelFor="$valueField" GridPane.rowIndex="3"/>
                     <TextField fx:id="unitField" editable="false" GridPane.rowIndex="4" GridPane.columnIndex="1"/>
                     <Label text="Jednostka:" labelFor="$unitField" GridPane.rowIndex="4"/>
                     <TextField text="GUS BDL" editable="false" GridPane.rowIndex="5" GridPane.columnIndex="1"/>
                     <Label text="Źródło:" GridPane.rowIndex="5"/>
                 </GridPane>
                 <CheckBox fx:id="includedBox" text="Dane zweryfikowane w rejestrze GUS" selected="true" wrapText="true"/>
                 <FlowPane hgap="8" vgap="8">
                     <Button fx:id="saveButton" text="Dodaj rekord" styleClass="btn-primary" defaultButton="true" onAction="#onSave"/>
                     <Button fx:id="deleteButton" text="Usuń zaznaczony" onAction="#onDelete"/>
                 </FlowPane>
             </VBox>
         </content>
     </ScrollPane>
     ```

     </figure>

   - **Plik:** `MainController.java` → **dopisać** pola formularza, tymczasową metodę `onDelete()` oraz **zastąpić** metodę `setService(...)` wersją ładującą słowniki i wybierającą domyślnie `PL82` oraz `UNEMP_RATE` po ich kodach (zaimportować `pl.uczelnia.ekopanel.model.Region` — przy podpowiedzi `Alt+Enter` wskazać rekord z pakietu `.model`, a nie klasę `javafx.scene.layout.Region`):

     <figure class="code-example" markdown="1">
     <figcaption>Pola formularza i zaktualizowane setService(...) w MainController.java</figcaption>

     ```java
     @FXML private TextField yearField;
     @FXML private ComboBox<Region> regionCombo;
     @FXML private ComboBox<Indicator> indicatorCombo;
     @FXML private TextField valueField;
     @FXML private CheckBox includedBox;
     @FXML private Button saveButton;
     @FXML private TextField unitField;
     @FXML private Button deleteButton;

     @FXML private void onDelete() { statusLabel.setText("Akcja Usuń — obsługa zostanie dodana w Zadaniu 2.5."); }

     public void setService(ObservationService service) {
         this.service = service;
         var regions = service.findAllRegions();
         var indicators = service.findAllIndicators();
         regionCombo.getItems().setAll(regions);
         regions.stream().filter(r -> "PL82".equals(r.code())).findFirst()
                 .ifPresentOrElse(regionCombo::setValue, () -> regionCombo.getSelectionModel().selectFirst());
         indicatorCombo.getItems().setAll(indicators);
         indicators.stream().filter(i -> "UNEMP_RATE".equals(i.code())).findFirst()
                 .ifPresentOrElse(indicatorCombo::setValue, () -> indicatorCombo.getSelectionModel().selectFirst());
         statusLabel.setText("Gotowe. Słowniki: " + regions.size()
                 + " regionów, " + indicators.size() + " wskaźniki.");
     }
     ```

     </figure>

   - Na końcu `initialize()` dopisać `indicatorCombo.valueProperty().addListener((o, prev, ind) -> unitField.setText(ind == null ? "" : ind.unit()));`. Aby w formularzu wyświetlić sam kod, ustawić `indicatorCombo.setButtonCell(new ListCell<Indicator>() { @Override protected void updateItem(Indicator ind, boolean empty) { super.updateItem(ind, empty); setText(empty || ind == null ? null : ind.code()); } });`.
   - **Sprawdzenie:** formularz pokazuje kolejno `PL82 — Podkarpackie`, `UNEMP_RATE`, `2024`, `6,10`, `%` i `GUS BDL`. Po wyborze `AVG_WAGE` jednostka zmienia się na `PLN`. W pakiecie ćwiczeniowym `included` określa, które obserwacje użytkownik zatwierdził do obliczeń. Kolumna `Weryfikacja` pokazuje tę lokalną decyzję.

4. **Tabela `TableView` z 8 kolumnami i `ContextMenu` w prawej części `dataSplit`**
   - W `main-view.fxml` odszukać `<Tab fx:id="dataTab" ...>`. W jego `<content>` **zastąpić pusty `<VBox/>`** poniższym `TableView`. Przycisk do importu jest już dostępny w menu `Plik`.

     <figure class="code-example" markdown="1">
     <figcaption>Tabela i menu kontekstowe wewnątrz zakładki dataTab w main-view.fxml</figcaption>

     ```xml
     <TableView fx:id="table" VBox.vgrow="ALWAYS">
         <columns>
             <TableColumn fx:id="regionCodeCol" text="Kod" prefWidth="70"/>
             <TableColumn fx:id="regionNameCol" text="Województwo" prefWidth="140"/>
             <TableColumn fx:id="indicatorCol" text="Wskaźnik GUS" prefWidth="130"/>
             <TableColumn fx:id="yearCol" text="Rok" prefWidth="70" styleClass="number-col"/>
             <TableColumn fx:id="valueCol" text="Wartość" prefWidth="100" styleClass="number-col"/>
             <TableColumn fx:id="unitCol" text="Jedn." prefWidth="65"/>
             <TableColumn fx:id="sourceCol" text="Źródło" prefWidth="100"/>
             <TableColumn fx:id="includedCol" text="Weryfikacja" prefWidth="105"/>
         </columns>
         <contextMenu>
             <ContextMenu>
                 <items>
                     <MenuItem text="Edytuj w formularzu" onAction="#onEditSelected"/>
                     <MenuItem text="Szczegóły regionu…" onAction="#onShowRegionDetails"/>
                     <MenuItem text="Pokaż na wykresie" onAction="#onShowOnChart"/>
                     <MenuItem text="Usuń" onAction="#onDelete"/>
                 </items>
             </ContextMenu>
         </contextMenu>
     </TableView>
     ```

     </figure>

   - **Plik:** `MainController.java` → **dopisać** pola 8 kolumn tabeli oraz dwie metody tymczasowe dla `ContextMenu` (importy `java.math.BigDecimal` i `pl.uczelnia.ekopanel.model.Observation`):

     <figure class="code-example" markdown="1">
     <figcaption>Pola TableView i metody ContextMenu dopisywane w MainController.java</figcaption>

     ```java
     @FXML private TableView<Observation> table;
     @FXML private TableColumn<Observation, Integer> yearCol;
     @FXML private TableColumn<Observation, String> regionCodeCol;
     @FXML private TableColumn<Observation, String> regionNameCol;
     @FXML private TableColumn<Observation, String> indicatorCol;
     @FXML private TableColumn<Observation, BigDecimal> valueCol;
     @FXML private TableColumn<Observation, String> unitCol;
     @FXML private TableColumn<Observation, Boolean> includedCol;
     @FXML private TableColumn<Observation, String> sourceCol;

     @FXML private void onEditSelected() { statusLabel.setText("Edycja wiersza — obsługa zostanie dodana w Zadaniu 2.5."); }
     @FXML private void onShowOnChart() { statusLabel.setText("Wykres regionu — obsługa zostanie dodana w Zadaniu 2.7."); }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `javafx:run` — okno dzieli się uchwytem `SplitPane` na formularz i tabelę z 8 nagłówkami kolumn, a kliknięcie prawym przyciskiem myszy na obszarze tabeli otwiera menu kontekstowe.

**Wynik:** formularz i tabela obsługują trzy encje GUS BDL, a wszystkie operacje są dostępne z paska `MenuBar`, skrótów klawiszowych oraz `ContextMenu`.

## Zadanie 2.5. Łańcuch `ObservableList` → `FilteredList` → `SortedList` i CRUD

🎬 **[Otwórz animowaną miniinstrukcję: Przepływ danych przez FilteredList i SortedList](poradnik.html#lists)**

<details markdown="1">
<summary><strong>Przepływ danych w dekoratorach kolekcji, fabryki komórek dla rekordów i recykling TableCell</strong></summary>

W JavaFX filtrowanie i sortowanie tabeli realizuje się za pomocą warstw dekorujących kolekcję obserwowalną bez kopiowania i bez modyfikowania listy źródłowej:

```mermaid
flowchart LR
    M["masterRows (ObservableList)"] --> F["filtered (FilteredList)"]
    F --> S["sorted (SortedList)"]
    S --> T["TableView (widok wierszy)"]
    F --> K["MetricCard"]
    M --> W["LineChart: wskaźnik wykresu i filtr województwa"]
```

- **Jedno źródło prawdy (`masterRows`):** Wszystkie zmiany zbioru danych wykonuje się **wyłącznie** na liście źródłowej `masterRows`, ponieważ `FilteredList` i `SortedList` są widokami tylko do odczytu (`add`/`remove` zgłasza `UnsupportedOperationException`). W odróżnieniu od `JTable` ze Swinga metoda `table.getSelectionModel().getSelectedItem()` zwraca bezpośrednio zaznaczony rekord `Observation`, bez ręcznego przeliczania indeksów widoku.
- **Fabryki wartości dla rekordów Javy (`record`) i recykling komórek:** Rekord `Observation` udostępnia akcesory bez przedrostka `get` (`year()`, `value()`, `included()`), dlatego w `setCellValueFactory` stosuje się wyrażenia lambda z `ReadOnlyObjectWrapper` / `SimpleStringProperty`. Kontrolka `TableView` wielokrotnie wykorzystuje (*recyklinguje*) te same instancje `TableCell` podczas przewijania, więc w nadpisanej metodzie `updateItem(item, empty)` należy zawsze wywołać `super.updateItem(item, empty)` i dla `empty || item == null` jawnie wyczyścić `setText(null)` oraz `setGraphic(null)`.
- **Interpretacja ekonomiczna kart KPI przy wielu wskaźnikach:** Średnia arytmetyczna obliczona łącznie ze stóp procentowych (`%`) i wynagrodzeń w złotych (`PLN`) nie ma sensu ekonomicznego. Dlatego przy wybranej opcji `"Wszystkie wskaźniki"` tabela prezentuje pełny zbiór obserwacji, karta `countCard` wyświetla ich liczbę, a trzy pozostałe karty miar wyświetlają `"—"` z komunikatem `"Wybierz jeden wskaźnik"`.
- **Rozdział formatu prezentacji (`6 980,00`) od formatu edycji (`6980,00`):** Polski `NumberFormat` (`pl-PL`) grupuje tysiące za pomocą spacji nierozdzielającej (`U+00A0`, np. `6 980,00`), podczas gdy metoda `Numbers.parseDecimal` z Lab 1 usuwa zwykłe spacje ASCII. Dlatego do wyświetlania komórek i kart służy `nf.format(...)`, natomiast do wypełniania pól tekstowych formularza i edytora komórki należy używać osobnej metody `formatForEdit(...)` zwracającej czysty zapis `6980,00` bez separatora tysięcy.

</details>

Obsługę danych w `MainController` należy wdrażać w pięciu kolejno uruchamianych etapach.

1. **Podłączenie łańcucha kolekcji, wspólnego formattera `nf`, fabryk kolumn i jednego wiersza kontrolnego**
   - **Plik:** `MainController.java` → na poziomie pól klasy (pod `private ObservationService service;`): **dopisać** kolekcje, mapy słownikowe, serwis statystyczny, pole `NumberFormat nf` do prezentacji, metodę `formatForEdit(...)` do pól edycji oraz metodę `reloadDictionaries()` (wymagane importy: `java.math.RoundingMode`, `java.text.NumberFormat`, `java.util.*`, `javafx.beans.property.*`, `javafx.collections.*`, `javafx.collections.transformation.*`, `pl.uczelnia.ekopanel.model.Statistics`, `pl.uczelnia.ekopanel.service.*`):

     <figure class="code-example" markdown="1">
     <figcaption>Pola danych, formatowanie kwot i metoda reloadDictionaries() dopisywane w MainController.java</figcaption>

     ```java
     private final ObservableList<Observation> masterRows = FXCollections.observableArrayList();
     private final FilteredList<Observation> filtered = new FilteredList<>(masterRows, r -> true);
     private final SortedList<Observation> sorted = new SortedList<>(filtered);
     private final Map<String, Region> regionsByCode = new HashMap<>();
     private final Map<String, Indicator> indicatorsByCode = new HashMap<>();
     private final StatisticsService statisticsService = new StatisticsService();
     private final NumberFormat nf = createDecimalFormat();

     private static NumberFormat createDecimalFormat() {
         NumberFormat format = NumberFormat.getNumberInstance(Locale.of("pl", "PL"));
         format.setMinimumFractionDigits(2);
         format.setMaximumFractionDigits(2);
         return format;
     }

     private static String formatForEdit(BigDecimal value) {
         return value == null ? ""
                 : value.setScale(2, RoundingMode.HALF_UP).toPlainString().replace('.', ',');
     }

     private void reloadDictionaries() {
         regionsByCode.clear();
         for (Region r : service.findAllRegions()) {
             regionsByCode.put(r.code(), r);
         }
         indicatorsByCode.clear();
         for (Indicator ind : service.findAllIndicators()) {
             indicatorsByCode.put(ind.code(), ind);
         }
         regionCombo.getItems().setAll(service.findAllRegions());
         service.findAllRegions().stream().filter(r -> "PL82".equals(r.code())).findFirst()
                 .ifPresentOrElse(regionCombo::setValue, () -> regionCombo.getSelectionModel().selectFirst());

         indicatorCombo.getItems().setAll(service.findAllIndicators());
         service.findAllIndicators().stream().filter(i -> "UNEMP_RATE".equals(i.code())).findFirst()
                 .ifPresentOrElse(indicatorCombo::setValue, () -> indicatorCombo.getSelectionModel().selectFirst());
     }
     ```

     </figure>

   - **Plik:** `MainController.java` → na końcu istniejącej metody `initialize()` (pod czterema wywołaniami `setMetric("—", "Brak danych")`): **dopisać** konfigurację `sorted`, przypisanie danych do `table` oraz fabryki 8 kolumn:

     <figure class="code-example" markdown="1">
     <figcaption>Fragment dopisywany na końcu metody MainController.initialize()</figcaption>

     ```java
     sorted.comparatorProperty().bind(table.comparatorProperty());
     table.setItems(sorted);

     yearCol.setCellValueFactory(c -> new ReadOnlyObjectWrapper<>(c.getValue().year()));
     regionCodeCol.setCellValueFactory(c -> new SimpleStringProperty(c.getValue().regionCode()));
     regionNameCol.setCellValueFactory(c -> {
         Region r = regionsByCode.get(c.getValue().regionCode());
         return new SimpleStringProperty(r != null ? r.name() : c.getValue().regionCode());
     });
     indicatorCol.setCellValueFactory(c -> new SimpleStringProperty(c.getValue().indicatorCode()));
     valueCol.setCellValueFactory(c -> new ReadOnlyObjectWrapper<>(c.getValue().value()));
     unitCol.setCellValueFactory(c -> {
         Indicator ind = indicatorsByCode.get(c.getValue().indicatorCode());
         return new SimpleStringProperty(ind != null ? ind.unit() : "");
     });
     sourceCol.setCellValueFactory(c -> new SimpleStringProperty("GUS BDL"));
     includedCol.setCellValueFactory(c -> new SimpleBooleanProperty(c.getValue().included()));

     valueCol.setCellFactory(col -> new TableCell<>() {
         @Override
         protected void updateItem(BigDecimal item, boolean empty) {
             super.updateItem(item, empty);
             setText(empty || item == null ? null : nf.format(item));
         }
     });
     ```

     </figure>

   - **Plik:** `MainController.java` → **zastąpić** metodę `setService(...)` wersją wywołującą `reloadDictionaries()` i dodającą jeden startowy rekord kontrolny, aby od razu zweryfikować renderowanie wiersza w tabeli:

     <figure class="code-example" markdown="1">
     <figcaption>Zaktualizowana metoda setService(...) w MainController.java</figcaption>

     ```java
     public void setService(ObservationService service) {
         this.service = service;
         reloadDictionaries();
         if (service.findAllObservations().isEmpty()) {
             service.save(new Observation(null, 2024, "PL82", "UNEMP_RATE", new BigDecimal("6.10"), true));
         }
         masterRows.setAll(service.findAllObservations());
         statusLabel.setText("Gotowe. Rekordów w pamięci: " + masterRows.size() + ".");
     }
     ```

     </figure>

   - **Sprawdzenie:** pierwszy wiersz tabeli zawiera `PL82 | Podkarpackie | UNEMP_RATE | 2024 | 6,10 | % | GUS BDL | true`. W punkcie 5 flagę logiczną zastąpi tekst `Tak` lub `Nie`.

2. **Dodawanie i edycja obserwacji przez formularz (`onNew`, `onSave`, `onEditSelected`)**
   - **Plik:** `MainController.java` → na końcu metody `initialize()`: **dopisać** nasłuchiwacz zaznaczenia wiersza wypełniający formularz:
     `table.getSelectionModel().selectedItemProperty().addListener((obs, oldRow, newRow) -> { if (newRow != null) fillForm(newRow); });`
   - **Plik:** `MainController.java` → **dopisać** pole `private Long editedId = null;`, metody pomocnicze `fillForm(...)` i `showError(...)`, a następnie **zastąpić** tymczasowe metody `onNew()`, `onSave()` oraz `onEditSelected()` poniższym kodem:

     <figure class="code-example" markdown="1">
     <figcaption>Obsługa formularza (zastąpić onNew, onSave i onEditSelected w MainController.java)</figcaption>

     ```java
     private Long editedId = null;

     private void fillForm(Observation obs) {
         editedId = obs.id();
         saveButton.setText("Zapisz zmiany");
         yearField.setText(String.valueOf(obs.year()));
         Region reg = regionsByCode.get(obs.regionCode());
         if (reg != null) regionCombo.setValue(reg);
         Indicator ind = indicatorsByCode.get(obs.indicatorCode());
         if (ind != null) indicatorCombo.setValue(ind);
         valueField.setText(formatForEdit(obs.value()));
         includedBox.setSelected(obs.included());
     }

     private void showError(String message) {
         statusLabel.setText("Błąd: " + message);
         Alert alert = new Alert(Alert.AlertType.ERROR, message);
         alert.initOwner(root.getScene().getWindow());
         alert.setHeaderText("Błąd danych");
         alert.showAndWait();
     }

     @FXML
     private void onEditSelected() {
         Observation selected = table.getSelectionModel().getSelectedItem();
         if (selected != null) {
             fillForm(selected);
             valueField.requestFocus();
         }
     }

     @FXML
     private void onNew() {
         editedId = null;
         saveButton.setText("Dodaj rekord");
         table.getSelectionModel().clearSelection();
         yearField.setText("2025");
         valueField.setText("5,80");
         includedBox.setSelected(true);
         statusLabel.setText("Tryb nowej obserwacji.");
     }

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
             service.save(new Observation(editedId, year, region.code(),
                     indicator.code(), value, includedBox.isSelected()));
             masterRows.setAll(service.findAllObservations());
             editedId = null;
             saveButton.setText("Dodaj rekord");
             table.getSelectionModel().clearSelection();
             statusLabel.setText("Zapisano obserwację.");
         } catch (IllegalArgumentException ex) {
             showError(ex.getMessage());
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** nacisnąć `Ctrl+N`, sprawdzić `2025 / PL82 / UNEMP_RATE / 5,80` i kliknąć `Dodaj rekord`. Zaznaczyć nowy wiersz, wpisać `5,60` i kliknąć `Zapisz zmiany`. W tabeli widać `5,60`. Ponownie nacisnąć `Ctrl+N` i kliknąć `Dodaj rekord`. Pojawia się komunikat `Obserwacja dla tego roku, regionu i wskaźnika już istnieje.`.

3. **Usuwanie obserwacji z reaktywnym wiązaniem `disableProperty` (`onDelete`)**
   - **Plik:** `MainController.java` → na końcu metody `initialize()`: **dopisać** wiązanie blokujące przycisk `Usuń zaznaczony` przy braku zaznaczenia:
     `deleteButton.disableProperty().bind(table.getSelectionModel().selectedItemProperty().isNull());`
   - **Plik:** `MainController.java` → **zastąpić** tymczasową metodę `onDelete()` poniższą implementacją (import `javafx.scene.control.ButtonType`):

     <figure class="code-example" markdown="1">
     <figcaption>Metoda onDelete() zastępowana w MainController.java</figcaption>

     ```java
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
         if (confirm.showAndWait().orElse(ButtonType.CANCEL) == ButtonType.OK) {
             service.delete(selected.id());
             masterRows.setAll(service.findAllObservations());
             onNew();
             statusLabel.setText("Usunięto obserwację.");
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `javafx:run` — dopóki żaden wiersz nie jest zaznaczony, przycisk `Usuń zaznaczony` jest nieaktywny. Zaznaczyć wiersz `2024 / PL82` i kliknąć `Usuń zaznaczony` → `OK` — wiersz znika z tabeli, a przycisk `Usuń zaznaczony` ponownie ulega zablokowaniu.

4. **Filtrowanie wielokryterialne i karty `MetricCard` (`updateFilter`, `refreshSummary`)**
   - **Plik:** `MainController.java` → na końcu metody `reloadDictionaries()`: **dopisać** konfigurację listy `filterIndicatorCombo` z pozycją `null` reprezentującą `"Wszystkie wskaźniki"` oraz domyślnym wyborem `UNEMP_RATE` po kodzie (import `javafx.scene.control.ListCell`):

     <figure class="code-example" markdown="1">
     <figcaption>Konfiguracja filterIndicatorCombo dopisywana na końcu reloadDictionaries()</figcaption>

     ```java
     List<Indicator> filterOptions = new ArrayList<>();
     filterOptions.add(null);
     filterOptions.addAll(service.findAllIndicators());
     filterIndicatorCombo.getItems().setAll(filterOptions);
     filterIndicatorCombo.setButtonCell(new ListCell<>() {
         @Override protected void updateItem(Indicator item, boolean empty) {
             super.updateItem(item, empty);
             setText(empty ? null : (item == null ? "Wszystkie wskaźniki" : item.code() + " — " + item.name() + " (" + item.unit() + ")"));
         }
     });
     filterIndicatorCombo.setCellFactory(cb -> new ListCell<>() {
         @Override protected void updateItem(Indicator item, boolean empty) {
             super.updateItem(item, empty);
             setText(empty ? null : (item == null ? "Wszystkie wskaźniki" : item.code() + " — " + item.name() + " (" + item.unit() + ")"));
         }
     });
     service.findAllIndicators().stream().filter(i -> "UNEMP_RATE".equals(i.code())).findFirst()
             .ifPresent(filterIndicatorCombo::setValue);
     var regions = service.findAllRegions();
     filterRegionCombo.getItems().setAll(new Region("ALL", "Wszystkie województwa (" + regions.size() + ")", ""));
     filterRegionCombo.getItems().addAll(regions);
     filterRegionCombo.getSelectionModel().selectFirst();
     ```

     </figure>

   - **Plik:** `MainController.java` → **dopisać** metody `updateFilter()`, `refreshSummary()` oraz pustą na razie metodę `refreshChart()` (wykorzystującą `StatisticsService` na `BigDecimal` do wyznaczenia średniej arytmetycznej, mediany `Me`, odchylenia standardowego z próby oraz przeciętnego odchylenia bezwzględnego):

     $$\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i, \qquad s = \sqrt{\frac{1}{n - 1}\sum_{i=1}^{n} \left(x_i - \bar{x}\right)^2}, \qquad d = \frac{1}{n}\sum_{i=1}^{n} \lvert x_i - \bar{x} \rvert$$

     <figure class="code-example" markdown="1">
     <figcaption>Metody updateFilter(), refreshSummary() i refreshChart() dopisywane w MainController.java</figcaption>

     ```java
     private void updateFilter() {
         Indicator selectedInd = filterIndicatorCombo.getValue();
         Region region = filterRegionCombo.getValue();
         filtered.setPredicate(obs ->
                 (selectedInd == null || selectedInd.code().equals(obs.indicatorCode()))
                 && (region == null || "ALL".equals(region.code()) || region.code().equals(obs.regionCode())));
         refreshSummary();
         refreshChart();
     }

     private void refreshSummary() {
         Statistics stats = statisticsService.calculate(filtered);
         Indicator selectedInd = filterIndicatorCombo.getValue();
         dataTab.setText("Tabela obserwacji (" + filtered.size() + ")");

         if (stats.count() == 0) {
             countCard.setMetric("0", "Widocznych wierszy: " + filtered.size());
             meanCard.setMetric("—", "Brak danych");
             medianCard.setMetric("—", "Brak danych");
             sdCard.setMetric("—", "Brak danych");
             return;
         }

         long regions = filtered.stream().filter(Observation::included).map(Observation::regionCode).distinct().count();
         String regionText = regions == 1 ? "1 województwo" : regions + (regions < 5 ? " województwa" : " województw");
         countCard.setMetric(Long.toString(stats.count()),
                 (selectedInd == null ? "Wszystkie wskaźniki" : selectedInd.code()) + " · " + regionText);
         if (selectedInd == null) {
             meanCard.setMetric("—", "Wybierz jeden wskaźnik");
             medianCard.setMetric("—", "Wybierz jeden wskaźnik");
             sdCard.setMetric("—", "Wybierz jeden wskaźnik");
             return;
         }

         String unit = " " + selectedInd.unit();
         String rangeUnit = "%".equals(selectedInd.unit()) ? " pkt proc." : unit;
         meanCard.setMetric(nf.format(stats.mean()) + unit + " / " + nf.format(stats.median()) + unit,
                 "BigDecimal (HALF_UP, skala 2)");
         medianCard.setMetric(nf.format(stats.min()) + unit + " – " + nf.format(stats.max()) + unit,
                 "Rozstęp: " + nf.format(stats.max().subtract(stats.min())) + rangeUnit);
         String sd = stats.sampleSd() == null ? "—" : nf.format(stats.sampleSd()) + unit;
         sdCard.setMetric("s = " + sd + " · d = " + nf.format(stats.meanAbsDeviation()) + unit,
                 "Z próby (n-1) i przeciętne");
     }

     private void refreshChart() {
         // Wypełniane w zadaniu 2.7, punkt 2.
     }
     ```

     </figure>

   - **Plik:** `MainController.java` → na końcu `initialize()` **dopisać** dwa nasłuchiwacze:
     `filterIndicatorCombo.valueProperty().addListener((o, oldV, newV) -> updateFilter());`
     oraz `filterRegionCombo.valueProperty().addListener((o, oldV, newV) -> updateFilter());`.
     Ponadto zaraz po każdym wywołaniu `masterRows.setAll(...)` w metodach `setService(...)`, `onSave()` i `onDelete()` **dopisać** wywołania `updateFilter();` (lub `refreshSummary(); refreshChart();`).
   - **Sprawdzenie:** zmienić wartość startowego wiersza na `4,00`. Nacisnąć `Ctrl+N` i dodać `2023 / PL82 / UNEMP_RATE / 2,00`. Karty pokazują `2`, `3,00 % / 3,00 %`, `2,00 % – 4,00 %` oraz `s = 1,41 % · d = 1,00 %`. Wybrać `Wszystkie wskaźniki` i sprawdzić podpis `Wybierz jeden wskaźnik`. Wybrać `PL21 — Małopolskie`. Zakładka pokazuje `Tabela obserwacji (0)`.

5. **Edycja w miejscu w `TableView` (kolumny `Weryfikacja` oraz `Wartość`)**
   - **Plik:** `MainController.java` → w metodzie `initialize()`: **zastąpić** wcześniejsze `valueCol.setCellFactory(...)` z punktu 1 poniższym kodem obejmującym włączenie edycji tabeli, komórkę z `CheckBox` dla kolumny `includedCol` oraz komórkę edycyjną z `TextField` dla kolumny `valueCol`:

     <figure class="code-example" markdown="1">
     <figcaption>Edycja kolumn Wartość i Weryfikacja w MainController.initialize() (zastąpić wcześniejsze valueCol.setCellFactory)</figcaption>

     ```java
     table.setEditable(true);
     valueCol.setEditable(true);
     includedCol.setEditable(true);

     includedCol.setCellFactory(col -> new TableCell<>() {
         private final CheckBox checkBox = new CheckBox();
         {
             checkBox.setOnAction(e -> {
                 if (getIndex() < 0 || getIndex() >= getTableView().getItems().size()) return;
                 Observation old = getTableView().getItems().get(getIndex());
                 service.save(new Observation(old.id(), old.year(), old.regionCode(),
                         old.indicatorCode(), old.value(), checkBox.isSelected()));
                 masterRows.setAll(service.findAllObservations());
                 refreshSummary();
                 refreshChart();
             });
         }
         @Override public void startEdit() {
             super.startEdit();
             if (isEditing()) {
                 checkBox.setSelected(Boolean.TRUE.equals(getItem()));
                 setText(null);
                 setGraphic(checkBox);
             }
         }
         @Override public void cancelEdit() {
             super.cancelEdit();
             updateItem(getItem(), isEmpty());
         }
         @Override protected void updateItem(Boolean item, boolean empty) {
             super.updateItem(item, empty);
             setGraphic(null);
             setText(empty || item == null ? null : (item ? "Tak" : "Nie"));
         }
     });

     valueCol.setCellFactory(col -> new TableCell<>() {
         private final TextField editor = new TextField();
         {
             editor.setOnAction(e -> {
                 try {
                     commitEdit(Numbers.parseDecimal(editor.getText()));
                 } catch (IllegalArgumentException ex) {
                     showError(ex.getMessage());
                 }
             });
         }
         @Override public void startEdit() {
             super.startEdit();
             if (getItem() != null) {
                 editor.setText(formatForEdit(getItem()));
                 setText(null);
                 setGraphic(editor);
                 editor.selectAll();
                 editor.requestFocus();
             }
         }
         @Override public void cancelEdit() {
             super.cancelEdit();
             setGraphic(null);
             setText(getItem() == null ? null : nf.format(getItem()));
         }
         @Override protected void updateItem(BigDecimal item, boolean empty) {
             super.updateItem(item, empty);
             if (empty || item == null) { setText(null); setGraphic(null); }
             else if (isEditing()) { editor.setText(formatForEdit(item)); setText(null); setGraphic(editor); }
             else { setGraphic(null); setText(nf.format(item)); }
         }
     });

     valueCol.setOnEditCommit(event -> {
         Observation old = event.getRowValue();
         try {
             service.save(new Observation(old.id(), old.year(), old.regionCode(),
                     old.indicatorCode(), event.getNewValue(), old.included()));
             masterRows.setAll(service.findAllObservations());
             refreshSummary();
             refreshChart();
         } catch (IllegalArgumentException ex) {
             showError(ex.getMessage());
             table.refresh();
         }
     });
     ```

     </figure>

   - **Sprawdzenie:**
     1. Uruchomić `javafx:run`, dodać drugi wiersz `2023 / PL82 / UNEMP_RATE / 2,00` (obok startowego `2024 / 6,10`), dwukrotnie kliknąć komórkę `6,10` w kolumnie `Wartość`, wpisać `8,00` i nacisnąć `Enter` — średnia na karcie `meanCard` zmienia się na `5,00 %`. Dwukrotnie kliknąć `Tak` w kolumnie `Weryfikacja` i odznaczyć pole przy jednym z wierszy — rekord pozostaje widoczny w tabeli, lecz `countCard` zmienia się na `1`, a odchylenie próby na `—`.
     2. **Próba formatowania i edycji kwoty powyżej tysiąca (`6 980,00` vs `6980,00`):** nacisnąć `Ctrl+N`, w formularzu wybrać wskaźnik `AVG_WAGE`, wpisać rok `2024`, wartość `6980,00` i kliknąć `Dodaj rekord`, a w filtrze `filterIndicatorCombo` wybrać `AVG_WAGE` — w tabeli kwota wyświetla się z separatorem tysięcy jako **`6 980,00`**. Dwukrotnie kliknąć komórkę `6 980,00` — w polu edycji pojawia się **`6980,00`** (bez spacji nierozdzielającej); nacisnąć `Enter` bez zmieniania tekstu (a następnie kliknąć ten wiersz i nacisnąć `Zapisz zmiany` w formularzu) — obie operacje kończą się sukcesem bez błędu parsowania.

**Wynik po imporcie z zadania 2.7:** dla `UNEMP_RATE` i `ALL` zakładka pokazuje 25 wierszy. Druga karta łączy średnią i medianę, trzecia przedstawia minimum, maksimum i rozstęp, a czwarta oba odchylenia.

## Zadanie 2.6. Drugie okno `Stage` ładowane z `/fxml/region-details.fxml`

🎬 **[Otwórz animowaną miniinstrukcję: Otwieranie modalnego okna Stage z osobnego FXML](poradnik.html#windows)** · 📚 [Javadoc `Stage`](https://openjfx.io/javadoc/27/javafx.graphics/javafx/stage/Stage.html)

<details markdown="1">
<summary><strong>Wzorzec wielu widoków FXML, przekazywanie danych między kontrolerami i modalność Stage</strong></summary>

Podczas gdy `TabPane` przełącza zakładki w obrębie tej samej sceny `Scene`, okno szczegółów regionu stanowi odrębny egzemplarz `Stage` z własną sceną, osobnym plikiem `/fxml/region-details.fxml` i dedykowanym kontrolerem `RegionDetailsController`:

```mermaid
sequenceDiagram
    participant MC as MainController
    participant FL as FXMLLoader
    participant RC as RegionDetailsController
    participant ST as Nowy Stage (WINDOW_MODAL)
    MC->>FL: load("/fxml/region-details.fxml")
    FL->>RC: konstruktor + @FXML + initialize()
    MC->>RC: setRegionData(region, indicators, observations)
    MC->>ST: initOwner(...) + initModality(WINDOW_MODAL) + stylesheets
    MC->>ST: showAndWait()
```

- **Przekazywanie parametrów i brak kolizji z edycją w miejscu:** Po `loader.load()` pobiera się drugi kontroler metodą `loader.getController()` i przekazuje mu wybrany `Region` przed wywołaniem `showAndWait()`. Okno szczegółów otwierane jest z przycisku `Szczegóły regionu…`, skrótu `Shortcut+D` oraz `ContextMenu` — nie podpina się pod nie dwukliku na tabeli, aby dwukrotne kliknięcie komórki `Wartość` bezkolizyjnie uruchamiało jej edycję w miejscu z Zadania 2.5.
- **Modalność, arkusze CSS i klawisz `Escape`:** Ustawienie `initOwner(...)` oraz `Modality.WINDOW_MODAL` blokuje okno główne do czasu zamknięcia dialogu, skopiowanie `getStylesheets()` przenosi aktywny motyw, a atrybut `cancelButton="true"` na przycisku `Zamknij` automatycznie podpina klawisz `Escape`.

</details>

Drugie okno należy zbudować w trzech małych uruchomieniach.

1. **Otwarcie i zamknięcie szkieletu drugiego okna (`region-details.fxml`, `RegionDetailsController`)**
   - Jeden wiersz tabeli szczegółów odpowiada jednemu rokowi. W kontrolerze użyć jako typu wiersza `Integer`. Wartości trzech wskaźników dla danego roku zostaną odczytane w punkcie 3.

   - **Plik:** `src/main/resources/fxml/region-details.fxml` — utworzyć plik widoku drugiego okna z nagłówkiem, 3 kartami `<MetricCard>`, tabelą i przyciskiem `Zamknij`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/resources/fxml/region-details.fxml (nowy plik)</figcaption>

     ```xml
     <?xml version="1.0" encoding="UTF-8"?>
     <?import javafx.geometry.Insets?>
     <?import javafx.scene.control.*?>
     <?import javafx.scene.layout.*?>
     <?import pl.uczelnia.ekopanel.fx.MetricCard?>

     <VBox xmlns="http://javafx.com/javafx/27" xmlns:fx="http://javafx.com/fxml/1"
           fx:controller="pl.uczelnia.ekopanel.fx.RegionDetailsController"
           spacing="12" styleClass="app-root">
         <padding><Insets top="16" right="16" bottom="16" left="16"/></padding>

         <Label fx:id="headerLabel" text="Szczegóły regionu" styleClass="page-title"/>
         <Label fx:id="periodLabel" text="Modalne okno szczegółów" styleClass="metric-title"/>
         <TilePane fx:id="detailsCards" hgap="10" vgap="8" prefColumns="3">
             <MetricCard fx:id="unempCard" title="ŚREDNIE BEZROBOCIE (UNEMP_RATE)"/>
             <MetricCard fx:id="wageCard" title="ŚREDNIE WYNAGRODZENIE (AVG_WAGE)"/>
             <MetricCard fx:id="invCard" title="ŚREDNIE INWESTYCJE (INV_PER_CAPITA)"/>
         </TilePane>

         <TableView fx:id="summaryTable" VBox.vgrow="ALWAYS">
             <columns>
                 <TableColumn fx:id="yearCol" text="Rok" prefWidth="80" styleClass="number-col"/>
                 <TableColumn fx:id="unempCol" text="Stopa bezrobocia (%)" prefWidth="190" styleClass="number-col"/>
                 <TableColumn fx:id="wageCol" text="Przeciętne wynagrodzenie (PLN)" prefWidth="245" styleClass="number-col"/>
                 <TableColumn fx:id="invCol" text="Inwestycje na 1 mieszk. (PLN)" prefWidth="245" styleClass="number-col"/>
                 <TableColumn fx:id="sourceCol" text="Źródło" prefWidth="120"/>
             </columns>
         </TableView>

         <HBox alignment="CENTER_RIGHT">
             <Button fx:id="closeButton" text="Zamknij (Esc)" styleClass="btn-primary" cancelButton="true" onAction="#onClose"/>
         </HBox>
     </VBox>
     ```

     </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/fx/RegionDetailsController.java` — utworzyć początkowy kontroler z polami `@FXML` oraz zamykaniem okna w `onClose()`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/fx/RegionDetailsController.java (punkt 1)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.fx;

     import java.math.BigDecimal;
     import javafx.fxml.FXML;
     import javafx.scene.control.*;
     import javafx.stage.Stage;
     import javafx.scene.layout.TilePane;

     public class RegionDetailsController {
         @FXML private Label headerLabel;
         @FXML private MetricCard unempCard;
         @FXML private MetricCard wageCard;
         @FXML private MetricCard invCard;
         @FXML private Label periodLabel;
         @FXML private TilePane detailsCards;
         @FXML private TableView<Integer> summaryTable;
         @FXML private TableColumn<Integer, Integer> yearCol;
         @FXML private TableColumn<Integer, String> unempCol, wageCol, invCol, sourceCol;
         @FXML private Button closeButton;

         @FXML
         private void onClose() {
             ((Stage) closeButton.getScene().getWindow()).close();
         }
     }
     ```

     </figure>

   - **Plik:** `MainController.java` → **zastąpić** tymczasową metodę `onShowRegionDetails()` otwieraniem nowego modalnego okna `Stage` (importy `java.io.IOException`, `javafx.fxml.FXMLLoader`, `javafx.scene.Parent`, `javafx.scene.Scene`, `javafx.stage.Modality`, `javafx.stage.Stage`):

     <figure class="code-example" markdown="1">
     <figcaption>Metoda onShowRegionDetails() zastępowana w MainController.java (punkt 1)</figcaption>

     ```java
     @FXML
     private void onShowRegionDetails() {
         try {
             FXMLLoader loader = new FXMLLoader(getClass().getResource("/fxml/region-details.fxml"));
             Parent dialogRoot = loader.load();

             Stage dialog = new Stage();
             dialog.setTitle("Szczegóły regionu");
             dialog.initOwner(root.getScene().getWindow());
             dialog.initModality(Modality.WINDOW_MODAL);
             Scene dialogScene = new Scene(dialogRoot, 940, 470);
             dialogScene.getStylesheets().setAll(root.getScene().getStylesheets());
             dialog.setScene(dialogScene);
             dialog.showAndWait();
         } catch (IOException ex) {
             showError("Nie udało się otworzyć okna szczegółów: " + ex.getMessage());
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `javafx:run` i kliknąć `Szczegóły regionu…` (lub `Ctrl+D`) — otwiera się drugie okno blokujące kliknięcia w oknie głównym, a przycisk `Zamknij` lub klawisz `Escape` je zamyka.

2. **Przekazanie wybranego obiektu `Region` (`PL82 — Podkarpackie`)**
   - **Plik:** `RegionDetailsController.java` → **dopisać** metodę `public void setRegionData(Region region, List<Indicator> indicators, List<Observation> regionObservations)` ustawiającą na tym etapie nagłówek:
     `headerLabel.setText("Przekrój makroekonomiczny województwa: " + region.name() + " (kod NUTS: " + region.code() + ")");` (zaimportować `java.util.List` oraz `Indicator`, `Observation`, `Region`, `Statistics` z `pl.uczelnia.ekopanel.model`).
   - **Plik:** `MainController.java` → w `onShowRegionDetails()` zaraz po `Parent dialogRoot = loader.load();` **dopisać** pobranie zaznaczonego regionu (z wiersza tabeli, a przy braku zaznaczenia z filtra województw, a przy `ALL` z formularza) i przekazanie go do drugiego kontrolera:

     <figure class="code-example" markdown="1">
     <figcaption>Przekazanie regionu w MainController.onShowRegionDetails() (dopisać po loader.load())</figcaption>

     ```java
     Observation selectedRow = table.getSelectionModel().getSelectedItem();
     Region region = selectedRow != null
             ? regionsByCode.get(selectedRow.regionCode())
             : (filterRegionCombo.getValue() != null && !"ALL".equals(filterRegionCombo.getValue().code())
                     ? filterRegionCombo.getValue() : regionCombo.getValue());
     if (region == null) {
         showError("Brak wybranego województwa.");
         return;
     }
     List<Observation> regionObs = service.findAllObservations().stream()
             .filter(o -> region.code().equals(o.regionCode()))
             .toList();
     RegionDetailsController controller = loader.getController();
     controller.setRegionData(region, service.findAllIndicators(), regionObs);
     ```

     </figure>

     Zastąpić tytuł przez `dialog.setTitle("Szczegóły regionu: " + region.name() + " (" + region.code() + ") — GUS BDL");`.
   - **Sprawdzenie:** przy filtrze `ALL` i formularzu `PL82` przycisk szczegółów otwiera okno z nagłówkiem `Przekrój makroekonomiczny województwa: Podkarpackie (kod NUTS: PL82)`.

3. **Średnie z całego okresu i tabela roczna**
   - W `RegionDetailsController.java` dodać poniższe pola i metody. Zastąpić dotychczasowe `setRegionData(...)`. Zaimportować `java.util.*`, `java.text.NumberFormat`, `javafx.beans.property.*` i `pl.uczelnia.ekopanel.service.StatisticsService`.

     <figure class="code-example" markdown="1">
     <figcaption>Metoda initialize() i pełne setRegionData(...) w RegionDetailsController.java</figcaption>

     ```java
     private final StatisticsService statisticsService = new StatisticsService();
     private final NumberFormat nf = createFormat();

     private static NumberFormat createFormat() {
         NumberFormat f = NumberFormat.getNumberInstance(Locale.of("pl", "PL"));
         f.setMinimumFractionDigits(2);
         f.setMaximumFractionDigits(2);
         return f;
     }

     private final Map<Integer, Map<String, BigDecimal>> byYear = new TreeMap<>();

     @FXML
     private void initialize() {
         yearCol.setCellValueFactory(c -> new ReadOnlyObjectWrapper<>(c.getValue()));
         setupColumn(unempCol, "UNEMP_RATE", "%");
         setupColumn(wageCol, "AVG_WAGE", "PLN");
         setupColumn(invCol, "INV_PER_CAPITA", "PLN");
         sourceCol.setCellValueFactory(c -> new SimpleStringProperty("GUS BDL"));
         detailsCards.widthProperty().addListener((o, oldW, w) -> {
             int columns = w.doubleValue() >= 750 ? 3 : (w.doubleValue() >= 500 ? 2 : 1);
             detailsCards.setPrefTileWidth(Math.floor((w.doubleValue() - 10 * (columns - 1)) / columns));
         });
     }

     private void setupColumn(TableColumn<Integer, String> column, String code, String unit) {
         column.setSortable(false);
         column.setCellValueFactory(c -> {
             BigDecimal value = byYear.get(c.getValue()).get(code);
             return new SimpleStringProperty(value == null ? "—" : nf.format(value) + " " + unit);
         });
     }

     public void setRegionData(Region region, List<Indicator> indicators, List<Observation> regionObservations) {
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
                 : "Modalne okno szczegółów · wartości zagregowane za lata " + years.getFirst()
                 + "–" + years.getLast() + " w arytmetyce BigDecimal");
         for (Indicator indicator : indicators) {
             MetricCard card = switch (indicator.code()) {
                 case "UNEMP_RATE" -> unempCard;
                 case "AVG_WAGE" -> wageCard;
                 case "INV_PER_CAPITA" -> invCard;
                 default -> null;
             };
             if (card == null) continue;
             var rows = regionObservations.stream().filter(o -> indicator.code().equals(o.indicatorCode())).toList();
             Statistics stats = statisticsService.calculate(rows);
             String unit = " " + indicator.unit();
             if (stats.count() == 0) card.setMetric("—", "Brak danych");
             else card.setMetric(nf.format(stats.mean()) + unit, "Mediana: " + nf.format(stats.median()) + unit
                     + " · s = " + (stats.sampleSd() == null ? "—" : nf.format(stats.sampleSd()) + unit));
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** dla startowego rekordu `PL82` jest jeden wiersz `2024 | 6,10 % | — | — | GUS BDL`. Po imporcie z zadania 2.7 tabela ma pięć lat od `2020` do `2024`. Trzy karty pokazują średnie `7,54 %`, `5 616,00 PLN` i `6 460,00 PLN`. W wierszu `2024` odczytać `6,10 %`, `6 980,00 PLN` i `7 650,00 PLN`.

**Wynik:** aplikacja wykorzystuje dwa niezależne widoki FXML i dwa kontrolery oraz reużywa komponent `MetricCard` w obu oknach.

<figure class="image-example" markdown="1">
  <img src="assets/ekopanel-fx-dialog.png" alt="Drugie okno Stage ładowane z osobnego pliku region-details.fxml prezentujące przekrój województwa PL82">
  <figcaption>PL82 po imporcie pełnego pakietu. Karty podsumowują pięć lat. Tabela pokazuje wartości roczne z CSV. Dla 2021 r. w pliku ćwiczeniowym są to 4 920,00 PLN i 5 800,00 PLN, a dla 2023 r. 6 180,00 PLN i 7 100,00 PLN.</figcaption>
</figure>

## Zadanie 2.7. Asynchroniczny import w `Task`, wykres wieloseryjny `LineChart` i kalkulator

<details markdown="1">
<summary><strong>Wielowątkowość w klasie Task, nakładka w StackPane i dynamiczny zakres osi LineChart</strong></summary>

- **Praca w tle (`javafx.concurrent.Task<V>`) i reset trybu edycji po imporcie:** Wybór pliku przez `FileChooser.showOpenDialog(...)` wykonuje się w wątku GUI przed startem wątku roboczego (`null` po anulowaniu przerywa metodę bez zmiany danych). Metoda `call()` działa w osobnym wątku (`worker.setDaemon(true)`) i wywołuje wyłącznie `GusCsvPackageReader` — nie wolno w niej odwoływać się do kontrolek FXML. Handlery `setOnRunning`, `setOnSucceeded` i `setOnFailed` wykonują się z powrotem w **JavaFX Application Thread**. Ponieważ `service.replaceDataset(...)` nadaje nowo wczytanym rekordom świeże identyfikatory od `1`, w `setOnSucceeded` należy wywołać `onNew()`, aby wyczyścić `editedId` i zaznaczenie sprzed importu — w przeciwnym razie kliknięcie `Zapisz` nadpisałoby inny rekord z nowego zbioru.
- **Deklaracja osi `LineChart` i zakres lat:** Kontrolka `LineChart` w FXML wymaga zdefiniowania `<xAxis><NumberAxis .../></xAxis>` oraz `<yAxis><NumberAxis .../></yAxis>`. Wyznaczanie granic `lowerBound` i `upperBound` osi X na podstawie minimalnego i maksymalnego roku obecnego w rysowanych seriach (`tickUnit="1"`, `autoRanging="false"`) zapobiega ułamkowym etykietom lat typu `2020,5` i pozwala automatycznie uwzględnić na wykresie rekordy dodane w formularzu np. dla roku `2025`.

</details>

1. **Asynchroniczny import pakietu CSV w `MainController.onImport()`**
   - **Plik:** `MainController.java` → **zastąpić** tymczasową metodę `onImport()` poniższym kodem z `FileChooser` i zadaniem `Task` (importy `java.io.File`, `java.nio.file.Files`, `java.nio.file.Path`, `javafx.concurrent.Task`, `javafx.stage.FileChooser`, `pl.uczelnia.ekopanel.io.GusCsvPackageReader`):

     <figure class="code-example" markdown="1">
     <figcaption>Metoda onImport() zastępowana w MainController.java</figcaption>

     ```java
     private record LoadedBatch(List<Region> regions, List<Indicator> indicators, List<Observation> observations) {}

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

         Task<LoadedBatch> task = new Task<>() {
             @Override
             protected LoadedBatch call() throws Exception {
                 GusCsvPackageReader reader = new GusCsvPackageReader();
                 Path parent = obsPath.getParent();
                 List<Region> regs = reader.readRegions(parent.resolve("regions.csv"));
                 List<Indicator> inds = reader.readIndicators(parent.resolve("indicators.csv"));

                 Map<String, Region> regMap = new HashMap<>();
                 regs.forEach(r -> regMap.put(r.code(), r));
                 Map<String, Indicator> indMap = new HashMap<>();
                 inds.forEach(i -> indMap.put(i.code(), i));

                 List<Observation> obs = reader.readObservations(obsPath, regMap, indMap);
                 return new LoadedBatch(regs, inds, obs);
             }
         };

         task.setOnRunning(e -> {
             loadingOverlay.setVisible(true);
             loadingOverlay.setManaged(true);
             statusLabel.setText("Wczytywanie pakietu GUS…");
         });
         task.setOnSucceeded(e -> {
             loadingOverlay.setVisible(false);
             loadingOverlay.setManaged(false);
             LoadedBatch batch = task.getValue();
             service.replaceDataset(batch.regions(), batch.indicators(), batch.observations());
             reloadDictionaries();
             masterRows.setAll(service.findAllObservations());
             updateFilter();
             onNew();
             yearField.setText("2024");
             valueField.setText("6,10");
             statusLabel.setText("Wczytano " + batch.observations().size()
                     + " obserwacji z 3 plików CSV (regions.csv, indicators.csv, " + obsPath.getFileName() + ")");
         });
         task.setOnFailed(e -> {
             loadingOverlay.setVisible(false);
             loadingOverlay.setManaged(false);
             Throwable ex = task.getException();
             showError(ex != null ? ex.getMessage() : "Błąd importu pakietu CSV.");
         });

         Thread worker = new Thread(task, "gus-csv-import");
         worker.setDaemon(true);
         worker.start();
     }
     ```

     </figure>

   - **Sprawdzenie importu:**
     1. **Anulowanie wyboru:** wybrać `Plik → Importuj pakiet GUS CSV…`, a w oknie wyboru pliku kliknąć `Anuluj` — dotychczasowy rekord w tabeli i tekst paska statusu pozostają bez zmian.
     2. Zaznaczyć startowy wiersz i zaimportować `data/observations.csv`. Status potwierdza wczytanie 75 obserwacji z trzech plików. Filtry pokazują `UNEMP_RATE` i `ALL — Wszystkie województwa (5)`, tabela ma 25 wierszy, formularz pokazuje `2024 / 6,10` i przycisk `Dodaj rekord`. Nacisnąć `Ctrl+N`, dodać proponowany rekord `2025 / 5,80`, sprawdzić 26 wierszy i usunąć nowy rekord. W filtrze wskaźnika wybrać `AVG_WAGE` i odczytać z drugiej karty `6 562,80 PLN / 6 490,00 PLN`. Przywrócić `UNEMP_RATE`.
     3. **Błędny import (`observations-bledne.csv`, `observations-duplikat.csv`, `observations-brak-klucza.csv`):** każdy z trzech plików wyświetla okno błędu wskazujące **wiersz 77**, a po jego zamknięciu w pamięci pozostaje wszystkie **75 wczytanych obserwacji** (tj. **25 widocznych wierszy** w tabeli przy wybranym pojedynczym wskaźniku lub **75 wierszy** po wybraniu `"Wszystkie wskaźniki"`).

2. **Wykres wieloseryjny `LineChart` (od jednej serii `PL82` do pięciu województw)**
   - **Plik:** `src/main/resources/fxml/main-view.fxml` → na początku pliku **dopisać** `<?import javafx.scene.chart.*?>`, a wewnątrz zakładki `Wykres` w `<VBox fx:id="chartBox" ...>` (pod znacznikiem `<padding>`) **dopisać** wybór wskaźnika i wykres liniowy:

     <figure class="code-example" markdown="1">
     <figcaption>Kontrolki dopisywane wewnątrz VBox fx:id="chartBox" w main-view.fxml</figcaption>

     ```xml
     <HBox spacing="8" alignment="CENTER_LEFT">
         <Label text="Wskaźnik GUS na wykresie:"/>
         <ComboBox fx:id="chartIndicatorCombo"/>
     </HBox>
     <LineChart fx:id="rateChart" animated="false" VBox.vgrow="ALWAYS">
         <xAxis>
             <NumberAxis fx:id="yearAxis" label="Rok" autoRanging="false" lowerBound="2020" upperBound="2025" tickUnit="1"/>
         </xAxis>
         <yAxis>
             <NumberAxis fx:id="valueAxis" label="Wartość [%]"/>
         </yAxis>
     </LineChart>
     ```

     </figure>

   - **Plik:** `MainController.java` → **dopisać** pola wykresu, w `reloadDictionaries()` wypełnić `chartIndicatorCombo` (z wyborem `"UNEMP_RATE"` po kodzie), na końcu `initialize()` podpiąć `chartIndicatorCombo.valueProperty().addListener((o, oldV, newV) -> refreshChart())`, a następnie **zastąpić** pustą metodę `refreshChart()` oraz tymczasową metodę `onShowOnChart()` poniższym kodem (wskaźnik na wykresie określa `chartIndicatorCombo`, natomiast widoczne województwa uwzględniają wybór z listy `filterRegionCombo` oraz flagę `included() == true`; import `javafx.scene.chart.*`):

     <figure class="code-example" markdown="1">
     <figcaption>Pola wykresu oraz metody refreshChart() i onShowOnChart() w MainController.java</figcaption>

     ```java
     @FXML private ComboBox<Indicator> chartIndicatorCombo;
     @FXML private LineChart<Number, Number> rateChart;
     @FXML private NumberAxis yearAxis;
     @FXML private NumberAxis valueAxis;

     private void refreshChart() {
         if (rateChart == null || chartIndicatorCombo == null) return;
         Indicator ind = chartIndicatorCombo.getValue();
         if (ind == null) {
             rateChart.getData().clear();
             return;
         }
         valueAxis.setLabel("Wartość [" + ind.unit() + "]");
         Region chosen = filterRegionCombo.getValue();

         Map<String, List<Observation>> byRegion = new TreeMap<>();
         int minYear = Integer.MAX_VALUE;
         int maxYear = Integer.MIN_VALUE;

         for (Observation obs : masterRows) {
             if (!obs.included() || obs.value() == null || !ind.code().equals(obs.indicatorCode())) {
                 continue;
             }
             if (chosen != null && !"ALL".equals(chosen.code()) && !chosen.code().equals(obs.regionCode())) continue;
             byRegion.computeIfAbsent(obs.regionCode(), k -> new ArrayList<>()).add(obs);
             minYear = Math.min(minYear, obs.year());
             maxYear = Math.max(maxYear, obs.year());
         }

         if (minYear <= maxYear) {
             yearAxis.setLowerBound(minYear);
             yearAxis.setUpperBound(Math.max(maxYear, minYear + 1));
         }

         List<XYChart.Series<Number, Number>> seriesList = new ArrayList<>();
         for (var entry : byRegion.entrySet()) {
             Region r = regionsByCode.get(entry.getKey());
             XYChart.Series<Number, Number> series = new XYChart.Series<>();
             series.setName(r != null ? r.toString() : entry.getKey());
             entry.getValue().stream()
                     .sorted(Comparator.comparingInt(Observation::year))
                     .forEach(o -> series.getData().add(new XYChart.Data<>(o.year(), o.value())));
             seriesList.add(series);
         }
         rateChart.getData().setAll(seriesList);
     }

     @FXML
     private void onShowOnChart() {
         Observation selected = table.getSelectionModel().getSelectedItem();
         if (selected != null) {
             Indicator ind = indicatorsByCode.get(selected.indicatorCode());
             if (ind != null) chartIndicatorCombo.setValue(ind);
             filterRegionCombo.setValue(regionsByCode.get(selected.regionCode()));
         }
         tabs.getSelectionModel().select(1);
     }
     ```

     </figure>

   - W `MainController.java` na końcu `reloadDictionaries()` wypełnić listę wykresu i wybrać ten sam wskaźnik początkowy co na pasku filtrów.

     <figure class="code-example" markdown="1">
     <figcaption>MainController.java — ostatnie dwie instrukcje w reloadDictionaries()</figcaption>

     ```java
     chartIndicatorCombo.getItems().setAll(service.findAllIndicators());
     chartIndicatorCombo.setValue(filterIndicatorCombo.getValue());
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `javafx:run` i zaimportować `data/observations.csv`:
     1. Wybrać `PL82 — Podkarpackie` na liście województw i przejść na zakładkę `Wykres` — wyświetlana jest **jedna seria** `PL82 — Podkarpackie` z 5 punktami za lata `2020–2024`.
     2. Wybrać `ALL — Wszystkie województwa (5)` i wrócić na `Wykres` — wyświetlanych jest **pięć serii wojewódzkich**.
     3. W zakładce tabeli nacisnąć `Ctrl+N` i kliknąć `Dodaj rekord` dla `2025 / PL82 / UNEMP_RATE / 5,80`, po czym sprawdzić zakładkę `Wykres` — oś X rozszerza górną granicę do roku **`2025`** i dorysowuje nowy punkt.

3. **Zakładka `Kalkulator` z klasą `ChangeCalculator`**
   - **Plik:** `src/main/resources/fxml/main-view.fxml` → wewnątrz `<Tab fx:id="calculatorTab">` w sekcji `<fx:define>` w `<VBox fx:id="calculatorBox" ...>` (pod `<padding>`): **dopisać** pola wejściowe, przycisk oraz etykietę wyniku:

     <figure class="code-example" markdown="1">
     <figcaption>Zawartość dopisywana wewnątrz VBox fx:id="calculatorBox" w main-view.fxml</figcaption>

     ```xml
     <GridPane hgap="8" vgap="8">
         <columnConstraints>
             <ColumnConstraints hgrow="NEVER" minWidth="170"/>
             <ColumnConstraints hgrow="ALWAYS" maxWidth="240"/>
         </columnConstraints>
         <TextField fx:id="startRateField" text="4520,00" GridPane.rowIndex="0" GridPane.columnIndex="1"/>
         <Label text="Wartość początkowa (x₀):" labelFor="$startRateField" GridPane.rowIndex="0" GridPane.columnIndex="0"/>

         <TextField fx:id="endRateField" text="6980,00" GridPane.rowIndex="1" GridPane.columnIndex="1"/>
         <Label text="Wartość końcowa (x₁):" labelFor="$endRateField" GridPane.rowIndex="1" GridPane.columnIndex="0"/>

         <Button text="Oblicz dynamikę" onAction="#onCalculate" GridPane.rowIndex="2" GridPane.columnIndex="1"/>
     </GridPane>
     <Label fx:id="calcResultLabel" text="Wprowadź wartości i kliknij Oblicz dynamikę." wrapText="true"/>
     ```

     </figure>

   - **Plik:** `MainController.java` → **dopisać** pola i metodę `onCalculate()` wywołującą `ChangeCalculator` z Lab 1:

     <figure class="code-example" markdown="1">
     <figcaption>Pola i metoda onCalculate() dopisywane w MainController.java</figcaption>

     ```java
     @FXML private TextField startRateField;
     @FXML private TextField endRateField;
     @FXML private Label calcResultLabel;
     private final ChangeCalculator changeCalculator = new ChangeCalculator();

     @FXML
     private void onCalculate() {
         try {
             BigDecimal start = Numbers.parseDecimal(startRateField.getText());
             BigDecimal end = Numbers.parseDecimal(endRateField.getText());
             BigDecimal diff = changeCalculator.difference(start, end);
             BigDecimal rel = changeCalculator.relativeChange(start, end);
             BigDecimal idx = changeCalculator.dynamicsIndex(start, end);
             String diffSign = diff.signum() > 0 ? "+" : "";
             String relSign = rel.signum() > 0 ? "+" : "";
             calcResultLabel.setText("Przyrost: " + diffSign + nf.format(diff)
                     + "; tempo zmian: " + relSign + nf.format(rel)
                     + " %; indeks dynamiki: " + nf.format(idx) + " %");
         } catch (IllegalArgumentException ex) {
             showError(ex.getMessage());
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** wybrać `Widok → Kalkulator dynamiki` i kliknąć `Oblicz dynamikę` dla `4520,00` i `6980,00` — pojawia się wynik `Przyrost: +2 460,00; tempo zmian: +54,42 %; indeks dynamiki: 154,42 %`. Wpisać wartość początkową `0,00` i końcową `100,00`, po czym kliknąć `Oblicz dynamikę` — wyświetla się okno błędu z dokładnym komunikatem **`Nie można obliczyć zmiany względnej dla zera.`**.

**Wynik:** import 75 rekordów oraz 3 plików z błędami w wierszu 77 działa bez blokowania wątku JavaFX, a wykres porównuje województwa dla wybranego wskaźnika GUS w pełnym zakresie lat z formularza.

## Zadanie 2.8. Responsywność (`SplitPane`), arkusze CSS i 3 tryby motywu (`SYSTEM`, `LIGHT`, `DARK`)

<details markdown="1">
<summary><strong>Kolory wyszukiwane (looked-up colors) w JavaFX CSS, widthProperty i Platform.Preferences</strong></summary>

- **Kolory wyszukiwane (*looked-up colors*):** W JavaFX CSS właściwości mają prefiks `-fx-` (`-fx-background-color`, `-fx-text-fill`, `-fx-border-color`). Zamiast `var(--kolor)` definiuje się nazwane stałe w selektorze `.root` arkuszy palety (`light.css` i `dark.css`), do których odwołuje się wspólny arkusz `base.css`. Podmiana arkuszy przez `scene.getStylesheets().setAll(baseUrl, themeUrl)` natychmiast zmienia kolory wszystkich kontrolek bez utraty danych formularza (nie należy używać sztywnych kolorów w `style="..."`).
- **Adaptacyjny układ i tryb `SYSTEM`:** Nasłuchiwanie `root.widthProperty()` pozwala przełączać orientację `SplitPane` bez odtwarzania kontrolek. W trybie `SYSTEM` aplikacja obserwuje [`Platform.getPreferences().colorSchemeProperty()`](https://openjfx.io/javadoc/27/javafx.graphics/javafx/application/Platform.Preferences.html), reagując w locie na zmianę motywu systemu operacyjnego, natomiast zapis wybranego wariantu (`SYSTEM`, `LIGHT`, `DARK`) w `java.util.prefs.Preferences` przywraca ustawienie po restarcie.

</details>

Adaptacyjny układ, motywy i testy skalowania należy wdrożyć w czterech sprawdzalnych etapach.

1. **Adaptacyjny układ `SplitPane` przy zmianie szerokości okna (`820 px` vs `700 px`)**
   - **Plik:** `MainController.java` → wewnątrz klasy **dopisać** metodę `updateSplitOrientation(double width)`, a na końcu metody `initialize()` zarejestrować nasłuchiwacz `root.widthProperty()` (import `javafx.geometry.Orientation`):

     <figure class="code-example" markdown="1">
     <figcaption>Responsywne przełączanie orientacji SplitPane w MainController.java</figcaption>

     ```java
     // Dopisać na końcu initialize():
     root.widthProperty().addListener((obs, oldW, newW) -> updateSplitOrientation(newW.doubleValue()));

     // Dopisać metodę w MainController:
     private void updateSplitOrientation(double width) {
         if (width < 760 && dataSplit.getOrientation() != Orientation.VERTICAL) {
             dataSplit.setOrientation(Orientation.VERTICAL);
             dataSplit.setDividerPositions(0.45);
         } else if (width >= 760 && dataSplit.getOrientation() != Orientation.HORIZONTAL) {
             dataSplit.setOrientation(Orientation.HORIZONTAL);
             dataSplit.setDividerPositions(0.29);
         }
     }
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `javafx:run`, wpisać w formularzu w polu `Wartość` liczbę `7,25`, ustawić szerokość okna na około **`820 px`** (formularz znajduje się **po lewej stronie obok tabeli**), a następnie zwęzić okno do około **`700 px`** — formularz przechodzi **nad tabelę** (układ pionowy `0.45`). Ponownie poszerzyć okno powyżej `820 px` — formularz wraca obok tabeli (`0.29`), a wpisana wartość `7,25` pozostaje w polu.

2. **Arkusze CSS (`base.css`, `light.css`, `dark.css`) oraz ręczne przełączanie `Jasny` i `Ciemny`**
   - Utworzyć trzy arkusze stylów w katalogu `src/main/resources/css/` (z akcentem `#0F766E` dla motywu jasnego oraz `#5EEAD4` dla ciemnego):

     <figure class="code-example" markdown="1">
     <figcaption>src/main/resources/css/base.css (nowy plik)</figcaption>

     ```css
     .root { -fx-font-family: "Segoe UI"; -fx-font-size: 13px; }
     .app-root, .workspace-split { -fx-background-color: -fx-background; }
     .workspace-split { -fx-padding: 0 14 10 14; }
     .workspace-split > .split-pane-divider { -fx-padding: 0 3; -fx-background-color: -fx-background; }
     .filter-toolbar, .card-panel, .card-panel > .viewport, .metric-card, .status-bar,
     .menu-bar, .tab-pane > .tab-content-area {
         -fx-background-color: -fx-control-inner-background;
     }
     .filter-toolbar, .card-panel, .status-bar, .table-view { -fx-border-color: app-border; }
     .filter-toolbar { -fx-padding: 10 16; }
     .status-bar { -fx-padding: 5 10; }
     .toolbar-label, .section-title, .tab-label { -fx-font-weight: bold; }
     .page-title { -fx-font-size: 1.2em; -fx-font-weight: bold; }
     .metric-card {
         -fx-border-color: app-border app-border app-border -fx-accent;
         -fx-border-width: 1 1 1 4;
         -fx-alignment: center-left;
         -fx-min-height: 84;
     }
     .metric-title { -fx-text-fill: app-muted; -fx-font-size: 0.9em; }
     .metric-value { -fx-font-size: 1.55em; -fx-font-weight: bold; }
     .metric-subtitle, .status-accent { -fx-text-fill: -fx-accent; }
     .btn-primary { -fx-background-color: #0f766e; -fx-text-fill: white; -fx-background-radius: 0; }
     .table-row-cell:filled:odd { -fx-background-color: app-stripe; }
     .table-row-cell:filled:selected { -fx-background-color: -fx-selection-bar; }
     .table-cell { -fx-border-color: transparent app-border app-border transparent; }
     .table-view { -fx-fixed-cell-size: 28; }
     .table-row-cell:empty, .table-row-cell:empty .table-cell {
         -fx-background-color: -fx-control-inner-background;
         -fx-border-color: transparent;
     }
     .table-cell.number-col { -fx-alignment: center-right; -fx-font-weight: bold; }
     .tab-pane > .tab-content-area { -fx-padding: 8; }
     .loading-overlay { -fx-background-color: rgba(15,23,42,0.70); }
     .chart-plot-background { -fx-background-color: -fx-control-inner-background; }
     .axis { -fx-tick-label-fill: -fx-text-background-color; }
     ```

     </figure>

     <figure class="code-example" markdown="1">
     <figcaption>src/main/resources/css/light.css oraz src/main/resources/css/dark.css (dwa osobne pliki)</figcaption>

     ```css
     /* Zawartość pliku src/main/resources/css/light.css */
     .root {
         -fx-base: #f1f5f9;
         -fx-background: #f8fafc;
         -fx-control-inner-background: #ffffff;
         -fx-text-background-color: #0f172a;
         app-stripe: #f1f5f9;
         -fx-accent: #0F766E;
         -fx-focus-color: #0F766E;
         app-muted: #475569;
         app-border: #cbd5e1;
         app-error: #b42318;
     }
     ```

     ```css
     /* Zawartość pliku src/main/resources/css/dark.css */
     .root {
         -fx-base: #1e293b;
         -fx-background: #0f172a;
         -fx-control-inner-background: #1e293b;
         -fx-text-background-color: #f8fafc;
         app-stripe: #172033;
         -fx-accent: #5EEAD4;
         -fx-focus-color: #5EEAD4;
         app-muted: #cbd5e1;
         app-border: #334155;
         app-error: #ffb4ab;
     }
     ```

     </figure>

   - Utworzyć plik `src/main/java/pl/uczelnia/ekopanel/fx/ThemeMode.java` z wyliczeniem `public enum ThemeMode { SYSTEM, LIGHT, DARK }` oraz plik `src/main/java/pl/uczelnia/ekopanel/fx/ThemeManager.java`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/fx/ThemeManager.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.fx;

     import java.util.ArrayList;
     import java.util.List;
     import java.util.Objects;
     import java.util.prefs.Preferences;
     import javafx.application.ColorScheme;
     import javafx.application.Platform;
     import javafx.collections.ObservableList;
     import javafx.scene.Scene;
     import javafx.scene.control.Dialog;

     public class ThemeManager {
         private static final String PREF_KEY = "themeMode";
         private final Preferences prefs = Preferences.userNodeForPackage(ThemeManager.class);
         private final List<Scene> scenes = new ArrayList<>();
         private ThemeMode mode;

         public ThemeManager() {
             String saved = prefs.get(PREF_KEY, ThemeMode.SYSTEM.name());
             try {
                 mode = ThemeMode.valueOf(saved);
             } catch (IllegalArgumentException ex) {
                 mode = ThemeMode.SYSTEM;
             }
             Platform.getPreferences().colorSchemeProperty().addListener((obs, oldS, newS) -> {
                 if (mode == ThemeMode.SYSTEM) {
                     scenes.forEach(this::applyTo);
                 }
             });
         }

         public ThemeMode getMode() { return mode; }

         public void setMode(ThemeMode newMode) {
             this.mode = Objects.requireNonNull(newMode);
             prefs.put(PREF_KEY, mode.name());
             scenes.forEach(this::applyTo);
         }

         public void registerScene(Scene scene) {
             if (!scenes.contains(scene)) {
                 scenes.add(scene);
             }
             applyTo(scene);
         }

         public void unregisterScene(Scene scene) { scenes.remove(scene); }

         public void applyTo(Scene scene) { applyStylesheets(scene.getStylesheets()); }

         public void styleDialog(Dialog<?> dialog) {
             applyStylesheets(dialog.getDialogPane().getStylesheets());
         }

         private void applyStylesheets(ObservableList<String> stylesheets) {
             boolean dark = mode == ThemeMode.DARK || (mode == ThemeMode.SYSTEM
                     && Platform.getPreferences().getColorScheme() == ColorScheme.DARK);
             String base = Objects.requireNonNull(getClass().getResource("/css/base.css")).toExternalForm();
             String palette = Objects.requireNonNull(
                     getClass().getResource(dark ? "/css/dark.css" : "/css/light.css")).toExternalForm();
             stylesheets.setAll(base, palette);
         }
     }
     ```

     </figure>

   - W `FxApp.start(...)` pomiędzy `stage.setScene(scene);` a `stage.show();` wstawić `ThemeManager themeManager = new ThemeManager(); themeManager.registerScene(scene); controller.setThemeManager(themeManager);`.
   - **Plik:** `MainController.java` → **dopisać** pole `@FXML private Label themeLabel;`, pole `private ThemeManager themeManager;`, metodę `setThemeManager(...)` oraz **zastąpić** tymczasową metodę `onThemeChange()`:

     <figure class="code-example" markdown="1">
     <figcaption>Podłączenie ThemeManager w MainController.java</figcaption>

     ```java
     private ThemeManager themeManager;

     public void setThemeManager(ThemeManager themeManager) {
         this.themeManager = themeManager;
         switch (themeManager.getMode()) {
             case LIGHT -> lightThemeItem.setSelected(true);
             case DARK -> darkThemeItem.setSelected(true);
             case SYSTEM -> systemThemeItem.setSelected(true);
         }
         javafx.application.Platform.getPreferences().colorSchemeProperty()
                 .addListener((o, previous, current) -> updateThemeLabel());
         updateThemeLabel();
     }

     @FXML
     private void onThemeChange() {
         if (themeManager == null) return;
         if (lightThemeItem.isSelected()) themeManager.setMode(ThemeMode.LIGHT);
         else if (darkThemeItem.isSelected()) themeManager.setMode(ThemeMode.DARK);
         else themeManager.setMode(ThemeMode.SYSTEM);
         updateThemeLabel();
     }

     private void updateThemeLabel() {
         boolean dark = themeManager.getMode() == ThemeMode.DARK
                 || (themeManager.getMode() == ThemeMode.SYSTEM && javafx.application.Platform.getPreferences()
                         .getColorScheme() == javafx.application.ColorScheme.DARK);
         themeLabel.setText("· Motyw: " + (dark ? "Ciemny" : "Jasny"));
         if (root.getScene() != null && root.getScene().getWindow() instanceof Stage stage) {
             stage.setTitle("EkoPanel GUS BDL — etap 2 (JavaFX 27: FXML + MetricCard + FilteredList, motyw "
                     + (dark ? "ciemny" : "jasny") + ")");
         }
     }
     ```

     </figure>

     W `onShowRegionDetails()` zastąpić kopiowanie arkuszy przez `themeManager.registerScene(dialogScene); dialog.setOnHidden(ev -> themeManager.unregisterScene(dialogScene));`. W `showError(...)` przed `alert.showAndWait()` dodać `themeManager.styleDialog(alert);`. W `onAbout()` przed `info.showAndWait()` dodać `themeManager.styleDialog(info);`. W `onDelete()` umieścić `themeManager.styleDialog(confirm);` przed warunkiem `if (confirm.showAndWait()...)`.
   - **Sprawdzenie:** uruchomić `javafx:run`, zaimportować `data/observations.csv`, wpisać w formularzu wartość `7,25` i kliknąć kolejno `Widok → Motyw → Ciemny` oraz `Widok → Motyw → Jasny`:
     - kolory tła, tabeli, wykresu `LineChart` i kart `MetricCard` (`#5EEAD4` vs `#0F766E`) zmieniają się natychmiast bez utraty wpisanej wartości `7,25` i bez resetowania tabeli;
     - w motywie ciemnym otwarte okno `Szczegóły regionu…` oraz dialog `Pomoc → O programie EkoPanel` mają ciemne tło i jasny tekst.

3. **Sprawdzenie trybu `Systemowy` i zapamiętania wyboru po restarcie**
   - Wykonać trzy próby bez zmian w kodzie:
     1. Wybrać w menu `Widok → Motyw → Ciemny`, zamknąć aplikację (`Ctrl+Q`) i ponownie uruchomić `javafx:run` — okno otwiera się od razu w motywie ciemnym, a w menu `Motyw` zaznaczona jest pozycja `Ciemny`.
     2. Przy wybranym ręcznie wariancie `Ciemny` przełączyć tryb jasny/ciemny w ustawieniach systemu Windows (**Ustawienia → Personalizacja → Kolory**) — wygląd aplikacji nie zmienia się (ręczny wybór nie jest nadpisywany).
     3. Przełączyć w menu na `Widok → Motyw → Systemowy` i zmienić motyw w ustawieniach systemu Windows podczas działania aplikacji — kolory otwartego okna przełączają się w locie bez restartu.

4. **Testy skalowania HiDPI (100%, 150%, 200%) i raport w `docs/lab2.md`**
   - Wykonać [macierz 12 prób DPI i motywów](../../jakosc-gui.html) dla trzech skal (`100%`, `150%`, `200%`), dwóch motywów (`Jasny`, `Ciemny` w trybie `Systemowy`) oraz dwóch szerokości okna (wąskie `700 px` i szerokie `1080 px`). Jeżeli zmiana skali systemowej w Windows nie jest możliwa, wykonać próby pomocnicze przez tymczasowe dopisanie `<option>-Dglass.win.uiScale=150%</option>` (a następnie `200%`) wewnątrz `<options>` wtyczki `javafx-maven-plugin` w `pom.xml` (po zakończeniu prób usunąć opcję wymuszającą skalę, zachowując `--enable-native-access=javafx.graphics`).
   - Utworzyć plik `docs/lab2.md` według poniższego szablonu (pierwszy wiersz pokazuje wzór opisu wyniku, pozostałe należy wypełnić na podstawie własnych prób):

     <figure class="code-example" markdown="1">
     <figcaption>Szablon pliku docs/lab2.md z przykładowo wypełnionym pierwszym wierszem</figcaption>

     ```markdown
     # Lab 2 — Raport responsywności, motywów i skalowania HiDPI (JavaFX 27)

     - **Środowisko:** JDK 27 GA, JavaFX 27, system Windows 11, rozdzielczość ekranu: ...
     - **Sposób uzyskania skali:** skala systemowa Windows / skala wymuszona JVM (`-Dglass.win.uiScale=...`)

     ## Macierz 12 prób GUI (w trybie Widok → Motyw → Systemowy)

     | Skala | Jasny, wąskie (700 px) | Jasny, szerokie (1080 px) | Ciemny, wąskie (700 px) | Ciemny, szerokie (1080 px) |
     |---|---|---|---|---|
     | 100% | OK — formularz nad tabelą (`VERTICAL`), karty MetricCard zawinięte, kwoty czytelne | OK — formularz obok tabeli (`HORIZONTAL`), 4 karty w 1 rzędzie, osie wykresu czytelne | OK — kontrast tekstu i kart `#5EEAD4` poprawny, ScrollPane dostępny | OK — pełna tabela, dialog szczegółów PL82 i Alert w ciemnym motywie |
     | 150% | ... | ... | ... | ... |
     | 200% | ... | ... | ... | ... |

     ## Próby trwałości motywu i reakcji na system
     - Zmiana motywu podczas edycji formularza (zachowanie wpisanej wartości `7,25`): ...
     - Odtworzenie wybranego motywu `Ciemny` po restarcie aplikacji: ...
     - Reakcja w locie w trybie `Systemowy` vs blokada nadpisania w trybie ręcznym: ...
     ```

     </figure>

   - **Sprawdzenie:** przy skali `200%` w oknie `700 px` i `1080 px` żaden tekst na przyciskach, w kartach `MetricCard`, w komórkach tabeli ani w oknie `Szczegóły regionu…` nie jest ucięty w sposób uniemożliwiający odczyt liczb, a `ScrollPane` pozwala przewinąć cały formularz.

<figure class="image-example" markdown="1">
  <img src="assets/ekopanel-fx-dark.png" alt="Główne okno aplikacji w JavaFX 27 przełączone do motywu ciemnego (dark.css)">
  <figcaption>Główne okno EkoPanel w motywie ciemnym.</figcaption>
</figure>

## Sprawdzenie końcowe przed oddaniem

Przed spakowaniem projektu należy przejść poniższy scenariusz weryfikacyjny od czystego uruchomienia:

1. W panelu **Maven → `ekopanel-fx` → Lifecycle** uruchomić `clean`, a następnie `compile` (`BUILD SUCCESS`), po czym uruchomić aplikację przez **Plugins → javafx → `javafx:run`**.
2. Wybrać `Widok → Motyw → Jasny` i `Plik → Importuj pakiet GUS CSV…` (`Ctrl+O`). Wskazać `data/observations.csv`. Przy szerokości około `1240` porównać okno z pierwszym PNG. Status potwierdza 75 obserwacji i motyw jasny. Widać dwie zakładki, a w `Tabela obserwacji (25)` pierwszy wiersz zaczyna się od `PL82 | Podkarpackie | UNEMP_RATE | 2020 | 9,10`. Cztery karty pokazują `25`, `4,73 % / 4,30 %`, `2,70 % – 9,10 %` i `s = 1,66 % · d = 1,23 %`.
3. Ponownie wywołać `Ctrl+O` i wskazać `data/observations-bledne.csv` — pojawia się komunikat o błędzie w **wierszu 77**, a w aplikacji pozostaje dotychczasowe **75 obserwacji**.
4. Nacisnąć `Ctrl+N`, dodać `2025 / PL82 / UNEMP_RATE / 5,80`, dwukrotnie kliknąć `5,80`, wpisać `5,60` i zatwierdzić klawiszem `Enter`. Na wykresie sprawdzić punkt dla 2025 r. W tabeli zmienić `Weryfikacja` na `Nie`, następnie na `Tak`, zaznaczyć ten wiersz i kliknąć `Usuń zaznaczony`.
5. Wybrać `PL82 — Podkarpackie` w filtrze i nacisnąć `Ctrl+D`. Porównać drugie okno z PNG. Odczytać trzy średnie (`7,54 %`, `5 616,00 PLN`, `6 460,00 PLN`) i wartości w wierszu `2024`. Zamknąć klawiszem `Esc`.
6. Wybrać `Widok → Kalkulator dynamiki` (`Ctrl+3`). Sprawdzić wynik dla `4520,00` i `6980,00` (`+54,42 %`) oraz błąd dla `0,00`. Zamknąć zakładkę kalkulatora krzyżykiem.
7. Ponownie zaimportować `observations.csv` i wybrać `Widok → Motyw → Ciemny`. Porównać okno z trzecim PNG. Liczby i układ pozostają takie jak w motywie jasnym, karty mają jasnoturkusowe paski, wiersze tabeli dwa odcienie granatu, a status kończy się tekstem `Motyw: Ciemny`. Zwęzić okno do `700`, sprawdzić formularz nad tabelą i ponownie uruchomić aplikację, aby sprawdzić zapamiętanie motywu.

**Do oddania:** projekt `ekopanel-fx`, pliki `main-view.fxml`, `metric-card.fxml`, `region-details.fxml`, arkusze CSS, dane GUS BDL, uzupełniony raport `docs/lab2.md` i zrzuty ekranu.
