# Laboratorium 11 : struktury, referencje i wskaźniki do struktur

## Cel laboratorium

Na tym laboratorium poznamy sposób grupowania danych różnych typów w jednej zmiennej oraz zarządzania obiektami tworzonymi dynamicznie w pamięci. Wykorzystamy poznane wcześniej funkcje, tablice, wskaźniki, pętle i instrukcje warunkowe.

Zakres materiału:

- definiowanie własnych typów danych za pomocą `struct`,
- pola struktury i operator `.`,
- przekazywanie struktur do funkcji przez wartość, referencję i wskaźnik,
- zastosowanie `const` w parametrach funkcji,
- wskaźniki do struktur i operator `->`,
- tablice struktur i tablice wskaźników do struktur,
- dynamiczna alokacja pojedynczych obiektów za pomocą `new` i `delete`,
- wskaźnik pusty `nullptr`,
- wyszukiwanie wolnego miejsca w tablicy,
- obliczanie odległości euklidesowej w przestrzeni trójwymiarowej,
- analizowanie wszystkich różnych par elementów tablicy,
- przetwarzanie dat zapisanych jako tekst,
- tworzenie menu programu za pomocą `switch`.

Przykłady przedstawione w materiale mają pomóc w samodzielnym wykonaniu zadań. Nie są gotowymi rozwiązaniami zadań laboratoryjnych.

---

## 1. Struktury – `struct`

### 1.1. Po co tworzymy struktury?

Dotychczas przechowywaliśmy pojedyncze wartości w zmiennych, a wiele wartości tego samego typu w tablicach. Czasami jednak chcemy przechowywać razem informacje różnych typów, które opisują jeden obiekt.

Przykładowo czujnik może mieć identyfikator, nazwę oraz wartość pomiaru:

```cpp
int id;
string nazwa;
double pomiar;
```

Jeżeli mamy wiele czujników, wygodniej połączyć te informacje w jeden własny typ danych:

```cpp
struct Czujnik {
    int id;
    string nazwa;
    double pomiar;
};
```

Do korzystania z `string` potrzebujemy nagłówka `<string>`. W przykładach zakładamy `using namespace std;`.

Każda zmienna typu `Czujnik` będzie zawierała trzy pola:

```text
Czujnik
+-------------------+
| id       : int    |
| nazwa    : string |
| pomiar   : double |
+-------------------+
```

Struktura może zawierać pola różnych typów. Definicję struktury kończymy średnikiem `;`.

### 1.2. Definicja typu a utworzenie zmiennej

Sama definicja `struct Czujnik` opisuje nowy typ danych. Nie tworzy jeszcze konkretnego czujnika.

Zmienną tworzymy tak samo jak zmienne innych typów:

```cpp
Czujnik c1;
Czujnik c2;
```

Są to dwa niezależne obiekty tego samego typu.

### 1.3. Dostęp do pól – operator kropki

Do pola struktury odwołujemy się za pomocą operatora `.`:

```cpp
c1.id = 10;
c1.nazwa = "Temperatura";
c1.pomiar = 21.5;

cout << c1.nazwa << ": " << c1.pomiar << endl;
```

Wynik:

```text
Temperatura: 21.5
```

Pola typu `int` i `double` w lokalnej strukturze utworzonej bez inicjalizacji nie muszą mieć początkowej wartości zero. Należy je ustawić przed odczytem.

Można również zainicjalizować wszystkie pola podczas tworzenia zmiennej:

```cpp
Czujnik c2 = {20, "Wilgotnosc", 45.2};
```

Wartości w nawiasach klamrowych odpowiadają kolejności deklaracji pól w strukturze.

---

## 2. Struktury jako parametry funkcji

Strukturę możemy przekazać do funkcji na kilka sposobów. Wybór sposobu wpływa na to, czy funkcja otrzyma kopię obiektu, czy będzie pracowała na oryginale.

### 2.1. Przekazywanie przez wartość

```cpp
void zmien(Czujnik c) {
    c.pomiar = 100.0;
}
```

Wywołanie:

```cpp
Czujnik c = {1, "Temperatura", 21.5};
zmien(c);
cout << c.pomiar << endl;
```

