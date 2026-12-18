# Laboratorium 12: programy wieloplikowe i struktury zagnieżdżone

Na poprzednich zajęciach poznaliśmy funkcje, tablice dynamiczne, wskaźniki, referencje oraz struktury.

Do tej pory najczęściej umieszczaliśmy cały program w jednym pliku `.cpp`. Na tych zajęciach nauczymy się dzielić program na kilka plików oraz tworzyć struktury, których pola są również strukturami.

## 1. Dlaczego dzielimy program na kilka plików?

Wraz ze wzrostem liczby funkcji i typów danych kod programu staje się coraz dłuższy.

Podział programu na pliki pozwala:

- uporządkować kod,
- oddzielić deklaracje funkcji od ich implementacji,
- wykorzystywać te same funkcje w różnych programach,
- łatwiej wyszukiwać i poprawiać błędy,
- pracować nad różnymi fragmentami programu niezależnie.

Najczęściej będziemy korzystać z dwóch rodzajów plików:

| Rozszerzenie | Rodzaj pliku | Zawartość |
| --- | --- | --- |
| `.h` | plik nagłówkowy (header) | deklaracje funkcji, definicje struktur i typów wyliczeniowych |
| `.cpp` | plik źródłowy | definicje funkcji, instrukcje programu |

Funkcja `main()` znajduje się w jednym z plików źródłowych.

**W jednym programie wykonywalnym może znajdować się tylko jedna funkcja `main()`.**

---

## 2. Przypomnienie: deklaracja i definicja funkcji

Deklaracja informuje kompilator o nazwie funkcji, typie zwracanej wartości oraz typach i kolejności parametrów.

Przykład deklaracji:

```cpp
double pole_prostokata(double a, double b);
```

Deklarację kończymy średnikiem.

Definicja zawiera kod wykonywany podczas wywołania funkcji:

```cpp
double pole_prostokata(double a, double b) {
    return a * b;
}
```

Wywołanie funkcji:

```cpp
double wynik = pole_prostokata(3.0, 4.0);
```

Deklaracja musi być znana kompilatorowi w miejscu wywołania funkcji. Jej definicja może znajdować się w innym pliku źródłowym.

Typ zwracany, nazwa i typy parametrów w deklaracji oraz definicji muszą być zgodne. Nazwy samych parametrów mogą być różne, ale dla czytelności warto pozostawić je takie same.

---

## 3. Dyrektywa `#include`

Z dyrektywą `#include` spotykamy się od pierwszych zajęć:

```cpp
#include <iostream>
#include <iomanip>
```

W ten sposób dołączamy nagłówki biblioteki standardowej.

Możemy również dołączać własne pliki nagłówkowe:

```cpp
#include "obliczenia.h"
```

Najważniejsza różnica:

- `#include <iostream>`: nagłówek biblioteki,
- `#include "obliczenia.h"`: własny plik nagłówkowy, którego kompilator najpierw szuka w katalogu pliku dołączającego.

Przed właściwą kompilacją preprocesor przetwarza dyrektywy `#include`. W uproszczeniu: w miejscu dyrektywy umieszcza zawartość wskazanego nagłówka.

Nie oznacza to automatycznego skompilowania odpowiadającego mu pliku `.cpp`.

---

## 4. Zabezpieczanie pliku nagłówkowego

Ten sam plik nagłówkowy może zostać dołączony bezpośrednio lub pośrednio przez inne nagłówki. W przypadku definicji struktur lub typów wyliczeniowych mogłoby to prowadzić do błędów ponownej definicji.

Stosujemy więc zabezpieczenie zwane *include guard*:

```cpp
#ifndef OBLICZENIA_H
#define OBLICZENIA_H

// Zawartość pliku nagłówkowego

#endif
```

Działanie:

1. `#ifndef`: sprawdza, czy makro `OBLICZENIA_H` nie zostało jeszcze zdefiniowane.
2. `#define`: definiuje to makro.
3. Zawartość nagłówka zostaje przetworzona.
4. `#endif`: kończy blok warunkowy.

