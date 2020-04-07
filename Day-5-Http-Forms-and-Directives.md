## Day 05 - Http Client, Reactive Forms and Custom Directives
### Projects:
|     |     |
| --- | --- |
| [tv-maze](https://github.com/kobi2294/Course-032020-Public-Angular/tree/master/Day%2005/tv-maze) | Demonstrating the `HttpClientModule` | 
| [fun-with-forms](https://github.com/kobi2294/Course-032020-Public-Angular/tree/master/Day%2005/fun-with-forms) | Demonstrating Reactive Forms, Validation, Async validations, Form Controls and Form Groups |
| [fun-with-directives](https://github.com/kobi2294/Course-032020-Public-Angular/tree/master/Day%2005/fun-with-directives) | Demonstrating custom element directives |

### Introduction to Http in Angular
* We talked about the structure of Http Request - Verb, URL, Header, Body
* We talked about the various types of verbs: 
    * `GET` to query a single or a list of objects
    * `POST` to add a new object
    * `PUT` to update an entire existing object
    * `DELETE` to delete an existing object or list of objects
    * `PATCH` to modify a part of an existing object (several fields only)
* We saw how to use **Postman** To test web APIs
* We used `HttpClientModule` to provide our services with the `HttpClient` service
* We used the `HttpClient` Service to create web requests to an online api called [TV Maze](https://www.tvmaze.com/api)
* We saw that the `HttpClient` methods all return Observables
    * Which means that no request happens until we subscribe
    * Which also means that if we subscribe 3 times, we run the request 3 times...
* We saw that it is preferable to use the `toPromise` operator, to convert the observable to promise.
* We saw that the `async pipe` also works with promises...
* We saw how to use sites like [QuickType](https://app.quicktype.io/) to automatically generate model for json data

### Introduction to Reactive Forms
* We have seen how to start using angular reactive forms by incorporating `FormsModule` and `ReactiveFormsModule`
* We have constructed instances of `FormControl` to manage specific fields
* We have connected the input elements to the managing `FormControl` using the `[FormControl]` directive
* We have grouped the form controls into a single `FormGroup` and used its method and properties to collectively manage all the form controls together
* We have used the css classes `ng-valid`, `ng-invalid`, `ng-touched`, `ng-dirty` to highlight invalid fields. 
* We have used the `valid` and `invalid` properties of the form group to control the ability to submit the data
* We have used the `.value` property to get the value of a form control, or a complete object.
* We have used the `.errors` property to present error information to the user
* We have seen how to create nested objects using a nested `FormGroup`
* We have seen how to create custom validators and custom async validators

### Introcution to Element Directives
* We talked about what is a directive and how it works internaly
* We talked about `ElementRef` and how to pass it to the directive and use it to change the properties of the host
* We talked about the Renderer and why it is needed
* We talked about how to use `HostBinding` to affect the host properties
* We talked about `HostListerner` and how to use it to register to host events
* We talked about how to pass event data to `HostListener` functions
* We talked about how to pass inputs to the directives
* We talked about how to use the shortcut syntax for inputs that have the same name as the directive
* We talked about the `selector` property and the fact that we can use any CSS selector to select the directive