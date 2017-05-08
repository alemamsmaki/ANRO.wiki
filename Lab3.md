# Cel ćwiczenia:
Stworzenie pakietu, który ma za zadanie rozwiązanie prostej kinematyki manipulatora.
# Opis plików źródłowych:
* **DKIN.cpp** - węzeł rozwiązujący kinematykę bez użycia KDL
* **KDLDKIN.cpp** -  węzeł rozwiązujący kinematykę przy użyciu KDL
* **DKIN.launch** - uruchamia węzeł bez KDL
* **KDLDKIN.lauch** - uruchamia węzeł z użyciem KDL
* **DKIN_KDLDKIN.launch** - uruchamia oba węzły
# Uruchomienie:
* Aby uruchomić odpowiedni węzeł wchodzimy do katalogu `catkin_ws`, wykonujemy `source ./devel/setup.bash` oraz wpisujemy odpowiednio `roslaunch beginner_tutorials DKIN.launch`, lub `roslaunch beginner_tutorials KDLKIN.launch` lub `roslaunch beginner_tutorials DKIN_KDLDKIN.launch`, zależnie które węzły chcemy uruchomić.
# Grafy komunikacji:
## NON KDL:
![](http://i.imgur.com/jHGQt6N.jpg)
## KDL:
![](http://i.imgur.com/Ggi4wzy.jpg)
## NON KDL i KDL:
![](http://i.imgur.com/qC8woBn.jpg)
