# DeskClock — instrukcja obsługi

Instrukcja dotyczy bieżącej wersji aplikacji publikowanej w repozytorium `panZaba/DeskClock-releases`.

## Ekran główny

DeskClock pracuje w orientacji poziomej i wyświetla konfigurowalne pola: zegar, datę, kalendarz, ostrzeżenia IMGW, temperaturę, minimum/maksimum, prognozę, stan Wi‑Fi i czas odświeżenia, ciśnienie, dużą ikonę pogody oraz ikonę radia.

- Krótkie dotknięcie zegara wymusza odświeżenie pogody i kalendarza.
- Długie przytrzymanie zegara otwiera **Ustawienia**.
- Długie przytrzymanie dowolnego innego widocznego pola otwiera edytor układu i od razu zaznacza to pole.
- Krótkie dotknięcie ikony radia otwiera panel radia.
- Krótkie dotknięcie ostrzeżenia otwiera jego szczegóły.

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
- Plik nie zawiera ustawień pogody, radia, kalendarza ani innych danych aplikacji.
- Layouty są przypisane do kubełka proporcji **4:3**, **20:9** albo **inne**. Aplikacja blokuje import pliku z innego kubełka.

Plik wyeksportowany na urządzeniu docelowym może zostać umieszczony w repo jako `app/src/main/assets/default_layout.json`. Wtedy staje się nowym domyślnym układem dla świeżych instalacji z tym samym kubełkiem proporcji.

## Radio internetowe

Panel radia przewija się w całości razem z tytułem, adresem sterowania, kodem QR, regulacją głośności, przyciskiem Stop i kafelkami. Przycisk **✕** pozostaje nieruchomy.

- Dotknij kafelka stacji, aby rozpocząć lub zatrzymać jej odtwarzanie.
- Przytrzymaj kafelek i przeciągnij go na inny, aby zmienić kolejność.
- Mały **✕** na kafelku usuwa stację po potwierdzeniu.
- **Dodaj nową → Wyszukaj w katalogu** wyszukuje stację w Radio Browser. Po wybraniu stacji DeskClock pokazuje dostępne streamy; wybierz ten, który ma zostać sprawdzony i zapisany.
- **Dodaj nową → Wpisz stację ręcznie** pozwala podać nazwę i adres HTTP/HTTPS.

## Sterowanie radiem przez WWW

Jeżeli sterowanie sieciowe jest włączone, adres i kod QR są widoczne w panelu radia oraz w Ustawieniach. Otwórz adres `http://IP:port` na urządzeniu w tej samej sieci lokalnej.

Strona WWW pozwala:

- uruchamiać i zatrzymywać stacje,
- regulować głośność,
- zmieniać kolejność przeciąganiem albo przyciskami ↑/↓,
- wyszukiwać stacje, wyświetlać listę streamów i dodawać wybrany stream,
- dodawać stację przez ręczny URL.

Aplikacja i strona WWW korzystają z jednej wspólnej kolejności stacji.

## Pogoda, efekty i jasność

Pogoda jest pobierana z Open‑Meteo zgodnie z lokalizacją, modelem i interwałem wybranym w Ustawieniach. Ostrzeżenia IMGW korzystają z ustawionej lokalizacji TERYT i źródła danych IMGW‑PIB.

W **Ustawienia → Efekty** można niezależnie włączyć błyski burzy:

- w dzień,
- w nocy.

Pozostałe elementy burzy i logika rozpoznawania pogody nie zmieniają się.

## Aktualizacje OTA

W **Ustawienia → Aktualizacje** wybierz kanał:

- **Stable** — sprawdzanie przy każdym udanym odświeżeniu pogody (standardowo co 15 minut),
- **Beta** — sprawdzanie co 5 minut.

Aktualizację można także sprawdzić ręcznie. APK jest pobierane z publicznego repozytorium wydań, a przed uruchomieniem instalatora aplikacja weryfikuje sumę SHA‑256.

## Instrukcja i „Co nowego”

- Po pierwszym uruchomieniu świeżej instalacji pojawia się ta instrukcja.
- Instrukcję można ponownie otworzyć w **Ustawienia → Instrukcja obsługi**.
- Po pierwszym uruchomieniu nowej wersji pojawia się okno **Co nowego**, tylko raz dla danego numeru wersji.
- Treść obu okien jest pobierana z publicznego repozytorium wydań. Brak internetu nie blokuje startu — aplikacja ma krótką treść awaryjną.

## Diagnostyka

W **Ustawienia → System → Diagnostyka** znajdują się informacje o wersji, urządzeniu, sieci, pogodzie, kalendarzu, czujnikach i ostatnich błędach. W razie problemów z pogodą, radiem lub OTA zacznij od tego ekranu.