Wynik:

```text
21.5
```

Funkcja otrzymała kopię struktury. Zmiana pola kopii nie wpływa na oryginalny obiekt.

```text
main                         funkcja zmien
c                            c (kopia)
+----------------+           +----------------+
| pomiar: 21.5   |  kopia -> | pomiar: 100.0  |
+----------------+           +----------------+
```

### 2.2. Przekazywanie przez referencję – `&`

Referencja jest inną nazwą istniejącego obiektu. Nie tworzymy kopii struktury.

```cpp
void zmien(Czujnik& c) {
    c.pomiar = 100.0;
}
```

Wywołanie pozostaje takie samo:

```cpp
zmien(c);
```

Tym razem wartość pola oryginalnej struktury zmieni się na `100.0`.

```text
main: c --------+
                 +----> ten sam obiekt Czujnik
funkcja: c ------+
```

Znak `&` w deklaracji parametru oznacza referencję. Nie jest tutaj operatorem pobierania adresu, takim jak w wyrażeniu `&c`.

Wewnątrz funkcji nadal używamy operatora `.`:

```cpp
c.pomiar = 100.0;
```

Referencja przydaje się szczególnie wtedy, gdy funkcja ma wczytać lub zmienić dane istniejącej struktury.

### 2.3. Referencja do obiektu stałego – `const T&`

Jeżeli funkcja ma wyłącznie odczytywać dane, możemy użyć:

```cpp
void pokaz(const Czujnik& c) {
    cout << c.id << " " << c.nazwa << " " << c.pomiar << endl;
}
```

Dzięki `const` funkcja nie może zmieniać pól struktury przez tę referencję. Jednocześnie nie musi tworzyć kopii całego obiektu.

Poniższa instrukcja byłaby błędem kompilacji wewnątrz takiej funkcji:

```cpp
c.pomiar = 0.0;
```

### 2.4. Przekazywanie przez wskaźnik

Możemy również przekazać adres struktury:

```cpp
void wyzeruj(Czujnik* c) {
    c->pomiar = 0.0;
}
```

Wywołanie:

```cpp
Czujnik c = {1, "Temperatura", 21.5};
wyzeruj(&c);
```

Tutaj `&c` oznacza adres zmiennej `c`.

Wskaźnik jest przekazywany przez wartość, ale nadal wskazuje na oryginalny obiekt, więc można zmieniać jego pola.

### 2.5. Porównanie sposobów przekazywania

| Parametr funkcji | Wywołanie dla zmiennej `c` | Kopia struktury? | Można zmienić oryginał przez parametr? |
|---|---|---|---|
| `Czujnik c` | `funkcja(c)` | Tak | Nie |
| `Czujnik& c` | `funkcja(c)` | Nie | Tak |
| `const Czujnik& c` | `funkcja(c)` | Nie | Nie |
| `Czujnik* c` | `funkcja(&c)` | Nie | Tak |
| `const Czujnik* c` | `funkcja(&c)` | Nie | Nie |

---

## 3. Wskaźniki do struktur i operator `->`

### 3.1. Adres struktury

```cpp
Czujnik c = {1, "Temperatura", 21.5};
Czujnik* p = &c;
```

```text
p (wskaźnik) ------> c (obiekt)
                    +---------------------+
                    | id: 1               |
                    | nazwa: Temperatura  |
                    | pomiar: 21.5        |
                    +---------------------+
```

`p` przechowuje adres, natomiast `*p` oznacza obiekt znajdujący się pod tym adresem.

Do pola obiektu przez wskaźnik można odwołać się na dwa równoważne sposoby:

```cpp
cout << (*p).pomiar << endl;
cout << p->pomiar << endl;
```

Operator `->` jest wygodniejszym zapisem dereferencji wskaźnika i dostępu do pola struktury.

```cpp
p->pomiar = 30.0;
```

zmienia pole `pomiar` oryginalnego obiektu `c`.

### 3.2. Kiedy używamy kropki, a kiedy strzałki?

| Zmienna | Typ | Dostęp do pola |
|---|---|---|
| `c` | `Czujnik` | `c.pomiar` |
| `r` | `Czujnik&` | `r.pomiar` |
| `p` | `Czujnik*` | `p->pomiar` |
| `*p` | obiekt typu `Czujnik` | `(*p).pomiar` |

