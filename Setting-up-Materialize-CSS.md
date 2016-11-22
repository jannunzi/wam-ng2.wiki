Prerequisites to use Materialize CSS with the app:
* [jQuery Package](https://www.npmjs.com/package/jquery)
```bash
npm install jquery@^2.2.4 --save
```

In order to get `MaterializeModule` and `MaterializeDirective` working with the app install packages:
* [materialize-css](https://www.npmjs.com/package/materialize-css)
```bash
npm install materialize-css --save
```
* [angular2-materialize](https://www.npmjs.com/package/angular2-materialize) 
```bash
npm install angular2-materialize --save
```

Add the scripts in `angular-cli.json`:  
```javascript
"scripts": [
    "../node_modules/jquery/dist/jquery.js",
    "../node_modules/materialize-css/dist/js/materialize.js"
],
```

Import **Material Icons** in the header of `index.html`:
```html
<link href="http://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
```

Import `MaterializeModule` in `app.module.ts`:
```javascript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { HttpModule } from '@angular/http';

import { WAMRoutingModule } from './app-routing.module';
import { MaterializeModule } from "angular2-materialize";

import { AppComponent } from './app.component';
import { LoginComponent } from './login/login.component';

@NgModule({
  declarations: [
    AppComponent,
    LoginComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    HttpModule,
    WAMRoutingModule,
    MaterializeModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

Customize the **theme** of your app quickly using **Sass**. Create a file, say `wam-theme.scss` at the top-level of your source folder i.e. `src` in this case, and add these lines for eg. to change the **color theme** of your app:
```css
/* This must be included to use the included variables and the color function */
@import "../node_modules/materialize-css/sass/components/color";
$primary-color: color("indigo", "base");
$secondary-color: color("blue", "lighten-1");

$roboto-font-path: "../node_modules/materialize-css/fonts/roboto/"; /* This is needed so the materialize.scss file can load the font */
@import "../node_modules/materialize-css/sass/materialize";
```
Then add the styles file - `wam-theme.scss` - in `angular-cli.json`:
```javascript
"styles": [
    "styles.css",
    "wam-theme.scss"
],
```




