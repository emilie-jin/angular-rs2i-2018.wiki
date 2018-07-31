rappelle:
1. nouveauté version 6 : 
 `ng add`

2. export: component/module 

Nouveau : 
1. création componentList
console : `ng g component items/components/list`

2. ngOnInit : cycle de vie d'un component ou d'une directive/
document : `https://angular.io/guide/lifecycle-hooks`
(plusieurs cycle de vie n'existe pas dans une directive, par exemple : ngAfterViewInit)

3. directive : 
*  directive de compenent
*  directive de attribut
*  directive de structure
*  directive personnel

4. CSS : 1rem : 1 fois la taille du marigateur ( 1 fois = 16px)
balise margin par defaut: 1em ( 1 fois font-size de balise)
la fusion demarche de css : choisir le plus grand valeur

5. CSS selector : simple/class/attribut/sedo selector/selector id/attribut style/
il faut choisir le poids plus léger

|selector |!important| attribut style | selector ID | sedo selector| class attribut| simple | poid|
|---------|----------|----------------|-------------|--------------|---------------|--------|-----|
|h1|0|0|0|0|0|1|poids|
|.tata[src]|0|0|0|0|1|0|poids|
|a:hover|0|0|0|1|0|0|poids|
|#toto|0|0|1|0|0|0|poids|
|attribut style|0|1|0|0|0|0|poids|
|!important|1|0|0|0|0|0|poids|
|#yeye|0|0|1|0|0|0|poids|
|div[id="yeye"]|0|0|0|0|1|0|poids|

6. deplacer paramètre @Input (decoration)
* item = "cmd" string cmd
* [item] = "cmd" objet cmd

7. ng-container pour éviter faire des boucle de class "container"

7. creation directive
`ng g directive shared/directives/state`
utilisation : `[appState]="item.state" `

8. supprimer les accent d'un string
`state.normalize('NFD').replace(/[\u0300-\u036f]/g, "")`

9. supprimer tous les espace d'un string 
`state.replace(/ /g,'')`

10. list event angular : 
* (focus)="myMethod()"
* (blur)="myMethod()" 
* (submit)="myMethod()"  
* (scroll)="myMethod()"

* (cut)="myMethod()"
* (copy)="myMethod()"
* (paste)="myMethod()"

* (keydown)="myMethod()"
* (keypress)="myMethod()"
* (keyup)="myMethod()"

* (mouseenter)="myMethod()"
* (mousedown)="myMethod()"
* (mouseup)="myMethod()"

* (click)="myMethod()"
* (dblclick)="myMethod()"

* (drag)="myMethod()"
* (dragover)="myMethod()"
* (drop)="myMethod()"

11. action de changement dans angular: 
* events( par exemple: click)
* observer (ajouter / modifier un element d'un observer)
* @Input() (une fois input changer)