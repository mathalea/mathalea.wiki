Configuration pour tester du JS pur et mathAlea :
```javascript
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [

        {   "name": "Tests JS Pure",
            "type": "node",
            "request": "launch",
            "program": "${file}", // Lance le débugger sur le fichier sur lequel on est en train de travailler

        /**
            "cwd": "${workspaceFolder}\\testsJS", // current working directory : Ça permet d'écrire directement
            // "program": "testClassPerteDuThis.js" au lieu d'être obligé d'écrire "program": "${workspaceFolder}\\testsJS\\testClassPerteDuThis.js"
            "program": "testClassPerteDuThis.js"
        */
        },
          {
            "name": "mathAlea",
            "type": "pwa-chrome",
            "request": "launch",
            "url": "http://localhost:8080/mathalea.html",
            "webRoot": "${workspaceFolder}"
        }
    ]
}
```