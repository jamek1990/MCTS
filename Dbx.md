Worked for 49s

Najważniejsza zmiana w myśleniu: nie przenosiłbym obecnej hurtowni 1:1 do Databricks. Potraktowałbym migrację jako okazję do zbudowania warstwy danych pod samoobsługową analitykę biznesową.

Masz dwa różne problemy, które warto rozdzielić:

* Problem techniczny: setki baz danych i dziesiątki tysięcy tabel, często z nieznanym znaczeniem, zależnościami i jakością.

* Problem biznesowy: użytkownik biznesowy nie powinien musieć znać struktury systemów źródłowych ani szukać właściwej tabeli. Powinien rozumieć dostępne pojęcia, np. klient, agent, sprzedaż, prowizja, aktywność, skuteczność.

Dlatego celem nie powinno być przeniesienie dziesiątek tysięcy tabel, lecz wybranie i uporządkowanie danych, z których powstaną zaufane, opisane i łatwe do wykorzystania produkty danych.

Databricks może być platformą zarówno do przetwarzania danych, jak i do udostępniania ich analitykom oraz użytkownikom biznesowym. Kluczowe będzie jednak zaprojektowanie warstwy biznesowej nad danymi, a nie samo załadowanie tabel do lakehouse.

### 1\. Zacząłbym od analizy wykorzystania danych, a nie od analizy samych tabel

To moim zdaniem najważniejszy krok. Przy takiej skali nie możesz analizować każdej tabeli ręcznie.

Podzieliłbym analizę na pięć obszarów.

### A. Analiza raportowania i potrzeb biznesowych

Zbierz wszystkie istniejące raporty, dashboardy, zapytania SQL i raporty agentów.

Dla każdego raportu spróbuj ustalić:

| Obszar        | Co chcemy ustalić                        |
| ------------- | ---------------------------------------- |
| Cel biznesowy | Jaką decyzję wspiera raport?             |
| Odbiorcy      | Kto z niego korzysta?                    |
| KPI           | Jakie wskaźniki są najważniejsze?        |
| Wymiary       | Agent, region, produkt, data, kanał itd. |
| Częstotliwość | Codziennie, tygodniowo, miesięcznie?     |
| Źródła        | Z jakich tabel korzysta?                 |
| Logika        | Jak liczone są wskaźniki?                |
| Ważność       | Czy raport jest krytyczny dla biznesu?   |

Następnie pogrupuj raporty według obszarów biznesowych.

Przykładowo:

* Efektywność agentów.

* Sprzedaż.

* Prowizje.

* Obsługa klientów.

* Aktywność operacyjna.

* Produkty i portfel.

* Finanse.

Efekt: powstaje mapa potrzeb biznesowych, dzięki której wiesz, jakie dane rzeczywiście muszą znaleźć się w nowej platformie.

Szczególnie ważne jest znalezienie raportów, które korzystają z tych samych danych, ale samodzielnie implementują tę samą logikę biznesową. To potencjalni kandydaci do konsolidacji.

### B. Automatyczna inwentaryzacja wszystkich baz i tabel

Tutaj wykorzystałbym Pythona, SQL i metadane systemów źródłowych.

Nie analizowałbym na początku zawartości wszystkich tabel. Najpierw stworzyłbym centralny katalog metadanych.

Proponuję zebrać następujące informacje:

| Grupa          | Metadane                                      |
| -------------- | --------------------------------------------- |
| Identyfikacja  | Baza, schemat, tabela, kolumny                |
| Struktura      | Typy danych, PK, FK, indeksy                  |
| Wielkość       | Liczba rekordów, rozmiar tabeli               |
| Aktywność      | Ostatnia aktualizacja, częstotliwość odczytów |
| Zależności     | Tabele źródłowe, tabele docelowe              |
| Wykorzystanie  | Raporty, dashboardy, procesy ETL              |
| Jakość         | NULL, duplikaty, unikalność, kompletność      |
| Znaczenie      | Opis biznesowy, właściciel, domena            |
| Bezpieczeństwo | Dane osobowe, poufne, finansowe               |

Efektem może być centralna tabela `metadata_inventory`, zawierająca jeden rekord na obiekt lub kolumnę.

Ważne: częstotliwość wykorzystania ustalałbym na podstawie logów zapytań hurtowni, definicji ETL oraz wykorzystania w narzędziu BI. Same statystyki bazy nie pokażą pełnego obrazu.

