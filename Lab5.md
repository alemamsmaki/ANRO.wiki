# Cel ćwiczenia:
Stworzenie pakietu, który ma rozwiązać zadanie kinematyki odwrotnej.
# Opis plików źródłowych:
* **LAB5.launch** - uruchamia pakiet
* **CMD_IKIN.cpp** - program pobierający dane
* **IKIN.cpp** - węzeł kinematyki
* **OINT_IKIN.cpp** - węzeł interpolujący ruch układu
# Uruchomienie:
* W każdym otwartym terminalu wchodzimy do katalogu `catkin_ws` i wpisujemy `source ./devel/setup.bash`
* Aby uruchomić pakiet wpisujemy w terminalu `roslaunch beginner_tutorials LAB5.launch`. 
* Aby uruchomić kinematykę odwrotną układu w nowym terminalu wpisujemy `rosrun beginner_tutorials CMD_IKIN x y z czas` lub `rosrun beginner_tutorials CMD_IKIN prostokat lub elipsa lub stop`
# Grafy komunikacji:
![](http://i.imgur.com/d2fSOUp.png)