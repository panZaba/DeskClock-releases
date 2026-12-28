# DeskClock — co nowego

## 4.6.x — kopia zapasowa, temperatura odczuwalna, radio i Bluetooth

- **Uporządkowane menu ustawień.** Zamiast 13 pozycji jest kawa i 6 sekcji: **Ekran**, **Pogoda**, **Jasność i noc**, **Kalendarz**, **Radio i sterowanie**, **System**. Ikona i temperatura przeszły do **Pogody**, RDS i klawiatura/pilot do **Radia i sterowania**, aktualizacje i kopia zapasowa do **Systemu**. Twoje ustawienia zostają bez zmian.
- **Chromecast (dodatek, eksperymentalny).** Radio może grać na głośniku Google Cast (Nest, Smart Clock, Google TV). Potrzebna jest osobna mała aplikacja **DeskClock Cast** (plik DeskClockCast.apk ze strony DeskClock-releases, instalowany ręcznie); wybór głośnika: **Ustawienia → Radio i sterowanie → Chromecast (dodatek)** albo przycisk w panelu radia. Bez niej nic się nie zmienia. Wymaga Androida 5.0+ i usług Google Play.
- **Kopia zapasowa.** Nowa sekcja **Ustawienia → System → Kopia zapasowa**. **Eksportuj kopię** zapisuje ustawienia, układ ekranu i listę stacji radiowych w jednym pliku JSON. **Importuj kopię** pyta, co przywrócić (ustawienia / układ / stacje), a dla stacji: zastąpić listę czy dopisać brakujące. W kopii nie ma zdjęć z ramki ani danych tego konkretnego urządzenia (lokalizacja, Wi-Fi, sparowany Bluetooth). Dzięki za pomysł, C.k. Darczuk!
- **Temperatura odczuwalna.** **Ustawienia → Pogoda → Wyświetlanie → Temperatura na ekranie**: **Rzeczywista** (domyślnie, jak dotąd), **Odczuwalna** albo **Obie** — wtedy pod dużą temperaturą jest mniejsze „(−7°C)”. Min/max i prognoza zostają rzeczywiste. Dzięki, Pa Ko!
- **Ustawienia → Radio i sterowanie** ma nową część **Odtwarzanie**. Wszystko domyślnie wyłączone:
  - **Nutka wznawia ostatnią stację** — gdy radio milczy, tapnięcie nutki włącza ostatnio graną stację. Gdy gra, tapnięcie otwiera panel jak dotąd.
  - **Graj po połączeniu Bluetooth** + **Urządzenia do autostartu** — radio startuje samo tylko po połączeniu urządzeń, które zaznaczysz. Wzmacniacz z innymi źródłami zostawiasz odznaczony i nie będzie się wpychał. Działa, gdy DeskClock jest na ekranie. Na Androidzie 12 i nowszym aplikacja poprosi o zgodę „Urządzenia w pobliżu”.
  - **Zatrzymaj po odłączeniu** — gdy rozłączy się głośnik Bluetooth albo wyjmiesz słuchawki, radio się zatrzymuje zamiast przeskoczyć na głośnik tabletu.
- **Wilgotność powietrza.** **Ustawienia → Pogoda → Wyświetlanie → Pokazuj wilgotność** (domyślnie wyłączone). Pole ciśnienia co 5 sekund pokazuje na zmianę ciśnienie i kroplę z wilgotnością, np. „65%”. Dane z Open-Meteo, z tego samego zapytania co pogoda.
- **Panel radia:** odstęp między napisem „Głośność” a paskiem.

## 4.5.x — jakość powietrza, szybsza ramka, panel radia

