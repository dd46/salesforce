# Plan nauki Salesforce pod rekrutację

Plan dla osoby, która wie o Salesforce niewiele, a przygotowuje się do rozmów na stanowisko [Head of Software Development Commercial Excellence](../stanowisko/head-of-software-development-commercial-excellence.md) w Haleon.

Cel nie brzmi „zostać programistą Salesforce”. Ogłoszenie opisuje lidera liderów, który ma praktyczną znajomość wytwarzania, integracji i governance na tej platformie oraz umie zakwestionować decyzję *buy, configure, extend, custom-built*. Plan prowadzi do tego języka i do na tyle dużej wprawy w narzędziach, żeby przeczytać Apex i Lightning Web Component, sprawdzić decyzję o automatyzacji i złożyć mały proof of concept.

Fakty o platformie pochodzą ze stron Salesforce sprawdzonych 5 grudnia 2026 r. Przy każdym bloku są linki. Czas modułów Trailhead Salesforce podaje przy badge’u i zmienia go między wydaniami. Przed rozpoczęciem modułu otwórz stronę i przeczytaj aktualny czas oraz cele.

## Jak odróżnić ten plan od certyfikatu

Salesforce samo opisuje, kogo dopuszcza do dwóch egzaminów najbliższych tej roli. To oczekiwania wydawcy certyfikacji, nie wymagania Haleon. Ogłoszenie nie wymienia żadnego egzaminu.

**Salesforce Certified Platform Developer.** Egzamin jest dla osoby, która buduje i wdraża podstawową logikę oraz interfejsy na Lightning Platform. Salesforce pisze, że kandydat ma zwykle 1–2 lata doświadczenia jako developer i co najmniej 6 miesięcy na Lightning Platform. Kandydat ma znać języki obiektowe takie jak Apex, Java, JavaScript, C# i TypeScript, limity governor, różnicę między metodą deklaratywną a programistyczną oraz testowanie, debugowanie i środowiska. Egzamin nie wymaga administrowania standardowymi aplikacjami, pisania aplikacji mobilnych, publikowania produktów na AppExchange, tuningu ani projektowania integracji takich jak callouty, API i email services. Forma: 60 pytań wielokrotnego wyboru i do pięciu pytań niepunktowanych, 105 minut, próg 68%. Pytania są zgodne z wydaniem Summer ’25. Opłata rejestracji podana w przewodniku: 200 USD. Wymagany wcześniejszy certyfikat: brak. Utrzymanie certyfikatu wymaga corocznego modułu na Trailhead. Źródło: [Salesforce Certified Platform Developer Exam Guide](https://help.salesforce.com/s/articleView?id=005298965&language=en_US&type=1). Wagi dziedzin, powtórzone w oficjalnym module przygotowawczym: Developer Fundamentals 27%, Process Automation and Logic 28%, User Interface 25%, Testing, Debugging, and Deployment 20%. Źródło: [Platform Developer I Certification Guide](https://trailhead.salesforce.com/content/learn/modules/platform-developer-i-certification-prep-fundamentals-and-database-modeling/pd1-1-get-started).