Warto później wykorzystać również możliwości Databricks:

* `system.query.history` – historia zapytań.

* `system.access.table_lineage` – zależności między tabelami.

* `system.access.column_lineage` – zależności między kolumnami.

Databricks udostępnia te dane w tabelach systemowych, przy czym lineage nie obejmuje wszystkich możliwych operacji, więc nie należy traktować go jako kompletnego źródła wiedzy. Databricks on AWS +1

### C. Analiza relacji i podobieństwa tabel

To jeden z najciekawszych obszarów do wykorzystania algorytmów.

Przy dziesiątkach tysięcy tabel prawdopodobnie masz:

* te same encje w wielu bazach;

* historyczne kopie danych;

* tabele o podobnych nazwach, ale różnych definicjach;

* różne wersje tej samej logiki biznesowej;

* tabele techniczne, których nikt już nie używa;

* tabele agregacyjne wykorzystywane wyłącznie przez konkretne raporty.

Zbudowałbym graf zależności.

Przykładowy graf analizy danych

Raport: Efektywność agentów

Wykorzystuje 4 źródła danych

AGENT

Tabela wymiaru

SPRZEDAŻ

Tabela faktów

AKTYWNOŚĆ

Tabela zdarzeń

PROWIZJE

Tabela finansowa

Produkt danych: Agent Performance

Ujednolicona struktura biznesowa

Metryki i dashboardy

Biznes samodzielnie analizuje dane

Uproszczony przykład docelowego przepływu.

Do budowania grafu wykorzystałbym kilka źródeł informacji:

* Klucze główne i obce.

* Zależności wynikające z SQL i ETL.

* Podobieństwo nazw tabel i kolumn.

* Podobieństwo typów danych.

* Rozkłady wartości i zgodność identyfikatorów między tabelami.

* Rzeczywiste wykorzystanie tabel w raportach.

Możesz zastosować Python, NetworkX, pandas, Spark oraz modele embeddingowe.

Dzięki temu będziesz mógł wykrywać grupy tabel opisujących ten sam obszar biznesowy, nawet jeśli technicznie znajdują się w różnych bazach.

### 2\. Jak wykorzystać LLM – tutaj widzę największy potencjał

Nie zlecałbym LLM bezpośrednio przebudowywania tabel. Zbudowałbym raczej proces automatycznej analizy, w którym LLM pełni rolę analityka danych i architekta modelu.

Przykładowo:

### Automatyczny proces analizy z wykorzystaniem AI

* Python – pobranie metadanych

    Informacje o wszystkich tabelach, kolumnach, typach danych, rozmiarach i zależnościach.

* Python / Spark – profilowanie danych

    NULL, unikalność, rozkłady wartości, potencjalne klucze, duplikaty oraz podobieństwo tabel.

* LLM – rozpoznawanie znaczenia biznesowego

    Identyfikacja encji, domen, tabel faktów, wymiarów i tabel technicznych.

* LLM – propozycja nowego modelu

    Grupowanie danych, proponowanie wspólnych encji, relacji i docelowych struktur.

* Python – walidacja propozycji

    Sprawdzenie kluczy, liczebności, zgodności rekordów, zależności i reguł biznesowych.

* Człowiek – akceptacja

    Data owner lub analityk biznesowy zatwierdza definicje i sposób modelowania.

* Generowanie SQL / PySpark

    Dopiero na podstawie zaakceptowanego modelu powstają transformacje do Silver i Gold.

### Jakie zadania konkretnie powierzyłbym LLM?

| Zadanie               | Zastosowanie LLM                                               |
| --------------------- | -------------------------------------------------------------- |
| Klasyfikacja tabel    | Rozpoznanie, czy tabela opisuje agenta, klienta, sprzedaż itd. |
| Opisywanie kolumn     | Generowanie opisów z nazw i próbek metadanych                  |
| Wykrywanie duplikatów | Proponowanie tabel o podobnym znaczeniu                        |
| Modelowanie           | Sugestie encji, faktów, wymiarów i relacji                     |
| Analiza SQL           | Rozpoznanie logiki biznesowej ukrytej w raportach              |
| Konsolidacja          | Proponowanie połączenia kilku tabel w jeden model              |
| Projektowanie Gold    | Propozycje zbiorów danych dla konkretnych potrzeb biznesu      |
| Dokumentacja          | Generowanie dokumentacji nowych produktów danych               |