- **Jakość powietrza GIOŚ.** Nowa sekcja **Ustawienia → Jakość powietrza**. Po zaznaczeniu **Pokazuj jakość powietrza** na środku ekranu pojawia się kafelek „Jakość powietrza” z kategorią indeksu (np. „Dobry”) w kolorze skali. Przesuniesz go i zmienisz jego rozmiar w edytorze układu (przytrzymaj kafelek).
- Stacja: domyślnie najbliższa, do 20 km od lokalizacji pogody. Jeśli w okolicy nie ma stacji, wybierzesz ją z listy (województwo → stacja).
- **Dotknięcie kafelka** otwiera szczegóły: indeks ogólny ze skalą 0–5, osobno PM10, PM2,5, NO2, SO2 i O3 (z zaznaczonym najgorszym wskaźnikiem), stacja i odległość, godziny danych.
- Ze względu na limity API GIOŚ DeskClock sam decyduje, kiedy odświeżyć dane — raz na godzinę, o pełnej godzinie. Źródło danych: GIOŚ - EKOINFONET.
- **Ramka na zdjęcia:** nowy, najkrótszy okres zmiany zdjęcia — **1 minuta**.
- **Panel radia (w aplikacji i na stronie WWW):** głośność i przycisk **Stop** są teraz na górze, nad stacjami. Pod nimi korektor (Bass / Mowa), dalej kafelki stacji.

## 4.4.x — korektor, aktualizacja z WWW, starsze Androidy

