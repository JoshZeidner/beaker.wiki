To configure the Javascript debugger follow these steps.

1. add the debugger flag to the CLI evocation in /build/tasks/start-cli.js

 change the line   

`  childProcess.spawn(electron, [NODE_FLAGS, './app'], {`

 to

``  childProcess.spawn(electron, [NODE_FLAGS, '--inspect=5858', './app'], {``

2. start your engines

 npm start

3. Open the Javascript Debugger

 browse to `chrome://inspect`

 you should see this

![](https://i.imgur.com/o7S5wkE.png)

4. Open the NPM debugger by clicking "inspect"