**Salesforce Certified Platform Development Lifecycle and Deployment Architect.** Egzamin jest dla osoby, która stosuje DevOps, application lifecycle management i governance na Salesforce oraz umie rozmawiać o kompromisach z biznesem i IT. Salesforce podaje typowe tło: 2–3 lata na platformie, 1–2 lata przy tematach DevOps, 1–2 lata pracy z ciałami governance, 1–2 lata przy application lifecycle management oraz znajomość agile, waterfall albo modelu hybrydowego. Typowe role w opisie: Technical Lead, Delivery Lead, Release Manager, Environment Manager, Ops Manager, Test Manager, Technical Architect. Kandydat ma umieć opisać metodyki, strategię środowisk i wydań, Metadata API i Tooling API, kontrolę wersji, ciągłą integrację, testy i governance. Nie oczekuje się od niego pisania skryptów migracji ANT albo CLI, stawiania kontroli wersji ani stawiania narzędzi CI. Forma: 60 pytań i do pięciu niepunktowanych, 105 minut, próg 65%. Pytania zgodne z wydaniem Spring ’23. Opłata rejestracji: 400 USD. Wymagany wcześniejszy certyfikat: brak. Utrzymanie: coroczny badge. Źródło: [Exam Guide](https://help.salesforce.com/s/articleView?id=005298968&language=en_US&type=1).

Wniosek do CV i do rozmowy: Trailhead i własne ćwiczenie w Developer Edition są nauką, nie „doświadczeniem w prowadzeniu Salesforce”. Certyfikat Platform Developer może później potwierdzić warstwę praktyczną, ale przewodnik Salesforce mówi wprost, że nie sprawdza projektowania integracji. Przewodnik egzaminu o cyklu życia jest dobrą listą tematów governance. Zdanie go po samych modułach, bez pracy na platformie, rozmija się z opisaną przez Salesforce publicznością egzaminu.

Oficjalny punkt startu architektów, podany na Architecture Center: Well-Architected Framework, potem Decision Guides i wzorce, Trailhead oraz — głębiej — certyfikacje. Źródło: [Salesforce Architects](https://architect.salesforce.com/docs/architect/well-architected/guide/overview).

## Co z ogłoszenia ten plan pokrywa

| Odpowiedzialność z ogłoszenia | Temat Salesforce w tym planie |
| --- | --- |
| Kierunek techniczny i mniej niepotrzebnej customizacji | Konfiguracja, Flow, Apex, rozszerzenie, AppExchange. Jedno wejście automatyzacji na obiekt |
| Przegląd kodu, jakości i bezpieczeństwa | Apex, testy, limity, tryb użytkownika, sharing, CRUD/FLS, Secure Coding |
| Integracja i API | Sześć wzorców integracji, API platformy, callout, Remote Site Settings |
| Standardy, CI/CD, GitHub, jakość kodu | Salesforce DX, model org i pakiet, scratch org, sandbox, CI |
| Ryzyko, dług, cykl życia, podatności | Application lifecycle management, wydania Salesforce trzy razy w roku, dług jako odstępstwo od standardu |
| *Buy, configure, extend, build*, koszt, partnerzy | Center of Excellence, Design Authority, ramy build versus buy, TCO |
| Rozmowa z osobami nietechnicznymi | Słownik na końcu i pytania, które head zadaje leadowi |

Ogłoszenie wymaga też Azure, kontenerów, observability i kosztu chmury publicznej. Tych tematów Salesforce nie opisuje jako swojej platformy. W planie jest tylko to, co Salesforce pisze o zużyciu własnych limitów, licencji, sandboxów i API.

## Zasady nauki

1. Konto Trailhead i darmowa organizacja Developer Edition. Rejestracja: [developer.salesforce.com/signup](https://developer.salesforce.com/signup). W artykule Salesforce Developers z 21 maja 2024 r. Developer Edition jest opisana jako darmowa organizacja zbliżona możliwościami do Enterprise Edition, bez subskrypcji. Nie da się z niej utworzyć sandboxów. Nie ma włączonego source trackingu i nie nadaje się jako trwałe środowisko deweloperskie pod część narzędzi Salesforce DX, w tym DevOps Center. Można na niej włączyć Dev Hub. W tym samym artykule Salesforce podaje limit scratch orgów z takiego Dev Huba: trzy aktywne i sześć dziennie. Limity warto sprawdzić w aktualnym opisie organizacji, bo artykuł je utrwala na datę publikacji. Źródło: [Choose the Right Salesforce Org for the Right Job](https://developer.salesforce.com/blogs/2024/05/choose-the-right-salesforce-org-for-the-right-job).
2. Ćwiczenia rób w Developer Edition albo w scratch orgu, nie w organizacji produkcyjnej.
3. Nazwy modułów, egzaminów i wzorców zostaw po angielsku. Tak nazywa je Salesforce.
4. Nie ucz się z zestawów pytań egzaminacyjnych spoza Salesforce. Przewodnik egzaminu mówi, że podczas egzaminu nie wolno korzystać z materiałów, a Salesforce wymaga przyjęcia Code of Conduct. Źródło: przewodnik Development Lifecycle and Deployment Architect, link wyżej.
5. Gdy strona Trailhead i przewodnik egzaminu mówią co innego, do faktu o egzaminie użyj przewodnika, do ćwiczenia użyj Trailhead.

## Ścieżka krótka i ścieżka pełna

**Na pierwszą rozmowę**, jeśli czasu jest mało, przejdź fazę 1, przewodnik decyzji Flow kontra Apex, rozdział 1 dokumentu wzorców integracji, moduł Center of Excellence o Design Authority, wzorzec build versus buy oraz stronę limitów Apex. To daje słownik i kryteria oceny cudzej propozycji.

**Żeby móc zajrzeć w kod i zrobić proof of concept**, dodaj fazy 2–4 w całości i ćwiczenie z końca tego pliku. Oficjalne czasy samych badge’y z faz 2–4, tam gdzie Trailhead je podał 5 grudnia 2026 r., sumują się do kilkudziesięciu godzin nauki przy komputerze. To nie jest staż w organizacji produkcyjnej.

Poniższe czasy są czasami podanymi przy badge’ach tego dnia. Nie są obietnicą, że temat da się opanować w tylu godzinach.

## Faza 1. Jak platforma trzyma dane i dostęp

Bez tego Apex i integracja są niezrozumiałe. Salesforce nie jest tylko bazą z REST-em. Rekord widoczny w interfejsie może być niewidoczny w kodzie, który wymusza uprawnienia użytkownika, i odwrotnie.

| Materiał | Po co | Czas podany przez Salesforce |
| --- | --- | --- |
| [Agentforce 360 Platform Basics](https://trailhead.salesforce.com/content/learn/modules/starting_force_com) | Architektura platformy i pierwsza własna funkcja bez zakładania, że „Salesforce = CRM z polami” | ok. 45 min |
| [Data Modeling](https://trailhead.salesforce.com/content/learn/modules/data_modeling) | Obiekty, pola, relacje. Badge jest w trailu [Admin Beginner](https://trailhead.salesforce.com/content/learn/trails/force_com_admin_beginner) (ok. 7 h 20 min) i w [Developer Beginner](https://trailhead.salesforce.com/content/learn/trails/force_com_dev_beginner) (ok. 14 h 10 min) | ok. 45 min |
| [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) | Warstwy dostępu | jednostki modułu, bez jednego czasu całego traila w tym planie |
| [Formulas and Validations](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic) | Logika bez kodu. Badge traila Developer Beginner | ok. 1 h |
| [User Management](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_user_setup_mgmt) | Użytkownicy i to, kto widzi albo edytuje dane. Badge traila [Developer Intermediate](https://trailhead.salesforce.com/content/learn/trails/force_com_dev_intermediate) | ok. 45 min |

Traile Admin Beginner i Developer Intermediate zawierają też Lightning App Builder, raporty i ekrany. Do tej roli nie są pierwszym priorytetem. Wróć do nich, gdy padnie pytanie o konfigurację interfejsu bez kodu.

### Co Salesforce pisze o bezpieczeństwie danych

Moduł Data Security, jednostka przeglądu: platforma pozwala określić, kto może oglądać, tworzyć, edytować albo usuwać rekord albo pole. Kontrole da się zestawiać na poziomie organizacji, obiektu, pola i rekordu. Model działa też na poziomie API, więc uprawnienia obowiązują przy odczycie i zapisie przez API, nie tylko w interfejsie. Źródło: [Data Security overview](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_overview).

Ta sama jednostka opisuje dostęp do rekordów w czterech mechanizmach:

- organization-wide defaults ustawiają domyślny dostęp do rekordów innych użytkowników; dane zamyka się na najbardziej restrykcyjnym poziomie, a potem selektywnie otwiera;
- hierarchia ról daje osobom wyżej dostęp do rekordów osób niżej;
- sharing rules są automatycznym wyjątkiem od domyślnych ustawień;
- manual sharing dotyczy pojedynczych rekordów.

Jednostka o uprawnieniach obiektu: Salesforce zaleca ustawiać uprawnienia obiektów, pól i użytkownika przez permission sets i permission set groups. Profil jest jeden na użytkownika i służy do ustawień domyślnych, takich jak aplikacje, record types i page layouts. Profil System Administrator ma uprawnienia View All Data i Modify All Data, które obchodzą pozostałe ustawienia udostępniania. Salesforce zaleca, tam gdzie to możliwe, profil Minimum Access - Salesforce i dokładanie uprawnień zestawami. Do profilu zostawia m.in. domyślne aplikacje i record types, zakresy IP, godziny logowania i przypisanie page layout. Źródło: [Control Access to Objects](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_objects).

Na rozmowę o środowisku regulowanym: dostęp jest warstwowy, domyślnie wąski, poszerzany świadomie, a API nie jest bocznymi drzwiami obok tych reguł. Szczegóły liczbowe organizacji Haleon poznasz dopiero w środku. Nie zgaduj ich.

## Faza 2. Konfiguracja, Flow i kod

Ogłoszenie pyta, czy zdolność kupić, skonfigurować, rozszerzyć, czy napisać. Na platformie Salesforce pierwszy podział przebiega między narzędziem deklaratywnym a Apexem.

### Przeczytaj decyzję, zanim napiszesz trigger

[Record-Triggered Automation](https://architect.salesforce.com/docs/architect/decision-guides/guide/record-triggered.html) w Decision Guides na Salesforce Architects. Salesforce pisze tam w skrócie:

- Flow to narzędzie wskazuj-i-kliknij do procesów, ekranów i logiki. Apex to język obiektowy platformy, porównywany przez Salesforce do Javy, do logiki, której narzędzia deklaratywne nie pokrywają.
- Flow i Apex potrafią to samo w podstawie: zapytanie, warunek, zmienna, DML. Wybór dotyczy skutków dla wydajności, skalowania i utrzymania.
- Przy niskiej gęstości automatyzacji obiektu: Record-Triggered Flow.
- Przy średniej: Flow uzupełniony o Invocable Apex.
- Przy wysokiej: triggery Apex.
- Jedno wejście automatyzacji na obiekt. Mieszanie Flow i triggerów jako osobnych wejść na tym samym obiekcie Salesforce odradza.
- Asynchroniczne odciążenie pracy, czy to z Flow, czy przez queueable Apex, zwiększa ryzyko błędów i limitów.
- Gęstość automatyzacji Salesforce każe oceniać po trzech rzeczach: liczbie automatyzacji odpalanych przy jednym DML, wolumenie rekordów w transakcji oraz głębokości kaskady DML na powiązane obiekty.

To jest kryterium przeglądu. Pytanie do leada brzmi: jaka jest gęstość tego obiektu i które jedno wejście wybraliście, a nie „czy da się to napisać w Apexie”.

Moduły, które pokazują narzędzie, a nie tylko jego nazwę:

| Materiał | Czas podany przez Salesforce |
| --- | --- |
| [Flow Builder Basics](https://trailhead.salesforce.com/content/learn/modules/flow-basics) | ok. 40 min, badge Developer Beginner |
| [Record-Triggered Flows](https://trailhead.salesforce.com/content/learn/modules/record-triggered-flows) | ok. 1 h 5 min, badge Developer Intermediate |
| [Salesforce Platform Development Basics](https://trailhead.salesforce.com/content/learn/modules/platform-development-basics) | ok. 55 min, badge Developer Beginner |
| [Apex Basics & Database](https://trailhead.salesforce.com/content/learn/modules/apex_database) | ok. 2 h 45 min |
| [Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_triggers) | ok. 1 h 30 min |
| [Apex Testing](https://trailhead.salesforce.com/content/learn/modules/apex_testing) | ok. 2 h 15 min |
| [Asynchronous Apex](https://trailhead.salesforce.com/content/learn/modules/asynchronous_apex) | ok. 3 h 30 min w trailu [Dive Deeper Into Salesforce Development Tools and Concepts](https://trailhead.salesforce.com/content/learn/trails/dive-deeper-into-salesforce-development-tools-and-concepts) |
| [Lightning Web Components Basics](https://trailhead.salesforce.com/content/learn/modules/lightning-web-components-basics) | ok. 1 h 10 min |
| [Lightning Web Components and Salesforce Data](https://trailhead.salesforce.com/content/learn/modules/lightning-web-components-and-salesforce-data) | ok. 1 h 10 min |

Trail Developer Beginner obejmuje też te badge’e w kolejności od podstaw platformy do LWC. Cały trail Salesforce ocenia na ok. 14 h 10 min. Nie musisz robić Quick Startu galerii przykładowych aplikacji, jeśli czas jest krótki.

Lightning Web Components są warstwą interfejsu na HTML i JavaScript. To jest oficjalny odpowiednik punktu ogłoszenia o JavaScript i TypeScript po stronie Salesforce. Trail [Build Lightning Web Components](https://trailhead.salesforce.com/content/learn/trails/build-lightning-web-components) Salesforce ocenia na ok. 11 h 10 min. Do rozmowy wystarczą dwa badge’e z tabeli. Osobny badge tego traila, Lightning Web Components Tests, pokazuje testy komponentów narzędziem Jest. Visualforce nadal występuje w opisie egzaminu Platform Developer jako starszy sposób rozszerzania interfejsu. Nie jest pierwszym tematem tego planu.

### Limity, bez których przegląd Apexu jest pozorny

Apex działa w środowisku wielodostępnym. Silnik wymusza limity, żeby kod jednej organizacji nie zajął wspólnych zasobów. Przekroczenie limitu kończy się wyjątkiem runtime, którego nie da się obsłużyć. Źródło całej tabeli: [Execution Governors and Limits](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm). Liczby poniżej są z tej strony na 5 grudnia 2026 r. Przy nauce otwórz stronę ponownie.

Limity na transakcję, para synchronicznie / asynchronicznie, gdy Salesforce podaje dwie wartości:

| Limit | Synchronicznie | Asynchronicznie |
| --- | --- | --- |
| Zapytania SOQL | 100 | 200 |
| Rekordy zwrócone przez SOQL | 50 000 | 50 000 |
| Instrukcje DML | 150 | 150 |
| Rekordy przetworzone przez DML | 10 000 | 10 000 |
| Callouty HTTP albo web service | 100 | 100 |
| Łączny czas calloutów | 120 s | 120 s |
| Heap | 10 MB | 25 MB |
| Czas CPU | 10 000 ms | 60 000 ms |
| Czas transakcji | 10 min | 10 min |
| Głębokość stosu rekurencyjnych triggerów od insert, update albo delete | 16 | 16 |

Dopiski z tej samej strony, które zmieniają rozmowę o incydencie:

- Scheduled Apex jest asynchroniczny, ale obowiązują go limity synchroniczne.
- Zapytanie z relacją rodzic–dziecko liczy się jako dodatkowe zapytanie SOQL.
- Czas CPU liczy Apex i procesy wywołane z tego Apexu, w tym kod pakietu. Czas bazy dla DML, SOQL i SOSL oraz czekanie na callout nie wliczają się do CPU. Czas CPU aplikacji przy DML wlicza się.
- Domyślny timeout pojedynczego calloutu to 10 sekund. Maks. rozmiar żądania albo odpowiedzi calloutu: 6 MB synchronicznie i 12 MB asynchronicznie. Te rozmiary wliczają się do heap.
- Trigger Apex dostaje rekordy partiami po 200. Dla platform events i Change Data Capture partia triggera ma 2 000.
- Cały kod Apex w organizacji: domyślnie 6 MB, nie licząc kodu zarządzanych pakietów 1GP i 2GP ani klas oznaczonych `@isTest`. W scratch orgu ta sama strona podaje 10 MB.

Limity dobowe, też z tej strony:

- Asynchroniczny Apex (batch, future, Queueable, scheduled) w oknie 24 h: 250 000 albo liczba liczonych licencji użytkownika razy 200, zależnie co większe. Limit jest na całą organizację.
- Równocześnie kolejkowane albo aktywne joby batch: 5. W kolejce flex w statusie Holding: 100.
- Równoległe transakcje trwające dłużej niż 5 sekund: od 10 do 50, zależnie od liczby licencji. Czas calloutu HTTP nie wlicza się do tego progu.

Pakiet zarządzany, który przeszedł security review AppExchange, ma własne limity większości operacji na transakcję. Nie dostaje własnego heapu, czasu CPU ani maksymalnego czasu transakcji. Kod pakietu bez tej certyfikacji zużywa limity organizacji. Stąd pytanie przy incydencie: czy limit zużył kod własny, czy pakiet z AppExchange.

Wniosek do przeglądu, wynikający wprost z tych liczb: trigger chodzi po 200 rekordach, a transakcja synchroniczna ma 100 zapytań SOQL. Zapytanie albo DML wewnątrz pętli po `Trigger.new` zużywa limit raz na rekord. Moduł Apex Triggers jest miejscem, w którym Salesforce uczy obsługi wielu rekordów naraz. Kolejność odpalania automatyzacji jest osobnym tematem trailmixu Platform Developer, pod nazwą Triggers and Order of Execution. Nie streszczam jej tutaj, bo łatwo podać nieaktualną kolejność. Otwórz ten materiał w trailmixie [Prepare for Your Salesforce Platform Developer Certification](https://trailhead.salesforce.com/users/strailhead/trailmixes/prepare-for-your-salesforce-platform-developer-i-credential).

Do pokrycia testami: w module Apex Integration Services Salesforce pisze, że wdrożenie albo spakowanie kodu Apex wymaga pokrycia testami co najmniej 75% tego kodu oraz że metody testowe nie wykonują prawdziwych calloutów. Do calloutów w teście służy mock. Źródło: [Apex SOAP Callouts](https://trailhead.salesforce.com/content/learn/modules/apex_integration_services/apex_integration_soap_callouts).

### Bezpieczeństwo kodu, który dotyka danych

[Secure Apex Classes](https://developer.salesforce.com/docs/platform/lwc/guide/apex-security) w Lightning Web Components Developer Guide, stan na odczyt 5 grudnia 2026 r.:

- Od API w wersji 67.0 Apex działa domyślnie w user mode: obowiązują uprawnienia bieżącego użytkownika i field-level security. Żeby je pominąć, operację albo zapytanie trzeba jawnie ustawić na system mode.
- W API 66.0 i starszych Apex działa domyślnie w system mode, czyli z szerokimi uprawnieniami. Kod musi wtedy sam wymusić kontrole, inaczej komponent pokaże dane ukryte w interfejsie.
- Salesforce zaleca jawną klauzulę trybu na operacjach, żeby kod nie zmieniał znaczenia przy zmianie wersji API.
- Do zapytań SOQL służą `WITH USER_MODE` i `WITH SYSTEM_MODE`.
- `with sharing` i `without sharing` dotyczą udostępniania rekordów, nie uprawnień obiektu i pola.
- Klasa `@AuraEnabled` bez jawnego `with sharing` albo `without sharing`, albo z `inherited sharing`, ma domyślnie `with sharing`. Salesforce i tak każe pisać słowo kluczowe wprost.
- `stripInaccessible()` usuwa z wyniku pola, do których użytkownik nie ma dostępu.
- Do pracy z rekordami z komponentu Salesforce zaleca Lightning Data Service, które obsługuje sharing, CRUD i field-level security.

[Secure Coding Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/secure_coding.pdf), rozdział o Flow:

- Flow uruchamiany z UI ma domyślnie User Mode. Inny Flow bez ustawionego kontekstu działa w System Mode Without Sharing. Rekordowy Flow działa w system mode. Salesforce zaleca ustawiać kontekst jawnie.
- User Mode stosuje CRUD i FLS. System Mode With Sharing stosuje reguły udostępniania, bez CRUD/FLS. System Mode Without Sharing zwraca wszystkie rekordy i jest do wąskich przypadków, na przykład użytkownika gościa z dodatkowymi kontrolami.
- Właściwe miejsce na własną logikę uprawnień to Apex, w tym `stripInaccessible`.
- Przegląd Flow i subflow ma być regularny, szczególnie po zmianie.

Trail [Learn Secure Development Best Practices](https://trailhead.salesforce.com/content/learn/trails/develop-securely) Salesforce ocenia na ok. 2 h. Badge’e: Security Principles (ok. 40 min), Secure Development Lifecycle (ok. 30 min), Threat Modeling for Developers (ok. 35 min), Privileged User Responsibilities (ok. 15 min). To jest warstwa wspólna z punktem ogłoszenia o secure development, uzupełniona o reguły właściwe tylko Salesforce.

## Faza 3. Integracja

Egzamin Platform Developer wprost nie sprawdza projektowania integracji. Ogłoszenie tej roli sprawdza. Materiały poniżej są z dokumentacji i Trailhead, nie z zakresu tego egzaminu.

### Sześć wzorców

Dokument [Integration Patterns and Practices](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/integration_patterns_and_practices.pdf) jest napisany dla osób projektujących integrację Lightning Platform z innymi aplikacjami. Salesforce pisze, że to skrót udanych wdrożeń architektów i partnerów oraz punkt odniesienia przy przeglądach architektury. Wzorzec opisuje podejście do scenariusza, nie jedną implementację. Interfejsowe „mashupy” są poza zakresem dokumentu.

Rozdział 1 dzieli integracje na trzy kategorie:

- Data integration: synchronizacja danych między systemami. Najprostsza w realizacji, zależna od zarządzania informacją, w tym master data management, governance danych, deduplikacji i projektu przepływu.
- Process integration: proces biznesowy korzysta z dwóch albo więcej aplikacji. Jest sterowanie centralne (orchestration) albo bez centralnego sterownika (choreography). Dłuższe transakcje, stan procesu, trudniejsze testy i wyjątki.
- Virtual integration: użytkownik ogląda, szuka i zmienia dane trzymane na zewnątrz, bez kopiowania ich do Salesforce.

Sześć wzorców z tego samego rozdziału:

| Wzorzec | Scenariusz w dokumencie |
| --- | --- |
| Remote Process Invocation—Request and Reply | Salesforce wywołuje proces w systemie zdalnym, czeka na koniec i śledzi stan na podstawie odpowiedzi |
| Remote Process Invocation—Fire and Forget | Wywołanie procesu zdalnego bez czekania na jego dokończenie |
| Batch Data Synchronization | Dane w Lightning Platform powstają albo są odświeżane z systemu zewnętrznego, a zmiany z platformy idą na zewnątrz, w obu kierunkach partiami |
| Remote Call-In | System zdalny tworzy, odczytuje, aktualizuje albo usuwa dane w Lightning Platform |
| UI Update Based on Data Changes | Interfejs Salesforce ma się sam odświeżyć po zmianie danych Salesforce |
| Data Virtualization | Salesforce sięga po dane zewnętrzne w czasie rzeczywistym i nie utrwala ich u siebie po to, żeby je potem godzić |

Tabela doboru w rozdziale 1 zależy od kierunku i od tego, czy wymiana jest synchroniczna. Przykłady z dokumentu: z Salesforce do innego systemu, proces synchroniczny, wzorzec Request and Reply; proces asynchroniczny, Fire and Forget; wirtualizacja synchroniczna, Data Virtualization. Z zewnątrz do Salesforce dokument wskazuje Remote Call-In dla procesu i dla danych synchronicznych oraz Batch Data Synchronization dla danych asynchronicznych. Przy części aspektów dokument zakłada zewnętrzne middleware albo szynę. Nie każdy wzorzec da się uczciwie „zaimplementować samym Apexem”.

Trail [Explore Integration Patterns and Practices](https://trailhead.salesforce.com/content/learn/trails/explore-integration-patterns-and-practices) Salesforce ocenia na ok. 2 h 10 min. Moduł [Application Integration Patterns](https://trailhead.salesforce.com/content/learn/modules/app-integration-patterns/app-integration-patterns-1) powtarza, że wzorzec nie jest instrukcją wdrożenia. Przed tym modułem Trailhead każe zrobić badge’e Salesforce & Heroku Integration oraz API Planning Framework for Architects. Heroku i wzorce MuleSoft są wprost poza tamtym modułem. Do roli z ogłoszenia ważniejszy jest dokument wzorców i ramowy dobór API niż Heroku.

### API i callout

| Materiał | Po co | Czas |
| --- | --- | --- |
| [360 Platform API Basics](https://trailhead.salesforce.com/content/learn/modules/api_basics) | Które API platformy do czego służy | ok. 1 h 35 min, badge Developer Intermediate |
| [Quick Start: Connect Postman to Salesforce](https://trailhead.salesforce.com/content/learn/projects/quick-start-connect-postman-to-salesforce) | Wywołanie API z zewnątrz na własnej organizacji | ok. 20 min w trailu Dive Deeper |
| [Apex Integration Services](https://trailhead.salesforce.com/content/learn/modules/apex_integration_services) | REST i SOAP z Apexu | ok. 2 h |

Z jednostki [Apex REST Callouts](https://trailhead.salesforce.com/content/learn/modules/apex_integration_services/apex_integration_callouts): callout to wywołanie zewnętrznej usługi z Apexu. SOAP przez WSDL generuje klasy narzędziem WSDL2Apex. HTTP callout obsługuje REST, zwykle JSON, i jest sposobem, który Salesforce zaleca wybierać, gdy da się wybrać. SOAP zostaje przy starszych systemach i przy wymianie, która potrzebuje formalnego kontraktu. Zanim kod wywoła adres, adres musi być na Remote Site Settings. Bez tego platforma blokuje połączenie.

Oficjalny trailmix [Prepare for your Platform Integration Architect Certification](https://trailhead.salesforce.com/users/strailhead/trailmixes/architect-integration-architecture) układa te tematy pod egzamin i podaje wagi części dziedzin: Evaluate the Current System Landscape 8%, Evaluate Business Needs 11%, Translate Needs to Integration Requirements 22%, Design Integration Solutions 28%. Resztę wag weź z przewodnika egzaminu na stronie certyfikacji, nie z zestawów pytań firm trzecich. Trailmix wymienia dodatkowo m.in. Change Data Capture, Platform Events, Salesforce Connect, External Services, Event Monitoring i API Planning Framework. Do tej roli przeczytaj te nazwy w trailmixie na tyle, żeby wiedzieć, który mechanizm służy do strumienia zmian, który do powiadomień, a który do danych zostawionych w systemie zewnętrznym. Nie zdawaj tego egzaminu jako substytutu praktyki. Opis certyfikacji: [Platform Integration Architect](https://trailhead.salesforce.com/credentials/platformintegrationarchitect).

Pytania eskalacyjne, które wynikają z tych materiałów:

- Czy to synchronizacja danych, krok procesu, czy podgląd danych, których nie chcemy kopiować?
- Kto inicjuje wywołanie i czy Salesforce ma czekać?
- Jaki jest wolumen względem 50 000 wierszy SOQL, 10 000 wierszy DML i 100 calloutów na transakcję?
- Czy błąd jest idempotentny i czy jest właściciel monitorowania?
- Czy integracja obchodzi user mode i sharing?

## Faza 4. Cykl życia, standard i koszt

To jest część najbliższa codzienności roli: standard, przegląd, środowiska, partner, koszt, dług.

### Modele wytwarzania i środowiska

Trail [Dive Deeper Into Salesforce Development Tools and Concepts](https://trailhead.salesforce.com/content/learn/trails/dive-deeper-into-salesforce-development-tools-and-concepts) Salesforce ocenia na ok. 28 h 32 min. Do tej roli zrób początek, nie cały superbadge na końcu, chyba że zostaje czas.

| Badge w tym trailu | Czas podany przy badge’u |
| --- | --- |
| [Quick Start: Salesforce DX](https://trailhead.salesforce.com/content/learn/projects/quick-start-salesforce-dx) | ok. 40 min |
| [Command-Line Interface](https://trailhead.salesforce.com/content/learn/modules/cli-basics) | ok. 55 min |
| [Quick Start: Visual Studio Code for Salesforce Development](https://trailhead.salesforce.com/content/learn/projects/quickstart-vscode-salesforce) | ok. 25 min |
| [Environments for Salesforce Developers](https://trailhead.salesforce.com/content/learn/modules/environments-for-developers) | ok. 45 min |
| [Org Development Model](https://trailhead.salesforce.com/content/learn/modules/org-development-model) | ok. 30 min |
| [Package Development Model](https://trailhead.salesforce.com/content/learn/modules/sfdx_dev_model) | ok. 35 min |

Artykuł [Set Up Continuous Integration for Your Salesforce Projects](https://developer.salesforce.com/blogs/2022/01/set-up-continuous-integration-for-your-salesforce-projects) (styczeń 2022) rozdziela dwa modele. W org-driven źródłem prawdy jest organizacja produkcyjna, a metadane ściąga się do pracy na sandboxach. W source-driven źródłem prawdy jest system kontroli wersji, a buduje się ze źródła i ze scratch orgów albo z sandboxu deweloperskiego ze source trackingiem. Artykuł opisuje pipeline, w którym osobno idą formatowanie, lint i testy Lightning Web Components (`npm ci`, Prettier, ESLint, Jest), a osobno wdrożenie metadanych i testy Apex przez Salesforce CLI. Statyczną analizę Apexu, na przykład PMD, artykuł podaje jako krok opcjonalny, który może zatrzymać pipeline. Do logowania bez przeglądarki za najbezpieczniejsze Salesforce uznaje w tym artykule JWT Bearer flow z certyfikatem self-signed.

[Continuous Integration](https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ci.html) w przewodniku Salesforce DX mówi krótko, że CI to regularne łączenie zmian w repozytorium oraz automatyczne buildy i testy, a Salesforce DX da się wpiąć w narzędzia CI. Przewodnik pokazuje przykłady na GitHubie z CircleCI, Jenkins i Travis CI, osobno dla modelu org i dla modelu pakietów. Narzędzie z ogłoszenia to GitHub. Przykłady Salesforce są właśnie na GitHubie. Sam wybór serwera CI przewodnik zostawia zespołowi.

### Sandboxy

[Sandbox Types and Templates](https://help.salesforce.com/s/articleView?id=sf.create_test_instance.htm&language=en_US): sandbox jest odcięty od produkcji. Cztery typy:

- Developer Sandbox: metadane produkcji, rozwój i testy w izolacji.
- Developer Pro Sandbox: to samo przeznaczenie, większe zbiory danych, także testy integracyjne i szkolenia.
- Partial Copy Sandbox: metadane i próbka danych według szablonu. Do testów, w tym UAT, testów integracyjnych i szkoleń.
- Full Sandbox: replika produkcji, w tym dane i załączniki. Tylko Full Sandbox obsługuje testy wydajności, testy obciążenia i staging. Długi odstęp odświeżenia utrudnia użycie go do bieżącego developmentu.

Licencje sandboxów kupuje się osobno i są hierarchiczne: wyższa licencja pozwala utworzyć także niższe typy.

Artykuł pomocy [Salesforce Sandbox Types and Management Best Practices](https://help.salesforce.com/s/articleView?id=000387743&language=en_US&type=1), z datą publikacji 28 sierpnia 2026 r. podaną na stronie, doprecyzowuje odświeżenie i pojemność:

- Developer: odświeżenie co dzień, dane nie kopiują się same, można załadować do 200 MB.
- Developer Pro: odświeżenie co dzień, do 1 GB danych.
- Partial Copy: odświeżenie co 5 dni, próbka do 10 000 rekordów rodzica z dziećmi albo 5 GB, wymagany szablon.
- Full Copy: odświeżenie co 29 dni, pełne dane produkcji. Artykuł wskazuje typowe użycie na QA i UAT na końcu cyklu.

Przy rozmowie o środowisku używaj Help, nie slajdu marketingowego. Artykuł deweloperski z 2024 r. w jednym miejscu przypisuje Partial Copy także testom wydajności, a Help przy typach sandboxów mówi, że testy wydajności i obciążenia obsługuje Full Sandbox. Do odpowiedzi bierz Help.

Egzamin o cyklu życia każe umieć dobrać typy sandboxów do wielu strumieni prac, szkoleń, stagingu, produkcji i poprawek oraz porównać model org-based z package-based i scratch org z sandboxem. Lista celów, z wagami ze [przewodnika](https://help.salesforce.com/s/articleView?id=005298968&language=en_US&type=1):

| Dziedzina | Waga | O co Salesforce pyta |
| --- | --- | --- |
| Application Lifecycle Management | 8% | Dobrać metodykę i governance do dojrzałości i ryzyka |
| Planning | 13% | Dojrzałość ALM, ludzie, technologia, proces, ryzyka środowiska, governance, strategia przy wydaniu Summer, Winter, Spring |
| System Design | 15% | Narzędzia agile, strategia organizacji, strategia sandboxów, narzędzia wdrożenia |
| Building | 14% | Gałęzie i scalanie, dane testowe i testy (pozytywne, negatywne, uprawnienia, duży wolumen), model wytwarzania, standard kodu, pull request, przegląd, analiza statyczna |
| Deploying | 14% | Metadata API i Tooling API, kroki przed i po wdrożeniu, dane referencyjne trzymane jako rekordy |
| Testing | 13% | Metodyka testów, wykonanie, pokrycie, dane testowe reprezentatywne i bezpieczne |
| Releasing | 13% | Pakiety managed, unmanaged i unlocked, plan wydań na strategii sandboxów |
| Operating | 10% | Zmiana zrobiona wprost na produkcji i jak ją wciągnąć z powrotem do ALM, wiele orgów |

Przeczytaj przewodnik jako listę kontrolną standardu zespołu. Salesforce pisze, że przygotowanie to praktyka plus nauka, a zalecanym trailmixem jest Architect Journey: Development Lifecycle and Deployment.

Trzy wydania w roku (Spring, Summer, Winter) są w celu „Planning”. Pytanie do leada: co zespół robi z release notes przed weekendem wydania i kto ma czas na utrzymanie, nie tylko na kolejne żądanie funkcji. To samo oczekiwanie jest w module Center of Excellence.

### Center of Excellence i decyzja kupić czy napisać

Moduł [Implement Your Salesforce CoE’s Core Capabilities](https://trailhead.salesforce.com/content/learn/modules/salesforce-governance-with-a-center-of-excellence/implement-your-salesforce-coes-core-capabilities) opisuje cztery zdolności CoE.

1. Transformation Management. Po co: wizja, roadmap, priorytet projektów o wyższym ROI, o wartości dla wizji albo o zdjęciu blokady technicznej. Wymagania wejścia dla żądania zmiany.
2. Digital Foundation Enablement. Jak: standardy procesu i języka, model danych, zakaz rozwiązań, które z góry są długiem. Design Authority. Dostawcy i licencje: zespół razem z CoE decyduje, czy budować, czy kupić aplikację. Szkolenie zespołu.
3. Project Delivery and Platform Optimization. Development i QA także dla Flow, nie tylko dla kodu. Ta sama ścieżka ze sandboxu do produkcji. Rytm wydań, z miejscem na poprawkę awaryjną i na spłatę długu. Czytanie release notes. Migracje danych i metadanych, kopie zapasowe. Integracja: katalog, governance API, błędy, ponawianie.
4. Adoption, Run, Operations, and Agentic. Administracja, komunikacja wydań, model wsparcia i SLA, dokumentacja wliczona w estymację.

Design Authority, słowami tej jednostki:

- wydaje wytyczne, kiedy Flow, kiedy Apex, kiedy rozwiązanie własne, kiedy aplikacja trzecia;
- przegląda konstrukcję żądania pod kątem zdublowanych struktur, niespodziewanych automatyzacji i integracji;
- z bezpieczeństwem i compliance ustala dostęp; jako punkt odniesienia Salesforce podaje Principle of Least Privilege oraz uwzględnienie GDPR i CCPA przy danych osobowych;
- zatwierdza rzadkie odstępstwo od wytycznej.

To jest bezpośredni język ogłoszenia: standard, wyjątek, dowód, partner, dług, mniej customizacji.

Bieżący [Well-Architected Framework](https://architect.salesforce.com/docs/architect/well-architected/guide/overview) jest ułożony w pięć filarów: Trust, Reliability, Operational Excellence, Resource and Cost Optimization, Fairness. Architecture Center każe zacząć od niego. Starsze artykuły używają układu Trusted, Easy, Adaptable. Mapę starego układu na nowe filary Salesforce trzyma na stronie [Legacy Framework Mapping](https://architect.salesforce.com/docs/architect/well-architected/guide/tea-pillar-mapping.html).

Ramę *build versus buy* bierz z filaru kosztu: [Cost Governance and Decision-Making](https://architect.salesforce.com/docs/architect/well-architected/guide/resource-and-cost-optimization-governance-patterns). Salesforce opisuje tam wzorzec, nie cennik Haleon. Kwoty w przykładach na tej stronie są ilustracją wzorca. Kryteria, które strona każe stosować za każdym razem:

- najpierw wartość strategiczna: zdolność, która odróżnia firmę, uzasadnia kod własny; zdolność towarowa (w przykładzie: generowanie dokumentów, podpis, wzbogacanie adresu) idzie w dojrzałe rozwiązanie z AppExchange;
- dojrzałość rozwiązania, oceny klientów, stabilność ISV, dopasowanie funkcji, model ceny;
- TCO na 3–5 lat: licencje, wdrożenie, utrzymanie, rozwój, zgodność z platformą; we wzorcu custom Salesforce przyjmuje rząd 15–20% kosztu budowy rocznie na utrzymanie, a AppExchange ma abonament, w którym utrzymanie już jest;
- czas: custom od miesięcy do lat, AppExchange w tygodniach; presja rynku może uzasadnić zakup mimo wyższego kosztu późniejszego;
- koszt wyjścia i ryzyko, że dostawca zniknie albo zostanie kupiony;
- uczciwa ocena, czy zespół ten kod potem utrzyma; brak tej zdolności jest argumentem za zakupem nawet przy wyższej cenie;
- decyzja jako Architecture Decision Record, ze skalą i z założeniami, żeby dało się ją później otworzyć.

Antywzorce z tej samej strony, użyteczne jako pytania na przeglądzie: „mamy programistów, więc piszemy”, „kupujemy wszystko, bo szybciej”, decyzja na jednym spotkaniu z porównania kosztu startowego, custom bez ludzi do utrzymania.

Obok tego strona każe widzieć zużycie: licencje, storage, sandboxy, API, progi ostrzeżeń, przypisanie kosztu do zespołu albo procesu. Dla osoby z ogłoszenia to jest ta część „cloud cost”, którą da się oprzeć na materiale Salesforce, zanim dojdzie Azure.

## Faza 5. Ćwiczenie, które da się pokazać

Zrób je w Developer Edition. Nie wkładaj do repozytorium danych osobowych ani sekretów. Trzy artefakty, każdy krótki.

1. **Notatka decyzji automatyzacji.** Wybierz jeden obiekt przykładowy, na przykład zgłoszenie handlowe. Opisz gęstość tak, jak definiuje ją Decision Guide. Wybierz jedno wejście: Flow, Flow z Invocable Apex albo trigger. Napisz, czego nie mieszasz. Podlinkuj przewodnik.
2. **Mały kod albo Flow plus test.** Albo Record-Triggered Flow, albo jeden trigger bulk, zgodny z limitem partii 200 i bez SOQL w pętli, plus test pozytywny i test, który sprawdza ścieżkę bez uprawnień albo pustą listę. Jeśli dodasz callout, zaślep go mockiem i dodaj Remote Site Setting tylko do adresu ćwiczenia. Opisz, czy kod jest w user mode.
3. **Jednostronicowy ADR.** Zdolność towarowa kontra zdolność, która miałaby odróżniać zespół. Dwie opcje: konfiguracja albo AppExchange oraz kod własny. Kryteria ze strony kosztu: wartość, TCO 3–5 lat, czas, wyjście, kto to utrzyma. Wskaż, jakiej danej brakuje, zamiast dopisywać fikcyjny krajobraz Haleon. Ogłoszenie nie opisuje ich organizacji.

Na rozmowie te trzy strony pokazują dokładnie to, o co ogłoszenie pyta przy Salesforce: przegląd, dowód i decyzję proporcjonalną do ryzyka. Mów, że powstały na Developer Edition według materiałów Salesforce, nie że prowadziłeś platformę w przedsiębiorstwie.

## Pytania, które head zadaje leadowi

Pytania są ułożone pod ogłoszenie. Poprawna odpowiedź leada ma się dać oprzeć na materiałach z tego planu. Twoja ocena odpowiedzi też.

**Kierunek.** Które obiekty mają więcej niż jedno wejście automatyzacji i dlaczego Design Authority na to pozwolił? Gdzie custom powiela funkcję, którą daje konfiguracja albo dojrzała aplikacja?

**Jakość.** Jaki jest próg pokrycia i czy 75% to jedyne kryterium, czy są testy uprawnień, pustych danych i większego wolumenu? Czy pull request odpala testy Apex i lint Lightning Web Components, zanim zmiana dojdzie do wspólnej gałęzi? Czy analiza statyczna blokuje pipeline, czy tylko raportuje?

**Bezpieczeństwo.** Które klasy są `without sharing` albo w system mode i jaki wyjątek to zatwierdził? Czy integracja i API honorują te same uprawnienia co ekran? Gdzie są dane osobowe i kto potwierdził zakres względem GDPR albo innej reguły, którą wskaże compliance?

**Integracja.** Który z sześciu wzorców opisuje tę wymianę? Co się dzieje przy ponowieniu? Kto widzi błąd w produkcji? Jak wolumen ma się do limitów transakcji i do dobowego limitu Apexu asynchronicznego?

**Środowiska.** Który typ sandboxu jest do rozwoju, który do UAT, który do testu wydajności? Czy źródłem prawdy jest repozytorium, czy organizacja? Co dzieje się ze zmianą zrobioną wprost na produkcji?

**Koszt i partner.** Jaki jest TCO 3–5 lat opcji kupić i opcji napisać, łącznie z utrzymaniem? Czy pakiet z AppExchange jest certyfikowanym pakietem zarządzanym, czy zużywa limity organizacji? Jaką kontrolę jakości i bezpieczeństwa przechodzi kod partnera, zanim wejdzie do tego samego pipeline’u?

**Ludzie.** Kto w zespole leada potrafi jeszcze przeczytać ten kod za pół roku? Który temat jest ztypowany na jedną osobę?

Gdy ten sam defekt wraca w kilku zespołach, ogłoszenie każe traktować go jako słabość standardu, platformy albo capability, nie jako lokalny incydent. W języku CoE: brak wytycznej Design Authority, brak jednego wejścia na obiekt, brak wspólnej ścieżki wydań albo integracja bez wspólnej obsługi błędu.

## Czego nie robić przed rozmową

- Nie przechodzić ścieżki do Certified Technical Architect. To zestaw wielu egzaminów i praktyka, której ten plan nie udaje. Mapa domen jest publiczna: [Architect certifications](https://trailhead.salesforce.com/credentials/architectoverview).
- Nie uczyć się Mobile SDK ani głębokiego Visualforce kosztem Flow, Apexu, integracji i CoE.
- Nie podawać godzin Trailhead jako lat doświadczenia.
- Nie cytować cen z przykładów Well-Architected jako cennika Salesforce albo Haleon.
- Nie opisywać krajobrazu systemów Haleon. Ogłoszenie go nie zawiera.

## Słownik na rozmowę

| Słowo | Znaczenie w materiale Salesforce |
| --- | --- |
| Org | Organizacja, instancja platformy. Produkcja, sandbox albo Developer Edition to osobne organizacje |
| Metadata | Konfiguracja i kod jako definicje, które da się przenieść między organizacjami |
| Objekt, pole, rekord | Odpowiednik tabeli, kolumny i wiersza, z własnym modelem uprawnień |
| SOQL / DML | Zapytanie o dane i operacja zapisu w Apexie. Mają osobne liczniki |
| Flow | Automatyzacja deklaratywna |
| Apex | Język programowania platformy |
| Lightning Web Component | Komponent interfejsu na standardach webowych |
| Governor limit | Twardy limit zużycia w transakcji albo w organizacji |
| User mode / system mode | Czy kod honoruje uprawnienia użytkownika |
| Sharing | Które rekordy użytkownik widzi, niezależnie od uprawnienia do obiektu |
| Sandbox | Kopia do prac, odcięta od produkcji. Cztery typy w Help |
| Scratch org | Krótkotrwała organizacja pod źródło w modelu Salesforce DX |
| Source-driven / org-driven | Źródłem prawdy jest repozytorium albo organizacja |
| AppExchange | Katalog aplikacji. Certyfikowany pakiet zarządzany ma własne limity większości operacji |
| CoE i Design Authority | Ciało standardu. DA rozstrzyga Flow kontra Apex i custom kontra aplikacja trzecia |
| Release Spring, Summer, Winter | Trzy wydania platformy w roku, które wchodzą także do kodu, którego zespół nie zmieniał |

## Źródła

Wszystkie poniżej są stronami Salesforce. Sprawdzone 5 grudnia 2026 r.

Ogłoszenie i kontekst roli: [opis stanowiska w tym repozytorium](../stanowisko/head-of-software-development-commercial-excellence.md).

Certyfikacje i listy tematów:

- [Platform Developer Exam Guide](https://help.salesforce.com/s/articleView?id=005298965&language=en_US&type=1)
- [Cert Prep: Platform Developer, wagi dziedzin](https://trailhead.salesforce.com/content/learn/modules/platform-developer-i-certification-prep-fundamentals-and-database-modeling/pd1-1-get-started)
- [Trailmix Platform Developer](https://trailhead.salesforce.com/users/strailhead/trailmixes/prepare-for-your-salesforce-platform-developer-i-credential)
- [Development Lifecycle and Deployment Architect Exam Guide](https://help.salesforce.com/s/articleView?id=005298968&language=en_US&type=1)
- [Platform Integration Architect](https://trailhead.salesforce.com/credentials/platformintegrationarchitect)
- [Trailmix Integration Architecture](https://trailhead.salesforce.com/users/strailhead/trailmixes/architect-integration-architecture)
- [Przegląd certyfikacji Architect](https://trailhead.salesforce.com/credentials/architectoverview)

Trailhead, ścieżki i moduły:

- [Developer Beginner](https://trailhead.salesforce.com/content/learn/trails/force_com_dev_beginner)
- [Developer Intermediate](https://trailhead.salesforce.com/content/learn/trails/force_com_dev_intermediate)
- [Admin Beginner](https://trailhead.salesforce.com/content/learn/trails/force_com_admin_beginner)
- [Dive Deeper Into Salesforce Development Tools and Concepts](https://trailhead.salesforce.com/content/learn/trails/dive-deeper-into-salesforce-development-tools-and-concepts)
- [Build Lightning Web Components](https://trailhead.salesforce.com/content/learn/trails/build-lightning-web-components)
- [Explore Integration Patterns and Practices](https://trailhead.salesforce.com/content/learn/trails/explore-integration-patterns-and-practices)
- [Learn Secure Development Best Practices](https://trailhead.salesforce.com/content/learn/trails/develop-securely)
- [Agentforce 360 Platform Basics](https://trailhead.salesforce.com/content/learn/modules/starting_force_com)
- [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security)
- [Apex Integration Services](https://trailhead.salesforce.com/content/learn/modules/apex_integration_services)
- [CoE: Implement Your Organization’s Core Capabilities](https://trailhead.salesforce.com/content/learn/modules/salesforce-governance-with-a-center-of-excellence/implement-your-salesforce-coes-core-capabilities)

Dokumentacja i Architecture Center:

- [Execution Governors and Limits](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm)
- [Secure Apex Classes](https://developer.salesforce.com/docs/platform/lwc/guide/apex-security)
- [Secure Coding Guide (PDF)](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/secure_coding.pdf)
- [Integration Patterns and Practices (PDF)](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/integration_patterns_and_practices.pdf)
- [Record-Triggered Automation](https://architect.salesforce.com/docs/architect/decision-guides/guide/record-triggered.html)
- [Well-Architected, przegląd filarów](https://architect.salesforce.com/docs/architect/well-architected/guide/overview)
- [Legacy Framework Mapping](https://architect.salesforce.com/docs/architect/well-architected/guide/tea-pillar-mapping.html)
- [Cost Governance and Decision-Making](https://architect.salesforce.com/docs/architect/well-architected/guide/resource-and-cost-optimization-governance-patterns)
- [Sandbox Types and Templates](https://help.salesforce.com/s/articleView?id=sf.create_test_instance.htm&language=en_US)
- [Sandbox Types and Management Best Practices](https://help.salesforce.com/s/articleView?id=000387743&language=en_US&type=1)
- [Continuous Integration w Salesforce DX](https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ci.html)
- [Set Up Continuous Integration for Your Salesforce Projects](https://developer.salesforce.com/blogs/2022/01/set-up-continuous-integration-for-your-salesforce-projects)
- [Choose the Right Salesforce Org for the Right Job](https://developer.salesforce.com/blogs/2024/05/choose-the-right-salesforce-org-for-the-right-job)
- [Rejestracja Developer Edition](https://developer.salesforce.com/signup)
