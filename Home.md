## Welcome to the Algebro wiki!

Level creation is made pretty easy since you basically just have to write the text which you want to be displayed and a few commands (depending on what you want to happen) in a _.txt_ file and voila...you just created your very first level for Algebro.
Examples can be found [here](https://github.com/Cromewell/Algebro/tree/master/src/main/resources/levels).


Following is a list of commands used to create levels (most of them are self-explanatory and can be found in Keywords.java).

Command                 | Effect                                                           |
------------------------|------------------------------------------------------------------|
**empty line**          | asks the player to press OK to continue                          |             
**$clear$**             | clears the console                                               |
**$showSolution$**      | shows the solution of the current level                          |  
**$isCorrect$**         | asks whether the problem was solved correctly or not             |
**$plyName$**           | displays the player name                                         |
**$getInput$**          | asks the player to input something                               | 
**$renamePly$**         | renames player to whatever the result of last input was          |
**$startLevel$**        | tries to start the level stored in lastInputText ($getInput$)    |
**$showTask$**          | shows the task of the current level                              |
**$giveXP$**            | gives the player XP according to the level he managed to solve   |
**$listSolvedLevels$**  | lists the levels already solved (see $isCorrect$)                |
**$returnToTavern$**    | returns to the tavern (menu screen)                              |
**$newLine$**           | prints a empty line (because empty line is already used)         |
**$evaluateInput$**     | used to evaluate input ($getInput$) in the tavern (see menu.txt) |

A few of those commands apparently rely on a file being part of the project. So when you create a level and use $showSolution$ for example there has to be a solution file in the resources folder! Moreover in this case: A solution file has to follow the pattern _sol_lvl4.txt_ if your current level was level 4.