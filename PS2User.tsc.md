The file `PS2User.tsc` in the root game directory is able to be run on demand while the game is running by using a key combination when the `EnableL2R2` debug flag is enabled. By default, this debug flag is disabled, but it can be toggled by running the command `EnableL2R2`. Despite the file having PS2 in the name, this can work on any platform. This command is famously seen commented out in the `usergame.tsc` file in the root game directory. The part of the `usergame.tsc` file that contains this command is

```java
// !!!!! To be removed for final submission !!!!!
//EnableL2R2
//EnableDebugViewport
//epm on
//adhud

//cheatcode
EnableDebugTools
// **********************************************
```

On PC, the `PS2User.tsc` file does not exist but it can be created manually and the game will load it when necessary. To run the script on PC one must hold down the left and right shift and control keys at the same time. My keyboard is unable to hold down all four of these keys at the same time. The [Key-Test Keyboard test online tool](https://en.key-test.ru/) can be used to test if your keyboard can hold down all four of these keys simultaneously.

On consoles, it is presumed that one must hold down the trigger buttons on the controller due to the command name.