Przy ponownym dołączeniu nagłówka podczas przetwarzania tego samego pliku źródłowego jego zawartość zostanie pominięta.

Każdy nagłówek powinien mieć własną, unikalną nazwę takiego zabezpieczenia.

Alternatywnie w kompilatorze g++ można użyć:

```cpp
#pragma once
```

Wystarczy zastosować jeden z tych sposobów. Klasyczne zabezpieczenie `#ifndef` jest przenośnym rozwiązaniem zgodnym ze standardem C++.

---

## 5. Przykład: program składający się z trzech plików

Utwórzmy przykładowy program obliczający pole prostokąta.

Struktura katalogu:

```text
przyklad/
├── obliczenia.h
├── obliczenia.cpp
└── main.cpp
```

### Plik `obliczenia.h`

Tutaj umieszczamy deklarację funkcji:

```cpp
#ifndef OBLICZENIA_H
#define OBLICZENIA_H

double pole_prostokata(double a, double b);

#endif
```

### Plik `obliczenia.cpp`

Tutaj umieszczamy definicję funkcji:

```cpp
#include "obliczenia.h"

double pole_prostokata(double a, double b) {
    return a * b;
}
```

W pliku źródłowym dołączamy własny nagłówek. Dzięki temu kompilator widzi deklarację i może wykryć niektóre niezgodności pomiędzy deklaracją a definicją.

### Plik `main.cpp`

Tutaj umieszczamy program główny:

```cpp
#include <iostream>
#include "obliczenia.h"

using namespace std;

int main() {
    double wynik = pole_prostokata(3.0, 4.0);

    cout << "Pole: " << wynik << endl;

    return 0;
}
```

Wyjście:

```text
Pole: 12
```

Zwróć uwagę, że w `main.cpp` nie ma definicji funkcji `pole_prostokata()`. Do jej wywołania wystarczy znajomość deklaracji z nagłówka.

---

## 6. Kompilacja i linkowanie

Przy programie wieloplikowym musimy przekazać kompilatorowi wszystkie potrzebne pliki źródłowe.

Jeżeli znajdujemy się w katalogu `przyklad`, możemy wykonać:

```bash
mkdir -p build
g++ main.cpp obliczenia.cpp -o build/przyklad.out
```

Uruchomienie:

```bash
./build/przyklad.out
```

Pliku `.h` nie podajemy osobno do kompilacji. Jest on dołączany przez dyrektywę `#include`.

### Co dzieje się podczas budowania programu?

W uproszczeniu:

```text
main.cpp                          obliczenia.cpp
    |                                  |
    | preprocesor, kompilacja          | preprocesor, kompilacja
    v                                  v
main.o                            obliczenia.o
    |                                  |
    +---------------+------------------+
                    |
                linkowanie
                    |
                    v
               przyklad.out
```

Każdy plik źródłowy jest przetwarzany oddzielnie, a następnie linker (konsolidator) łączy skompilowane fragmenty programu.

Możemy wykonać te kroki również osobno:

```bash
mkdir -p build
g++ -c main.cpp -o build/main.o
g++ -c obliczenia.cpp -o build/obliczenia.o
g++ build/main.o build/obliczenia.o -o build/przyklad.out
./build/przyklad.out
```

Opcja `-c` oznacza kompilację bez końcowego linkowania. Pliki `.o` nazywamy plikami obiektowymi.

Opcja `-o` określa nazwę pliku wynikowego.

---

## 7. Uruchamianie programów wieloplikowych w GitHub Codespaces

**Uwaga:** dotychczas do uruchamiania programów używaliśmy przycisku Run Code ▶. Nasza dotychczasowa konfiguracja kompiluje pojedynczy aktywny plik. W przypadku programu składającego się z kilku plików źródłowych taka konfiguracja nie wystarczy.

Na tych zajęciach najprościej będzie kompilować programy wieloplikowe ręcznie w terminalu.

Przykładowa organizacja plików zadania 12a:

```text
lab12/
├── README.md
└── zad12a/
    ├── 12a.cpp
    ├── funkcje.h
    └── funkcje.cpp
```

Jeżeli znajdujemy się w katalogu głównym repozytorium i przyjęliśmy powyższą organizację:

```bash
mkdir -p build
g++ lab12/zad12a/12a.cpp lab12/zad12a/funkcje.cpp -o build/12a.out
./build/12a.out
```

Jeśli pliki znajdują się bezpośrednio w katalogu `lab12`, należy odpowiednio zmienić ścieżki.

Po każdej zmianie kodu ponownie kompilujemy program.

Nie kompiluj wszystkich plików z całego repozytorium jedną komendą, ponieważ różne zadania zawierają własne funkcje `main()`. W poleceniu `g++` podawaj tylko pliki należące do danego programu.

---

## 8. Najczęstsze błędy

### `undefined reference to ...`

Deklaracja została odnaleziona, ale linker nie znalazł odpowiedniej definicji funkcji.

Przyczyny:

- pominięcie pliku źródłowego w poleceniu kompilacji,
- brak definicji funkcji,
- niezgodne typy parametrów lub inna nazwa funkcji.

### `multiple definition of ...`

Linker znalazł więcej niż jedną definicję tej samej zwykłej funkcji.

Często zdarza się to, gdy do nagłówka wpiszemy pełną definicję funkcji, a nagłówek dołączymy do kilku plików źródłowych.

**Nie dołączamy plików źródłowych przez `#include "obliczenia.cpp"`.** Dołączamy nagłówek, a pliki źródłowe kompilujemy razem.

### `No such file or directory`

Kompilator nie może znaleźć pliku. Sprawdź jego nazwę, ścieżkę, rozszerzenie oraz katalog, w którym aktualnie znajduje się terminal.

---

## 9. Przypomnienie: tablice dynamiczne przekazywane do funkcji

Podział programu na pliki nie zmienia zasad przekazywania argumentów.

Przykładowa deklaracja funkcji w nagłówku:

```cpp
void zwieksz_elementy(int* tab, int n);
```

Jej definicja w pliku źródłowym:

```cpp
void zwieksz_elementy(int* tab, int n) {
    for (int i = 0; i < n; i++) {
        tab[i] += 10;
    }
}
```

Parametr `int* tab` informuje funkcję, gdzie znajduje się pierwszy element tablicy, ale nie przekazuje informacji o jej długości. Dlatego nadal potrzebujemy parametru `n`.

Funkcja modyfikuje elementy oryginalnej tablicy.

Jeżeli funkcja nie powinna modyfikować danych, można zastosować parametr:

```cpp
const int* tab
```

Nie wolno wtedy zmieniać elementów przez ten wskaźnik.

**Ważne:** podczas przenoszenia istniejących funkcji do osobnych plików zachowujemy sygnatury wymagane w treści zadania oraz dotychczasowe zasady alokacji i zwalniania pamięci (`new[]` i `delete[]`).

---

## 10. Typ wyliczeniowy `enum class` w pliku nagłówkowym

Na wcześniejszych zajęciach poznaliśmy typy wyliczeniowe pozwalające ograniczyć możliwe wartości do określonego zbioru.

Jeśli z tego samego typu korzysta zarówno program główny, jak i funkcje z innego pliku, jego definicję umieszczamy w nagłówku.

Przykład: wybór jednostki długości.

### Plik `jednostki.h`

```cpp
#ifndef JEDNOSTKI_H
#define JEDNOSTKI_H

enum class Jednostka {
    METR,
    CENTYMETR,
    MILIMETR
};

double na_metry(double wartosc, Jednostka j);

#endif
```

### Plik `jednostki.cpp`

```cpp
#include "jednostki.h"

double na_metry(double wartosc, Jednostka j) {
    switch (j) {
        case Jednostka::METR:
            return wartosc;

        case Jednostka::CENTYMETR:
            return wartosc / 100.0;

        case Jednostka::MILIMETR:
            return wartosc / 1000.0;
    }

    return 0.0;
}
```

