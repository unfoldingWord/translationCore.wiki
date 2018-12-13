# The main process

To set up debugging for the main process check out this article https://electron.rocks/debugging-electron-in-vs-code/

# The render process

1. Install the "Debugger for Chrome" plugin.
2. Add this argument at the end of the run command in package.json ` -remote-debugging-port=9222`
3. Add the following debug configuration to VSC:
```json
 {
    "version": "0.2.0",
        
    "configurations": [
        {
            "type": "chrome",
            "request": "attach",
            "name": "Attach to Chrome",
            "port": 9222,
            "webRoot": "${workspaceFolder}"
        }
    ]
}
```
4. add a breakpoint to your code
5. start the app with `npm start`
6. attach the debugger from within VSC.

below is a demonstration:

![demo](https://user-images.githubusercontent.com/166412/49907050-5f40da00-fe29-11e8-9067-def89076d6a9.gif)