Bardzo ważne: LLM musi otrzymywać również kontekst wykorzystania tabel. Sama nazwa `AGT_HST_01` niczego nie mówi. Jeżeli jednak pokażesz mu kolumny, zapytania korzystające z tabeli, powiązania i przykładowe wartości po anonimizacji, może wypracować całkiem dobre hipotezy.

### Przykład wyniku pracy LLM

Załóżmy, że analizujesz 500 tabel.

Model powinien wygenerować dla każdej z nich uporządkowaną klasyfikację:

```json
{
  "table": "AGENT_ACTIVITY_HIST",
  "business_domain": "AGENT_NETWORK",
  "business_entity": "AGENT_ACTIVITY",
  "table_role": "FACT",
  "grain": "one row per agent activity event",
  "candidate_keys": ["ACTIVITY_ID"],
  "candidate_relationships": [
    "AGENT_ID -> DIM_AGENT"
  ],
  "similar_tables": [
    "AGENT_ACTIVITY",
    "AGT_EVENT_HISTORY"
  ],
  "proposed_layer": "SILVER",
  "proposed_action": "CONSOLIDATE",
  "confidence": 0.87,
  "requires_business_validation": true
}
```

To tylko przykładowa hipoteza, nie wynik rzeczywistej analizy.

Takie wyniki możesz zapisywać do tabeli `ai_table_assessment`, a następnie budować na ich podstawie raport analityczny.

Z czasem dostaniesz mapę całej hurtowni, którą można przeglądać według domen, encji, zależności i potencjału konsolidacji.

Istotna zasada: LLM proponuje, Python weryfikuje, człowiek zatwierdza, pipeline wykonuje.

Nie udostępniałbym też modelom niepotrzebnych danych osobowych. Do klasyfikacji w większości przypadków wystarczą metadane i odpowiednio przygotowane próbki.

### 3\. Jak poukładałbym dane w Databricks?

Nie tworzyłbym osobnej struktury dla każdej starej bazy. Nie robiłbym też jednej wielkiej tabeli ze wszystkim.

Postawiłbym na trzy warstwy oraz dodatkową warstwę semantyczną.

BRONZE – źródła danych

Raw

Dane z systemów źródłowych, z zachowaniem pochodzenia i możliwości odtworzenia procesów.

Odpowiada na pytanie: co przyszło ze źródła?

SILVER – wspólny model danych

Conformed

Oczyszczone, znormalizowane dane, wspólne encje, jednoznaczne klucze, historia zmian i reguły jakości.

Odpowiada na pytanie: jakie dane naprawdę mamy?

GOLD – produkty danych

Business ready

Zbiory przygotowane według domen biznesowych, potrzeb analitycznych i wspólnych definicji.

Odpowiada na pytanie: co biznes może analizować?

SEMANTIC LAYER

Business semantics

Metryki, miary, wymiary, definicje biznesowe, synonimy i uprawnienia.

Odpowiada na pytanie: jak rozumiemy wskaźniki?

Dashboardy

Samodzielna analityka

Genie

Pytania językiem biznesowym

Databricks opisuje ten model jako architekturę medallion. Istotna różnica polega na tym, że Gold ma już odzwierciedlać potrzeby biznesowe, a nie strukturę systemów źródłowych. Databricks on AWS +1

### Co powinno znaleźć się w Silver?

Tutaj wykonałbym właściwą przebudowę modelu.

Przykładowo, jeżeli agent występuje w dziesięciu różnych bazach, nie powinien funkcjonować jako dziesięć niezależnych definicji.

Powinieneś mieć wspólną encję `DIM_AGENT` z uzgodnioną definicją:

* identyfikator agenta;

* systemowy identyfikator źródłowy;

* dane organizacyjne;

* region;

* status;

* daty obowiązywania;

* relacje z innymi encjami.

Podobnie dla klienta, produktu, umowy, sprzedaży, aktywności czy prowizji.

Nie oznacza to, że wszystko trzeba sprowadzić do jednej tabeli. Chodzi o spójność definicji i kluczy.

### Co powinno znaleźć się w Gold?

Nie tworzyłbym Gold na zasadzie jeden raport = jedna tabela.

Tworzyłbym produkty danych odpowiadające obszarom biznesowym:

