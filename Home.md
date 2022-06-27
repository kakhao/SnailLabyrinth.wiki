# **Snail Labyrinth Challenge**

## Main Rules
1. Game goes on flat (2D) surface;
2. Surface consists of cells drawn by grid;
3. Any cell can by filled with ink;
4. There are drawn Labyrinth via filled cells;
5. Labyrinth should have one and only one entry point and one exit point;
<br/>![Labyrinth Drawing](https://github.com/kakhao/SnailLabyrinth/blob/main/Grid1.png)
6. There is a snail that can move only on painted cells;
7. Snail can execute only 3 commands:
> * **Move Forward** - moving forward by one cell in snail's heading direction;
> * **Turn Left** - turn CCW by 90deg, staying in current cell;
> * **Turn Right** - turn CW by 90deg, staying in current cell;
![Snail Commands](https://github.com/kakhao/SnailLabyrinth/blob/main/Moves.png width=50% height=50%)
<img src="https://github.com/kakhao/SnailLabyrinth/blob/main/Moves.png" width="300">
8. Snail has 3 sensors to sense whether cell is painted or not:
> * **Left Sensor** - inspects left cell relative to snail;
> * **Center Sensor** - inspects forward cell next to snail to heading direction;
> * **Right Sensor** - inspects right cell relative to snail;
![Snail Sensors](https://github.com/kakhao/SnailLabyrinth/blob/main/Sensors.png)

