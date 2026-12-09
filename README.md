# SzkolaWPF

Prosta aplikacja okienkowa napisana w C# przy użyciu WPF.
Program służy do wczytywania i wyświetlania danych uczniów
z podziałem na klasy.

## Funkcje programu

- Wczytywanie danych uczniów z pliku TXT.
- Automatyczne przydzielanie uczniów do klas.
- Tworzenie zakładek dla każdej klasy.
- Sortowanie zakładek alfabetycznie.
- Wyświetlanie danych za pomocą DataGrid.
- Sortowanie uczniów po kliknięciu nagłówka kolumny.
- Naprzemienne szare i białe kolory kolumn.

## Technologie

- C#
- WPF
- XAML
- .NET Framework
- Microsoft Visual Studio

## Struktura projektu

- Uczen.cs - przechowuje dane pojedynczego ucznia.
- Klasa.cs - przechowuje nazwę klasy i tablicę uczniów.
- Szkola.cs - przechowuje tablicę klas i wczytuje dane.
- MainWindow.xaml - wygląd aplikacji.
- MainWindow.xaml.cs - obsługa działania aplikacji.
- dane.txt - przykładowe dane uczniów.

## Format danych

Każdy uczeń zapisany jest w osobnej linii według schematu:

Imię Nazwisko Klasa NumerWDzienniku

Przykład:

    Jan Kowalski 2TI 2
    John X 2PI 4
    Adam Nowak 3TI 3
    Anna Wisniewska 3PI 4

Przykładowy plik zawiera 16 uczniów podzielonych na
4 klasy: 2PI, 2TI, 3PI i 3TI.

## Uruchomienie

1. Otworzyć projekt w Visual Studio.
2. Uruchomić program za pomocą F5.
3. Kliknąć przycisk "Wczytaj plik".
4. Wybrać plik TXT z danymi uczniów.
5. Wybrać zakładkę z odpowiednią klasą.

## Informacje

Projekt wykonany w ramach nauki programowania w C# i WPF.
Do przechowywania danych wykorzystano zwykłe tablice.