Nawiasy w `(*p).pomiar` są konieczne, ponieważ operator `.` ma wyższy priorytet niż operator dereferencji `*`.

### 3.3. Wskaźnik do obiektu stałego

```cpp
void pokazPomiar(const Czujnik* p) {
    cout << p->pomiar << endl;
}
```

`const Czujnik*` oznacza, że nie możemy zmieniać obiektu przez wskaźnik `p`. Sam wskaźnik może jednak zostać przestawiony na inny obiekt.

Przed odczytem pola trzeba mieć pewność, że wskaźnik wskazuje na istniejący obiekt.

---

## 4. Tablice struktur

### 4.1. Tablica o ustalonym rozmiarze

```cpp
Czujnik tab[3];
```

Tablica zawiera trzy obiekty typu `Czujnik`, a nie trzy wskaźniki.

```cpp
tab[0].id = 1;
tab[0].nazwa = "Temperatura";
tab[0].pomiar = 21.5;
```

### 4.2. Tablica dynamiczna struktur

Gdy liczba obiektów jest znana dopiero podczas działania programu:

```cpp
int n;
cin >> n;

Czujnik* tab = new Czujnik[n];
```

Po sprawdzeniu, że `n` jest poprawną liczbą, można wczytywać i analizować obiekty w pętli.

```cpp
for (int i = 0; i < n; i++) {
    cin >> tab[i].id >> tab[i].nazwa >> tab[i].pomiar;
}
```

Równoważne odwołania do pola:

```cpp
tab[i].pomiar
(tab + i)->pomiar
```

Po zakończeniu pracy:

```cpp
delete[] tab;
```

### 4.3. Przekazywanie elementu tablicy do funkcji

Jeżeli funkcja otrzymuje referencję:

```cpp
void pokaz(const Czujnik& c);
```

wywołujemy ją dla elementu tablicy:

```cpp
pokaz(tab[i]);
```

Jeżeli funkcja otrzymuje wskaźnik:

```cpp
void pokazPomiar(const Czujnik* p);
```

przekazujemy adres elementu:

```cpp
pokazPomiar(&tab[i]);
```

Można też zapisać:

```cpp
pokazPomiar(tab + i);
```

---

## 5. Odległość euklidesowa

### 5.1. Odległość na osi i płaszczyźnie

Na jednej osi odległość dwóch współrzędnych to wartość bezwzględna ich różnicy.

Na płaszczyźnie, dla dwóch punktów A = (x₁, y₁) i B = (x₂, y₂), odległość wynika z twierdzenia Pitagorasa:

```math
d = \sqrt{(x_2-x_1)^2+(y_2-y_1)^2}
```

Przykład: A = (1, 2), B = (4, 6).

```text
Różnica współrzędnych x: 4 - 1 = 3
Różnica współrzędnych y: 6 - 2 = 4
Odległość: sqrt(3² + 4²) = 5
```

```text
y
6 |          B
  |          |\
  |          | \
  |        4 |  \ 5
2 |    A-----+   
  |       3
  +---------------- x
       1     4
```

### 5.2. Odległość w przestrzeni trójwymiarowej

Dla punktów A = (x₁, y₁, z₁) i B = (x₂, y₂, z₂) uwzględniamy także różnicę współrzędnych na osi OZ:

```math
d(A,B) = \sqrt{(x_2-x_1)^2+(y_2-y_1)^2+(z_2-z_1)^2}
```

Przykład niezależny od danych zadania:

```text
A = (2, 1, -1)
B = (4, 4, 5)

Δx = 4 - 2 = 2
Δy = 4 - 1 = 3
Δz = 5 - (-1) = 6

d = sqrt(2² + 3² + 6²)
  = sqrt(4 + 9 + 36)
  = sqrt(49)
  = 7
```

Odległość jest nieujemna, nie zależy od kolejności punktów i wynosi zero dla punktów o jednakowych współrzędnych.

### 5.3. Pierwiastek i potęgowanie w C++

Do obliczania pierwiastka potrzebujemy:

```cpp
#include <cmath>
```

