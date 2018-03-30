What is A component 
* The bulk of an Angular Application
* Pieces of UI 
* Includes a class with mehods
* Includes Template
* Bind data from class --> template and  class <-- Template  

Why Use Components 
* Code Organisation
* Break up the UI 
* Contains Properties and Methods
* Promotes Re-usability 
* Better Teamwork 


`import { Component } from '@angular/core';`

`@Component({`
  `selector: 'app-root',`
  `templateUrl: './app.component.html',`
  `styleUrls: [ './app.component.css' ]`
`})`
`export class AppComponent  {`
  `name = 'Angular 5 a';`
`}`


