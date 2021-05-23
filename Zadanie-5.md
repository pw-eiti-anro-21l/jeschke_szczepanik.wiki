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
colcon build --packages-select lab4 interpolation_srv
```
2. Uruchomienie rviza i oint_contron_srv
```
ros2 launch lab4 oint.launch.py
```
3. Wysłanie żądania interpolacji
```
ros2 run lab4 oint_cli <x> <y> <z> <roll> <pitch> <yaw> <czas> <typ>
```
Przykładowe polecenie:
`ros2 run lab4 oint_cli 3 4 2 1 -1 2 6 Polynomial`