Przykład:

```cpp
double wynik = sqrt(49.0);
```

Kwadrat liczby najprościej obliczyć przez mnożenie:

```cpp
double kwadrat = a * a;
```

**Uwaga:** operator `^` w C++ oznacza bitowy XOR, a nie potęgowanie.

Przy dużych współrzędnych całkowitych warto wykonywać odejmowanie i mnożenie na typie `double`, aby uniknąć przepełnienia typu `int`. Przykład bezpiecznego obliczania różnicy dwóch liczb całkowitych:

```cpp
double roznica = static_cast<double>(a) - b;
```

### 5.4. Parametry funkcji z zadania

W zadaniu występują trzy różne sposoby przekazywania struktury:

```cpp
void wczytaj(Punkt& p);
void wypisz(const Punkt& p);
float odleglosc(const Punkt* p1, const Punkt* p2);
```

- `wczytaj` otrzymuje referencję, ponieważ ma zmienić dane obiektu.
- `wypisz` otrzymuje stałą referencję, ponieważ ma jedynie odczytać dane.
- `odleglosc` otrzymuje dwa wskaźniki do obiektów, których nie powinna modyfikować.

Zastanów się, jakiego operatora dostępu do pól należy użyć w każdej z tych funkcji.

---

## 6. Analiza wszystkich różnych par elementów

Jeżeli mamy cztery elementy A, B, C i D, chcemy rozpatrzyć każdą parę tylko raz. Nie porównujemy elementu z samym sobą.

| Pierwszy / drugi | A | B | C | D |
|---|---|---|---|---|
| A | – | A–B | A–C | A–D |
| B | – | – | B–C | B–D |
| C | – | – | – | C–D |
| D | – | – | – | – |

Dla pierwszego elementu istnieje N − 1 par, dla drugiego N − 2 itd.

```math
(N-1)+(N-2)+\ldots+1=\frac{N(N-1)}{2}
```

| Liczba elementów N | Liczba różnych par |
|---:|---:|
| 1 | 0 |
| 2 | 1 |
| 3 | 3 |
| 4 | 6 |
| 5 | 10 |

### Przykład: pary indeksów

Poniższy przykład pokazuje sposób przechodzenia po parach indeksów, niezależnie od typu elementów tablicy:

```cpp
int n = 4;

for (int i = 0; i < n; i++) {
    for (int j = i + 1; j < n; j++) {
        cout << i << " " << j << endl;
    }
}
```

Wynik:

```text
0 1
0 2
0 3
1 2
1 3
2 3
```

Zwróć uwagę, że `j` rozpoczyna się od `i + 1`, a nie od `0`. Dzięki temu nie pojawiają się pary `(i, i)` ani powtórzenia w odwrotnej kolejności.

---

## 7. Formatowanie liczb zmiennoprzecinkowych

Do formatowania wyjścia służy nagłówek:

```cpp
#include <iomanip>
```

Przykład:

```cpp
double x = 1.234567;
cout << fixed << setprecision(3) << x << endl;
```

Wynik:

```text
1.235
```

`fixed` wraz z `setprecision(3)` oznacza trzy miejsca po przecinku. Formatowanie zaokrągla wartość przy wypisywaniu, ale nie zmienia wartości przechowywanej w zmiennej.

Bez `fixed` funkcja `setprecision` określa zwykle liczbę cyfr znaczących, a nie liczbę miejsc po przecinku.

W zadaniu z punktami odległości należy wyświetlać z dokładnością do trzech miejsc po przecinku.

---

## 8. Dynamiczna alokacja pojedynczej struktury

Do tej pory korzystaliśmy głównie z dynamicznych tablic. Można także utworzyć jeden obiekt dynamicznie:

```cpp
Czujnik* p = new Czujnik;

p->id = 5;
p->nazwa = "Cisnienie";
p->pomiar = 1013.2;
```

`new Czujnik` tworzy obiekt i zwraca jego adres.

Po zakończeniu korzystania z obiektu:

```cpp
delete p;
p = nullptr;
```

### Różnica pomiędzy `delete` i `delete[]`

