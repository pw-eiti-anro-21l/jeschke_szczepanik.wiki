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

## Opis plików źródłowych
### non_kdl.py
* Węzeł NONKDL_DKIN, który rozwiązuje kinematykę prostą manipulatora metodą analiztyczną bez użycia KDL
* Subskrybuje temat wysyłany przez wezeł joint_states z wiadomością JointStates. 
* Na podstawie parametrów tabeli DH z pliku params.yaml wyznaczana jest pozycja końcówki robota. 
* Wynik jest publikowany ba temacue /pose_stamped_nonkdl wiadomością geometry_msgs/PoseStamped
### kdl.py
* Węzeł KDL_DKIN subskrybuje ten sam temat ze stanami stawów oraz publikuje tą samą wiadmość tylko że na temacie /pose_stamped_kdl