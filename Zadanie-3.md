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
* Subskrybuje temat wysyłany przez wezeł joint_states z wiadomością sensor_msgs/JointStates. 
* Na podstawie parametrów tabeli DH z pliku params.yaml wyznaczana jest pozycja końcówki robota. 
* Wynik jest publikowany wiadomością **geometry_msgs/PoseStamped** na temacie **/pose_stamped_nonkdl**
### kdl.py
* Węzeł KDL_DKIN subskrybuje ten sam temat ze stanami stawów oraz publikuje tą samą wiadmość tylko, że na temacie /pose_stamped_kdl
* Do obiektu klasy Chain dodawane są segmenty (Segments) złożone z elementów. Są nimi rodzaj stawu (w okół jakiej osi jest obrót) oraz położenie i orientacja układu połączonego ze stawem ( Rotation.RPY oraz Vector). Patametry tę są wczytywane z tabeli DH z pliku params.yaml
* Stany stawów z wiadomości sensor_msgs/JointState są przekazywane do listy JntArray
* Nastepnie solwer ChainFkSolverPos_recursive rozwiązuje zadanie kinematyki prostej. Orientacja jest przekształcana do postaci kwaternionu.
* Pozycja końcówki robota jest publikowana wiadomością **geometry_msgs/PoseStamped** na temacie **/pose_stamped_kdl**

## Struktura komunikacji między węzłami:
![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/main/lab3/images/lab3_graph.png)

## Sprawdzenie poprawności
Aby sprawdzić poprawność obu rozwiązań, przetestowano publikowane tematy w programie RVIZ zestawiając działanie węzłów NONKDL_DKIN oraz KDL_DKIN z manipulatorem wizualizowanym na podstawie danych dostarczanych z robot_state_publisher.
Na zdjęciu przedstawiono rezultaty węzłów jako strzałki. Wizualizują one wiadomości przychodzące z tematów:
* Żółta - /pose_stamped_kdl
* Turkusowa - /pose_stamped_nonkdl
![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/main/lab3/images/lab3_strzalki.png)
* Jak widać na ilustracji wszystkie układy są tożsame - końcówka manipulatora jest zgodna z obydwoma układami otrzymanymi układami z utworzonych węzłów

### Testy przeprowadzone za pomocą rqt_plot:
Zmiany położenia i orientacji zostały przedstawione na wykresach.
* Wykresy położenia:
![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/main/lab3/images/lab3_plot_position.png)

* Wykresy orientacji:
![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/main/lab3/images/lab3_plot_orientation.png)

Przebiegi dla obu węzłów zarówno dla pozycji jak i orientacji są takie same