| Alokacja | Zwalnianie |
|---|---|
| `new Czujnik` | `delete p;` |
| `new Czujnik[n]` | `delete[] p;` |
| `new int` | `delete p;` |
| `new int[n]` | `delete[] p;` |

Nie wolno mieszać tych dwóch sposobów zwalniania pamięci.

Nie wolno też wykonywać `delete` na adresie zwykłej lokalnej zmiennej, która nie została utworzona przez `new`.

---

## 9. Wskaźnik pusty – `nullptr`

Wskaźnik może nie wskazywać na żaden obiekt:

```cpp
Czujnik* p = nullptr;
```

Możemy sprawdzić, czy wskaźnik jest pusty:

```cpp
if (p == nullptr) {
    cout << "Brak obiektu" << endl;
}
```

Jeżeli chcemy odczytać dane, należy najpierw upewnić się, że obiekt istnieje:

```cpp
if (p != nullptr) {
    cout << p->pomiar << endl;
}
```

Nie wolno wykonywać `p->pomiar` ani `*p`, kiedy `p == nullptr`.

Po `delete p` zmienna `p` nie staje się automatycznie wskaźnikiem pustym. Nadal może przechowywać stary, już nieprawidłowy adres. Dlatego warto przypisać jej `nullptr`.

---

## 10. Tablica wskaźników do struktur

### 10.1. Tablica struktur a tablica wskaźników

Są to dwie różne konstrukcje:

```cpp
Czujnik tab1[4];
Czujnik* tab2[4] = {};
```

Pierwsza zawiera cztery obiekty. Druga zawiera cztery wskaźniki, początkowo puste.

```text
tab1 – tablica obiektów
+---------+---------+---------+---------+
| Czujnik | Czujnik | Czujnik | Czujnik |
+---------+---------+---------+---------+

tab2 – tablica wskaźników
+---------+---------+---------+---------+
| nullptr | nullptr | nullptr | nullptr |
+---------+---------+---------+---------+
```

Zapis `= {}` inicjalizuje wszystkie wskaźniki wartością `nullptr`.

### 10.2. Tworzenie obiektów w wybranych miejscach

Możemy utworzyć obiekty tylko w niektórych miejscach tablicy:

```cpp
tab2[0] = new Czujnik{1, "Temperatura", 21.5};
tab2[2] = new Czujnik{2, "Wilgotnosc", 45.2};
```

```text
indeks       0          1          2          3
         +--------+---------+--------+---------+
tab2     | adres  | nullptr | adres  | nullptr |
         +---|----+---------+---|----+---------+
             |                  |
             v                  v
          Czujnik 1          Czujnik 2
```

Tablica ma cztery miejsca, ale tylko dwa obiekty zostały utworzone dynamicznie.

### 10.3. Dostęp do danych

Dla tablicy wskaźników:

```cpp
if (tab2[0] != nullptr) {
    cout << tab2[0]->nazwa << endl;
}
```

Porównanie:

```cpp
tab1[0].nazwa    // element jest obiektem
tab2[0]->nazwa   // element jest wskaźnikiem
```

### 10.4. Przekazywanie tablicy wskaźników do funkcji

Jeżeli funkcja otrzymuje tablicę wskaźników, możemy użyć parametru:

```cpp
int policzZajete(Czujnik** tab, int n) {
    int ile = 0;

    for (int i = 0; i < n; i++) {
        if (tab[i] != nullptr) {
            ile++;
        }
    }

    return ile;
}
```

Wywołanie:

```cpp
cout << policzZajete(tab2, 4);
```

`Czujnik**` jest wskaźnikiem do wskaźnika typu `Czujnik*`. Nie oznacza automatycznie macierzy dwuwymiarowej. Tutaj służy do obsługi jednowymiarowej tablicy wskaźników.

---

## 11. Zarządzanie wolnymi i zajętymi miejscami

W tablicy wskaźników przyjmujemy:

- `nullptr` oznacza wolne miejsce,
- wskaźnik do istniejącego obiektu oznacza zajęte miejsce.

### 11.1. Wyszukiwanie pierwszego wolnego miejsca

Przykładowy stan tablicy:

```text
Indeks:      0       1       2       3
Stan:       zajęte  wolne   zajęte  wolne
```