| Produkt danych        | Przykładowa zawartość                |
| --------------------- | ------------------------------------ |
| Agent Performance     | Wyniki, aktywność, realizacja planów |
| Agent Network         | Struktura sieci, statusy, regiony    |
| Sales Performance     | Sprzedaż według produktów i kanałów  |
| Commission Analytics  | Prowizje, naliczenia, rozliczenia    |
| Customer Analytics    | Klienci, segmentacja, aktywność      |
| Operational Analytics | Procesy, statusy, czasy realizacji   |

Dzięki temu wiele dashboardów będzie mogło wykorzystywać te same produkty danych.

### 4\. Jak zaprojektować strukturę katalogów Databricks?

Tutaj uważałbym na odwzorowywanie każdej starej bazy jako osobnego katalogu.

W Unity Catalog katalog jest przede wszystkim jednostką organizacji i izolacji dostępu. Schematy służą do bardziej szczegółowego grupowania obiektów. Databricks on AWS +1

Przykładowa koncepcja:

```text
prod_raw
    crm_bronze
        customer
        agent
    policy_bronze
        policy
        contract
    finance_bronze
        commission
        payment

prod_curated
    customer
        dim_customer
    agent
        dim_agent
    sales
        fact_sales
    finance
        fact_commission

prod_business
    agent_performance
        fact_agent_day
        mv_agent_performance
    sales_analytics
        fact_sales_month
        mv_sales_performance
    customer_analytics
        customer_360
```

To jest przykład, nie sztywna recepta. Granice katalogów dobierałbym do rzeczywistych wymagań bezpieczeństwa, własności danych i cyklu życia. Gdy domeny mają różne uprawnienia i właścicieli, warto rozdzielić je na osobne katalogi.

### 5\. Klucz do samoobsługi: Semantic Layer i Genie

To prawdopodobnie najważniejszy element całej inicjatywy.

Nie oczekiwałbym, że biznes zacznie samodzielnie budować dobre dashboardy, gdy udostępnisz mu 5000 tabel.

Potrzebuje prostego modelu, np.:

Agent Performance – dostępny model biznesowy

Przykładowy interfejs pojęciowy

Wymiary (Dimensions)

AgentRegionProduktDataKanał sprzedażyStatus

Miary (Measures)

Liczba sprzedaży

COUNT / DISTINCT

Wartość sprzedaży

SUM

Aktywni agenci

Zdefiniowane kryterium aktywności

Realizacja planu

Wspólna definicja KPI

Dostęp biznesowy

Własne dashboardy

Pytania w języku naturalnym

W Databricks wykorzystałbym tutaj przede wszystkim Unity Catalog Metric Views.

Pozwalają definiować miary i wymiary biznesowe w jednym miejscu. Ta sama definicja może być wykorzystywana w zapytaniach SQL, dashboardach, Genie oraz zewnętrznych narzędziach BI. Databricks on AWS

Do samoobsługi wykorzystałbym dwa mechanizmy:

* AI/BI Dashboards – biznes tworzy własne dashboardy.

* Genie Agents – użytkownik pyta np. „Którzy agenci osiągnęli najwyższy wzrost sprzedaży w ostatnim kwartale?”.

Ważna rzecz: nie tworzyłbym jednego Genie obejmującego wszystkie dane. Databricks zaleca zaczynać od wąskiego zakresu tematycznego; wskazuje nawet pięć lub mniej tabel jako dobry punkt wyjścia, a jeden Genie Agent obsługuje maksymalnie 50 obiektów danych. Powiązane dane lepiej wcześniej połączyć w widoki lub Metric Views. Databricks on AWS

To bardzo dobrze uzasadnia wcześniejszą koncepcję budowania domenowych produktów danych.

### 6\. Jak ustalić kolejność prac?

Nie zaczynałbym od migracji wszystkich baz. Zbudowałbym ranking obszarów i tabel.

Możesz zastosować ocenę od 1 do 5 dla pięciu kryteriów:

| Kryterium                 | Pytanie                                     |
| ------------------------- | ------------------------------------------- |
| Wartość biznesowa         | Jak ważny jest obszar?                      |
| Wykorzystanie             | Jak często dane są wykorzystywane?          |
| Wielokrotne wykorzystanie | Ile raportów korzysta z tych samych danych? |
| Jakość danych             | Na ile dane są wiarygodne?                  |
| Gotowość                  | Czy znamy właściciela i logikę biznesową?   |

