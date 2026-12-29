# Zasady

Styl, belkę, ustawienia, ekran kodu i wspólne słowa opisuje [ZASADY-SERII.md](../ZASADY-SERII.md). Tu jest tylko to, co dotyczy tej aplikacji. Gdy zasady się różnią, wygrywa wyjątek opisany tutaj z powodem.

## Do ustalenia

Te decyzje podejmuje właściciel projektu. Do tego czasu nie wpisuj w kodzie wartości domyślnych. Po decyzji przenieś ją do właściwej części tego pliku i usuń wiersz z tabeli.

| Co | Uwagi |
|---|---|
| Nazwa aplikacji i numer tomu | Trafiają do jednego pliku z konfiguracją produktu |
| Odbiorca i zakres | Także to, czego aplikacja celowo nie uczy |
| Rodzaj aplikacji | Z ćwiczeniami albo bez. Od tego zależy, która część filozofii serii obowiązuje |
| Dokument źródłowy | Pełny tytuł, sygnatura i wydanie |
| Kto zatwierdza treść | Właściciel projektu albo ekspert |
| Kolor tomu | Ciemny i inny niż zajęte: `#1E4630`, `#8A1A20`, `#625C1C`, `#1F3557`, `#4E2A4F`, `#4A4230` |
| Znak aplikacji | Czytelny w 48 px, bez litery Z i bez znaków chronionych |
| Słownik terminów | Jedno pojęcie ma jedną nazwę |

## Treść

1. Liczby, nazwy i polecenia ze źródła są w jednym miejscu w kodzie, każda z punktem dokumentu. Nigdzie indziej ich nie wpisuj.
2. Gdy źródło czegoś nie podaje, aplikacja mówi to wprost. Własne założenie jest oznaczone w kodzie i czeka na zatwierdzenie.
3. Każda karta Bazy wiedzy ma źródło. Zmiana treści karty przywraca status `projekt`.
4. Status `zatwierdzona` nadaje wyłącznie osoba wskazana przez właściciela projektu, z datą.
5. Własne słowa i własne rysunki. Bez skanów, godeł i znaków Wojska Polskiego.
6. Dopóki treść nie jest zatwierdzona, aplikacja pokazuje „Wersja robocza”, a budowanie paczki do publikacji się przerywa.

## Wygląd

- Kolory i wymiary pochodzą z jednego pliku ze zmiennymi stylu.
- Każdy gest ma odpowiednik z klawiatury.
- Rysunek jest schematem i pokazuje jedną rzecz naraz. W zadaniu nie zdradza odpowiedzi.

## Świadome różnice

Na razie brak. Każdą nową wpisz tu razem z powodem.

## Kod

- Czysty JavaScript, bez bibliotek w paczce i bez żądań do sieci. Wyjątek: wejście kodem i wylogowanie na stronie WWW.
- Reguły i generator zadań nie używają DOM. Testy uruchamiają ten sam kod co przeglądarka.
- Numer zadania zawsze daje to samo zadanie. Zmiana generatora zmienia numery, więc po publikacji wymaga decyzji.
- Pamięć urządzenia ma własny prefiks kluczy, żeby aplikacje serii nie nadpisywały sobie postępów.
- Kod skopiowany z innej aplikacji serii ma zapisane pochodzenie: repozytorium, wersję i commit.
- Nie edytuj zbudowanych plików. Przed wysłaniem zmian uruchom budowanie i testy ekranów.
- Sekrety, klucze i dane osobowe nie trafiają do repozytorium.