Pierwsze wolne miejsce ma indeks 1. Aby je znaleźć, należy sprawdzać elementy od początku tablicy i zakończyć wyszukiwanie po napotkaniu `nullptr`.

Jeżeli wszystkie miejsca są zajęte, nie można dopisać kolejnego obiektu bez zwolnienia miejsca.

W zadaniu z bazą osób tablica ma zawsze 10 miejsc, o indeksach od 0 do 9.

### 11.2. Usuwanie obiektu

Przykład usunięcia czujnika spod indeksu 2, zakładając, że obiekt istnieje:

```cpp
delete tab2[2];
tab2[2] = nullptr;
```

```text
Przed usunięciem:
[obiekt 1] [wolne] [obiekt 2] [wolne]

Po usunięciu:
[obiekt 1] [wolne] [wolne]    [wolne]
```

Pozostałe obiekty nie zmieniają indeksów. Usunięcie obiektu nie wymaga przesuwania elementów tablicy.

Samo przypisanie `nullptr` do wskaźnika bez wcześniejszego `delete` spowodowałoby utratę adresu dynamicznie utworzonego obiektu (wyciek pamięci).

### 11.3. Sprawdzanie poprawności indeksu

Przed odwołaniem się do tablicy należy sprawdzić zakres indeksu:

```cpp
if (indeks < 0 || indeks >= n) {
    // indeks niepoprawny
}
```

Dopiero po upewnieniu się, że indeks jest poprawny, można sprawdzić, czy `tab[indeks]` jest pusty.

Kolejność sprawdzeń ma znaczenie:

```text
Czy indeks należy do zakresu?
    NIE -> komunikat o niepoprawnym indeksie
    TAK -> czy pod indeksem istnieje obiekt?
               NIE -> komunikat o braku obiektu
               TAK -> wykonanie operacji
```

### 11.4. Zwalnianie pamięci przed zakończeniem programu

Wszystkie dynamicznie utworzone obiekty należy zwolnić, również te, które nie zostały usunięte przez użytkownika podczas działania programu.

```cpp
for (int i = 0; i < 4; i++) {
    delete tab2[i];
    tab2[i] = nullptr;
}
```

`delete nullptr` jest bezpieczne i nie wykonuje żadnej operacji.

W tym przykładzie sama tablica `tab2` została zadeklarowana jako zwykła lokalna tablica o stałym rozmiarze. Nie wykonujemy więc `delete[] tab2`.

Jeżeli natomiast sama tablica wskaźników została utworzona przez `new Czujnik*[n]{}`, po usunięciu wszystkich obiektów należy dodatkowo wykonać `delete[] tab`.

---

## 12. Wczytywanie danych tekstowych i dat

### 12.1. Dane typu `string`

```cpp
string nazwa;
cin >> nazwa;
```

Operator `>>` wczytuje tekst do pierwszego białego znaku. Jest odpowiedni dla pojedynczych słów, np. imienia i nazwiska w formacie pokazanym w zadaniu.

Jeżeli chcemy wczytać całą linię zawierającą spacje:

```cpp
getline(cin, nazwa);
```

Po wcześniejszym użyciu `cin >>` można zastosować `getline(cin >> ws, nazwa)`, aby pominąć pozostawione białe znaki. Dla danych, w których początkowe spacje mają znaczenie, należy inaczej obsłużyć pozostały znak końca linii.

### 12.2. Data jako napis

Datę zapisaną w formacie `RRRR-MM-DD` można przechowywać w zmiennej typu `string`.

```cpp
string data = "2010-09-15";
```

W takim formacie pierwsze cztery znaki opisują rok:

```text
Indeks: 0 1 2 3 4 5 6 7 8 9
Znak:   2 0 1 0 - 0 9 - 1 5
```

Metoda `substr(pozycja, liczba_znakow)` pozwala pobrać fragment napisu:

```cpp
string rokTekst = data.substr(0, 4);
```

Wynik to napis `"2010"`.

### 12.3. Zamiana napisu na liczbę

Do zamiany napisu na liczbę całkowitą można użyć `stoi`:

```cpp
int rok = stoi(rokTekst);
```

