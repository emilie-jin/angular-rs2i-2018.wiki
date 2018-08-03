## Icon
Installation fontawesome : <br/>
  `npm install @fortawesome/fontawesome-svg-core`<br/>
  `npm install @fortawesome/free-solid-svg-icons`<br/>
  `npm install @fortawesome/angular-fontawesome`<br/>

Utilisation Icon 'fontawesome'
1. creer un module pour icon et export le module.
2. dans le module on va utliser icon, on import le module
3. dans le component on va utliser icon, on import le icon qu'on veut
4. dans html ajouter icon `<fa-icon [icon]="faEdit"></fa-icon>`

##ReactiveForm
1. creation component from-reactive
2. import ReactiveFormsModule dans module besoin (pour nous shared) : 
`import { ReactiveFormsModule } from '@angular/forms'`
3. create a FormGroup avec FormBuilder
