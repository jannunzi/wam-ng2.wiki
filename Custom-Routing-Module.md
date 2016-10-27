## Generating Routes

Since generating routes had been disabled in [angular-cli](https://github.com/angular/angular-cli) at the time the development on WebAppMaker FE began, we'll be creating our own custom Routing Module using the new official [Angular Router](https://angular.io/docs/ts/latest/guide/router.html) provided by https://angular.io/

The router module has been setup in the `app` folder that lives in `src` folder of our app's folder structure in the file `app-routing.module.ts`:

```javascript
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';

const routes: Routes = [];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule],
  providers: []
})
export class WAMRoutingModule { }
```

All of our routes will be configured as JSON objects in the `const routes: Routes` array. For instance, if we have a `HomeComponent` in our app that lives in the `app` folder and pertains to url path `/home`, the above code will be modified as:

```javascript
import { HomeComponent } from './home'

const routes: Routes = [
  { path: '/home', component: HomeComponent }
];
```