Osobno oceniałbym złożoność migracji i ryzyka regulacyjne.

Na tej podstawie podzieliłbym dane na pięć kategorii:

A

Migrować i modelować

Dane kluczowe dla biznesu, wykorzystywane w wielu raportach.

B

Migrować jako raw

Dane potrzebne, ale jeszcze nierozpoznane biznesowo.

C

Konsolidować

Kilka tabel opisujących tę samą encję lub proces.

D

Archiwizować

Dane historyczne lub rzadko wykorzystywane, wymagające zachowania.

E

Nie migrować

Dane zbędne, nieużywane, po weryfikacji właściciela i zależności.

Potem wybrałbym jeden obszar biznesowy do pilotażu, np. efektywność agentów. Zbudowałbym jego Silver, Gold, Metric Views i kilka dashboardów. Porównałbym wyniki ze starą hurtownią, a następnie skalował podejście na kolejne domeny.

### 7\. Jakie rozwiązanie techniczne bym zbudował?

Widzę tutaj możliwość zbudowania wręcz osobnego narzędzia: Data Warehouse Intelligence / AI Data Architect.

Jego zadaniem byłoby automatyczne rozpoznanie istniejącej hurtowni i proponowanie docelowej struktury.

### AI Data Architect – koncepcja

Źródłowa hurtownia

Setki baz, tysiące schematów i tabel

Python Metadata Extractor

Metadane, statystyki, SQL, zależności, profiling

AI Analysis Engine

LLM

Klasyfikacja biznesowa

Embeddings

Podobieństwo tabel

Graph Analysis

Relacje i zależności

Python

Walidacja i scoring

Data Model Recommendation

Docelowe domeny, encje, tabele Silver i Gold, Metric Views

Data Architect Workbench

Wizualizacja grafu, akceptacja zmian, porównanie modeli i generowanie SQL

Databricks – docelowa architektura

Najciekawsze byłoby to, że nie musisz podejmować wszystkich decyzji samodzielnie. Narzędzie może proponować:

* Połączenie 15 tabel w jeden wspólny model.

* Odrzucenie 300 tabel, których nikt nie wykorzystuje.

* Wyodrębnienie 20 wspólnych encji biznesowych.

* Przeniesienie 50 tabel do odpowiednich produktów danych.

* Przygotowanie dokumentacji i opisów tabel.

* Wygenerowanie pierwszej wersji transformacji SQL.

Każda propozycja powinna mieć uzasadnienie i poziom pewności.

### 8\. Co konkretnie zrobiłbym jako pierwsze?

Moja rekomendacja to nie rozpoczynać od migracji, ale od stworzenia trzech artefaktów:

| Artefakt            | Zawartość                                                   | Rola                    |
| ------------------- | ----------------------------------------------------------- | ----------------------- |
| Data Inventory      | Wszystkie bazy, tabele, kolumny, zależności i wykorzystanie | Poznanie stanu obecnego |
| Business Domain Map | Domeny, encje, KPI i powiązania z raportami                 | Określenie celu         |
| Target Data Model   | Docelowy Silver, Gold, produkty danych i metryki            | Projekt migracji        |

Następnie zautomatyzować ich tworzenie i aktualizowanie za pomocą Pythona i LLM.

Jedna ważna myśl: nie optymalizuj hurtowni pod kątem liczby tabel. Optymalizuj ją pod kątem liczby dobrze zdefiniowanych pojęć biznesowych, które biznes może samodzielnie wykorzystać.

### Proponuję zejść teraz poziom niżej – do konkretnego projektu AI

Najbardziej wartościowym kolejnym krokiem byłoby zaprojektowanie mechanizmu, który przyjmuje metadane całej starej hurtowni i automatycznie tworzy jej analizę biznesową.

Potrzebuję tylko jednej informacji, żeby dobrać technologię ekstrakcji i profilowania:

Na jakim silniku działa obecna hurtownia danych? SQL Server, Oracle, Teradata, DB2, Snowflake, coś innego?

Na tej podstawie można zaprojektować konkretny pipeline Python + LLM, strukturę tabel metadanych, scoring oraz prompty, które będą analizować dziesiątki tysięcy tabel bez ręcznego przeglądania każdej z nich.
