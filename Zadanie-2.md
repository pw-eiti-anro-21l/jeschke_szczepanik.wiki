# Zadanie 2
[Lista zadań](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/wiki)
### Potrzebne pakiety:
   xacro, robot_state_publisher, joint_state_publisher_gui
### Instalacja:
* sudo apt-get install ros-foxy-xacro
* sudo apt-get install ros-foxy-robot-state-publisher
* sudo apt-get install ros-foxy-joint-state-publisher-gui

## Uruchomienie:
1. Uruchomienie rviza z plikiem konfiguracyjnycm
```
ros2 launch lab2 rviz.launch.py
```
2. Wizualizacja robota z nieruchomymi stawami
```
ros2 launch lab2 robot_fixed.launch.py
```
3. Ruszanie stawami
```
ros2 launch lab2 robot.launch.py
```
## Sterowanie:
Robot jest sterowany poprzez przesuwanie suwaków w okienku graficznym.
![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/lab2/lab2/images/robot_lab2.png)
## Modyfikacje robota
### Zmiana wymiarów robota
Aby zmienić wymiary robota, należy zmienić odpowiadające wartości w plikach params.yaml i pos_params.yaml. 
### Zmiana pozycji robota nieruchomego
Aby zminić pozycję robota z nieruchomymi stawami należy zmienić odpowiednie wartości w pliku pos_params.yaml.
## Węzły
### state_publisher
Węzeł odpowiedzialny za wysłanie początkowych wiadomości.
### 
![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/lab2/lab2/images/graph_la2.png)