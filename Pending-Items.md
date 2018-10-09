# Pending Items

**Welcome to the pending section of academia wiki! Items listed here will be moved over time to their respective folders.**

## angular, audit, build size, budget

[Medium: How Did Angular CLI Budgets Save My Day And How They Can Save Yours](https://medium.com/@tomastrajan/how-did-angular-cli-budgets-save-my-day-and-how-they-can-save-yours-300d534aae7a)

## javascript, console

list of several other things that can be done in js console other can _log info warn error etc_

[freecodecamp - How you can improve your workflow using the JavaScript](https://medium.freecodecamp.org/how-you-can-improve-your-workflow-using-the-javascript-console-bdd7823a9472?gi=3744bacac30e)

## vscode, chromium, debugger for chrome, linux (ubuntu 18.04)

launch.json configuration:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "chrome",
      "request": "launch",
      "name": "Launch Chromium against localhost",
      "url": "http://localhost:4200/#",
      "webRoot": "${workspaceFolder}/mean-app",
      "runtimeExecutable": "/usr/bin/chromium-browser",
      "runtimeArgs": [
        "--new-Window",
        "-user-data-dir=\"/${workspaceFolder}/DevProfile\"",
        "--remote-debugging-port=9222",
        "--disable-background-networking"
      ]
    }
  ]
}
```

Reference: [Medium link](https://medium.com/@JSantaCL/how-to-debug-an-angular-app-using-vs-code-and-chromium-7eb60b0b0cee)

## chromium/chrome, disable web security (like CORS etc)

`chromium-browser --disable-web-security --user-data-dir="[some directory here]"`

## css, focus, outline

`:focus:not(:focus-visible) { outline: none }`

> Gets rid of the annoying outline for mouse users but preserves it for keyboard users, and is ignored by browsers that don’t support :focus-visible.

Reference: [twitter](https://twitter.com/LeaVerou/status/1045768279753666562)

## angular, forms, validator

Create a stackblitz example to understand the difference between below code and [this example code](https://angular.io/guide/form-validation#custom-validators) in Angular's documentation.

```typescript
export const noPastDate = (control: AbstractControl)" {[key:string]:any} | null => {
  // check here
  return something;
}
```