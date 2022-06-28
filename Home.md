# **Snail Labyrinth Challenge**

<a name="MainRules"></a>
## Main Rules
1. Game goes on flat (2D) surface;
2. Surface consists of cells drawn by grid;
3. Any cell can by filled with ink;
4. There are drawn Labyrinth via filled cells;
5. Labyrinth should be drawn considering that snail can be move only forward by one cell or turn, no way to jump or go diagonally;
6. There are two types of the game:
6.1. Looped Labyrinth - It's allowed routes intersection that may cause looping;
6.2. Nonlooped Labyrinth - It isn't allowed looped labyrinth, i.e. there are only one way from one point to another and maybe some dead ends;
7. Labyrinth should have one and only one entry point (Start Cell) and one exit point (Finish Cell);
<br/>![Labyrinth Drawing](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/Grid1.png)
8. Labyrinth lines can intersect but can't be parallelly and touching;
<br/>![Labyrinth Rules](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/LabyrinthRulesNoParalel.png)<br/>
9. There is a snail that can move only on painted cells;
<a name="Step10"></a>
10. Snail can execute only 3 commands:
   * **Move Forward** - moving forward by one cell in snail's heading direction;
   * **Turn Left** - turn CCW by 90deg, staying in current cell;
   * **Turn Right** - turn CW by 90deg, staying in current cell;
<br/><img src="https://github.com/kakhao/SnailLabyrinth/blob/main/Images/Moves.png" width="300"><br/>

<a name="Step11"></a>
11. Snail has 3 sensors to sense whether cell is painted or not:
   * **Left Sensor** - inspects left cell relative to snail;
   * **Center Sensor** - inspects forward cell next to snail to heading direction;
   * **Right Sensor** - inspects right cell relative to snail;
<br/><img src="https://github.com/kakhao/SnailLabyrinth/blob/main/Images/Sensors.png" width="300"><br/>
12. At the Start, snail placed on Start Cell;<br/>
<a name="Step13"></a>
13. Game goes with steps (turns, ticks), at each step snail receives signals on own sensors and snail should reply with any desired command of 3 possible (Move Forward, Turn Left, Turn Right);
14. After snail reply, game controller translates snail according replied command;
15. If after command execution, snail appeared on empty cell, it placed to Start Cell;
16. If snail reaches Finish Cell, it informed about success;
17. After finish reached, game can be restarted and snail should try to reach Finish Cell as fast as possible (i.e. in fewer number of steps)

## Computer Environment

This section explains how to play and contest via computer using Unity and C#. No need of professional knowledge of C#, just basics, like Variables, Arrays, Lists, Iterations. Remember, this challenge to train algorithmic thinking not to learn specific programming language, although some of you may try to play with coding to get more optimized code with different optimization options (used memory/speed/clear code/… maybe even beautiful code)

### Environment Preparation - How to Install/Configure

