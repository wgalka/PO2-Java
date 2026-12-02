---
layout: default
title: "Lab 5 — polecenia: portal wskaźników GUS BDL w Servlet i JSP"
---

# Lab 5. Zbudowanie aplikacji webowej GUS BDL w Servlet 6.0 i JSP 3.1


[Etap 4: Hibernate ORM](../../lab4/v2/README.html) · [Wyjaśnienia Servlet/JSP (v1)](../v1/README.html) · [Interaktywny poradnik animowany](poradnik.html) · [Punkt startowy Lab 5 (ZIP)](projekt-startowy.zip) · [Etap 6: Czyszczenie danych, 4 tabele i dystrybucja](../../lab6/v2/README.html)

Należy wykonywać zadania w podanej kolejności. Wszystkie zadania są wymagane. W ramach laboratorium powstaje odrębny projekt webowy `ekopanel-web` (`packaging=war`) prezentujący w przeglądarce katalog wskaźników i przekroje pięciu województw GUS BDL z wykorzystaniem wzorca **Model–View–Controller (MVC)**, przekierowania **POST–Redirect–GET (PRG)** oraz **reużywalnych komponentów widoku JSP** (wspólnych fragmentów `.jspf` i własnego znacznika `/WEB-INF/tags/kpiCard.tag`). Projekt semestralny pozostaje aplikacją desktopową; niniejsze laboratorium stanowi ćwiczenie porównawcze z architektury klient–serwer i protokołu HTTP.

**Trzy główne efekty nauki w tym laboratorium:**
1. **Cykl żądanie–odpowiedź HTTP i kontener Apache Tomcat 10.1:** budowanie archiwum `lab5.war`, ochrona widoków wewnątrz katalogu prywatnego `/WEB-INF/views/` oraz przekazywanie atrybutów z kontrolera (`HttpServlet`) do szablonu JSP przez `RequestDispatcher.forward(...)`.
2. **Reużywalne komponenty widoku JSP i wzorzec PRG:** wydzielenie wspólnego nagłówka/stopki (`.jspf`), własnego komponentu karty `<ui:kpiCard>` (`.tag`), łącznego filtrowania `GET`, operacji dodawania/edycji/usuwania `POST` z kodami `302 Found` oraz `400 Bad Request` i wyliczania średniej na typie `BigDecimal`.
3. **Bezpieczeństwo XSS oraz jakość interfejsu WWW:** konsekwentne escapowanie danych wyjściowych znacznikiem `<c:out>`, obsługa drugiej podstrony `/indicator?code=...` ze statusem `404 Not Found` dla nieistniejących kluczy, responsywny arkusz CSS i trzy tryby motywu (`system`, `light`, `dark`) z pamięcią `localStorage`.

**Środowisko pracy:** **IntelliJ IDEA 2026.3** (stabilne wydanie GA, w tym wydanie Community — bez konieczności instalowania wtyczki serwerowej IDE), **JDK 27 GA**, **Apache Tomcat 10.1.61** (Jakarta EE 10: Servlet 6.0, JSP 3.1, JSTL 3.0) oraz Maven — szczegóły w [konfiguracji środowiska](../../srodowisko.html).

<figure class="image-example" markdown="1">
  <img src="assets/ekopanel-web-list.png" alt="Widok katalogu wskaźników GUS BDL w przeglądarce z 4 komponentami ui:kpiCard, formularzem POST (PRG) i filtrem GET">
  <figcaption>Docelowy widok katalogu wskaźników GUS BDL z czterema kartami ui:kpiCard, filtrem GET oraz formularzem POST realizującym wzorzec PRG.</figcaption>
</figure>

<details markdown="1">
<summary><strong>Czym architektura webowa (Servlet / JSP) różni się od aplikacji desktopowej JavaFX?</strong></summary>

W aplikacjach Swing i JavaFX (Lab 1–4) cały stan widoku utrzymywany był ciągle w pamięci jednego procesu użytkownika, a kliknięcie przycisku wywoływało bezpośrednio metodę kontrolera w wątku GUI. W aplikacji webowej interfejs renderowany jest w przeglądarce na podstawie bezstanowego protokołu **HTTP**:

| Zagadnienie | Aplikacja desktopowa JavaFX (Lab 2–4) | Aplikacja webowa Servlet 6.0 + JSP 3.1 (Lab 5) |
|---|---|---|
| Jednostka wdrożeniowa | Aplikacja uruchamiana lokalnie (`javafx:run`) | Archiwum **WAR** (`lab5.war`) wdrażane w katalogu `webapps/` serwera **Tomcat 10.1** |
| Komunikacja z kontrolerem | Bezpośrednie zdarzenia `@FXML onAction` w pamięci JVM | Żądania sieciowe HTTP `GET` (odczyt i filtrowanie) oraz `POST` (modyfikacja stanu) |
| Wielowątkowość kontrolera | Jedna instancja kontrolera na otwarte okno użytkownika | **Jedna współdzielona instancja servletu** obsługująca równolegle wątki wielu klientów (zakaz trzymania danych żądania w polach klasy!) |
| Reużywalny komponent KPI | Klasa `KpiCardPanel` (Swing) / `MetricCard` z `fx:root` (JavaFX) | Plik znacznika JSP `/WEB-INF/tags/kpiCard.tag` wywoływany jako `<ui:kpiCard .../>` |
| Motywy i responsywność | JavaFX CSS + `Platform.Preferences` + `java.util.prefs` | CSS `@media (prefers-color-scheme: dark)` + `@media (max-width: 48rem)` + `localStorage` |

</details>

## Zadanie 5.1. Uruchomienie projektu WAR na serwerze Apache Tomcat 10.1

