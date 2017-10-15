# Podstawowe komendy
* `/zabij [kogo]` - wydanie rozkazu ataku, wskazanie jako cel ataku, zaatakowanie; jeżeli argument _kogo_ zostanie pominięty, zaatakowany zostanie domyślny cel ataku
* `/bij [kogo]` - wskazanie jako cel ataku, zaatakowanie; jeżeli argument _kogo_ zostanie pominięty, zaatakowany zostanie domyślny cel ataku
* `/prz [kogo]` - wyjście zza zaslony, przełamanie obrony; jeżeli argument _kogo_ zostanie pominięty, przełamana zostanie obrona domyślnego cel ataku
* `/cel [kogo]` - ustawienie domyślnego celu ataku; jeżeli argument _kogo_ zostanie pominięty, wyświetlony zostanie obecny domyślny cel ataku

* `/db` - dobądź broni
* `/pw` - przestań walczyć

## Personalizacja
* `/opcje [opcja [+/-]]` - wyświetlenie bądź zmiana ustawień, które respektowane są przez komendy `/zabij` i `/bij` (ta jednak, niezależnie od wybranych opcji, zawsze pomija rozkaz ataku). Przykłady użycia:
    * `/opcje` - wyświetlenie wszystkich opcji
    * `/opcje rozkazy` - wyświetlenie usawienia rozkazów
    * `/opcje cel +` - włączenie wskazywania przeciwnika jako cel ataku

# Antyspam
Antyspam sprawia, że walka, szczególnie w dużej grupie, staje się dużo bardziej przejrzysta. Poziom antyspamu może być ustawiony na liczbę z zakresu <0, 10>. Przy antyspamie ustawionym na 0, widzimy wszystkie ataki, włącznie z unikami, wyparowaniami, zbiciami tarczą i ciosami nietrafionymi. Im wyższy poziom, tym więcej komunikatów dotyczących zadawanych obrażeń jest filtrowanych. Wartość 4-5 jest dobrą wartością na start.
* `/antyspam` - pozwala sprawdzić obecnie ustawiony poziom antyspamu
* `/antyspam <liczba>` - pozwala ustawić nową wartość antyspamu

# Klawisze funkcyjne
## Podstawowe
Gdy prowadzący drużyne wskaże cel ataku, atak na niego zostaje podbindowany pod przycisk **F2**. Gdy cel ataku zostanie zasłonięty, przełamanie zostaje podbindowane pod przycisk **F1**.  
Dodatkowo, gdy ktoś nie będący celem ataku zostanie zasłonięty przed ciosami twoimi bądź członka twojej drużyny, atak na niego zostaje podbindowany pod przycisk **F4**, a przełamanie pod przycisk **F3**.  
Gdy prowadzący drużyne wskaże cel obrony, zasłona zostaje podbindowana pod przycisk **F5**. Gdy ty jesteś prowadzącym, a członek twojej drużyny zostaje przełamany, rozkaz zasłony oraz wskazanie jako cel obrony zostaje podbindowane pod przycisk **F6**.
## Drużynowe
Sprawdzając kondycję, przy imieniu członków drużyny widzimy numerację (np. D1, D2, ...), a także oznaczenie lidera (np. L3). Numer ten wykorzystujemy korzystając z klawiszy funkcyjnych w połączeniu z przyciskami ALT i/lub SHIFT. Domyślne ustawienia są następujące:
* **SHIFT + Fx** - zasłona x-tego członka drużyny
* **ALT + Fx** - rozkaz zasłony x-tego członka drużyny
    * **ALT + F10** - rozkaz zasłony siebie
* **ALT + SHIFT + Fx** - grupowa zasłona x-tego członka drużyny

## Personalizacja
Działanie klawiszy funkcyjnych w połączeniu z przyciskami ALT i/lub SHIFT możemy spersonalizować w pliku naszej postacji (np. ~/tf-data/dhogrin/character_config.tf). Domyślne ustawienia wyglądają następująco:  
`/set _shift_action=_zaslon`  
`/set _alt_shift_action=_wycofaj`  
`/set _alt_action=_order_zaslon`

Możliwe do wyboru opcje to:
* `_zaslon` - zasłona
* `_order_zaslon` - rozkaz zasłony
* `_wycofka` - wycofanie się

# Statystyki walki
/zabici - Licznik ofiar  (sesja/razem)
/dzisiaj - Ofiary dzisiaj (sesja/razem)