- **Korektor dźwięku radia.** Pod głośnością (w panelu radia i na stronie WWW) są dwa przyciski: **Bass** (kolejne naciśnięcia: 0 → +1 → +2 → +3 → 0) i **Mowa** (ON/OFF — mniej dudnienia, wyraźniejszy głos). Bass i Mowa wykluczają się nawzajem. Ustawienie jest zapamiętywane. Działa tylko na urządzeniach z systemowym korektorem; na pozostałych przyciski są wyszarzone.
- **Aktualizacja ze strony WWW.** Na stronie sterowania jest sekcja **Aktualizacja DeskClock**: sprawdzenie, pobranie i otwarcie instalacji na tablecie. Samą instalację trzeba potwierdzić na ekranie tabletu — tego Android nie pozwala zrobić zdalnie.
- **Starsze Androidy (przed 7.1.1):** katalog stacji i strumienie HTTPS nie działały z błędem „Trust anchor for certification path not found”. Aplikacja dołącza teraz brakujące, zaufane certyfikaty główne (m.in. Let's Encrypt). Na nowszych Androidach nic się nie zmienia.
- W panelu radia i na stronie WWW jest link do strony projektu: pomoc, nowości i kontakt z autorem.

## 4.3.x — RDS, klawiatura i pilot

- **RDS — tytuł utworu w polu daty.** Gdy gra radio, pole daty pokazuje na zmianę: 5 sekund datę, potem ♪ tytuł utworu. Długi tytuł przewija się jak tekst kalendarza. Gdy stacja nie podaje tytułu, widać jej nazwę. Włączysz i wyłączysz to w **Ustawienia → Wygląd → RDS** oraz przyciskiem **RDS** na stronie WWW. Po wyłączeniu w polu daty jest zawsze sama data.
- **Obsługa klawiatury i pilota** (Bluetooth, USB, prezenter). Nowa sekcja **Ustawienia → Klawiatura i pilot**: włącznik i przypisywanie klawiszy przez ich naciśnięcie. Krótkie naciśnięcie i przytrzymanie (od 0,6 s) to osobne klawisze, więc 4-przyciskowy prezenter obsłuży 8 akcji.
- Akcje: głośniej/ciszej (co 5%), następna/poprzednia stacja, radio włącz/wyłącz (włącza ostatnio graną stację), Bluetooth włącz/wyłącz, ulubione stacje 1–9 (pozycje 1–9 z listy stacji), ramka — następne zdjęcie, wyłącznik czasowy radia 30 → 60 → 90 min → wył., odświeżenie (zerowanie cyklu odświeżania).
- **Duży komunikat na ekranie** po każdym poleceniu z klawiatury: ikona i krótki tekst (np. głośnik „+ 45”, radio „>>”, serce „3”, zegarek „60”), widoczny przez sekundę i czytelny z kilku metrów.
- **Nowe przyciski na stronie WWW:** **Sleep**, **Refresh**, **Zdjęcie >>** (aktywny tylko w trybie ramki) i **RDS ON/OFF**.

## 4.2 — ramka na zdjęcia, Bluetooth, nowy katalog stacji

- **Cyfrowa ramka na zdjęcia.** Tło „Zdjęcia (ramka)” pokazuje zbiór zdjęć zamiast jednego obrazu. Zdjęcia dodasz kilka naraz, usuniesz zaznaczone, ustawisz zmianę co 3, 5, 10, 15 lub 30 minut (od 4.5.x także co 1 minutę) i kolejność: wg nazwy, wg daty zdjęcia (EXIF) albo losowo. Dotychczasowe zdjęcie tła trafiło do zbioru automatycznie. Zdjęcia z telefonu nie są już obrócone.
- **Bluetooth w panelu radia i na stronie WWW** (Android do 11, np. tablet z Androidem 7): włączanie/wyłączanie Bluetooth i wybór sparowanego głośnika.
- **Nowy katalog stacji.** „Z katalogu” od razu pokazuje listę polskich stacji, a każda litera filtruje ją po fragmencie nazwy („rock” znajdzie i „Radio Rock”, i „Rock Radio”). Od 3 znaków dochodzą wyniki z całego świata; jest też przycisk **Szukaj w całym katalogu**.
- **Usuwanie stacji ze strony WWW** — przycisk **×** przy stacji.
- Na górze Ustawień pojawiła się pozycja **Podziękowania** z linkiem do buycoffee.to — całkowicie dobrowolnie.
- Pełna informacja o źródle danych IMGW-PIB w szczegółach ostrzeżenia, w Ustawieniach → Ostrzeżenia IMGW i w „O aplikacji”.

## 4.1.x — poprzednia paczka

- Panel radia przewija teraz całą zawartość razem z nagłówkiem; przycisk ✕ pozostaje nieruchomy.
- Stacje można układać metodą przeciągnij i upuść w aplikacji oraz przeciąganiem lub przyciskami ↑/↓ w panelu WWW. Oba interfejsy używają jednej kolejności.
- Przy dodawaniu stacji z katalogu można wyświetlić listę dostępnych streamów i wybrać właściwy adres.
- Długie przytrzymanie dowolnego pola poza zegarem otwiera edytor z zaznaczonym tym polem. Zegar nadal otwiera Ustawienia.
- Edytor ma bezpośredni przycisk **⚙ Ustawienia**.
- Każdy zapis layoutu automatycznie zachowuje lokalną kopię poprzedniej wersji; kopię można wczytać z historii.
- Dodano eksport i import layoutu przez systemowe okno plików, z kontrolą kubełków proporcji **4:3 / 20:9 / inne**.
- Wyeksportowany plik może zostać użyty w repo jako nowy domyślny layout świeżych instalacji.
- Dodano wspólny cykl odświeżania liczony od startu aplikacji: co 5 minut zmienia się licznik `n=1,2,3`; pogoda i zaraz po niej ostrzeżenia IMGW są pobierane po 10 sekundach tylko dla `n=1`, kalendarz po 90 sekundach w każdym cyklu, a sprawdzanie OTA po 270 sekundach (**Beta** w każdym cyklu, **Stable** tylko dla `n=3`). Zadania sieciowe działają w tle z niskim priorytetem także podczas odtwarzania radia.
- Dodano instrukcję przy pierwszym uruchomieniu oraz wejście **Instrukcja obsługi** w Ustawieniach. Treść jest pobierana z publicznego repozytorium wydań.
- Po aktualizacji aplikacja pokazuje raz dla danej wersji okno **Co nowego**.
- Błyski burzy mają osobne przełączniki dla dnia i nocy.
- Krótkie dotknięcie zegara zeruje cykl odświeżania do `n=1`; pogoda rusza po 10 sekundach. Długie przytrzymanie nadal otwiera Ustawienia.
- Etykieta **Aktualizacja** na ekranie głównym jest aktywna i otwiera Ustawienia bezpośrednio w sekcji Aktualizacje.
- Automatyczne sprawdzanie OTA pobiera wyłącznie metadane wersji. APK jest pobierane dopiero po potwierdzeniu przez użytkownika.
- Czas ostatniej aktualizacji na ekranie głównym oznacza ostatnie udane pobranie pogody.
- Naprawiono otwieranie katalogu radia na starszych Androidach, wyszukiwanie krótkich nazw (np. „Eska”) oraz zapis stacji wybranej z listy streamów.

## 4.0 — poprzednia wersja

- Elastyczny edytor układu WYSIWYG.
- Radio internetowe i sterowanie radiem z przeglądarki w sieci lokalnej.
- Aktualizacje OTA Stable/Beta z weryfikacją APK.
- Pogoda Open‑Meteo, kalendarz oraz ostrzeżenia IMGW.
