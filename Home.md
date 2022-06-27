# **Snail Labyrinth Challenge**

## Main Rules
1. Game goes on flat (2D) surface;
2. Surface consists of cells drawn by grid;
3. Any cell can by filled with ink;
4. There are drawn Labyrinth via filled cells;
5. Labyrinth should have one and only one entry point (Start Cell) and one exit point (Finish Cell);
<br/>![Labyrinth Drawing](https://github.com/kakhao/SnailLabyrinth/blob/main/Grid1.png)
6. There is a snail that can move only on painted cells;
7. Snail can execute only 3 commands:
> * **Move Forward** - moving forward by one cell in snail's heading direction;
> * **Turn Left** - turn CCW by 90deg, staying in current cell;
> * **Turn Right** - turn CW by 90deg, staying in current cell;
<br/><img src="https://github.com/kakhao/SnailLabyrinth/blob/main/Moves.png" width="300"><br/>
8. Snail has 3 sensors to sense whether cell is painted or not:
> * **Left Sensor** - inspects left cell relative to snail;
> * **Center Sensor** - inspects forward cell next to snail to heading direction;
> * **Right Sensor** - inspects right cell relative to snail;
<br/><img src="https://github.com/kakhao/SnailLabyrinth/blob/main/Sensors.png" width="300"><br/>
9. At the Start, snail placed on Start Cell;
10. Game goes with steps (turns, ticks), at each step snail receives signals on own sensors and snail should reply with any desired command of 3 possible (Move Forward, Turn Left, Turn Right);
11. After snail reply, game controller translates snail according replied command;
12. If after command execution, snail appeared on empty cell, it placed to Start Cell;
13. If snail reaches Finish Cell, it informed about success;
14. After finish reached, game can be restarted and snail should try to reach Finish Cell as fast as possible (i.e. in fewer number of steps)