### Wywołanie funkcji w programie głównym

Po dołączeniu `jednostki.h` możemy napisać:

```cpp
double wynik = na_metry(250.0, Jednostka::CENTYMETR);
```

Wynik: `2.5`.

W przypadku `enum class` używamy operatora zakresu `::`, aby wskazać wartość należącą do określonego typu.

Definicję typu umieszczamy **przed deklaracjami funkcji, które z niego korzystają**.

W zadaniu 12a analogicznie należy udostępnić typ `Warunek` w pliku nagłówkowym, aby był znany zarówno funkcjom, jak i programowi głównemu.

---

## 11. Przypomnienie: losowanie liczb

Funkcje `srand()` i `rand()` są dostępne po dołączeniu:

```cpp
#include <cstdlib>
```

Ustawienie ziarna generatora:

```cpp
std::srand(5);
```

Przykład losowania liczby z zakresu od 0 do 9:

```cpp
int liczba = std::rand() % 10;
```

Ziarno ustawiamy raz, przed rozpoczęciem losowania. Ponowne ustawianie tego samego ziarna przed każdym losowaniem powoduje ponowne rozpoczęcie tej samej sekwencji.

Dla tego samego ziarna i tej samej implementacji generatora otrzymujemy tę samą sekwencję liczb pseudolosowych. W różnych środowiskach sekwencje mogą się różnić.

Przeniesienie funkcji do innego pliku nie powinno zmieniać kolejności losowań ani otrzymanych wyników.

---

## 12. Przypomnienie: struktury

Struktura pozwala przechowywać w jednej zmiennej kilka powiązanych informacji, również różnych typów.

```cpp
struct Wymiary {
    double szerokosc;
    double wysokosc;
    double glebokosc;
};
```

Po zdefiniowaniu struktury możemy utworzyć zmienną nowego typu:

```cpp
Wymiary w = {20.0, 30.0, 40.0};
```

Dostęp do pól uzyskujemy za pomocą operatora kropki:

```cpp
w.szerokosc = 25.0;
```

Pamiętaj o średniku po klamrze zamykającej definicję struktury.

---

## 13. Struktura w strukturze

Pole struktury nie musi być typem podstawowym, takim jak `int`, `float` lub `char`. Może być również inną, wcześniej zdefiniowaną strukturą.

Przykład:

```cpp
#include <string>

struct Wymiary {
    double szerokosc;
    double wysokosc;
    double glebokosc;
};

struct Paczka {
    std::string kod;
    Wymiary rozmiar;
    double masa;
};
```

Struktura `Paczka` zawiera pole `rozmiar` typu `Wymiary`.

Możemy przedstawić to następująco:

```text
Paczka
├── kod
├── rozmiar (Wymiary)
│   ├── szerokosc
│   ├── wysokosc
│   └── glebokosc
└── masa
```

Utworzenie i inicjalizacja zmiennej:

```cpp
Paczka p = {"A12", {20.0, 30.0, 40.0}, 2.5};
```

Dostęp do pól:

```cpp
p.kod = "B25";
p.masa = 3.0;

p.rozmiar.szerokosc = 25.0;
p.rozmiar.wysokosc = 35.0;
p.rozmiar.glebokosc = 45.0;
```

Zapis:

```cpp
p.rozmiar.szerokosc
```

oznacza: odwołaj się do pola `rozmiar` paczki `p`, a następnie do pola `szerokosc` przechowywanego w tej strukturze.

Jedna struktura może mieć kilka pól tego samego typu strukturalnego. Na przykład:

```cpp
struct Prostokat {
    int x;
    int y;
    int szerokosc;
    int wysokosc;
};

struct Ekran {
    Prostokat obszar_menu;
    Prostokat obszar_tresci;
};
```

Każde z tych pól przechowuje własny, niezależny zestaw danych.

**W zadaniu z danymi osobowymi należy wykorzystać tę samą zasadę:** data powinna być osobnym typem strukturalnym, a nie pojedynczym napisem ani zbiorem niezależnych pól umieszczonych bezpośrednio w strukturze osoby.

