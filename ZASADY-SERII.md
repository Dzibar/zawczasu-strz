# Zasady serii Zawczasu

Wersja 2, 2026-12-29. Wzorcem jest aplikacja Topografia.

Ten plik jest taki sam w każdym repozytorium serii. Zmianę wpisz we wszystkich i podnieś numer wersji. Zasady tylko jednej aplikacji, w tym jej kolor i wyjątki, są w jej własnych zasadach. Gdy się różnią, wygrywa wyjątek opisany tam z powodem.

## Filozofia serii

„Szczęście sprzyja przygotowanym.” Ta dewiza stoi w stopce ekranu głównego każdej aplikacji i strony głównej.

### Wszystkie aplikacje

1. Aplikacja jest dla kursanta i dla instruktora. Kursant uczy się sam, a instruktor ma czym prowadzić zajęcia.
2. Aplikacja przygotowuje do działania. Nie zastępuje instruktora, przełożonego ani przepisów.
3. Treść ma podane źródło. Gdy źródło milczy, aplikacja mówi to wprost.
4. Nauka działa bez sieci, konta, reklam i śledzenia. Postępy zostają na urządzeniu. Sieć służy tylko do wejścia kodem i zadań z kodu QR.
5. Kto zna jedną aplikację, od razu porusza się po następnej. Temat zmienia układ tylko wtedy, gdy wymaga tego nauka.
6. Usuwamy to, co dubluje inne narzędzie albo odciąga uwagę od zadania.
7. Każda wartość, nazwa i ustawienie ma jedno miejsce w kodzie. Ekrany czytają je stamtąd.
8. Telefon i strona WWW mają jeden wspólny kod. Osobno są tylko różnice powłok.
9. Ukrycie w interfejsie nie jest zabezpieczeniem. Sekrety są poza repozytorium, a brak sekretu przerywa budowanie.
10. Zasady, którą da się sprawdzić automatycznie, pilnuje test.
11. Dokumentacja opisuje stan obecny. Historia jest w Git.

### Aplikacje z ćwiczeniami

1. Uczymy przez czynność. Użytkownik pracuje przyrządem albo sprzętem podobnym do prawdziwego.
2. Aplikacja nie wyręcza. Użytkownik sam odczytuje, liczy i decyduje.
3. Nauka ma stałą kolejność: pokaz, zadanie z Asystą, zadanie samodzielne, analiza błędu.
4. Bez Asysty nie ma ułatwień. Aplikacja nie wskazuje obiektów i nie sygnalizuje dobrego ustawienia.
5. Asysta mówi, co zrobić, ale nie podaje wyniku.
6. Błąd uczy. Najpierw widać odpowiedź użytkownika i prawdopodobną przyczynę, a wzór dopiero na żądanie.
7. Najpierw pojedyncze umiejętności, na końcu zadanie, które je łączy. Ścieżka podpowiada kolejny krok, ale niczego nie blokuje.
8. Ten sam numer daje to samo zadanie na każdym urządzeniu.
9. Każde zadanie da się rozwiązać, a tolerancja odpowiada dokładności prawdziwego odczytu.
10. Baza wiedzy mówi słowami Asysty i prowadzi do ćwiczenia.

## 1. Wartości stylu

| Element | Wartość |
|---|---|
| Tło aplikacji | `#ECECE7` |
| Powierzchnia | `#FFFFFF` |
| Tekst, „tusz” | `#181E1A` |
| Główna akcja | tło `#C87A19`, tekst `#181E1A`, ramka `#9A5B0E` |
| Główna akcja po najechaniu | tło `#D98A28` |
| Bursztynowy tekst na jasnym tle | `#7A4508` |
| Krój | IBM Plex Sans, a cyfry i kody IBM Plex Mono. Oba lokalnie |
| Narożniki | 2, 3 albo 4 px |
| Linie | 1 px. Grubsza tylko jako znacznik koloru tomu albo wyniku |

- Nazwy zmiennych CSS mogą się różnić między aplikacjami, wartości nie.
- Bez cieni, rozmyć, gradientów, pastylek i ramek w ramkach.
- Każda aplikacja ma jeden kolor tomu, ten z grzbietu ikony. Oznacza strukturę i wybór: belki, grzbiet, zaznaczenie. Nie oznacza głównej akcji.
- Bursztyn ma tylko główna akcja, następny krok i wskazanie Asysty. Na ekranie jest jeden główny przycisk.
- Na bursztynie tekst jest zawsze ciemny. Biały ma za mały kontrast.
- Bursztynowy przycisk nie może leżeć na tle, z którym się zlewa. Potrzebny kontrast to co najmniej 2,7:1.
- Wynik i stan mają zawsze słowo albo ikonę, nie sam kolor.

