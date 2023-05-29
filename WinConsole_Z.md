There exists a console window in Zouna games that is presumably used during development to help debug and run commands. This window has a number of tabs and a text field to enter commands. Much of the functionality of this window has been stripped in FUEL. The class used to handle this window is called `WinConsole_Z`.

The [win_console.js](https://gist.github.com/widberg/60b1eb66ee0d5fad6215dabb14a4b438#file-win_console-js) agent for [Frida](https://frida.re/) can be used to unlock this functionality in FUEL. This agent can be run the same way the [atk](https://github.com/widberg/atk) agent is run. The addresses, offsets, and flags at the top of the file can be edited to work with other games.

## System Infos

![System Infos](https://i.imgur.com/dLu1tB1.png)

## Message

In earlier games, this window showed log text and command output. In FUEL this logging output has been stripped from the release build.

![Message](https://i.imgur.com/EnI9Nfr.png)

## Script

![Script](https://i.imgur.com/B7tsvVo.png)

## Memory

![ Memory](https://i.imgur.com/DgcChxj.png)