---

## 14. Struktury i funkcje w osobnych plikach

Tak samo jak typy wyliczeniowe, definicje struktur możemy umieszczać w nagłówkach. Muszą one znajdować się przed deklaracjami funkcji, które ich używają na potrzeby naszego przykładu.

Poniższy przykład pokazuje podział programu, który przechowuje wymiary paczki i oblicza jej objętość.

### Plik `paczka.h`

```cpp
#ifndef PACZKA_H
#define PACZKA_H

#include <string>

struct Wymiary {
    double szerokosc;
    double wysokosc;
    double glebokosc;
};

struct Paczka {
    std::string kod;
    Wymiary rozmiar;
    double masa;
};

void zmien_mase(Paczka& p, double nowa_masa);
double objetosc(const Paczka& p);

#endif
```

### Plik `paczka.cpp`

```cpp
#include "paczka.h"

void zmien_mase(Paczka& p, double nowa_masa) {
    p.masa = nowa_masa;
}

double objetosc(const Paczka& p) {
    return p.rozmiar.szerokosc *
           p.rozmiar.wysokosc *
           p.rozmiar.glebokosc;
}
```

### Plik `main.cpp`

```cpp
#include <iostream>
#include "paczka.h"

using namespace std;

int main() {
    Paczka p = {"A12", {2.0, 3.0, 4.0}, 1.5};

    zmien_mase(p, 2.0);

    cout << "Masa: " << p.masa << endl;
    cout << "Objetosc: " << objetosc(p) << endl;

    return 0;
}
```

Kompilacja z katalogu, w którym znajdują się te trzy pliki:

```bash
mkdir -p build
g++ main.cpp paczka.cpp -o build/paczka.out
./build/paczka.out
```

Wyjście:

```text
Masa: 2
Objetosc: 24
```

W pliku nagłówkowym korzystamy z zapisu `std::string`, zamiast umieszczać w nim `using namespace std;`. Dyrektywa `using namespace std;` w nagłówku oddziaływałaby również na pliki, które go dołączają, i mogłaby powodować konflikty nazw.

Każdy plik powinien sam dołączać nagłówki, których potrzebuje.

---

## 15. Przekazywanie struktur do funkcji

### Przez wartość

```cpp
void funkcja(Paczka p);
```

Funkcja otrzymuje kopię struktury. Zmiana jej zwykłych pól nie zmienia oryginału.

### Przez referencję

```cpp
void funkcja(Paczka& p);
```

Funkcja pracuje na oryginalnej strukturze i może zmieniać jej pola.

Jest to wygodne np. podczas wczytywania danych lub ich aktualizacji.

### Przez stałą referencję

```cpp
void funkcja(const Paczka& p);
```

Funkcja nie tworzy kopii struktury i nie może modyfikować jej pól przez tę referencję.

Jest to wygodne podczas wypisywania lub obliczania wartości na podstawie zapisanych danych.

### Przez wskaźnik

```cpp
void funkcja(Paczka* p);
```

Wówczas do pól odwołujemy się operatorem `->`:

```cpp
p->masa = 4.0;
p->rozmiar.szerokosc = 15.0;
```

Dla przykładu:

```cpp
Paczka p{};
Paczka* wsk = &p;

wsk->rozmiar.wysokosc = 30.0;
```

Wskaźnik musi wskazywać na istniejący obiekt, zanim odwołamy się do jego pól.

---

## 16. Wczytywanie danych rozdzielonych znakami

Operator `>>` pozwala wczytywać dane różnych typów w jednym wyrażeniu.

Przykładowo chcemy wczytać godzinę w formacie `HH:MM`:

```cpp
int godzina = 0;
int minuta = 0;
char separator;

cin >> godzina >> separator >> minuta;
```

Dla wejścia:

```text
9:05
```

otrzymamy:

```text
godzina = 9
separator = ':'
minuta = 5
```

