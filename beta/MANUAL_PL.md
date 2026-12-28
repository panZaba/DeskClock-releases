# DeskClock — instrukcja obsługi

Instrukcja dotyczy bieżącej wersji aplikacji publikowanej w repozytorium `panZaba/DeskClock-releases`.

## Mapa ustawień

- **Podziękowania** — kawa dla autora (dobrowolnie 🙂).
- **Ekran** — Wygląd (formaty, kolory, czcionka, obrys, ikona Wi-Fi, ochrona ekranu), Elastyczny układ, Tło i ramka na zdjęcia.
- **Pogoda** — Źródło i lokalizacja, Wyświetlanie (prognoza, temperatura rzeczywista/odczuwalna, wilgotność, kolory temperatur, ikona pogody), Efekty, Ostrzeżenia IMGW, Jakość powietrza.
- **Jasność i noc** — czujnik światła, harmonogram nocy i przyciemnianie.
- **Kalendarz** — wybór kalendarzy, synchronizacja, wielkość tekstu.
- **Radio i sterowanie** — Odtwarzanie (RDS, nutka, Bluetooth), sterowanie z przeglądarki, Chromecast (dodatek), Klawiatura i pilot.
- **System** — Aktualizacje, Kopia zapasowa, Urządzenie (Wi-Fi, autostart, restart), Pomoc i informacje (instrukcja, diagnostyka, o aplikacji).

## Ekran główny

DeskClock pracuje w orientacji poziomej i wyświetla konfigurowalne pola: zegar, datę, kalendarz, ostrzeżenia IMGW, temperaturę, minimum/maksimum, prognozę, stan Wi‑Fi i czas odświeżenia, ciśnienie, dużą ikonę pogody, ikonę radia oraz (po włączeniu) kafelek jakości powietrza.

- Krótkie dotknięcie zegara zeruje cykl odświeżania do `n=1`. Pogoda zostanie pobrana po 10 sekundach, a ostrzeżenia IMGW bezpośrednio po niej.
- Długie przytrzymanie zegara otwiera **Ustawienia**.
- Długie przytrzymanie dowolnego innego widocznego pola otwiera edytor układu i od razu zaznacza to pole.
- Krótkie dotknięcie ikony radia otwiera panel radia.
- Krótkie dotknięcie ostrzeżenia otwiera jego szczegóły.
- Krótkie dotknięcie kafelka jakości powietrza otwiera szczegóły indeksu GIOŚ.
- Jeżeli pojawi się etykieta **Aktualizacja**, jej dotknięcie otwiera Ustawienia od razu w sekcji **Aktualizacje**.

### Cykl odświeżania

Od startu aplikacji DeskClock pracuje w cyklu 5-minutowym. Licznik przyjmuje kolejno `n=1`, `n=2`, `n=3`, a potem wraca do `n=1`.

- `+10 s` — pogoda i bezpośrednio po niej ostrzeżenia IMGW, tylko dla `n=1` (co 15 minut),
- `+90 s` — kalendarz w każdym cyklu,
- `+270 s` — sprawdzenie aktualizacji: kanał **Beta** w każdym cyklu, kanał **Stable** tylko dla `n=3`.

Odtwarzanie radia nie wstrzymuje harmonogramu. Operacje sieciowe są wykonywane poza głównym wątkiem, z niskim priorytetem.

## Edytor układu WYSIWYG

W edytorze można przesuwać pola, zmieniać ich rozmiar uchwytami w rogach, ukrywać je, ustawiać warstwy oraz wyrównanie poziome i pionowe.

- **Zapisz** zapisuje układ. Przed każdym zapisem DeskClock automatycznie kopiuje poprzedni zapisany układ do lokalnej historii.
- **Poprzednie układy** otwiera historię kopii. Wybrana kopia trafia najpierw do podglądu; użyj **Zapisz**, aby ją zachować.
- **Cofnij** cofa zmiany wykonane podczas bieżącej sesji edytora.
- **Domyślny** wczytuje domyślny układ właściwy dla urządzenia.
- **⚙ Ustawienia** otwiera pełne ustawienia aplikacji.