## 2. Wymiary

- Najmniejszy tekst w interfejsie ma 11 px, tekst do czytania co najmniej 14 px.
- Nowy przycisk na telefonie ma co najmniej 44 px wysokości, w belce co najmniej 38 px.
- Strona nigdy nie przewija się w bok. Szeroka tabela przewija się we własnym polu.
- Każdy ekran działa na 390×844, 844×390 i 1280×800.

## 3. Belka

- Od lewej: znak aplikacji z grzbietem, małe „ZAWCZASU” w kolorze `#9A5B0E`, a pod nim nazwa. Oba napisy wersalikami, a nazwa jest większa. Ten sam znak jest ikoną aplikacji i okładką na stronie głównej.
- Znakiem nie jest litera Z.
- Naciśnięcie znaku prowadzi na ekran główny aplikacji.
- Koło zębate otwiera ustawienia aplikacji. Suwaki tylko ustawienia jednego ćwiczenia.
- Baza wiedzy ma ikonę książki, szukanie lupę.

## 4. Ustawienia

Na końcu, zawsze w tej kolejności:

1. „Wszystkie aplikacje”: odsyłacz do `https://zawczasu.app/`.
2. „Prywatność”: polityka aplikacji albo wspólna strona `https://zawczasu.app/prywatnosc`.
3. „Wyloguj”: tylko na stronie WWW po wejściu kodem.

Aplikacja bez okna ustawień ma te pozycje na dole ekranu startowego.

## 5. Ekran kodu

- Karta na szarym tle z grubszą lewą krawędzią w kolorze tomu.
- Kolejno: znak, „ZAWCZASU” i nazwa, „Kod dostępu”, pole, podpowiedź, bursztynowy przycisk „Wejdź”.
- Podpowiedź i komunikat o błędzie są w tym samym miejscu, więc karta nie skacze.
- Bez reklam, opisów funkcji i drugiego przycisku o tej samej wadze.
- Na stronie głównej obok formularza stoi okładka.

## 6. Ekran główny i ćwiczenie

- Aplikacja do nauki zaczyna się od paska z następnym krokiem w kolorze tomu i bursztynowym przyciskiem „Rozpocznij krok”. Pod nim kafelki z rysunkiem.
- Notes z zadaniem jest na papierze `#FBF8EC`, z grzbietem w kolorze tomu.
- Rozkaz, czyli treść zadania przed startem, ma jedną ramkę.
- „Asysta” to przycisk z ramką. Po włączeniu ma jasne tło w kolorze tomu, a nie pełny kolor, żeby nie konkurował z główną akcją.
- Baza wiedzy na szerokim ekranie ma listę po lewej i kartę po prawej. Na telefonie to dwa ekrany. Pozycja z rysunkiem ma na liście miniaturę.
- Aplikacja, której treści nikt jeszcze nie zatwierdził, mówi to na ekranie głównym. Zaczyna od słów „Wersja robocza”. Taki sam status ma na stronie głównej.

## 7. Teksty

- Po polsku, krótko, pełnymi zdaniami. Jedna informacja w jednym miejscu.
- „Wybierz”, nigdy „dotknij” ani „kliknij”, bo aplikacja działa na telefonie i komputerze.
- Bez objaśnień w nawiasach. Wyjątek: jednostki, tolerancje i punkty dokumentów.
- Bez patosu, haseł reklamowych i wypełniaczy.
- Jedno pojęcie ma jedną nazwę: w poleceniu, na rysunku i w bazie wiedzy. Słownik terminów jest w zasadach aplikacji.
- Jedno zdanie zawiera jedno polecenie.
- Krok Asysty to czynność, której wykonanie aplikacja widzi.
- Komunikat mówi o stanie, bez form „podano” i „skopiowano”.
- Jedna myśl w zdaniu, bez myślnika łączącego, średnika i wykrzyknika.
- Te same słowa w całej serii: Asysta, Baza wiedzy, Ustawienia, Kod dostępu, Wejdź, Wyloguj, Sprawdź, Rozpocznij krok, Wszystkie aplikacje, Prywatność.

## 8. Przed wysłaniem zmiany wyglądu

1. Obejrzyj ekran na telefonie i komputerze.
2. Porównaj go z tym samym ekranem Topografii.
3. Jeśli część pochodzi z innego repozytorium, sprawdź, czy tam też trzeba ją poprawić. Kopie nie aktualizują się same.
4. Nową, świadomą różnicę wpisz do zasad aplikacji, razem z powodem.