Wczytując liczbę całkowitą, strumień zatrzymuje się przed znakiem, który nie należy do tej liczby. Następnie możemy wczytać ten znak do zmiennej typu `char`.

Możemy również sprawdzić, czy format był poprawny:

```cpp
if (cin >> godzina >> separator >> minuta) {
    if (separator == ':' && godzina >= 0 && godzina <= 23 &&
        minuta >= 0 && minuta <= 59) {
        cout << "Poprawny czas" << endl;
    }
}
```

Analogicznie można wczytywać wartości liczbowe rozdzielone kropkami, ukośnikami lub myślnikami. Pamiętaj, że wczytanie separatora nie sprawdza jeszcze, czy jest on oczekiwanym znakiem.

---

## 17. Formatowanie liczb: `setw()` i `setfill()`

Funkcje te są dostępne w nagłówku:

```cpp
#include <iomanip>
```

`setw(n)` ustawia minimalną szerokość pola dla następnej wypisywanej wartości.

```cpp
cout << setw(4) << 7 << endl;
```

Liczba zostanie poprzedzona trzema spacjami.

`setfill()` pozwala zmienić znak wypełnienia.

```cpp
cout << setfill('0') << setw(4) << 7 << endl;
```

Wynik:

```text
0007
```

Przykład: wypisanie godziny i minuty w formacie dwucyfrowym:

```cpp
int godzina = 9;
int minuta = 5;

cout << setfill('0')
     << setw(2) << godzina << ":"
     << setw(2) << minuta
     << setfill(' ') << endl;
```

Wynik:

```text
09:05
```

**Uwaga:**

- `setw()` trzeba zastosować osobno przed każdą wartością wymagającą określonej szerokości.
- `setfill()` pozostaje aktywne do momentu zmiany znaku wypełnienia.
- `setw()` nie skraca liczby, jeśli ta ma więcej cyfr niż zadana szerokość.
- Początkowe zera nie są częścią wartości liczbowej. Dodajemy je dopiero podczas wypisywania.

To szczególnie przydatne, kiedy dzień lub miesiąc zapisany jako liczba całkowita ma zostać wyświetlony w postaci dwucyfrowej.

---

## 18. Na co zwrócić uwagę podczas wykonywania zadań?

### Zadanie 12a

- Przenieś istniejące deklaracje funkcji oraz typ wyliczeniowy do nagłówka.
- Implementacje funkcji pozostaw w osobnym pliku źródłowym.
- Zachowaj dotychczasowe sygnatury funkcji, sposób losowania i format wyjścia.
- W pliku programu głównego pozostaw funkcję `main()`.
- Dołącz odpowiednie nagłówki w każdym pliku.
- Kompiluj wszystkie pliki źródłowe należące do tego programu.

### Zadanie 12b

- Zapoznaj się z dostarczonymi plikami i istniejącymi deklaracjami funkcji.
- Zdefiniuj typ reprezentujący datę przed strukturą, która przechowuje daty.
- Wykorzystaj dwa niezależne pola typu strukturalnego do przechowywania dwóch dat.
- Dobierz sposób przekazywania struktury do funkcji zgodnie z dostarczonymi sygnaturami.
- Zwróć uwagę na separatory przy wczytywaniu dat oraz początkowe zera przy ich wypisywaniu.
- Zachowaj dokładny format wyjścia wymagany przez tester na UPEL-u.

---

## 19. Podsumowanie

Po tych zajęciach powinniśmy umieć:

- rozróżniać deklaracje i definicje funkcji,
- tworzyć własne pliki nagłówkowe i źródłowe,
- stosować zabezpieczenia plików nagłówkowych,
- kompilować i linkować program składający się z kilku plików,
- umieszczać struktury i typy `enum class` w nagłówkach,
- tworzyć struktury zawierające inne struktury,
- przekazywać struktury do funkcji przez referencję i wskaźnik,
- wczytywać dane rozdzielone znakami,
- formatować wyjście za pomocą `setw()` i `setfill()`.

Zadania do samodzielnego wykonania i oddania znajdują się na platformie **UPEL**.