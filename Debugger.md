The debugger is rewritten from scratch, It was made to include some [features](#features-list) unavailable on standard debugger.
From the version 0.7.7 xHarbour is supported too.

## How use it ##
First of all, you need the debugger code, it can be done using integrate command **Harbour:Get debugger code**

![Harbour: Get debugger code](https://github.com/APerricone/harbourCodeExtension/raw/master/images/debuggerCode.png)

This file need to be included on your project, and compile all source files with -b(debug info) switch active.

At this point you need to configure the debugger, if no debugger is configured go in the debugger page with  <kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>D</kbd> and press the gear wheel:

![cursor on gear wheel on debug setting](https://github.com/APerricone/harbourCodeExtension/raw/master/images/newConf1.png)

then select harbour, it creates a config file like this:

```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "type": "harbour-dbg",
            "request": "launch",
            "name": "Launch Program",
            "program": "${workspaceRoot}/Program",
            "workingDir": "${workspaceRoot}/",
            "sourcePaths": [
                "${workspaceRoot}"
            ]
        }
    ]
}
```
So:

**type** is the type of the debugger

**request** can be _launch_, meaning the program will be run, or _attach_, meaning the debugger connect on an executing application. The attach is not supported.

**name** needed to identify the debug session, it is possible define more then one configuration on launch.json

**program** is the path of executable 

**workingDir** is the path where start the executable

**sourcePaths** is a list of path where looking for source code

In case of launch.json is already present in your workspace, you need do press "Add configuration..."

![Add configuration position](https://github.com/APerricone/harbourCodeExtension/raw/master/images/debuggerAdd.png)

Then select harbour

![Add configuration menu](https://github.com/APerricone/harbourCodeExtension/raw/master/images/debuggerAdd2.png)

and a configuration like above is created.

## Features list ##
In bold feature unsupported by standard debugger.

| Features      | Harbour | xHarbour |
|---------------|---------|----------|
| **Pause execution** | Done  | Done     |
| Step | Done | Done |
| Step in | Done | Done |
| Step out | Done | Done |
| Watch local   | Done    | Done     |
| Watch Public  | Done    | Done     |
| Watch Private | Done    | Partial<sup id="a1">[1](#f1)</sup>|
| Watch statistics | Done    | Partial<sup id="a2">[2](#f2)</sup> |
| Watch global  |    |  |
| [**Copy expression**](#copy-expression)  |  Done  | Done |
| Object support | Done | Partial<sup id="a3">[3](#f3)</sup> |
| Hash support | Done | Done |
| Breakpoints  | Done    | Done     |
| **Conditional breakpoints** | Done | untested |
| **Hitcount breakpoints** | Done | untested |
| Break on error | Done | |
| Multi thread support | | |

<sup id="f1">1</sup>Only private local are supported, it is an xHarbour limitation. [↩](#a1)

<sup id="f2">2</sup>File level statistics are not supported, It will be fixed. [↩](#a2)

<sup id="f3">3</sup>It does not support hidden and protected, It will be fixed. [↩](#a2)

### copy expression ###
From the 0.7.8 version it is possibile on watch use the commands copy expression and add to watch:

![debug context menu](https://github.com/APerricone/harbourCodeExtension/raw/master/images/copyExpression.png)

that allow to obtain a piece of code that point to this value:

![result](https://github.com/APerricone/harbourCodeExtension/raw/master/images/copyExpression2.png)