### Eksport i import

- **Eksportuj** zapisuje do pliku pozycje, rozmiary, widoczność, warstwy i wyrównanie pól.
- **Importuj** korzysta z systemowego okna wyboru pliku, więc plik może znajdować się lokalnie lub np. na Dysku Google.
- Plik nie zawiera ustawień pogody, radia, kalendarza ani innych danych aplikacji. Do przeniesienia wszystkiego naraz służy **Ustawienia → System → Kopia zapasowa** (patrz niżej).
- Layouty są przypisane do kubełka proporcji **4:3**, **20:9** albo **inne**. Aplikacja blokuje import pliku z innego kubełka.

Plik wyeksportowany na urządzeniu docelowym może zostać umieszczony w `app/src/main/assets/` jako `default_layout.json` dla 20:9, `DeskClock-layout-4-3.json` dla 4:3 albo `DeskClock-layout-inne.json` dla pozostałych proporcji. Aplikacja wybiera właściwy plik dla świeżej instalacji i po użyciu polecenia **Domyślny**.

## Radio internetowe

Panel radia przewija się w całości razem z tytułem, adresem sterowania i kodem QR. Zaraz pod nimi są regulacja głośności i przycisk **Stop** (widoczny, gdy radio gra), potem korektor, a niżej kafelki stacji. Tak samo jest ułożona strona WWW. Przycisk **✕** pozostaje nieruchomy.

- Dotknij kafelka stacji, aby rozpocząć lub zatrzymać jej odtwarzanie.
- Przytrzymaj kafelek i przeciągnij go na inny, aby zmienić kolejność.
- Mały **✕** na kafelku usuwa stację po potwierdzeniu.
- **Dodaj nową → Wyszukaj w katalogu** od razu pokazuje listę polskich stacji z katalogu Radio Browser (zapamiętaną w tablecie, odświeżaną co 7 dni). Każda wpisana litera filtruje nazwy po fragmencie — „rock” znajdzie „Radio Rock” i „Rock Radio”; wielkość liter i polskie znaki nie mają znaczenia. Od 3 znaków, po krótkiej pauzie, dochodzi sekcja **Cały świat**; przycisk **Szukaj w całym katalogu** wymusza to wyszukiwanie. Stacja z kilkoma streamami ma ich liczbę w nawiasie — wybierz jeden.
- Przycisk **Bluetooth** w nagłówku panelu (tylko Android do 11) włącza i wyłącza Bluetooth oraz łączy wybrany, wcześniej sparowany głośnik. Parowanie nowego urządzenia robi się w ustawieniach Androida.
- **Dodaj nową → Wpisz stację ręcznie** pozwala podać nazwę i adres HTTP/HTTPS.
- Pod głośnością i przyciskiem Stop jest **korektor**: **Bass** (0 → +1 → +2 → +3 → 0) i **Mowa** (ON/OFF). Włączenie basu wyłącza Mowę i odwrotnie. Ustawienie obowiązuje dla wszystkich stacji i jest zapamiętywane. Jeśli urządzenie nie ma systemowego korektora, przyciski są wyszarzone.
- Na dole panelu jest link do strony projektu (pomoc, nowości, kontakt z autorem).

### Ustawienia radia — odtwarzanie

W **Ustawienia → Radio i sterowanie → Odtwarzanie** są trzy opcje, wszystkie domyślnie wyłączone:

- **Nutka wznawia ostatnią stację** — gdy radio milczy, tapnięcie nutki na ekranie głównym włącza ostatnio graną stację (albo pierwszą z listy). Gdy radio gra, tapnięcie otwiera panel radia, jak bez tej opcji.
- **Graj po połączeniu Bluetooth** — po włączeniu wskaż **Urządzenia do autostartu** (lista sparowanych urządzeń; audio na początku). Gdy połączy się zaznaczone urządzenie, po ok. 2 s zaczyna grać ostatnia stacja. Jeśli radio już gra, nic się nie dzieje. Urządzenia niezaznaczone (np. wzmacniacz, który obsługuje też inne źródła) niczego nie uruchamiają. Działa na każdej wersji Androida, ale tylko wtedy, gdy DeskClock jest na ekranie — aplikacja nie gra w tle. Na Androidzie 12 i nowszym potrzebna jest zgoda **„Urządzenia w pobliżu”**; aplikacja zapyta o nią po włączeniu opcji.
- **Zatrzymaj po odłączeniu** — gdy rozłączy się głośnik lub słuchawki Bluetooth albo wyjmiesz przewód słuchawek, radio zatrzymuje się, zamiast grać z głośnika tabletu. Działa dla każdego urządzenia, niezależnie od listy autostartu.

### Chromecast — dodatek (eksperymentalny)

Radio może grać na głośniku Google Cast (Nest, Smart Clock, telewizor z Google TV). Obsługuje to osobna, mała aplikacja **DeskClock Cast** — kto jej nie zainstaluje, nie zobaczy w DeskClocku żadnych zmian.

- Instalacja: pobierz plik **DeskClockCast.apk** ze strony DeskClock-releases i zainstaluj go jak każdą aplikację spoza sklepu. DeskClock sam niczego nie pobiera ani nie instaluje — aktualizuje wyłącznie samego siebie.
- Dodatek wymaga Androida 5.0 lub nowszego i usług Google Play.
- Po instalacji w panelu radia pojawia się przycisk **📺 Graj na głośniku Cast…**. Wybierz głośnik — grająca stacja od razu przenosi się na niego, a kolejne stacje z panelu, pilota i strony WWW też grają na głośniku. Suwak głośności steruje głośnością głośnika.
- Ten sam przycisk (**📺 nazwa · zmień / rozłącz**) pozwala rozłączyć głośnik. Po rozłączeniu radio się zatrzymuje, nie przeskakuje na tablet.
- Podczas grania na głośniku nie działają korektor ani RDS — dźwięk nie przechodzi przez tablet.
- Wyjście z ekranu zegara zatrzymuje radio także na głośniku (jak zwykle: radio nie gra w tle).
- Nie każdy strumień zagra na głośniku Cast. Jeśli stacja nie ruszy, panel pokaże błąd — wtedy wybierz inny adres tej stacji.

## Sterowanie radiem przez WWW

Jeżeli sterowanie sieciowe jest włączone, adres i kod QR są widoczne w panelu radia oraz w Ustawieniach. Otwórz adres `http://IP:port` na urządzeniu w tej samej sieci lokalnej.

Strona WWW pozwala:

- uruchamiać i zatrzymywać stacje,
- regulować głośność,
- zmieniać kolejność przeciąganiem albo przyciskami ↑/↓,
- usuwać stacje przyciskiem **×** (po potwierdzeniu; grająca stacja zostaje zatrzymana),
- przeglądać katalog stacji z filtrem po fragmencie nazwy, szukać na całym świecie i dodawać wybrany stream,
- sterować Bluetooth tabletu: włączać/wyłączać i wybierać głośnik (przycisk **Bluetooth**, widoczny tylko na Androidzie do 11),
- dodawać stację przez ręczny URL.

- **Sleep** — wyłącznik czasowy radia: kolejne naciśnięcia ustawiają 30 → 60 → 90 min → wyłączony (działa tylko, gdy radio gra),
- **Refresh** — zeruje cykl odświeżania, tak jak dotknięcie zegara,
- **Zdjęcie >>** — następne zdjęcie ramki (przycisk jest aktywny tylko w trybie ramki na zdjęcia),
- **RDS ON/OFF** — tytuł utworu w polu daty (to samo ustawienie co w aplikacji),
- **Bass** i **Mowa** — korektor, tak samo jak w panelu radia w aplikacji,
- **Aktualizacja DeskClock** — sprawdzenie aktualizacji, pobranie i otwarcie instalacji na tablecie; instalację trzeba potwierdzić na ekranie tabletu.

