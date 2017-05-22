# Cel ćwiczenia:
Stworzenie pakietu, który ma za zadanie wykonać interpolację ruchu.
# Opis plików źródłowych:
* **JINT_OINT.launch** - uruchamia oba węzły
* **JCMD.cpp** - program pobierający dane do interpolacji ruchu manipulatora
* **JINT.cpp** - węzeł interpolujący ruch manipulatora
* **OMCD.cpp** - program pobierający dane do interpolacji układ współrzędnych
* **OINT.cpp** - węzeł interpolujący ruch układu
# Uruchomienie:
* W każdym otwartym terminalu wchodzimy do katalogu `catkin_ws` i wpisujemy `source ./devel/setup.bash`
* Aby uruchomić interpolację manipulatora w nowym terminalu wpisujemy `rosrun beginner_tutorials JINT` oraz następnie w kolejnym terminalu `rosrun beginner_tutorials JCMD 1` (interpolacja liniowa) lub `rosrun beginner_tutorials JCMD 2` (interpolacja funkcjami sklejanymi) `teta1 teta2 teta3 czas`
* Aby uruchomić interpolację układu w nowym terminalu wpisujemy `rosrun beginner_tutorials OINT` oraz następnie w kolejnym terminalu `rosrun beginner_tutorials OCMD x y z roll pitch yaw czas`
# Grafy komunikacji:
![](http://i.imgur.com/saFaLa0.png)