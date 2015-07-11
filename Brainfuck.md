# CC Brainfuck Wiki

CC Brainfuck is a script for ComputerCraft turtles that can run small brainfuck programs.  
You can download the latest version at [the GitHub page](https://github.com/Yggdrasil128/CCprogs/tree/master/brainfuck).  
  
_Note:_ This wiki assumes that you have some experience with the [Brainfuck language](https://en.wikipedia.org/wiki/Brainfuck).

![Hello World!](https://raw.githubusercontent.com/Yggdrasil128/CCprogs/master/brainfuck/screenshots/helloworld_turtle.png)

## Installing CC Brainfuck on your turtle

Oh, that's easy! Simply go to [the GitHub page](https://github.com/Yggdrasil128/CCprogs/tree/master/brainfuck), copy the pastebin command and run it on your turtle. Done!

## Creating your Brainfuck program

Every CC Brainfuck program is made of Minecraft blocks.  
Every character in a Brainfuck program equals one block.  
Here are all the blocks:  

Character | Block | Command
:-------------: | :-------------: | :-------------:
`+`  | Lime wool | Increment the current cell
`-`  | Red wool | Decrement the current cell
`>`  | White wool | Increment the cell pointer
`<`  | Black wool | Decrement the cell pointer
`[`  | Oak stairs* | Start a loop
`]`  | Oak stairs* | End a loop
`.`  | Torch | Write a character/value to the console
`,`  | **Standing** sign | Read a character/value from the console  
  
*Scroll down to the loop section for more information about loops  
  
Every block that isn't recognized will be skipped.  
To make the interpreter stop at the end of your program place an **obsidian** block.  
  
To build your program simply blace all the blocks in a row and leave the space directly above it free, so the turtle can move freely.  

### Loops

You can build loops by placing oak stairs facing the inside of your loop.  
It's very intuitive. Just look at the example and you will understand how it works.  
  
Example: Loops  
![Example for loops](https://raw.githubusercontent.com/Yggdrasil128/CCprogs/master/brainfuck/screenshots/42l_view.png)  
The related Brainfuck code for this loop would be: `[>++++<-]`  
  
Of course you can put loops inside other loops, too.

### Output

You can use torches to output the value of the current cell to the console.  
Cell values will be printed as [ASCII-chars](http://www.asciitable.com/) by default, but you can change this in the config.  
See the configuration chapter for more information.  
  
Example: Output asterisk
![Example for loops](https://raw.githubusercontent.com/Yggdrasil128/CCprogs/master/brainfuck/screenshots/42_view.png)  
`++++++++++[>++++<-]>++.`  
This program will save 42 to the second cell and output it using a torch.  
  
_Note:_ Since the interpreter ignores every block he doesn't know (including air)  
you have to place an obsidian block at the end of your program to make it stop  
without needing to terminate the interpreter.

## Running your Brainfuck program

Place your turtle on top of the first block of your program.  
The turtle needs to be facing the direction your program goes.  
  
Here's an example program that will output the famous "Hello World!":  
![Hello World!](https://raw.githubusercontent.com/Yggdrasil128/CCprogs/master/brainfuck/screenshots/helloworld_view.png)