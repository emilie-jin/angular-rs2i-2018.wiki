#Préparation : 
##Installation plugin "Vs Code"
1. Angular Essentials
2. AngularDoc for Visual Studio Code
3. Bracket Pair Colorizer
4. Material Icon Theme
5. Beautify
### Enregistrement Automatique (Fichier --> Enregistrement Automatique)

##Installation Angular 
1. install "Angular CLI globally"
`npm install -g @angular/cli`
2. create a new project
`ng new my-app`
3. lancer un projet
`cd my-app
ng serve --open`

!une fois git clone projet, il faut create le fichier "/src/environments/environment.firebase.ts"
- jasmine (karma outil) : un logiciel pour excuter test unitaire dans un navigateur

angular.json --> main --> module pricipale --> premier component
app.module.ts:
* declarations: tous les component
* imports: tous les modules
* providers: service utiliser par ce module et tout les modules children
* bootstrap: premier component utiliser par application


https://angularbayonne2.firebaseapp.com/#/items

creation de module/enum:
1. cli command
`ng generate/g module/m nomDeModule`
`ng g m core`
`ng g m shared`
2. Avec AngularDoc 
open projet "my-app", click droit sur 'app' --> schematics --> module -->donner le nom de module

installation bootstrap : 
`ng add @ng-bootstrap/schematics`