`stoi` jest dostępne w nagłówku `<string>`. Zakładamy poprawny format danych wejściowych; w przeciwnym razie konwersja może zakończyć się wyjątkiem.

Alternatywnie możemy wykorzystać znane wcześniej działania na znakach:

```cpp
char znak = '7';
int cyfra = znak - '0';
```

Wynik to liczba całkowita 7. Przy odczytywaniu kilku cyfr należy uwzględnić ich pozycje dziesiętne.

### 12.4. Wiek liczony rocznikowo

W zadaniu przyjęto uproszczony sposób obliczania wieku, bez uwzględniania miesiąca i dnia urodzenia:

```text
wiek = rok odniesienia - rok urodzenia
```

Rok odniesienia w treści zadania to **2023**, niezależnie od aktualnej daty. Nie należy pobierać bieżącego roku z systemu.

Przykład:

```text
Data urodzenia: 2001-09-15
Rok odniesienia: 2023
Wiek: 22
```

**Uwaga dotycząca przykładów z zadania:** przykładowy wiek 96 lat dla rocznika 1926 oraz 99 lat dla rocznika 1923 odpowiada odejmowaniu od roku 2022, a nie 2023. Zgodnie z opisanym wymaganiem wyniki dla roku 2023 wynoszą odpowiednio 97 i 100 lat. W razie rozbieżności z automatycznym testerem należy ustalić właściwy rok odniesienia z prowadzącym.

---

## 13. Menu programu i instrukcja `switch`

Menu pozwala użytkownikowi wielokrotnie wybierać operacje bez ponownego uruchamiania programu.

Poniższy przykład dotyczy prostego licznika, a nie bazy osób:

```cpp
int wybor;
int licznik = 0;

do {
    cout << "1. Zwieksz" << endl;
    cout << "2. Pokaz" << endl;
    cout << "0. Zakoncz" << endl;
    cin >> wybor;

    switch (wybor) {
        case 1:
            licznik++;
            break;
        case 2:
            cout << licznik << endl;
            break;
        case 0:
            break;
        default:
            cout << "Nieprawidlowy wybor" << endl;
    }
} while (wybor != 0);
```

`break` wewnątrz `switch` kończy wykonywanie instrukcji `switch`, a nie całej pętli `do...while`.

Pętla kończy się dopiero po niespełnieniu warunku `wybor != 0`.

W zadaniu z bazą osób poszczególne opcje odpowiadają dodawaniu, usuwaniu, wypisywaniu i zakończeniu programu. Złożone operacje warto wydzielić do osobnych funkcji. Zwróć uwagę na wymagany przez zadanie format wyświetlania menu oraz komunikatów.

---

## 14. Jak podejść do zadania z punktami 3D?

Przed rozpoczęciem pisania programu odpowiedz na pytania:

1. Jakie pola powinna mieć struktura `Punkt`? Które pole jest typu `char`, a które są typu `int`?
2. Jak utworzyć tablicę struktur, jeżeli liczba punktów N jest znana dopiero po wczytaniu danych?
3. Dlaczego funkcja wczytująca dane otrzymuje referencję, a funkcja wypisująca stałą referencję?
4. Jak przekazać adres dwóch elementów tablicy do funkcji obliczającej odległość?
5. Jak obliczyć kwadraty różnic współrzędnych i pierwiastek ich sumy?
6. Jak uniknąć porównywania punktu z samym sobą i powtarzania par?
7. Jak wypisać odległość z trzema miejscami po przecinku?
8. Kiedy i w jaki sposób należy zwolnić dynamicznie utworzoną tablicę?

Proponowane testy własne: jeden punkt, dwa punkty o identycznych współrzędnych, współrzędne ujemne, cztery punkty. Sprawdź również, czy liczba wypisanych par jest zgodna ze wzorem.

---

## 15. Jak podejść do zadania z bazą osób?

Zaprojektuj najpierw strukturę przechowującą wszystkie wymagane dane. Następnie osobno przetestuj mechanizm zajmowania i zwalniania miejsc w tablicy wskaźników.

Pytania kontrolne:

1. Jak utworzyć tablicę dziesięciu wskaźników do struktur `Osoba` i ustawić je jako puste?
2. Jak znaleźć pierwsze wolne miejsce?
3. Kiedy należy użyć `new Osoba`, a kiedy `delete`?
4. Jak odróżnić niepoprawny indeks od poprawnego indeksu wskazującego wolne miejsce?
5. Jak wyświetlić wszystkie dziesięć pozycji, również te wolne?
6. Jak wyznaczyć wiek rocznikowy z daty urodzenia?
7. Co powinno się stać po usunięciu osoby i ponownym dodaniu innej osoby?
8. Jak zakończyć pętlę menu i zwolnić pamięć pozostałych obiektów?

Proponowane testy własne:

| Sytuacja | Oczekiwane zachowanie |
|---|---|
| Wypisanie pustej bazy | Wszystkie 10 miejsc jest wolnych |
| Dodanie dwóch osób | Zajęte indeksy 0 i 1 |
| Usunięcie osoby o indeksie 0 | Indeks 0 jest wolny, indeks 1 bez zmian |
| Dodanie kolejnej osoby | Zajmuje pierwsze wolne miejsce, czyli indeks 0 |
| Usunięcie spod indeksu −1 lub 10 | Komunikat o indeksie poza zakresem |
| Usunięcie spod wolnego indeksu | Komunikat o braku osoby |
| Próba dodania jedenastej osoby | Komunikat o braku wolnych miejsc |
| Wybór nieistniejącej opcji | Komunikat o nieprawidłowym wyborze |

W automatycznym testerze istotne jest dokładne brzmienie komunikatów podanych w treści zadania, łącznie z polskimi znakami oraz formatem daty.

---

## 16. Najczęstsze błędy

| Błąd | Na co zwrócić uwagę |
|---|---|
| Brak średnika po `struct` | Definicję kończymy `};` |
| Zmiana kopii zamiast oryginału | W funkcji modyfikującej użyj referencji lub wskaźnika |
| Użycie `p.pole` dla wskaźnika | Użyj `p->pole` |
| Użycie `c->pole` dla zwykłego obiektu | Użyj `c.pole` |
| Próba zmiany pola przez `const` | Parametr ma służyć wyłącznie do odczytu |
| Niezainicjalizowane wskaźniki | Ustaw początkowo `nullptr` |
| Dostęp do pola pustego wskaźnika | Najpierw sprawdź, czy obiekt istnieje |
| Wyjście poza zakres tablicy | Sprawdzaj indeks przed odwołaniem do elementu |
| Użycie `delete[]` dla pojedynczego obiektu | Dla pojedynczego `new` stosuj `delete` |
| Utrata adresu bez zwolnienia pamięci | Wykonaj `delete` przed przypisaniem `nullptr` |
| Powtarzanie par punktów | Rozpatruj tylko pary różnych indeksów z `i < j` |
| Użycie `^` zamiast potęgowania | Kwadrat oblicz przez mnożenie |
| Nieodpowiednie formatowanie odległości | Użyj `fixed` i `setprecision(3)` |
| Użycie aktualnego roku do obliczenia wieku | Stosuj rok odniesienia ustalony w zadaniu |

---

## Podsumowanie

Najważniejsze konstrukcje z laboratorium:

```cpp
struct Typ {
    int pole;
};

Typ obiekt;
Typ* wskaznik = &obiekt;

obiekt.pole = 5;
wskaznik->pole = 10;
```

Przekazywanie struktur do funkcji:

```cpp
void zmien(Typ& t);
void pokaz(const Typ& t);
void analizuj(const Typ* t);
```

Dynamiczna alokacja pojedynczego obiektu:

```cpp
Typ* p = new Typ;
delete p;
p = nullptr;
```

Dynamiczna alokacja tablicy obiektów:

```cpp
Typ* tab = new Typ[n];
delete[] tab;
```

Tablica wskaźników z początkowo wolnymi miejscami:

```cpp
Typ* wskazniki[10] = {};
```

Po tym laboratorium należy rozumieć różnicę pomiędzy obiektem, jego kopią, referencją i wskaźnikiem oraz umieć świadomie zarządzać pamięcią dynamiczną. Te umiejętności będą przydatne także przy tworzeniu bardziej rozbudowanych struktur danych.
