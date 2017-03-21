## How to build from source and contribute

To begin with, thank you for your consideration to contribute to PrimeNG.

PrimeNG package.json configuration is in distribution mode by default, meaning there are no dependencies defined to run the samples. To build PrimeNG from source and run the showcase locally, follow the instructions below;

[Fork and Clone the Repository](https://help.github.com/articles/cloning-a-repository/)

Your clone has a package.json at the root folder, add the following dependencies section so that the npm can download the required files to run the showcase.

```js
  "dependencies": {
      "@angular/common": "4.0.0-rc.5",
      "@angular/compiler": "4.0.0-rc.5",
      "@angular/core": "4.0.0-rc.5",
      "@angular/forms": "4.0.0-rc.5",
      "@angular/http": "4.0.0-rc.5",
      "@angular/platform-browser": "4.0.0-rc.5",
      "@angular/platform-browser-dynamic": "4.0.0-rc.5",
      "@angular/router": "4.0.0-rc.5",
      "@angular/animations": "4.0.0-rc.5",
      "core-js": "^2.4.1",
      "rxjs": "^5.2.0",
      "zone.js": "^0.7.7"
  },
```

Then run the following commands in order;

* `npm install` - Downloads the dependencies
* `gulp build`  - Creates resource bundle for css
* `npm start`   - Runs the development server

Navigate to http://localhost:8080/

Now you'll be able to make changes to PrimeNG components and hopefully provide pull requests to contribute.