## Welcome to the Algebro wiki!


Followoing is a list of commands used to create levels (most of them are self-explanatory and can be found in Keywords.java).

Command             | Effect                                                               |
--------------------|----------------------------------------------------------------------|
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