**Install Unity** - You can download and install free version from [Unity Site](https://unity.com/) , no additional Unity options are necessary to play game.
**Visual Studio** - For old unity versions it isn't necessary but anyway it's better to install from [Visual Studio Site](https://visualstudio.microsoft.com/), you need Visual Studio Code or Visual Studio (choose Community Edition, it's free). Visual Studio Code is lighter than Visual Studio IE, in other hand Visual Studio have more tools for programming. 

**Create Game Project** - 
1. Open Unity Hub and Create a new Project with 2D template;
2. On scene explorer locate Main Camera and Select it;
<br/>![Main Camera](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/Main%20Camera.jpg)
3. Shows up inspector tab, locate and press Add Component button;
<br/>![Add Component](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/Add%20Component.jpg)
4. Find in appeared menu New Script and press it, enter new script name **mainScript**;
5. New Script Element should appeared in inspector tab, you can use menu to edit it;
<br/>![Edit Script](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/EditScrip.png)
6. You should see Script Text in Visual Studio Editor window;
7. Open [mainScript.cs](https://github.com/kakhao/SnailLabyrinth/blob/main/mainScript.cs) from this repository and copy whole script text;
8. Select whole text in Visual Studio window and paste copied script text from repository, all text should be replaced by copied text, after paste you should see something like this
<br/>![Script](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/Script.jpg)
9. On Project browser, find Assets folder, by right click, select Create > C# Script;
10. Name a new script by TestSnail;
11. Open in repository [TestSnail.cs](https://github.com/kakhao/SnailLabyrinth/blob/main/TestSnail.cs) and copy and paste text to your script to replace all existing text.
12. Select again MainCamera and in inspector window find SnailScripts section, press + sign to add a new record for scripts;
<br/>![Add Snail Script](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/AddSnailScript.png)<br/>
13. In Assets tab find TestSnail script and drag&drop on a empty script field;
<br/>![SnailScrips List](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/SnailScripts.jpg)

That's all, you're done now!

### Let's Play and Test

Now you should be able to run game environment and test the game.
Press start button on Unity ![Start Button](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/StartGame.png)
You'll see game window
<br/>![](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/GameWindow.png)<br/>
**First thing to do is to draw a labyrinth**: 
* Each click on game screen paints a cell or erases it if already painted. 
* To draw a start cell, you should first click "Start Cell" button, for Finish Cell - "Finish Cell"; 
* Any time you can zoom/unzoom game field by scrolling and move if by drugging;
* Button "Save" saves drawn labyrinth, "Load" - loads respectively;
* Button "Start" runs the snail, first it placed in start cell and then game controls snail(snails) step by step;
* In running state you'll see steps count passed after start and "Stop" button;
* When (if) snail reaches Finish Cell, you should press "Stop" button and then press "Start" again, this way Snail will be placed at start position but without erasing it's "memory", therefore it can try to go shortest way;
* If you press "Reset Game" button, snail gets amnesia
<br/>![Amnesia](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/Amnesia.jpg)<br/>


### Now Programming
Your goal is to create script like "TestSnail" with better logics. To do this, you can just copy this script to a new one created and when done. After coping, you should change a name of Class to your script name (find in script text "public class TestSnail : ISnail" and change there only word "TestSnail" with name of your script/class)
<br/>![](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/ClassName.jpg)<br/>
Then add your script to mainScript's list "SnailScripts" as done in [step 13](#Step13)
**Rules for Snail Script**
1. Script represents class that implements interface _ISnail_

```C#
public enum SnailCommand{ NoCommand, MoveForward, TurnRight, TurnLeft}
public interface ISnail
{
    SnailCommand Think(bool LeftSensor, bool CenterSensor, bool RightSensor);
    string GetName();
    Color GetColor();
    void Finish();
    void Failed();
}
```

2. Method _Think_ is called on each step with parameters according current states of [3 sensors](#Step11);
3. _GetName_ method should return a name of the snail (player);
4. _GetColor_ method should return a color of he snail (player);
5. Method _Finish_ is called when snail reaches Finish Cell;
6. Method _Failed_ is called when snail fails, it occurs when snail tries to move to empty cell; 
If you don't understand what is the Interface, don't worry, just edit SnailScript functions and do not touch functions definitions;
7. No special statements like reflection or threading should be used to avoid cheating;

<br/>The game should looks like this YouTube video<br/>
<a href="http://www.youtube.com/watch?feature=player_embedded&v=Kde-H2LuM0w" target="_blank">
 <img src="http://img.youtube.com/vi/Kde-H2LuM0w/mqdefault.jpg" alt="Watch the video" width="240" height="180" border="10" />
</a><br/>

<div align="left">
      <a href="https://www.youtube.com/watch?v=Kde-H2LuM0w">
         <img src="https://img.youtube.com/vi/Kde-H2LuM0w/0.jpg" style="width:100%;">
      </a>
</div>

## Without Computer? 
YES! you can play without computer and there are several options, even you can create your own version.
### Table Game
1. Two players at least should take part;
2. We need exactly one with _Controller_ role and one or several players with _Snail_ roles;
3. All players need a piece of paper (better checkered) and pen;
4. _Controller_ also needs snail characters, as much as _Snails_ participate. Character should fit in labyrinth grid cell and have some sign of heading. You can cut out it from cartoon sheet, something like this
<br/>![Snail Character](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/SnailCharacter.jpg)<br/>
5. _Controller_ draws labyrinth according [rules](#MainRules) mentioned above;
6. _Controller_ starts the game and places all snails on start cell;
7. Then begins game steps, on each step:
<br/>7.1. _Controller_ tells to each _Snail_ player sensors sensing for their snails, for example according this picture - "Blue Snail, left and forward". For fair game, it's better to tell snails sensing privately;
<br/>![Snail Sensing](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/SnailSensing.jpg)<br/>
7.2. _Snail_ player thinks and replies with [one of possible command](#Step10);<br/>
7.3. _Controller_ executes the command received from _Snail_ with corresponding snail character;<br/>
7.4. If snail goes on empty cell, _Controller_ informs _Snail_ about failure and the character is places at the starting position;<br/>
7.5. If snail reaches Finish Cell, _Controller_ informs _Snail_ about success;<br/>
8. Steps repeat until all snails success or it's obvious that snail isn't able to finish;
9. After that _Controller_ places all snails at the starting position and sage 2 begins, when all snails should try to reach finish in fewer steps, for _Controller_ second stage is absolutely same as the first, just snails should use another logics.

### Action Game
What if snail character is the snail player by itself? Suppose floor tile is grid and snail player should move through it with covered ayes. Game controller directs him according commands he/she replies. All other rules are the same. Try it, it should be funny, more funny is to try orienting without a paper just on own memory.

All variants can be played with looped or nonlooped labyrinths, just players should know witch option is chosen in advance.

## Resume

I believe that good programmer isn't a person who just remembers all statements and rules of the language perfectly. I think first of all, programmer is a person who think a special way creating an algorithm for the task he has and maybe he forgets some syntax, but you can refer to it in doc anytime but you newer refer to algorithm you need. Modern software market consumes programmers as code writers with syntax knowledge and for business it's too hard and risky to search a persons with ability on thinking out of box. Try to improve your ability of thinking, train your brain whole life.

![Train Brain](https://github.com/kakhao/SnailLabyrinth/blob/main/Images/TrainBrain.png)



