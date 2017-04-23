# Cel ćwiczenia:
Stworzenie nowego pakietu, który ma za zadanie zrealizować wizualizację robota w RVIZ, z użyciem `robot_state_publisher`
# Opis plików źródłowych:
* **zablokowany.launch** - uruchamia model z zablokowanymi stawami
* **zablokowany.urdf** - model robota z zablokowanymi stawami
* **ruchomy.launch** - uruchamia model z ruchomymi stawami
* **ruchomy.urdf** - model robota z ruchomymi stawami
* **urdf.rviz** - plik konfiguracyjny do wizualizacji
* **konwersja.cpp** - program przeliczający notację D-H na RPY
# Uruchomienie:
* Aby uruchomić plik do konwersji D-H na RPY wchodzimy do katalogu `catkin_ws/src/beginner_tutorials/src`, kompilujemy plik poleceniem `g++ konwersja.cpp` i włączamy plik poleceniem `./a.out`
* Aby uruchomić model z zablokowanymi stawami wchodzimy do katalogu `catkin_ws`, wykonujemy `source ./devel/setup.bash`, wchodzimy do katalogu `catkin_ws/src/beginner_tutorials/urdf`, oraz wpisujemy `roslaunch beginner_tutorials zablokowany.launch`
* Aby uruchomić model z ruchomymi stawami wchodzimy do katalogu `catkin_ws`, wykonujemy `source ./devel/setup.bash`, wchodzimy do katalogu `catkin_ws/src/beginner_tutorials/urdf` oraz wpisujemy `roslaunch beginner_tutorials ruchomy.launch`
# Grafy komunikacji:
## Stawy ruchome:
![](http://i.imgur.com/vKoe5G2.png)
## Stawy zablokowane:
![](http://i.imgur.com/CWGF8Cd.png)
# Diagram robota:
## Stawy ruchome:
![](http://i.imgur.com/emWgCbp.png)
## Stawy zablokowane:
![](http://i.imgur.com/QpMvnA4.png)

