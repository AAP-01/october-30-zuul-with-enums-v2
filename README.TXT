Project: zuul-with-enums-v2
Authors: Michael Kölling and David J. Barnes

This project is part of the material for the book

   Objects First with Java - A Practical Introduction using BlueJ
   Seventh edition
   David J. Barnes and Michael Kölling
   
This project is a simple framework for an adventure game. In this version,
it has a few rooms and the ability for a player to walk between these rooms.
That's all.

To start this application, create an instance of class "Game" and call its
"play" method.

This project was written to illustrate the use of enums to support
language independence of the game logic.

Read chapter 8 of the book to get a detailed description of the project.

Lab IV
44. Like in question 39, I've edited CommandWord and Game to include the look command. This time
However, the user input and associated command are in the same class:
GO("go"), QUIT("quit"), HELP("help"), UNKNOWN("?"), LOOK("look");
This does the same as in v1. Game now has the method lookAround(). Again, exactly the same as in 
v1.

45. Like in v1, the help command won't run if the associated user input is more than one word. 
However, The line "Type 'aid' if you need help." in the welcome message now changes the word 
'help' to the string associated with that command (now 'aid'). It does so by simply replacing 
help in System.out.println("Type '" + CommandWord.HELP + "' if you need help."); with 
CommandWord.HELP.
