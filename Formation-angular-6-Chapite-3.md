##Routing : 
1. Il faut garder le `<base href="/">` dans index.html 
2. création module `app-routing` sortir le `app-routing.module.ts` et mettre dans la racine de `app`
3. Import RouterModule et Routes dans `app-routing.module.ts` : 
`import { RouterModule, Routes } from '@angular/router';`
4. création des components qu'on besoin (home; login; pageNotFound, etc)
5. configuration des routs: <br/>
`const appRoutes: Routes = [ ` <br/>
`  { path: 'crisis-center', component: CrisisListComponent },`<br/>
`  { path: 'hero/:id',      component: HeroDetailComponent },`<br/>
`  {`<br/>
`    path: 'heroes',`<br/>
`    component: HeroListComponent,`<br/>
`    data: { title: 'Heroes List' }`<br/>
`  },`<br/>
`  { path: '',`<br/>
`    redirectTo: '/heroes',`<br/>
`    pathMatch: 'full'`<br/>
`  },`<br/>
`  { path: '**', component: PageNotFoundComponent }`<br/>
`];`<br/>
les paths sont onbjet;

6. dans la decorator de `@NgModule` import notre `RouterModule`<br/>
`RouterModule.forRoot(`<br/>
`      appRoutes,`<br/>
`      { enableTracing: true } // <-- debugging purposes only`<br/>
`    )`<br/>

7. on va utiliser directive `<router-outlet></router-outlet>`
en dessous de ce balise, il va afficher les component concerné
exemple : app.compopnent.html : <br/>
`<app-nav></app-nav>`<br/>
`<router-outlet></router-outlet>`<br/>

8. dans `app.module.ts` importer `AppRoutingModule`

9. modifier `nav-component.html` , ajouter attribut `routerLink="/crisis-center" routerLinkActive="active"`

10. dans `share.module.ts` importer `AppRoutingModule`

11. dans `Appmodule` ajouter dans la constructor un console pour indiquer tous les paths <br/>
`constructor(router: Router) {`<br/>
`    console.log('Routes: ', JSON.stringify(router.config, undefined, 2));`<br/>
`  }`<br/>

Child Route configuration : 
* https://angular.io/guide/router#child-route-configuration

* Bonne pratique : 
* chaque module a son propos routing 

Lazy Loading route configuration: 
https://angular.io/guide/router#milestone-6-asynchronous-routing

precharger component ( prelodingStrategy) : 
`preloadingStrategy: PreloadAllModules,`

## formulaire
1. `<form novalidate>` novalidate: pas de validation par navigateur

2. Type de formulaire: template-driven forms/reactive forms

3. Template-driven Validation Forms:<br/>
  **  angular va creation une l'instance de formulaire en `#nomFom="ngForm#` <br/>
  **  `(ngSubmit)="process()#` c'est une fonction une fois submit notre formulaire <br/>
  **  two way binlding :[()] <banana in box> exemple : `[(ngModel)]` <br/>
  **  ne oublier pas import dans le module.ts actuelle <br/>

4. $event.stopPropagation() pour excuter la méthod sans excuter la méthod parent