Aplikacja i strona WWW korzystają z jednej wspólnej kolejności stacji.

### RDS — tytuł utworu w polu daty

Gdy radio gra, a w **Ustawienia → Radio i sterowanie → Odtwarzanie** włączone jest **RDS**, pole daty pokazuje na zmianę: 5 sekund datę, potem ♪ tytuł aktualnego utworu. Długi tytuł przewija się, krótki jest widoczny 5 sekund. Jeżeli stacja nie podaje tytułu, pojawia się jej nazwa. Po wyłączeniu RDS w polu daty jest zawsze sama data. Tytuł pochodzi z metadanych strumienia (ICY) — nie każda stacja je wysyła.

## Klawiatura i pilot

DeskClock można obsługiwać klawiaturą lub pilotem Bluetooth/USB, np. prezenterem. W **Ustawienia → Radio i sterowanie → Klawiatura i pilot**:

1. Włącz **Obsługa klawiatury i pilota**.
2. Wybierz **Przypisz klawisze**, dotknij akcji i naciśnij klawisz. Krótkie naciśnięcie i przytrzymanie (co najmniej 0,6 s) to osobne przypisania. Jeżeli klawisz jest już zajęty, aplikacja zapyta, czy go zastąpić. Jedna akcja może mieć kilka klawiszy.

| Akcja | Komunikat na ekranie |
|---|---|
| Głośniej / ciszej (co 5%) | głośnik + poziom, np. „+ 45” |
| Następna / poprzednia stacja | radio „>>” / „<<” |
| Radio włącz / wyłącz (włącza ostatnio graną stację) | radio „ON” / „OFF” |
| Bluetooth włącz / wyłącz | Bluetooth „ON” / „OFF” |
| Ulubiona stacja 1–9 (pozycja 1–9 na liście stacji) | serce + numer |
| Ramka — następne zdjęcie (tylko w trybie ramki) | zdjęcie „>>” |
| Wyłącznik czasowy radia 30 → 60 → 90 min → wył. | zegarek „30” / „60” / „90” / „OFF” |
| Odśwież — zerowanie cyklu odświeżania | strzałki odświeżania |

Komunikat jest widoczny przez sekundę. Kreska „–” oznacza, że akcji nie dało się wykonać (np. brak stacji na danej pozycji, radio nie gra przy wyłączniku czasowym, ekran nie jest w trybie ramki).

- Przypisane klawisze obsługuje DeskClock, pozostałe działają normalnie.
- Klawisz tylko z krótkim naciśnięciem reaguje od razu. Gdy ma też akcję długą, krótka wykona się po puszczeniu klawisza.
- Klawisze działają, gdy widoczny jest główny ekran DeskClock (także z ramką na zdjęcia).
- Wyłączenie Bluetooth rozłącza też pilota lub klawiaturę Bluetooth. Ponownie włączysz go z ekranu tabletu albo ze strony WWW.
- Ręczne wyłączenie radia kasuje wyłącznik czasowy. Zmiana stacji go nie kasuje.

## Pogoda, efekty i jasność

Pogoda jest pobierana z Open‑Meteo co 15 minut, zgodnie z lokalizacją i modelem wybranym w Ustawieniach. **Ustawienia → Pogoda → Wyświetlanie → Temperatura na ekranie** wybiera, co pokazuje duża temperatura: **Rzeczywista** (domyślnie), **Odczuwalna** albo **Obie** (pod spodem mniejsze „(−7°C)”). Min/max i prognoza są zawsze rzeczywiste. **Ustawienia → Wygląd → Pokazuj wilgotność** (domyślnie wyłączone) sprawia, że pole ciśnienia co 5 sekund pokazuje na zmianę ciśnienie i kroplę z wilgotnością względną, np. „65%”. Gdy brak danych o wilgotności, widać samo ciśnienie. Godzina obok ikony odświeżania na ekranie głównym oznacza czas ostatniego udanego pobrania pogody. Ostrzeżenia IMGW korzystają z ustawionej lokalizacji TERYT i źródła danych IMGW‑PIB.

