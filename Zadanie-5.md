# Zadanie 5
[Lista zadań](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/wiki)
### Potrzebne pakiety:
Ros2:    
      xacro, robot_state_publisher;   
Python:    
     mathutils;
### Instalacja:
* sudo apt-get install ros-foxy-xacro
* sudo apt-get install ros-foxy-robot-state-publisher
* python3 -m pip install mathutils
## Uruchomienie


### Oint
1. Zbudowanie pakietów
```
colcon build --packages-select lab5 interpolation_srv
```
2. Uruchomienie rviza i oint_contron_srv
```
ros2 launch lab5 lab5.launch.py
```
3. Wysłanie żądania interpolacji
```
ros2 run lab5 oint_cli <x> <y> <z> <czas> <typ>
```
Typem interpolacji może być `Linear` lub `Polynomial`.

Przykładowe polecenie:
`ros2 run lab5 oint_cli 0.3 0.3 1 4 Polynomial`

### Trajectory
1. Zbudowanie pakietów
```
colcon build --packages-select lab5 interpolation_srv
```
2. Uruchomienie rviza i oint_contron_srv
```
ros2 launch lab5 lab5.launch.py
```
3. Wysłanie żądania narysowania figury
```
ros2 run lab5 trajectory_cli <typ> <szerokość> <wysokość> <czas>
```
Typem figury może być `Rectangle` lub `Ellipse`

Przykładowe polecenie:
`ros2 run lab5 trajectory_cli Rectangle 0.6 0.3 6`


***

## Struktura systemu

![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/main/lab5/images/lab5_rqt_graph.png)


***

### Wizualizacja

* Zadanie ruchu do punktu:

![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/main/lab5/images/lab5_oint_cli.png)

* Rysowanie prostokąta:

![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/main/lab5/images/lab5_rectangle.png)

* Rysowanie elipsy:

![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/main/lab5/images/lab5_elipsa.png)

***    
### Pliki    
* **oint_control_srv.py** - plik z węzłem serwera *'oint_control_srv'* obsługującym interpolację. Po podaniu prawidłowych parametrów publikowane są kolejne położenia układu oraz jego orientacja poprzez PoseStamped na temacie */position* . Temat publikowany jest co okres próbkowania *rate* (domyślnie 0.1s). W tym węźle znajduje się również publisher *marker_pub*, który na temacie */path_marker* publikuje trajektorię ruchu interpolowanego układu.
* **oint.py** -  plik będący klientem serwisu *'oint_control_srv'* obsługującego interpolację w przestrzeni operacyjnej(kartezjańskiej). Przy wywoływaniu w konsoli przyjmuje konieczne parametry takie jak: położenie, czas oraz rodzaj interpolacji. Wyświetla informację o pomyślnie wykonanej interpolacji lub komunikat o błędzie, jeśli parametry były niepoprawne.
* **trajectory.py** - plik będący klientem serwisu *'oint_control_srv'* obsługującego poruszanie się po elipsie lub prostokącie. Przy wywoływaniu w konsoli przyjmuje konieczne parametry takie jak: typ kształtu, parametry kształtu (w przypadku prostokąta długości boków, a elipsy - długości półosi) oraz czas. Wyświetla informację o pomyślnie wykonanej interpolacji lub komunikat o błędzie, jeśli parametry były niepoprawne.
* **ikin.py** - plik z węzłem subskrybującym temat */position*, oblicza analitycznie kinematykę odwrotną robota i wybiera jedną z czterech opcji, a następnie publikuje ją na temacie */joint_states*
    
***
## Porównanie wykresów położenia

* Zadanie ruchu końcówki manipulatora do punktu:

![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/main/lab5/images/lab5_oint_graph_poprawa.png)

* Ruch po trajektorii prostokąta:

![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/main/lab5/images/lab5_rectangle_graph_poprawa.png)

* Ruch po trajektorii elipsy:

![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/main/lab5/images/lab5_ellipse_graph_poprawa.png)
