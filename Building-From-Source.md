## How to build from source and contribute

To begin with, thank you for your consideration to contribute to PrimeNG.

PrimeNG package.json configuration is in distribution mode by default, meaning there are no dependencies defined to run the samples. To build PrimeNG from source and run the showcase locally, follow the instructions below;

[Fork and Clone the Repository](https://help.github.com/articles/cloning-a-repository/)

Your clone has a package.json at the root folder, remove the peerDependencies section and replace it with the following so that the npm can download the required dependencies to run the showcase.

```js
  "dependencies": {
    "@angular/common": "2.0.0-rc.6",
    "@angular/compiler": "2.0.0-rc.6",
    "@angular/compiler-cli": "0.6.0",
    "@angular/core": "2.0.0-rc.6",
    "@angular/forms": "2.0.0-rc.6",
    "@angular/http": "2.0.0-rc.6",
    "@angular/platform-browser": "2.0.0-rc.6",
    "@angular/platform-browser-dynamic": "2.0.0-rc.6",
    "@angular/router": "3.0.0-rc.2",
    "@angular/upgrade": "2.0.0-rc.6",
    "core-js": "^2.4.1",
    "reflect-metadata": "^0.1.3",
    "rxjs": "5.0.0-beta.11",
    "zone.js": "^0.6.17",
    "angular2-in-memory-web-api": "0.0.18"
  },
```

Then run the following commands in order;

* `npm install`
* `typings install`
* `npm start`

A browser window will popup and runs the showcase at http://localhost:3000. After this stage, you may revert the change in package.json above to its original state as it will still run perfectly.

Now you'll be able to make changes to PrimeNG components and hopefully provide pull requests to contribute.