Źródłem pochodzenia danych jest Instytut Meteorologii i Gospodarki Wodnej – Państwowy Instytut Badawczy. Dane Instytutu Meteorologii i Gospodarki Wodnej – Państwowego Instytutu Badawczego zostały przetworzone.

### Ramka na zdjęcia

W **Ustawienia → Ekran → Tło** wybierz rodzaj tła **Zdjęcia (ramka)**. **Zdjęcia w ramce…** otwiera zbiór: **Dodaj zdjęcia** pozwala zaznaczyć kilka zdjęć naraz, dotknięcie miniatury zaznacza ją do usunięcia. Aplikacja zapisuje pomniejszone kopie (do 1920 px, maks. 300 zdjęć); oryginały w galerii zostają nietknięte. Ustaw **Zmiana zdjęcia co** (1–30 min) i **Kolejność zdjęć** (wg nazwy, wg daty zdjęcia z EXIF, losowo). Maska przyciemnienia, rozmycie i dopasowanie działają dla każdego zdjęcia. Pusty zbiór to czarne tło z napisem „Dodaj zdjęcia”.

W **Ustawienia → Pogoda → Efekty** można niezależnie włączyć błyski burzy:

- w dzień,
- w nocy.

Pozostałe elementy burzy i logika rozpoznawania pogody nie zmieniają się.

## Jakość powietrza (GIOŚ)

W **Ustawienia → Pogoda → Jakość powietrza** zaznacz **Pokazuj jakość powietrza**. Dopiero wtedy aktywne są pozostałe pola.

- Kafelek „Jakość powietrza” pojawia się na środku ekranu, na wierzchu. Przesuń go i ustaw rozmiar w edytorze układu: przytrzymaj kafelek albo dotknij **Położenie kafelka** w ustawieniach.
- **Stacja pomiarowa:** domyślnie automatycznie najbliższa stacja GIOŚ w promieniu 20 km od lokalizacji ustawionej dla pogody. Gdy w tym promieniu nie ma stacji, ustawienia pokazują „brak stacji w okolicy” — wybierz wtedy stację z listy (województwo → stacja). Pozycja **Automatycznie – najbliższa** przywraca wybór automatyczny.
- Kafelek pokazuje kategorię indeksu ogólnego w kolorze skali (0 – najlepiej, 5 – najgorzej). „–” oznacza brak aktualnych danych (np. dane starsze niż 3 godziny), „Brak stacji” — brak stacji w promieniu 20 km.
- Dotknięcie kafelka otwiera szczegóły: indeks ogólny, PM10, PM2,5, NO2, SO2 i O3 (wskaźniki, których stacja nie mierzy, mają opis „brak pomiaru”), najgorszy wskaźnik, stację i odległość oraz godziny danych źródłowych, obliczenia indeksu i pobrania. Okno nie pobiera danych — pokazuje ostatnio zapisane.
- **Odświeżanie:** ze względu na limity API GIOŚ DeskClock sam decyduje, kiedy pobrać dane. Indeks jest pobierany raz na godzinę, o pełnej godzinie (każde urządzenie z drobnym, stałym przesunięciem do 4 minut). Jeśli GIOŚ nie przeliczył jeszcze danych z poprzedniej godziny, jest jedna ponowna próba po 10 minutach. Cała aplikacja pobiera dane GIOŚ nie częściej niż dwa razy na godzinę — także po restarcie i przy zmianie stacji. Lista stacji jest pobierana raz i odświeżana co 30 dni.
- Najbliższa stacja jest liczona na urządzeniu; do GIOŚ trafia wyłącznie numer stacji.

