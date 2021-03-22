
# Zadanie 1
[Lista zadań](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/wiki)
## Uruchomienie:
1. Wszystkie węzły jednocześnie:
```
ros2 launch lab1 lab1.launch.py
```
2. Pojedynczo
(węzeł *my_teleop* musi być uruchomiony przed węzłem *keyboard_reader*):
```
ros2 run turtlesim turtlesim_node
ros2 run lab1 my_teleop
ros2 run lab1 keyboard_reader
```
## Sterowanie:
Żółw sterowany jest poprzez wciskanie odpowiednich klawiszy w konsoli z uruchomionym węzłem keyboard_reader

## Węzły
### keyboard_reader
Węzeł publikuje wiadomości na temacie *keyboard_reader*.
Pierwsza wiadomość jest prośbą o podanie parametrów.
Kolejne to litery odpowiadające wciśniętym klawiszom.
Subskrybuje temat *param_topic* na którym przychodzi wiadomość z począrtkowymi parametrami.

### my_teleop
Węzeł subskrybuje temat *keyboard_reader*, z którego odbiera informacje o wciśniętych klawiszach (oprócz pierwszej wiadomości).
Odpowiada na prośbę o wysłanie parametrów na temacie *param_topic*, publikuje prędkości żółwia na temacie *turtle1/cmd_vel* po otrzymaniu wiadomości o wciśnięciu klawisza.
![](https://github.com/pw-eiti-anro-21l/jeschke_szczepanik/blob/main/lab1/images/rqt_graph.png)