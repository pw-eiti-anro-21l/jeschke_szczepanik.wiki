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
ros2 run lab5 trajectory_cli <typ> <x> <y> <z> <czas>
```
Przykładowe polecenie:
`ros2 run lab4 trajectory_cli Rectangle 0.6 0.3 6`