Źródło danych: GIOŚ - EKOINFONET. Dane są udostępniane na licencji CC BY 4.0. DeskClock wykorzystuje fragment danych (bieżący indeks jednej stacji) w formie skróconej i przetworzonej. Dane nie są na bieżąco weryfikowane i mogą ulec zmianie.

## Kopia zapasowa

**Ustawienia → System → Kopia zapasowa** przenosi konfigurację na inne urządzenie albo zabezpiecza ją przed resetem.

- **Eksportuj kopię** zapisuje w jednym pliku JSON: wszystkie ustawienia, układ ekranu i listę stacji radiowych. Plik możesz zapisać lokalnie albo np. na Dysku Google.
- **Importuj kopię** pokazuje, co jest w pliku, i pozwala odznaczyć części: **Ustawienia**, **Układ ekranu**, **Stacje radiowe**. Dla stacji wybierasz **Zastąp obecną listę** albo **Dopisz brakujące stacje**.
- Układ z ekranu o innych proporcjach (np. z telefonu 20:9 na tablet 4:3) też da się wczytać — jest wtedy oznaczony, bo może wymagać poprawek w edytorze. Poprzedni układ trafia do historii edytora, więc można do niego wrócić.
- W kopii **nie ma**: zdjęć z ramki, wykrytej lokalizacji, zapamiętanej sieci Wi-Fi, sparowanych urządzeń Bluetooth do autostartu, wyboru kalendarzy, danych podręcznych (pogoda, ostrzeżenia, jakość powietrza) ani logu. O uprawnienia nowe urządzenie zapyta od nowa.

## Aktualizacje OTA

W **Ustawienia → System → Aktualizacje** wybierz kanał:

- **Stable** — sprawdzanie przy `n=3`, czyli co 15 minut,
- **Beta** — sprawdzanie w każdym cyklu, czyli co 5 minut.

Sprawdzanie automatyczne i ręczne pobiera tylko mały plik z informacją o wersji. APK nie jest pobierane w tle — pobieranie rozpoczyna się dopiero po dotknięciu opcji instalacji i potwierdzeniu przez użytkownika. Przed uruchomieniem instalatora aplikacja weryfikuje sumę SHA‑256.

Aktualizację można też uruchomić ze strony sterowania WWW (sekcja **Aktualizacja DeskClock**). Strona sprawdza i pobiera aktualizację tak samo jak Ustawienia, ale okno instalacji pojawia się na tablecie i trzeba je potwierdzić na miejscu. Po instalacji DeskClock uruchamia się ponownie sam (jeżeli włączony jest autostart).

### Starsze Androidy i certyfikaty

Androidy starsze niż 7.1.1 nie znają części współczesnych certyfikatów głównych (np. Let's Encrypt). DeskClock dołącza brakujące, zaufane certyfikaty i używa ich na takich urządzeniach do wszystkich połączeń HTTPS — katalogu stacji, strumieni radia, pogody i ostrzeżeń. Weryfikacja certyfikatów nie jest wyłączana. Jeżeli mimo to któraś stacja HTTPS nie gra, podaj jej adres na grupie projektu.

## Instrukcja i „Co nowego”

- Po pierwszym uruchomieniu świeżej instalacji pojawia się ta instrukcja.
- Instrukcję można ponownie otworzyć w **Ustawienia → System → Pomoc i informacje → Instrukcja obsługi**.
- Po pierwszym uruchomieniu nowej wersji pojawia się okno **Co nowego**, tylko raz dla danego numeru wersji.
- Treść obu okien jest pobierana z publicznego repozytorium wydań. Brak internetu nie blokuje startu — aplikacja ma krótką treść awaryjną.

## Diagnostyka

W **Ustawienia → System → Pomoc i informacje → Diagnostyka** znajdują się informacje o wersji, urządzeniu, sieci, pogodzie, kalendarzu, czujnikach i ostatnich błędach. W razie problemów z pogodą, radiem lub OTA zacznij od tego ekranu.
