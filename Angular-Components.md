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

//Its bringing in core Component Class from angular Core library <br>
`import { Component } from '@angular/core';`<br>
 
// this is called component decorator its allows us to add metadata to our component  
// the selector is directive 
<br>
`@Component({`<br>
  `selector: 'app-root',`<br>
  `templateUrl: './app.component.html',`<br>
  `styleUrls: [ './app.component.css' ]`<br>
`})`<br>

<br>
`export class AppComponent  {`<br>
  `name = 'Angular 5 a';`<br>
`}`<br>


