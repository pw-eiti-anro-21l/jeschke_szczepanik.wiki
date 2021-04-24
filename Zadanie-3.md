# Zadanie 3
[Lista zadań](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/wiki)
### Potrzebne pakiety:
Ros2:    
      xacro, robot_state_publisher, joint_state_publisher_gui;   
Python:    
     mathutils, PyKDL;
### Instalacja:
* sudo apt-get install ros-foxy-xacro
* sudo apt-get install ros-foxy-robot-state-publisher
* sudo apt-get install ros-foxy-joint-state-publisher-gui
* sudo apt-get install python3-pykdl
* python3 -m pip install mathutils

## Uruchomienie
* Rviz ze sterowaniem    
``` 
ros2 launch lab3 lab3.launch.py
```
* Obliczanie końcówki manipulatora metodą analityczną    
``` 
ros2 launch lab3 non_kdl.launch.py
```
* Obliczanie końcówki manipulatora za pomocą KDL    
``` 
ros2 launch lab3 kdl.launch.py
```