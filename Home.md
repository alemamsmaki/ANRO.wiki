# Opis plików źródłowych:

## 1. turtle.launch
Tworzy węzeł żółwia i sterowania.

## 2. add_two_ints_client.cpp
Plik wygenerowany przez tutorial.

## 3. add_two_ints_server.cpp
Plik wygenerowany przez tutorial.

## 4. turtle.cpp
Sterowanie żółwiem. Plik źródłowy programu sterującego zawierający instrukcje przetwarzające wejścia z klawiatury na dane wyjściowe do środowiska z żółwiem.

## 5. CMakeLists.txt
Tworzy cały pakiet.

## 6. talker.cpp
Plik wygenerowany przez tutorial.

## 7. listener.cpp
Plik wygenerowany przez tutorial.

# Uruchomienie:
* Uruchomić pierwszy terminal wykonując kolejno kroki poprzedzając instrukcją `cd ~/catkin_ws`.
Wykonać polecenie `source ./devel/setup.bash`, zainicjować przestrzeń roboczą poleceniem `catkin_make`, uruchomić roscore `roscore`.
* Uruchomić drugi terminal wykonując kolejno kroki poprzedzając instrukcją `cd ~/catkin_ws`.
Następnie `source ./devel/setup.bash`.
* Uruchomić całość `roslaunch` `beginner_tutorials` `turtle.launch`.

# Sterowanie:
* w - sterowanie do przodu
* s - sterowanie do tyłu
* a - sterowanie w lewo
* d - sterowanie w prawo

# Graf sterowania:
![](http://i.imgur.com/Z2JS9Vz.jpg)