📚 [Dokumentacja Apache Tomcat 10.1](https://tomcat.apache.org/tomcat-10.1-doc/index.html) · [Jakarta Servlet 6.0 API](https://jakarta.ee/specifications/servlet/6.0/apidocs/)

<details markdown="1">
<summary><strong>Przestrzeń nazw jakarta.*, zakres provided, rola katalogu /WEB-INF/ oraz automatyczne przeładowanie WAR</strong></summary>

- **Dlaczego wymagany jest Apache Tomcat 10.1 (a nie Tomcat 9)?** Od specyfikacji Jakarta EE 9/10 pakiety serwerowe zmieniły nazwę z `javax.servlet.*` na `jakarta.servlet.*`. Serwer Tomcat 9 obsługuje wyłącznie starsze `javax.*` i nie załaduje servletów z pakietu `jakarta.*`, natomiast **Tomcat 10.1.x** implementuje Jakarta Servlet 6.0 oraz JSP 3.1.
- **Dlaczego `jakarta.servlet-api` ma `<scope>provided</scope>`?** Biblioteka API servletów jest potrzebna Mavenowi wyłącznie do kompilacji klas Javy — w czasie działania dostarcza ją sam kontener Tomcata (`lib/servlet-api.jar`). Natomiast biblioteka znaczników JSTL (`jakarta.servlet.jsp.jstl`) nie jest wbudowana w Tomcata, dlatego trafia do wnętrza `WEB-INF/lib/` w pliku `lab5.war`.
- **Ochrona katalogu `/WEB-INF/`:** Każdy plik umieszczony bezpośrednio w `src/main/webapp/` (np. `/css/app.css`) jest publicznie dostępny przez URL. Z kolei katalog `src/main/webapp/WEB-INF/` jest zablokowany przez serwer dla bezpośrednich żądań z przeglądarki (zwraca `404`), lecz servlet może przekazać do niego sterowanie wewnątrz serwera metodą `req.getRequestDispatcher("/WEB-INF/views/indicators.jsp").forward(req, resp)`. Dzięki temu użytkownik nigdy nie otworzy „surowego” szablonu JSP z pominięciem kontrolera.

</details>

Pierwsze wdrożenie projektu webowego należy wykonać w czterech krokach.

1. **Pobranie projektu startowego i otwarcie w IntelliJ IDEA**
   - Pobrać archiwum [projekt-startowy.zip](projekt-startowy.zip) i rozpakować jego zawartość do katalogu `PO2-EkoPanel/ekopanel-web` (tak aby plik `pom.xml` znajdował się bezpośrednio w `PO2-EkoPanel/ekopanel-web/pom.xml`).
   - Otworzyć `PO2-EkoPanel/ekopanel-web/pom.xml` w IntelliJ IDEA (**File → Open… → Open as Project**), sprawdzić ustawienie **JDK 27 GA** w **Project Structure** i zapoznać się ze strukturą plików startowych:

     <figure class="code-example" markdown="1">
     <figcaption>Struktura projektu startowego PO2-EkoPanel/ekopanel-web</figcaption>

     ```text
     PO2-EkoPanel/ekopanel-web/
     ├── pom.xml                        ← packaging=war, finalName=lab5, JDK 27
     ├── docs/
     └── src/main/
         ├── java/pl/uczelnia/ekopanel/web/
         │   ├── EconomicIndicator.java ← rekord wskaźnika z wartością BigDecimal (skala 2)
         │   ├── RegionSeriesRow.java   ← rekord przekroju 5 województw GUS (2020, 2022, 2024, średnia)
         │   ├── IndicatorDataService.java ← słownik GUS BDL i dane regionalne
         │   └── IndicatorServlet.java  ← kontroler @WebServlet("/indicators")
         └── webapp/
             ├── index.jsp              ← przekierowanie startowe na /indicators
             └── WEB-INF/
                 └── views/
                     └── indicators.jsp ← chroniony widok JSP przekazywany przez forward()
     ```

     </figure>

   <details markdown="1">
   <summary><strong>Odczyt rekordów Javy w wyrażeniach EL na serwerze Tomcat 10.1</strong></summary>

   Silnik Apache Tomcat 10.1 implementuje Jakarta Expression Language 5.0, w którym domyślny `BeanELResolver` rozpoznaje gettery `getXxx()`, natomiast natywny `RecordELResolver` pojawił się dopiero w EL 6.0 (Jakarta EE 11). W projekcie startowym rekordy `EconomicIndicator` i `RegionSeriesRow` udostępniają zarówno metody akcesorowe wywoływane z nawiasami (np. `${item.code()}`, `${item.formattedValue()}`), jak i delegujące gettery JavaBeans — dzięki temu oba warianty zapisu w JSP działają bez wyjątku `PropertyNotFoundException`.

   </details>

2. **Zbudowanie archiwum `target/lab5.war` w Mavenie**
   - W prawym panelu **Maven** rozwinąć **`ekopanel-web` → Lifecycle** i kliknąć dwukrotnie **`clean`**, a następnie **`package`**.
   - **Sprawdzenie:** w konsoli pojawia się komunikat **`BUILD SUCCESS`**, a w katalogu `PO2-EkoPanel/ekopanel-web/target/` powstaje plik **`lab5.war`** (nazwa pliku określa ścieżkę kontekstu aplikacji `/lab5` na serwerze Tomcat).

3. **Pobranie serwera Apache Tomcat 10.1.61 i uruchomienie aplikacji**
   - Pobrać archiwum ZIP **Apache Tomcat 10.1.61** z oficjalnego repozytorium Apache ([katalog wydania v10.1.61/bin](https://archive.apache.org/dist/tomcat/tomcat-10/v10.1.61/bin/) — plik `apache-tomcat-10.1.61.zip` lub `apache-tomcat-10.1.61-windows-x64.zip`) i rozpakować je obok projektu jako `PO2-EkoPanel/apache-tomcat-10.1.61`.
   - Otworzyć terminal **PowerShell** w katalogu `PO2-EkoPanel/apache-tomcat-10.1.61`, skopiować zbudowany plik `lab5.war` do podkatalogu `webapps/`, wskazać zmienną `JAVA_HOME` na **JDK 27 GA** i uruchomić serwer w bieżącym oknie konsoli:

     <figure class="code-example" markdown="1">
     <figcaption>Wdrożenie lab5.war i uruchomienie Apache Tomcat 10.1.61 w PowerShell</figcaption>

     ```powershell
     cd C:\ścieżka\do\PO2-EkoPanel\apache-tomcat-10.1.61
     Copy-Item ..\ekopanel-web\target\lab5.war .\webapps\ -Force
     $env:JAVA_HOME = Split-Path (Split-Path (Get-Command javac.exe).Source)
     .\bin\catalina.bat run
     ```

     </figure>

     *(Jeżeli polecenie `Get-Command javac.exe` nie znajduje JDK 27 w zmiennej `PATH`, przypisać ścieżkę bezpośrednio, np. `$env:JAVA_HOME = "C:\Users\...\openjdk-27.0.1"` — katalog nadrzędny nad `bin\java.exe`. Aby w kolejnych zadaniach odświeżyć działającą aplikację po zmianach w kodzie, wystarczy przebudować `Maven → Lifecycle → package` i ponownie wykonać w drugim oknie PowerShell samo polecenie `Copy-Item ..\ekopanel-web\target\lab5.war .\webapps\ -Force` — uruchomiony Tomcat automatycznie wypakuje nową wersję `lab5.war` w ciągu około 2 sekund).*

4. **Weryfikacja działania servletu oraz ochrony katalogu `/WEB-INF/`**
   - Otworzyć w przeglądarce adres `http://localhost:8080/lab5/indicators` — wyświetla się tabela 4 startowych wskaźników GUS BDL (`UNEMP_RATE` = `6,10 %`, `AVG_WAGE` = `6 980,00 PLN`, `INV_PER_CAPITA` = `7 650,00 PLN`, `CPI_INDEX` = `103,60 pkt`).
   - Wpisać w pasku adresu bezpośrednią ścieżkę do pliku JSP: `http://localhost:8080/lab5/WEB-INF/views/indicators.jsp` (oraz nacisnąć `F12` → zakładka **Network**).
   - **Sprawdzenie:** dla `/lab5/indicators` serwer zwraca status **`200`**, natomiast dla bezpośredniego wejścia w `/WEB-INF/views/indicators.jsp` zwraca status **`404 Not Found`**.

**Wynik:** aplikacja `lab5.war` działa na serwerze Apache Tomcat 10.1 z JDK 27 GA, a widoki JSP w `/WEB-INF/views/` są chronione przed bezpośrednim odczytem z przeglądarki.

## Zadanie 5.2. Reużywalne komponenty widoku JSP: arkusz CSS, fragmenty `.jspf` oraz znacznik `kpiCard.tag`

🎬 **[Otwórz animowaną miniinstrukcję: Własny znacznik kpiCard.tag i wspólne fragmenty JSP](poradnik.html#tags)**

<details markdown="1">
<summary><strong>Dyrektywa include (.jspf), kodowanie UTF-8 fragmentów oraz własne pliki znaczników (.tag)</strong></summary>

W profesjonalnych aplikacjach JSP nie powiela się nagłówka, paska nawigacji ani kart podsumowań na każdej podstronie:
1. **Zewnętrzne zasoby statyczne (`/css/app.css`, `/js/theme.js`):** Umieszczone poza `WEB-INF` są pobierane i buforowane przez przeglądarkę dla wszystkich podstron. Zawsze należy odwoływać się do nich z prefiksem kontekstu `${pageContext.request.contextPath}/css/app.css`, aby ścieżki działały poprawnie pod kontekstem `/lab5`.
2. **Fragmenty JSP (`/WEB-INF/views/fragments/header.jspf`, `footer.jspf`):** Dołączane statyczną dyrektywą `<%@ include file="/WEB-INF/views/fragments/header.jspf" %>` podczas kompilacji strony JSP. **Ważne:** na początku każdego pliku `.jspf` należy umieścić `<%@ page pageEncoding="UTF-8" %>`, ponieważ bez tej deklaracji kompilator Jasper w Tomcacie 10.1 odczytuje dołączane pliki `.jspf` w kodowaniu `ISO-8859-1`, uszkadzając polskie znaki diakrytyczne.
3. **Własne pliki znaczników (`/WEB-INF/tags/kpiCard.tag`):** Stanowią webowy odpowiednik `KpiCardPanel` ze Swinga i `MetricCard` z JavaFX — przyjmują typowane atrybuty (`<%@ attribute name="title" required="true" %>`), hermetyzują strukturę HTML i wywołują `<c:out value="..."/>` w jednym miejscu.

</details>

Warstwę reużywalnych zasobów i komponentów widoku należy zbudować w trzech krokach.

1. **Arkusz stylów `src/main/webapp/css/app.css` oraz skrypt motywu `src/main/webapp/js/theme.js`**
   - **Plik:** `src/main/webapp/css/app.css` — utworzyć responsywny arkusz CSS obsługujący motyw systemowy (`prefers-color-scheme: dark`), ręczne przełączniki `data-theme="light"` / `data-theme="dark"` oraz układ mobilny poniżej `48rem` (`768 px`):

     <figure class="code-example" markdown="1">
     <figcaption>src/main/webapp/css/app.css (nowy plik)</figcaption>

     ```css
     :root {
         color-scheme: light;
         --bg: #f7f9fc;
         --surface: #ffffff;
         --text: #1f2937;
         --muted: #5b6878;
         --border: #d6dee9;
         --accent: #0F766E;
         --accent-hover: #115e59;
         --danger: #b42318;
         --danger-bg: #fee4e2;
     }

     :root[data-theme="dark"] {
         color-scheme: dark;
         --bg: #1b2430;
         --surface: #242f3e;
         --text: #edf2f8;
         --muted: #a9b6c7;
         --border: #3c4a5d;
         --accent: #5EEAD4;
         --accent-hover: #2dd4bf;
         --danger: #ffb4ab;
         --danger-bg: #451a1a;
     }

     @media (prefers-color-scheme: dark) {
         :root:not([data-theme]) {
             color-scheme: dark;
             --bg: #1b2430;
             --surface: #242f3e;
             --text: #edf2f8;
             --muted: #a9b6c7;
             --border: #3c4a5d;
             --accent: #5EEAD4;
             --accent-hover: #2dd4bf;
             --danger: #ffb4ab;
             --danger-bg: #451a1a;
         }
     }

     * { box-sizing: border-box; }
     body {
         margin: 0;
         font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
         background: var(--bg);
         color: var(--text);
         line-height: 1.5;
     }
     .container { max-width: 1140px; margin: 0 auto; padding: 1rem 1.25rem 2rem; }
     .top-bar {
         display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center;
         gap: 1rem; padding: 0.85rem 1.25rem; background: var(--surface);
         border-bottom: 1px solid var(--border); margin-bottom: 1.25rem;
     }
     .brand { font-weight: 700; font-size: 1.15rem; color: var(--accent); text-decoration: none; }
     .nav-links { display: flex; flex-wrap: wrap; align-items: center; gap: 1rem; }
     .nav-links a { color: var(--text); text-decoration: none; font-weight: 500; }
     .nav-links a:hover { color: var(--accent); text-decoration: underline; }

     .kpi-grid {
         display: grid;
         grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
         gap: 0.85rem;
         margin-bottom: 1.25rem;
     }
     .kpi-card {
         background: var(--surface);
         border: 1px solid var(--border);
         border-left: 4px solid var(--accent);
         border-radius: 10px;
         padding: 0.85rem 1rem;
     }
     .kpi-title { font-size: 0.82rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.03em; }
     .kpi-value { font-size: 1.45rem; font-weight: 700; margin: 0.2rem 0; }
     .kpi-unit { font-size: 0.95rem; font-weight: 600; color: var(--muted); margin-left: 0.25rem; }
     .kpi-subtitle { font-size: 0.85rem; color: var(--accent); }

     .workspace {
         display: grid;
         grid-template-columns: minmax(270px, 340px) 1fr;
         gap: 1.25rem;
         align-items: start;
     }
     @media (max-width: 48rem) {
         .workspace { grid-template-columns: 1fr; }
     }

     .panel {
         background: var(--surface);
         border: 1px solid var(--border);
         border-radius: 10px;
         padding: 1.1rem;
     }
     .panel h2 { margin: 0 0 0.85rem; font-size: 1.1rem; }
     .field { display: flex; flex-direction: column; gap: 0.3rem; margin-bottom: 0.75rem; font-size: 0.9rem; }
     input, select, button {
         font: inherit; padding: 0.45rem 0.65rem; border-radius: 6px;
         border: 1px solid var(--border); background: var(--surface); color: var(--text);
     }
     .btn-primary {
         background: var(--accent); color: #ffffff; border: none; font-weight: 600; cursor: pointer;
     }
     :root[data-theme="dark"] .btn-primary { color: #0f172a; }
     @media (prefers-color-scheme: dark) {
         :root:not([data-theme]) .btn-primary { color: #0f172a; }
     }
     .btn-danger {
         background: transparent; color: var(--danger); border: 1px solid var(--danger);
         padding: 0.2rem 0.55rem; font-size: 0.82rem; cursor: pointer;
     }
     .alert-error {
         background: var(--danger-bg); color: var(--danger); border: 1px solid var(--danger);
         border-radius: 8px; padding: 0.75rem 1rem; margin-bottom: 1rem; font-weight: 500;
     }
     .filter-bar { display: flex; flex-wrap: wrap; gap: 0.65rem; align-items: end; margin-bottom: 0.85rem; }
     .table-wrap { overflow-x: auto; }
     table { width: 100%; border-collapse: collapse; }
     th, td { padding: 0.65rem 0.75rem; border-bottom: 1px solid var(--border); text-align: left; }
     th { font-size: 0.82rem; color: var(--muted); text-transform: uppercase; }
     .num { text-align: right; font-variant-numeric: tabular-nums; }
     .actions { display: flex; flex-wrap: wrap; gap: 0.5rem; align-items: center; }
     .actions a { color: var(--accent); text-decoration: none; font-size: 0.88rem; font-weight: 500; }
     .footer { margin-top: 2rem; font-size: 0.85rem; color: var(--muted); text-align: center; }
     ```

     </figure>

   - **Plik:** `src/main/webapp/js/theme.js` — utworzyć skrypt przełączający i utrwalający motyw w `localStorage`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/webapp/js/theme.js (nowy plik)</figcaption>

     ```javascript
     (() => {
         const root = document.documentElement;
         const select = document.getElementById('themeMode');
         const allowed = ['system', 'light', 'dark'];

         function applyMode(mode) {
             const chosen = allowed.includes(mode) ? mode : 'system';
             if (chosen === 'system') {
                 root.removeAttribute('data-theme');
             } else {
                 root.setAttribute('data-theme', chosen);
             }
             if (select) {
                 select.value = chosen;
             }
             localStorage.setItem('themeMode', chosen);
         }

         applyMode(localStorage.getItem('themeMode') || 'system');
         if (select) {
             select.addEventListener('change', () => applyMode(select.value));
         }
     })();
     ```

     </figure>

2. **Wspólny nagłówek `header.jspf`, stopka `footer.jspf` oraz komponent `kpiCard.tag`**
   - **Plik:** `src/main/webapp/WEB-INF/views/fragments/header.jspf` — utworzyć wspólny pasek nawigacji i selektor motywu:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/webapp/WEB-INF/views/fragments/header.jspf (nowy plik)</figcaption>

     ```jsp
     <%@ page pageEncoding="UTF-8" %>
     <header class="top-bar">
         <a class="brand" href="${pageContext.request.contextPath}/indicators">
             EkoPanel Web — GUS BDL
         </a>
         <nav class="nav-links" aria-label="Główna nawigacja">
             <a href="${pageContext.request.contextPath}/indicators">Katalog wskaźników GUS</a>
             <a href="${pageContext.request.contextPath}/indicator?code=AVG_WAGE">Porównanie województw (AVG_WAGE)</a>
             <label for="themeMode">Motyw:
                 <select id="themeMode" name="themeMode">
                     <option value="system">Systemowy</option>
                     <option value="light">Jasny</option>
                     <option value="dark">Ciemny</option>
                 </select>
             </label>
         </nav>
     </header>
     ```

     </figure>

   - **Plik:** `src/main/webapp/WEB-INF/views/fragments/footer.jspf` — utworzyć wspólną stopkę ładującą `theme.js`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/webapp/WEB-INF/views/fragments/footer.jspf (nowy plik)</figcaption>

     ```jsp
     <%@ page pageEncoding="UTF-8" %>
     <footer class="footer">
         EkoPanel Web · Bank Danych Lokalnych GUS · Jakarta Servlet 6.0 &amp; JSP 3.1
     </footer>
     <script src="${pageContext.request.contextPath}/js/theme.js"></script>
     ```

     </figure>

   - **Plik:** `src/main/webapp/WEB-INF/tags/kpiCard.tag` — utworzyć reużywalny plik znacznika z dwoma atrybutami wymaganymi (`title`, `value`) i dwoma opcjonalnymi (`unit`, `subtitle`), wypisujący dane wyłącznie przez `<c:out>`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/webapp/WEB-INF/tags/kpiCard.tag (nowy plik)</figcaption>

     ```jsp
     <%@ tag pageEncoding="UTF-8" trimDirectiveWhitespaces="true" %>
     <%@ taglib prefix="c" uri="jakarta.tags.core" %>
     <%@ attribute name="title" required="true" type="java.lang.String" %>
     <%@ attribute name="value" required="true" type="java.lang.Object" %>
     <%@ attribute name="unit" required="false" type="java.lang.String" %>
     <%@ attribute name="subtitle" required="false" type="java.lang.String" %>

     <article class="kpi-card">
         <div class="kpi-title"><c:out value="${title}"/></div>
         <div class="kpi-value">
             <c:out value="${value}"/>
             <c:if test="${not empty unit}">
                 <span class="kpi-unit"><c:out value="${unit}"/></span>
             </c:if>
         </div>
         <c:if test="${not empty subtitle}">
             <div class="kpi-subtitle"><c:out value="${subtitle}"/></div>
         </c:if>
     </article>
     ```

     </figure>

3. **Podłączenie `header.jspf`, `footer.jspf` i czterech kart `<ui:kpiCard>` w `indicators.jsp`**
   - **Plik:** `src/main/webapp/WEB-INF/views/indicators.jsp` → **zastąpić** zawartość pliku widokiem korzystającym z arkusza `app.css`, fragmentów `.jspf` oraz czterech instancji `<ui:kpiCard>`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/webapp/WEB-INF/views/indicators.jsp (po Zadaniu 5.2)</figcaption>

     ```jsp
     <%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
     <%@ taglib prefix="c" uri="jakarta.tags.core" %>
     <%@ taglib prefix="ui" tagdir="/WEB-INF/tags" %>
     <!doctype html>
     <html lang="pl">
     <head>
         <meta charset="UTF-8">
         <meta name="viewport" content="width=device-width, initial-scale=1.0">
         <title>EkoPanel Web — Katalog wskaźników GUS BDL</title>
         <link rel="stylesheet" href="${pageContext.request.contextPath}/css/app.css">
     </head>
     <body>
     <%@ include file="/WEB-INF/views/fragments/header.jspf" %>

     <main class="container">
         <section class="kpi-grid" aria-label="Podsumowanie słownika GUS">
             <ui:kpiCard title="Liczba wskaźników" value="${totalCount}" unit="szt." subtitle="Słownik GUS BDL"/>
             <ui:kpiCard title="Kategorie GUS" value="${categoryCount}" unit="grup" subtitle="Aktywne dziedziny"/>
             <ui:kpiCard title="Widoczne wskaźniki" value="${not empty filteredCount ? filteredCount : totalCount}" unit="z ${totalCount}" subtitle="Wynik aktywnego filtra"/>
             <ui:kpiCard title="Liczba województw" value="${regionCount}" unit="NTS-2" subtitle="PL82 · PL21 · PL22 · PL91 · PL41"/>
         </section>

         <section class="panel">
             <h2>Katalog wskaźników GUS BDL</h2>
             <div class="table-wrap">
                 <table>
                     <thead>
                     <tr>
                         <th>Kod</th>
                         <th>Nazwa wskaźnika GUS</th>
                         <th>Kategoria</th>
                         <th class="num">Wartość</th>
                         <th>Jedn.</th>
                     </tr>
                     </thead>
                     <tbody>
                     <c:forEach var="item" items="${indicators}">
                         <tr>
                             <td><strong><c:out value="${item.code()}"/></strong></td>
                             <td><c:out value="${item.name()}"/></td>
                             <td><c:out value="${item.category()}"/></td>
                             <td class="num"><c:out value="${item.formattedValue()}"/></td>
                             <td><c:out value="${item.unit()}"/></td>
                         </tr>
                     </c:forEach>
                     </tbody>
                 </table>
             </div>
         </section>
     </main>

     <%@ include file="/WEB-INF/views/fragments/footer.jspf" %>
     </body>
     </html>
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `Maven → Lifecycle → package`, przekopiować `target/lab5.war` do `apache-tomcat-10.1.61/webapps/` i odświeżyć `http://localhost:8080/lab5/indicators` — u góry strony widoczny jest pasek nawigacji z selektorem `Motyw`, poniżej siatka czterech stylizowanych kart `<ui:kpiCard>` (`4 szt.`, `4 grup`, `4 z 4`, `5 NTS-2`), a przełączenie `Motyw → Ciemny` i odświeżenie `F5` zachowuje ciemną paletę kolorów.

**Wynik:** nagłówek, stopka, arkusz CSS i komponent `kpiCard.tag` są zdefiniowane w jednym miejscu i gotowe do współdzielenia między wieloma podstronami.

## Zadanie 5.3. Filtrowanie `GET`, dodawanie i edycja `POST` z wzorcem PRG oraz walidacja na `BigDecimal`

🎬 **[Otwórz animowaną miniinstrukcję: Przepływ POST → Redirect (302) → GET vs status 400](poradnik.html#prg)**

<details markdown="1">
<summary><strong>Dlaczego filtrowanie używa GET, zapis używa POST z przekierowaniem 302 (PRG) lub statusem 400, a katalog pokazuje licznik zamiast średniej?</strong></summary>

- **Idempotentne żądania `GET` dla filtrów:** Formularz wyszukiwania ma atrybut `method="get"`, dzięki czemu wybrane kryteria pojawiają się jawnie w adresie URL (np. `/lab5/indicators?category=Wynagrodzenia&q=brutto`) — taki link można zapisać w zakładce i bezpiecznie odświeżać.
- **Dlaczego na liście katalogowej prezentuje się licznik (`Widoczne wskaźniki: k z n`), a nie średnią?** Katalog gromadzi wskaźniki wyrażone w nieporównywalnych jednostkach miary (`%`, `PLN`, `pkt`), więc średnia arytmetyczna łącząca stopę bezrobocia z płacą brutto w złotych nie ma interpretacji ekonomicznej. Miary przekrojowe na typie `BigDecimal` wyznacza się w Zadaniu 5.4 na podstronie pojedynczego wskaźnika (`/indicator?code=...`), gdzie wszystkie obserwacje wojewódzkie mają tę samą jednostkę.
- **Wzorzec POST–Redirect–GET (PRG) dla modyfikacji stanu:** Operacje zmieniające dane (`add`, `update`, `delete`) przesyłane są metodą `POST`. Gdyby po udanym zapisie servlet wykonał `forward()` bezpośrednio z metody `doPost()`, wciśnięcie klawisza `F5` w przeglądarce ponowiłoby wysłanie formularza `POST` i spowodowało duplikat lub błąd. Zamiast tego servlet:
  - **przy sukcesie** odsyła nagłówek przekierowania **`302 Found`** (`resp.sendRedirect(req.getContextPath() + "/indicators")`), po którym przeglądarka wykonuje świeże, bezpieczne żądanie `GET /lab5/indicators` (`200 OK`);
  - **przy błędzie walidacji** ustawia kod **`400 Bad Request`** (`resp.setStatus(HttpServletResponse.SC_BAD_REQUEST)`), zapisuje komunikat błędu oraz dotychczas wpisane teksty w atrybutach `req.setAttribute(...)` i wykonuje `forward()` do `indicators.jsp`, aby użytkownik poprawił błędne pole bez ponownego wpisywania całego formularza.

```mermaid
sequenceDiagram
    actor U as Przeglądarka
    participant S as IndicatorServlet
    participant D as IndicatorDataService
    U->>S: POST /lab5/indicators (formularz)
    alt Dane poprawne
        S->>D: add(...) lub update(...)
        S-->>U: HTTP 302 Found (Location: /lab5/indicators)
        U->>S: GET /lab5/indicators
        S-->>U: HTTP 200 OK (zaktualizowany widok)
    else Błąd walidacji
        S-->>U: HTTP 400 Bad Request + forward() z zachowanymi polami
    end
```

</details>

Obsługę filtru i operacji CRUD należy zbudować w trzech krótkich krokach, wdrażając archiwum `lab5.war` już po uruchomieniu filtrowania `GET`.

1. **Filtrowanie listy metodą `GET` (`category` i `q`) z licznikiem widocznych wskaźników**
   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/web/IndicatorDataService.java` → dodać na górze import `java.util.Locale`, a bezargumentową metodę `findAll()` **zastąpić** metodą filtrującą jednocześnie po kategorii i frazie wyszukiwania:

     <figure class="code-example" markdown="1">
     <figcaption>Metoda findAll(categoryFilter, query) zastępowana w IndicatorDataService.java</figcaption>

     ```java
     public List<EconomicIndicator> findAll(String categoryFilter, String query) {
         String cat = categoryFilter == null ? "" : categoryFilter.strip();
         String q = query == null ? "" : query.strip().toLowerCase(Locale.ROOT);

         return storage.stream()
                 .filter(i -> cat.isEmpty() || "Wszystkie".equalsIgnoreCase(cat)
                         || i.category().equalsIgnoreCase(cat))
                 .filter(i -> q.isEmpty()
                         || i.code().toLowerCase(Locale.ROOT).contains(q)
                         || i.name().toLowerCase(Locale.ROOT).contains(q))
                 .toList();
     }
     ```

     </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/web/IndicatorServlet.java` → **zastąpić** zawartość pliku kontrolerem odczytującym parametry `category` oraz `q` w `doGet()` i przekazującym atrybut `filteredCount` (`filtered.size()`):

     <figure class="code-example" markdown="1">
     <figcaption>IndicatorServlet.java — krok 1: obsługa filtrowania GET i licznika filteredCount</figcaption>

     ```java
     package pl.uczelnia.ekopanel.web;

     import jakarta.servlet.ServletException;
     import jakarta.servlet.annotation.WebServlet;
     import jakarta.servlet.http.HttpServlet;
     import jakarta.servlet.http.HttpServletRequest;
     import jakarta.servlet.http.HttpServletResponse;
     import java.io.IOException;
     import java.util.List;

     @WebServlet("/indicators")
     public class IndicatorServlet extends HttpServlet {
         private final IndicatorDataService service = IndicatorDataService.getInstance();

         @Override
         protected void doGet(HttpServletRequest req, HttpServletResponse resp)
                 throws ServletException, IOException {
             String category = req.getParameter("category");
             String query = req.getParameter("q");
             populateViewAttributes(req, category, query);
             req.getRequestDispatcher("/WEB-INF/views/indicators.jsp").forward(req, resp);
         }

         private void populateViewAttributes(HttpServletRequest req, String category, String query) {
             String selectedCategory = (category == null || category.isBlank()) ? "Wszystkie" : category.strip();
             String searchQuery = query == null ? "" : query.strip();
             List<EconomicIndicator> filtered = service.findAll(selectedCategory, searchQuery);

             req.setAttribute("indicators", filtered);
             req.setAttribute("categories", IndicatorDataService.CATEGORIES);
             req.setAttribute("units", IndicatorDataService.UNITS);
             req.setAttribute("selectedCategory", selectedCategory);
             req.setAttribute("searchQuery", searchQuery);
             req.setAttribute("totalCount", service.countAll());
             req.setAttribute("categoryCount", service.countDistinctCategories());
             req.setAttribute("filteredCount", filtered.size());
             req.setAttribute("regionCount", IndicatorDataService.REGION_COUNT);
         }
     }
     ```

     </figure>

   - **Plik:** `src/main/webapp/WEB-INF/views/indicators.jsp` → wewnątrz istniejącej sekcji `<section class="panel">` (bezpośrednio pod `<h2>Katalog wskaźników GUS BDL</h2>`, nad `<div class="table-wrap">`) **dopisać** pasek filtru `method="get"`, a w `<tbody>` pod `</c:forEach>` **dopisać** wiersz pustego wyniku:

     <figure class="code-example" markdown="1">
     <figcaption>Pasek filtru GET i komunikat pustej tabeli dopisywane w WEB-INF/views/indicators.jsp</figcaption>

     ```jsp
     <%-- 1. Dopisać pod <h2>Katalog wskaźników GUS BDL</h2> (nad <div class="table-wrap">): --%>
     <form method="get" action="${pageContext.request.contextPath}/indicators" class="filter-bar">
         <label class="field" style="margin-bottom:0;">Kategoria:
             <select name="category">
                 <option value="Wszystkie" <c:if test="${selectedCategory == 'Wszystkie'}">selected</c:if>>Wszystkie</option>
                 <c:forEach var="cat" items="${categories}">
                     <option value="<c:out value="${cat}"/>"
                             <c:if test="${cat == selectedCategory}">selected</c:if>>
                         <c:out value="${cat}"/>
                     </option>
                 </c:forEach>
             </select>
         </label>
         <label class="field" style="margin-bottom:0; flex:1; min-width:180px;">Szukaj kodu lub nazwy:
             <input type="text" name="q" value="<c:out value="${searchQuery}"/>" placeholder="np. bezrobocia lub AVG">
         </label>
         <button type="submit" class="btn-primary">Filtruj (GET)</button>
         <a href="${pageContext.request.contextPath}/indicators">Wyczyść</a>
     </form>

     <%-- 2. Dopisać w <tbody> bezpośrednio pod </c:forEach>: --%>
     <c:if test="${empty indicators}">
         <tr>
             <td colspan="5" style="text-align:center; padding:1.25rem;">
                 Brak wskaźników spełniających podane kryteria.
             </td>
         </tr>
     </c:if>
     ```

     </figure>

   - **Sprawdzenie:** uruchomić `Maven → Lifecycle → package`, skopiować `target/lab5.war` do `webapps/` i sprawdzić w przeglądarce:
     1. Wybrać kategorię `Wynagrodzenia` i kliknąć `Filtruj (GET)` — adres zmienia się na `/lab5/indicators?category=Wynagrodzenia&q=`, karta `Widoczne wskaźniki` pokazuje **`1 z 4`**, a w tabeli widnieje tylko `AVG_WAGE`.
     2. Wpisać w polu `Szukaj` frazę `BRAK_TAKIEGO_KODU` i kliknąć `Filtruj (GET)` — serwer zwraca status **`200 OK`**, karta `Widoczne wskaźniki` pokazuje **`0 z 4`**, a w tabeli wyświetla się komunikat `Brak wskaźników spełniających podane kryteria.`. Kliknąć `Wyczyść` (`4 z 4`).

2. **Dodawanie nowego wskaźnika metodą `POST` z walidacją `BigDecimal` i wzorcem PRG (`302` vs `400`)**
   - **Plik:** `IndicatorDataService.java` → na końcu klasy **dopisać** synchronizowaną metodę zapisu z kontrolą unikalności kodu:

     <figure class="code-example" markdown="1">
     <figcaption>Metoda add(...) dopisywana w IndicatorDataService.java</figcaption>

     ```java
     public synchronized void add(EconomicIndicator indicator) {
         boolean exists = storage.stream().anyMatch(i -> i.code().equalsIgnoreCase(indicator.code()));
         if (exists) {
             throw new IllegalArgumentException("Wskaźnik o kodzie " + indicator.code() + " już istnieje.");
         }
         storage.add(indicator);
     }
     ```

     </figure>

   - **Plik:** `IndicatorServlet.java` → dodać na górze importy `java.math.BigDecimal`, `java.math.RoundingMode` oraz `java.util.Locale`, a wewnątrz klasy (pod `doGet(...)`) **dopisać** metodę `doPost(...)` realizującą wzorzec PRG oraz metody pomocnicze `validateInput(...)` i `parseDecimal(...)`:

     <figure class="code-example" markdown="1">
     <figcaption>Metody doPost(...), validateInput(...) i parseDecimal(...) dopisywane w IndicatorServlet.java</figcaption>

     ```java
     @Override
     protected void doPost(HttpServletRequest req, HttpServletResponse resp)
             throws ServletException, IOException {
         req.setCharacterEncoding("UTF-8");

         String rawCode = req.getParameter("code");
         String rawName = req.getParameter("name");
         String rawCategory = req.getParameter("category");
         String rawValue = req.getParameter("latestValue");
         String rawUnit = req.getParameter("unit");

         String code = rawCode == null ? "" : rawCode.strip().toUpperCase(Locale.ROOT);
         String name = rawName == null ? "" : rawName.strip();
         String category = rawCategory == null ? "" : rawCategory.strip();
         String valueText = rawValue == null ? "" : rawValue.strip();
         String unit = rawUnit == null ? "" : rawUnit.strip();

         try {
             validateInput(code, name, category, unit);
             BigDecimal parsedValue = parseDecimal(valueText);
             service.add(new EconomicIndicator(code, name, category, parsedValue, unit));
             resp.sendRedirect(req.getContextPath() + "/indicators");
         } catch (IllegalArgumentException ex) {
             resp.setStatus(HttpServletResponse.SC_BAD_REQUEST);
             req.setAttribute("errorMessage", ex.getMessage());
             req.setAttribute("formCode", code);
             req.setAttribute("formName", name);
             req.setAttribute("formCategory", category);
             req.setAttribute("formValue", rawValue == null ? "" : rawValue);
             req.setAttribute("formUnit", unit);
             populateViewAttributes(req, null, null);
             req.getRequestDispatcher("/WEB-INF/views/indicators.jsp").forward(req, resp);
         }
     }

     private static void validateInput(String code, String name, String category, String unit) {
         if (!code.matches("[A-Z][A-Z0-9_]{1,29}")) {
             throw new IllegalArgumentException(
                     "Kod wskaźnika musi mieć 2–30 znaków: wielka litera na początku, dalej wielkie litery, cyfry lub podkreślenia.");
         }
         if (name.isEmpty() || name.length() > 120) {
             throw new IllegalArgumentException("Nazwa wskaźnika musi liczyć od 1 do 120 znaków.");
         }
         if (!IndicatorDataService.CATEGORIES.contains(category)) {
             throw new IllegalArgumentException("Należy wybrać kategorię ze słownika GUS.");
         }
         if (!IndicatorDataService.UNITS.contains(unit)) {
             throw new IllegalArgumentException("Dozwolone jednostki miary to: %, PLN lub pkt.");
         }
     }

     private static BigDecimal parseDecimal(String text) {
         if (text == null || text.isBlank()) {
             throw new IllegalArgumentException("Wartość wskaźnika nie może być pusta.");
         }
         try {
             String normalized = text.strip().replace(" ", "").replace("\u00A0", "").replace(',', '.');
             return new BigDecimal(normalized).setScale(2, RoundingMode.HALF_UP);
         } catch (NumberFormatException ex) {
             throw new IllegalArgumentException("Wartość wskaźnika musi być poprawną liczbą dziesiętną.");
         }
     }
     ```

     </figure>

   - **Plik:** `src/main/webapp/WEB-INF/views/indicators.jsp` → otoczyć istniejącą sekcję katalogu `<section class="panel">...</section>` dwukolumnowym kontenerem `<div class="workspace">`, wstawiając nad nim pasek błędu `alert-error`, a po lewej stronie formularz `method="post"` (przygotowany już także pod tryb `${editMode}` z kroku 3):

     <figure class="code-example" markdown="1">
     <figcaption>Pasek błędu i lewa kolumna formularza POST w WEB-INF/views/indicators.jsp</figcaption>

     ```jsp
     <c:if test="${not empty errorMessage}">
         <div class="alert-error" role="alert">
             <c:out value="${errorMessage}"/>
         </div>
     </c:if>

     <div class="workspace">
         <section class="panel">
             <h2>
                 <c:choose>
                     <c:when test="${editMode}">Edycja wskaźnika: <c:out value="${formCode}"/></c:when>
                     <c:otherwise>Nowy wskaźnik GUS BDL</c:otherwise>
                 </c:choose>
             </h2>
             <form method="post" action="${pageContext.request.contextPath}/indicators">
                 <input type="hidden" name="action" value="${editMode ? 'update' : 'add'}">

                 <label class="field">Kod wskaźnika:
                     <input type="text" name="code" value="<c:out value="${formCode}"/>"
                            placeholder="np. AVG_WAGE_2024" <c:if test="${editMode}">readonly</c:if>>
                 </label>

                 <label class="field">Nazwa GUS:
                     <input type="text" name="name" value="<c:out value="${formName}"/>"
                            placeholder="np. Przeciętne wynagrodzenie">
                 </label>

                 <label class="field">Kategoria:
                     <select name="category">
                         <c:forEach var="cat" items="${categories}">
                             <option value="<c:out value="${cat}"/>"
                                     <c:if test="${cat == formCategory}">selected</c:if>>
                                 <c:out value="${cat}"/>
                             </option>
                         </c:forEach>
                     </select>
                 </label>

                 <label class="field">Wartość (BigDecimal):
                     <input type="text" name="latestValue" value="<c:out value="${formValue}"/>"
                            placeholder="np. 6980,00">
                 </label>

                 <label class="field">Jednostka:
                     <select name="unit">
                         <c:forEach var="u" items="${units}">
                             <option value="<c:out value="${u}"/>"
                                     <c:if test="${u == formUnit}">selected</c:if>>
                                 <c:out value="${u}"/>
                             </option>
                         </c:forEach>
                     </select>
                 </label>

                 <div class="actions">
                     <button type="submit" class="btn-primary">
                         ${editMode ? 'Zapisz zmiany (POST)' : 'Dodaj wskaźnik (POST)'}
                     </button>
                     <c:if test="${editMode}">
                         <a href="${pageContext.request.contextPath}/indicators">Anuluj edycję</a>
                     </c:if>
                 </div>
             </form>
         </section>

         <%-- Tutaj pozostaje istniejąca prawa sekcja <section class="panel"> z filtrem GET i tabelą --%>
     </div>
     ```

     </figure>

   - **Sprawdzenie (`F12 → Network`):** przebudować `package`, skopiować `target/lab5.war` do `webapps/` i wykonać dwie próby:
     1. Wpisać kod `AVG_WAGE_2024`, nazwę `Wynagrodzenie 2024`, kategorię `Wynagrodzenia`, wartość `6980,00`, jednostkę `PLN` i kliknąć `Dodaj wskaźnik (POST)` — w zakładce *Network* widoczna jest sekwencja **`302 Found` → `GET /lab5/indicators` (`200 OK`)**, licznik kart rośnie do **`5 szt.`** i **`5 z 5`**, a naciśnięcie klawisza **`F5`** odświeża sam `GET` bez ponowienia `POST` i bez błędu duplikatu.
     2. Wpisać w formularzu wartość `abc` (lub kod `123_ZLY`) i wysłać formularz — serwer zwraca status **`400 Bad Request`**, nad formularzem pojawia się czerwony pasek `alert-error`, a wpisane wcześniej dane pozostają zachowane w polach.

3. **Edycja istniejącego wskaźnika (`?edit=KOD`, `action=update`) oraz usuwanie (`action=delete`)**
   - **Plik:** `IndicatorDataService.java` → dodać na górze import `java.util.Optional`, a w klasie **dopisać** metody `findByCode(...)`, `update(...)` oraz `delete(...)`:

     <figure class="code-example" markdown="1">
     <figcaption>Metody findByCode, update i delete dopisywane w IndicatorDataService.java</figcaption>

     ```java
     public Optional<EconomicIndicator> findByCode(String code) {
         if (code == null || code.isBlank()) {
             return Optional.empty();
         }
         String normalized = code.strip().toUpperCase(Locale.ROOT);
         return storage.stream()
                 .filter(i -> i.code().equals(normalized))
                 .findFirst();
     }

     public synchronized void update(EconomicIndicator updated) {
         for (int i = 0; i < storage.size(); i++) {
             if (storage.get(i).code().equalsIgnoreCase(updated.code())) {
                 storage.set(i, updated);
                 return;
             }
         }
         throw new IllegalArgumentException("Nie znaleziono wskaźnika o kodzie " + updated.code() + ".");
     }

     public synchronized boolean delete(String code) {
         if (code == null || code.isBlank()) {
             return false;
         }
         return storage.removeIf(i -> i.code().equalsIgnoreCase(code.strip()));
     }
     ```

     </figure>

   - **Plik:** `IndicatorServlet.java` → **zastąpić** metody `doGet(...)` oraz `doPost(...)` wersjami obsługującymi parametr `edit` oraz akcje `update` i `delete`:

     <figure class="code-example" markdown="1">
     <figcaption>Rozszerzone metody doGet(...) i doPost(...) w IndicatorServlet.java</figcaption>

     ```java
     @Override
     protected void doGet(HttpServletRequest req, HttpServletResponse resp)
             throws ServletException, IOException {
         String category = req.getParameter("category");
         String query = req.getParameter("q");
         String editCode = req.getParameter("edit");

         if (editCode != null && !editCode.isBlank()) {
             service.findByCode(editCode).ifPresent(ind -> {
                 req.setAttribute("editMode", true);
                 req.setAttribute("formCode", ind.code());
                 req.setAttribute("formName", ind.name());
                 req.setAttribute("formCategory", ind.category());
                 req.setAttribute("formValue", ind.editValue());
                 req.setAttribute("formUnit", ind.unit());
             });
         }

         populateViewAttributes(req, category, query);
         req.getRequestDispatcher("/WEB-INF/views/indicators.jsp").forward(req, resp);
     }

     @Override
     protected void doPost(HttpServletRequest req, HttpServletResponse resp)
             throws ServletException, IOException {
         req.setCharacterEncoding("UTF-8");
         String action = req.getParameter("action");

         if ("delete".equalsIgnoreCase(action)) {
             service.delete(req.getParameter("code"));
             resp.sendRedirect(req.getContextPath() + "/indicators");
             return;
         }

         boolean isUpdate = "update".equalsIgnoreCase(action);
         String rawCode = req.getParameter("code");
         String rawName = req.getParameter("name");
         String rawCategory = req.getParameter("category");
         String rawValue = req.getParameter("latestValue");
         String rawUnit = req.getParameter("unit");

         String code = rawCode == null ? "" : rawCode.strip().toUpperCase(Locale.ROOT);
         String name = rawName == null ? "" : rawName.strip();
         String category = rawCategory == null ? "" : rawCategory.strip();
         String valueText = rawValue == null ? "" : rawValue.strip();
         String unit = rawUnit == null ? "" : rawUnit.strip();

         try {
             validateInput(code, name, category, unit);
             BigDecimal parsedValue = parseDecimal(valueText);
             EconomicIndicator indicator = new EconomicIndicator(code, name, category, parsedValue, unit);

             if (isUpdate) {
                 service.update(indicator);
             } else {
                 service.add(indicator);
             }
             resp.sendRedirect(req.getContextPath() + "/indicators");
         } catch (IllegalArgumentException ex) {
             resp.setStatus(HttpServletResponse.SC_BAD_REQUEST);
             req.setAttribute("errorMessage", ex.getMessage());
             req.setAttribute("editMode", isUpdate);
             req.setAttribute("formCode", code);
             req.setAttribute("formName", name);
             req.setAttribute("formCategory", category);
             req.setAttribute("formValue", rawValue == null ? "" : rawValue);
             req.setAttribute("formUnit", unit);
             populateViewAttributes(req, null, null);
             req.getRequestDispatcher("/WEB-INF/views/indicators.jsp").forward(req, resp);
         }
     }
     ```

     </figure>

   - **Plik:** `src/main/webapp/WEB-INF/views/indicators.jsp` → w tabeli prawej sekcji **dopisać** szóstą kolumnę `Akcje` z linkami `Szczegóły` (obsługiwanym w Zadaniu 5.4), `Edytuj` oraz formularzem `Usuń` (zmieniając `colspan="5"` na `colspan="6"` w wierszu pustego wyniku):

     <figure class="code-example" markdown="1">
     <figcaption>Kolumna Akcje w tabeli pliku WEB-INF/views/indicators.jsp</figcaption>

     ```jsp
     <%-- W <thead><tr> pod <th>Jedn.</th> dopisać: --%>
     <th>Akcje</th>

     <%-- W <tbody> wewnątrz <c:forEach var="item" items="${indicators}"><tr> pod komórką jednostki dopisać: --%>
     <td>
         <div class="actions">
             <a href="${pageContext.request.contextPath}/indicator?code=<c:out value="${item.code()}"/>">Szczegóły</a>
             <a href="${pageContext.request.contextPath}/indicators?edit=<c:out value="${item.code()}"/>">Edytuj</a>
             <form method="post" action="${pageContext.request.contextPath}/indicators" style="margin:0;">
                 <input type="hidden" name="action" value="delete">
                 <input type="hidden" name="code" value="<c:out value="${item.code()}"/>">
                 <button type="submit" class="btn-danger">Usuń</button>
             </form>
         </div>
     </td>
     ```

     </figure>

   - **Sprawdzenie:** przebudować `package`, skopiować `target/lab5.war` do `webapps/`, dodać `AVG_WAGE_2024` (`6980,00`), kliknąć przy nim `Edytuj` (pole kodu staje się `readonly`), zmienić wartość na `7120,50` i zapisać (`302` → `200`, w tabeli `7 120,50`), a następnie usunąć go przyciskiem `Usuń` (`302` → `200`, licznik wraca do `4 z 4`).

**Wynik:** formularz i filtr realizują pełny cykl CRUD zgodnie z wzorcem PRG, zachowują dokładność `BigDecimal` i zwracają status `400` przy błędnych danych.

## Zadanie 5.4. Podstrona szczegółów wskaźnika (`/indicator`) ze średnią na `BigDecimal`, ochrona przed XSS oraz testy jakości WWW

<details markdown="1">
<summary><strong>Średnia porównywalnych jednostek, obsługa kodu 404 (sendError) oraz obrona przed Cross-Site Scripting (XSS)</strong></summary>

- **Średnia międzyregionalna na `BigDecimal` dla jednego wskaźnika:** Na podstronie `/lab5/indicator?code=AVG_WAGE` wszystkie pięć obserwacji wojewódzkich (`PL82`, `PL21`, `PL22`, `PL91`, `PL41`) wyrażone są w tej samej jednostce (`PLN`), dlatego ich średnia arytmetyczna i rozstęp (`max - min`) mają pełną interpretację ekonomiczną.
- **Semantyczny kod `404 Not Found`:** Gdy użytkownik wywoła adres szczegółów dla nieistniejącego klucza (np. `/lab5/indicator?code=NIEISTNIEJACY`), aplikacja nie powinna wyświetlać pustego szablonu ze statusem `200 OK` ani rzucać wyjątku `NoSuchElementException` (`500`). Wywołanie `resp.sendError(HttpServletResponse.SC_NOT_FOUND, "Nie znaleziono wskaźnika.")` zwraca prawidłowy kod protokołu HTTP `404`.
- **Jak działa atak XSS i dlaczego `<c:out>` przed nim chroni?** Gdyby widok JSP wstawiał nazwę wskaźnika surowym wyrażeniem `${item.name()}`, zapisanie nazwy zawierającej znaczniki `<script>alert(1)</script>` lub `<b>Próba</b>` sprawiłoby, że przeglądarka każdego odwiedzającego zinterpretowałaby ten tekst jako kod wykonywalny JavaScript lub znaczniki HTML! Znacznik `<c:out value="..."/>` zamienia znaki sterujące HTML na encje znakowe (`<` → `&lt;`, `>` → `&gt;`, `"` → `&quot;`, `&` → `&amp;`), dzięki czemu przeglądarka wyświetla je bezpiecznie jako zwykły tekst zarówno w komórkach tabeli, w nagłówkach, jak i wewnątrz atrybutu `value="..."` pola edycji.

</details>

1. **Średnia na `BigDecimal` w `IndicatorDataService`, kontroler `IndicatorDetailsServlet` (`@WebServlet("/indicator")`) i widok `indicator-details.jsp`**
   - **Plik:** `IndicatorDataService.java` → **dopisać** metodę `calculateAverageValue(List<BigDecimal> values)` obliczającą w pętli `for` średnią arytmetyczną z zaokrągleniem `RoundingMode.HALF_UP` do skali `2` (dla pustej listy zwracającą `0.00`):

     $$\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i$$

     <figure class="code-example" markdown="1">
     <figcaption>Metoda calculateAverageValue(...) dopisywana w IndicatorDataService.java</figcaption>

     ```java
     public BigDecimal calculateAverageValue(List<BigDecimal> values) {
         if (values == null || values.isEmpty()) {
             return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
         }
         BigDecimal sum = BigDecimal.ZERO;
         for (BigDecimal val : values) {
             sum = sum.add(val);
         }
         return sum.divide(BigDecimal.valueOf(values.size()), 2, RoundingMode.HALF_UP);
     }
     ```

     </figure>

   - **Plik:** `src/main/java/pl/uczelnia/ekopanel/web/IndicatorDetailsServlet.java` — utworzyć servlet obsługujący parametr `code`, zwracający `404` dla brakującego klucza oraz wyliczający za pomocą `service.calculateAverageValue(...)` średnią z 5 województw za 2024 r. i rozstęp międzyregionalny (`max - min`):

     <figure class="code-example" markdown="1">
     <figcaption>src/main/java/pl/uczelnia/ekopanel/web/IndicatorDetailsServlet.java (nowy plik)</figcaption>

     ```java
     package pl.uczelnia.ekopanel.web;

     import jakarta.servlet.ServletException;
     import jakarta.servlet.annotation.WebServlet;
     import jakarta.servlet.http.HttpServlet;
     import jakarta.servlet.http.HttpServletRequest;
     import jakarta.servlet.http.HttpServletResponse;
     import java.io.IOException;
     import java.math.BigDecimal;
     import java.math.RoundingMode;
     import java.text.NumberFormat;
     import java.util.List;
     import java.util.Locale;
     import java.util.Optional;

     @WebServlet("/indicator")
     public class IndicatorDetailsServlet extends HttpServlet {
         private final IndicatorDataService service = IndicatorDataService.getInstance();

         @Override
         protected void doGet(HttpServletRequest req, HttpServletResponse resp)
                 throws ServletException, IOException {
             String code = req.getParameter("code");
             Optional<EconomicIndicator> found = service.findByCode(code);
             if (found.isEmpty()) {
                 resp.sendError(HttpServletResponse.SC_NOT_FOUND, "Nie znaleziono wskaźnika.");
                 return;
             }

             EconomicIndicator indicator = found.get();
             List<RegionSeriesRow> rows = service.findRegionalSeries(indicator);
             List<BigDecimal> values2024 = rows.stream().map(RegionSeriesRow::value2024).toList();
             BigDecimal mean2024 = service.calculateAverageValue(values2024);

             RegionSeriesRow minRow = rows.getFirst();
             RegionSeriesRow maxRow = rows.getFirst();
             for (RegionSeriesRow r : rows) {
                 if (r.value2024().compareTo(minRow.value2024()) < 0) {
                     minRow = r;
                 }
                 if (r.value2024().compareTo(maxRow.value2024()) > 0) {
                     maxRow = r;
                 }
             }
             BigDecimal spread2024 = maxRow.value2024().subtract(minRow.value2024())
                     .setScale(2, RoundingMode.HALF_UP);

             NumberFormat nf = NumberFormat.getNumberInstance(Locale.of("pl", "PL"));
             nf.setMinimumFractionDigits(2);
             nf.setMaximumFractionDigits(2);

             req.setAttribute("indicator", indicator);
             req.setAttribute("regionalRows", rows);
             req.setAttribute("mean2024", nf.format(mean2024));
             req.setAttribute("spread2024", nf.format(spread2024));
             req.setAttribute("spreadSubtitle", "Min: " + nf.format(minRow.value2024()) + " " + indicator.unit()
                     + " (" + minRow.regionCode() + ") · Max: " + nf.format(maxRow.value2024()) + " "
                     + indicator.unit() + " (" + maxRow.regionCode() + ")");

             req.getRequestDispatcher("/WEB-INF/views/indicator-details.jsp").forward(req, resp);
         }
     }
     ```

     </figure>

   - **Plik:** `src/main/webapp/WEB-INF/views/indicator-details.jsp` — utworzyć widok drugiej podstrony reużywający ten sam `header.jspf`, `footer.jspf`, `app.css` oraz trzy karty `<ui:kpiCard>`:

     <figure class="code-example" markdown="1">
     <figcaption>src/main/webapp/WEB-INF/views/indicator-details.jsp (nowy plik)</figcaption>

     ```jsp
     <%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
     <%@ taglib prefix="c" uri="jakarta.tags.core" %>
     <%@ taglib prefix="ui" tagdir="/WEB-INF/tags" %>
     <!doctype html>
     <html lang="pl">
     <head>
         <meta charset="UTF-8">
         <meta name="viewport" content="width=device-width, initial-scale=1.0">
         <title>Szczegóły wskaźnika <c:out value="${indicator.code()}"/> — EkoPanel Web</title>
         <link rel="stylesheet" href="${pageContext.request.contextPath}/css/app.css">
     </head>
     <body>
     <%@ include file="/WEB-INF/views/fragments/header.jspf" %>

     <main class="container">
         <section class="kpi-grid" aria-label="Miary międzyregionalne 2024">
             <ui:kpiCard title="Wskaźnik GUS BDL" value="${indicator.code()}" subtitle="${indicator.name()}"/>
             <ui:kpiCard title="Średnia z 5 województw (2024)" value="${mean2024}" unit="${indicator.unit()}" subtitle="BigDecimal (HALF_UP, skala 2)"/>
             <ui:kpiCard title="Rozstęp międzyregionalny (2024)" value="${spread2024}" unit="${indicator.unit()}" subtitle="${spreadSubtitle}"/>
         </section>

         <section class="panel">
             <h2>Przekrój regionalny wskaźnika <c:out value="${indicator.code()}"/> (<c:out value="${indicator.name()}"/>)</h2>
             <div class="table-wrap">
                 <table>
                     <thead>
                     <tr>
                         <th>Kod NTS</th>
                         <th>Województwo</th>
                         <th class="num">Rok 2020 (<c:out value="${indicator.unit()}"/>)</th>
                         <th class="num">Rok 2022 (<c:out value="${indicator.unit()}"/>)</th>
                         <th class="num">Rok 2024 (<c:out value="${indicator.unit()}"/>)</th>
                         <th class="num">Średnia 2020–2024 (<c:out value="${indicator.unit()}"/>)</th>
                     </tr>
                     </thead>
                     <tbody>
                     <c:forEach var="r" items="${regionalRows}">
                         <tr>
                             <td><strong><c:out value="${r.regionCode()}"/></strong></td>
                             <td><c:out value="${r.regionName()}"/></td>
                             <td class="num"><c:out value="${r.formatted2020}"/></td>
                             <td class="num"><c:out value="${r.formatted2022}"/></td>
                             <td class="num"><c:out value="${r.formatted2024}"/></td>
                             <td class="num"><strong><c:out value="${r.formattedMean}"/></strong></td>
                         </tr>
                     </c:forEach>
                     </tbody>
                 </table>
             </div>
             <p style="margin:1rem 0 0;">
                 <a href="${pageContext.request.contextPath}/indicators" style="color:var(--accent); font-weight:600;">
                     ← Powrót do katalogu wskaźników GUS
                 </a>
             </p>
         </section>
     </main>

     <%@ include file="/WEB-INF/views/fragments/footer.jspf" %>
     </body>
     </html>
     ```

     </figure>

   - **Sprawdzenie:** przebudować `package`, skopiować `target/lab5.war` do `webapps/` i sprawdzić trzy adresy:
     1. `http://localhost:8080/lab5/indicator?code=AVG_WAGE` — status `200 OK`, karty pokazują porównywalną średnią **`8 158,00 PLN`** (2024) oraz rozstęp **`2 640,00 PLN`** (`Min: 6 980,00 PLN (PL82) · Max: 9 620,00 PLN (PL91)`), a tabela prezentuje 5 województw (dla `PL82` średnia 2020–2024 wynosi `5 616,00`).
     2. `http://localhost:8080/lab5/indicator?code=UNEMP_RATE` — karty pokazują średnią stopę bezrobocia **`3,94 %`** oraz rozstęp **`3,40 %`**.
     3. `http://localhost:8080/lab5/indicator?code=NIEISTNIEJACY` — serwer zwraca status **`404 Not Found`**.

<figure class="image-example" markdown="1">
  <img src="assets/ekopanel-web-details.png" alt="Widok podstrony szczegółów wskaźnika (/indicator?code=AVG_WAGE) z przekrojem 5 województw">
  <figcaption>Podstrona szczegółów wskaźnika AVG_WAGE dla pięciu województw GUS BDL reużywająca komponenty z katalogu głównego.</figcaption>
</figure>

2. **Próba odporności na atak Cross-Site Scripting (XSS)**
   - Na stronie `/lab5/indicators` dodać nowy rekord:
     - Kod: `TEXT_CHECK`
     - Nazwa GUS: `<b>Próba</b> <script>alert('XSS')</script>`
     - Kategoria: `Ceny`, Wartość: `100,00`, Jednostka: `pkt`
   - **Sprawdzenie:** w tabeli katalogu, po kliknięciu `Szczegóły` (`/lab5/indicator?code=TEXT_CHECK` — także w podtytule karty `<ui:kpiCard>`) oraz po kliknięciu `Edytuj` (`/lab5/indicators?edit=TEXT_CHECK`) nie wyskakuje żadne okno `alert`, napis `Próba` **nie jest pogrubiony**, a przeglądarka wyświetla dosłowny ciąg znaków `<b>Próba</b> <script>alert('XSS')</script>`. Następnie kliknąć przy `TEXT_CHECK` przycisk `Usuń`.

3. **Testy responsywności, motywów i powiększenia (`100%`, `150%`, `200%`) oraz raport w `docs/lab5.md`**
   - Sprawdzić webowy odpowiednik [wymagań jakości interfejsu](../../jakosc-gui.html):
     1. **Tryby motywu:** wybrać `Motyw → Systemowy` i zmienić motyw jasny/ciemny w ustawieniach systemu Windows — otwarta strona zmienia kolory w locie bez przeładowania. Wybrać ręcznie `Ciemny`, przejść z `/indicators` na `/indicator?code=AVG_WAGE` — ciemny motyw utrzymuje się między podstronami dzięki `localStorage`.
     2. **Układ adaptacyjny i powiększenie:** zwęzić okno przeglądarki poniżej `768 px` (lub włączyć podgląd urządzenia w `F12`) — formularz przechodzi nad tabelę (`.workspace` przełącza się na `1fr`). Sprawdzić czytelność obu podstron przy powiększeniu przeglądarki **`100%`**, **`150%`** oraz **`200%`** (`Ctrl` + `+`).
   - Utworzyć plik `docs/lab5.md` według poniższego szablonu:

     <figure class="code-example" markdown="1">
     <figcaption>Szablon raportu docs/lab5.md</figcaption>

     ```markdown
     # Lab 5 — Raport aplikacji webowej GUS BDL (Servlet 6.0, JSP 3.1, PRG i bezpieczeństwo XSS)

     - **Środowisko:** JDK 27 GA, Apache Tomcat 10.1.61, przeglądarka: ...

     ## 1. Weryfikacja protokołu HTTP, wzorca PRG i bezpieczeństwa

     | Próba testowa | Adres / żądanie | Kod HTTP i zaobserwowane zachowanie |
     |---|---|---|
     | Ochrona katalogu `/WEB-INF/` | `GET /lab5/WEB-INF/views/indicators.jsp` | `404 Not Found` — brak bezpośredniego dostępu |
     | Pusty wynik filtru `GET` | `GET /lab5/indicators?q=BRAK_TAKIEGO_KODU` | `200 OK` — 0 wierszy, licznik `0 z 4` bez wyjątku |
     | Dodanie rekordu i test `F5` (PRG) | `POST /lab5/indicators` (`AVG_WAGE_2024`, `6980,00`) | ... |
     | Walidacja błędnych danych | `POST /lab5/indicators` (`latestValue=abc`) | ... |
     | Średnia międzyregionalna w szczegółach | `GET /lab5/indicator?code=AVG_WAGE` | ... |
     | Nieistniejący wskaźnik | `GET /lab5/indicator?code=NIEISTNIEJACY` | ... |
     | Odporność na XSS (`<c:out>`) | Nazwa `<b>Próba</b> <script>alert('XSS')</script>` | ... |

     ## 2. Porównanie architektury desktopowej (JavaFX) i webowej (Servlet / JSP)
     - **Zarządzanie stanem i cyklem życia widoku:** ...
     - **Model wielowątkowości (JavaFX Application Thread vs wielowątkowy kontener servletów):** ...
     - **Reużywalność komponentów (`MetricCard` z FXML vs `kpiCard.tag` i `.jspf`):** ...

     ## 3. Jakość interfejsu WWW (powiększenie 100% / 150% / 200%, motywy, szerokość < 768 px)
     - Wyniki prób dla `/lab5/indicators` oraz `/lab5/indicator?code=AVG_WAGE`: ...
     ```

     </figure>

## Sprawdzenie końcowe przed oddaniem

Przed spakowaniem projektu należy wykonać pełny scenariusz weryfikacyjny:

1. Zatrzymać serwer Tomcat (`Ctrl+C`), w panelu **Maven → `ekopanel-web` → Lifecycle** uruchomić `clean`, a następnie `package` (`BUILD SUCCESS`), skopiować świeży `target/lab5.war` do `apache-tomcat-10.1.61/webapps/` i uruchomić `.\bin\catalina.bat run`.
2. Wejść na `http://localhost:8080/lab5/WEB-INF/views/indicators.jsp` — potwierdzić status **`404`**, a następnie otworzyć `http://localhost:8080/lab5/indicators` (`200 OK`, licznik widocznych pozycji `4 z 4`).
3. Przefiltrować listę po kategorii `Wynagrodzenia` (`1 z 4`) oraz po frazie `BRAK` (`0 z 4`), wyczyścić filtr, dodać wskaźnik z wartością dziesiętną z przecinkiem, nacisnąć `F5` (potwierdzić brak ponowienia `POST`), wyedytować go, a dla błędnej liczby `abc` potwierdzić status **`400`** i zachowanie pól formularza.
4. Otworzyć `http://localhost:8080/lab5/indicator?code=AVG_WAGE` (średnia z 5 województw **`8 158,00 PLN`**, rozstęp `2 640,00 PLN`), `http://localhost:8080/lab5/indicator?code=UNEMP_RATE` (średnia **`3,94 %`**) oraz `http://localhost:8080/lab5/indicator?code=BRAK` (**`404`**).
5. Wykonać próbę XSS z nazwą `<b>Próba</b>`, przełączyć motywy (`Systemowy`, `Jasny`, `Ciemny`) i sprawdzić powiększenie `200%`.

**Do oddania:** projekt `ekopanel-web`, zbudowane archiwum `target/lab5.war`, plik znacznika `src/main/webapp/WEB-INF/tags/kpiCard.tag`, uzupełniony raport `docs/lab5.md` oraz zrzuty ekranu.
