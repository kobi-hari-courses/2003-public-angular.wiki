## Day 04 - RxJS Operators and Routing
### Projects:
|     |     |
| --- | --- |
| [fun-with-rxjs-operators](https://github.com/kobi2294/Course-032020-Public-Angular/tree/master/Day%2004/fun-with-rxjs-operators) | Demonstrating RxJS operators | 
| [reactive-colors](https://github.com/kobi2294/Course-032020-Public-Angular/tree/master/Day%2004/reactive-colors) | Practical example of using reactive operators |
| [fun-with-router](https://github.com/kobi2294/Course-032020-Public-Angular/tree/master/Day%2004/fun-with-router) | First introduction to the router |
| [movies-app](https://github.com/kobi2294/Course-032020-Public-Angular/tree/master/Day%2004/movies-app) | Practical example of using router, parameters and guards |
| [ex3-questions-app](https://github.com/kobi2294/Course-032020-Public-Angular/tree/master/Day%2004/ex3-questions-app) | Solution to exercise practicing RxJS and Router |

### Introduction to `RxJS` operators
* We talked about the concept of operators in math, strings and arrays
* We understood that RxJS operators create observables. 
* We saw 3 documentation web sites that serve as reference guide for reactive operators
    * [ReactiveX docs](http://reactivex.io/)
    * [RxJS docs](https://rxjs-dev.firebaseapp.com/)
    * [Rx Marbles](https://rxmarbles.com/)
* We covered some simple operators
    * [map](https://rxjs-dev.firebaseapp.com/api/operators/map)
    * [from](https://rxjs-dev.firebaseapp.com/api/index/function/from)
    * [interval](https://rxjs-dev.firebaseapp.com/api/index/function/interval)
    * [filter](https://rxjs-dev.firebaseapp.com/api/operators/filter)
    * [take](https://rxjs-dev.firebaseapp.com/api/operators/take)
    * [takeLast](https://rxjs-dev.firebaseapp.com/api/operators/takeLast)
    * [skip](https://rxjs-dev.firebaseapp.com/api/operators/skip)
    * [skipLast](https://rxjs-dev.firebaseapp.com/api/operators/skipLast)
    * [merge](https://rxjs-dev.firebaseapp.com/api/index/function/merge)
* We created an example that uses observable to convert user search keyword into a list of matching results (Colors)
* We Understood that the `map` operator cannot be used when we apply an asyncronous function on each event because it creates an Observable of Promises
* We saw how to use `mergeMap` and `SwitchMap` as asynchronous alternative for map when using async projections
* We understood the difference between [mergeMap](https://rxjs-dev.firebaseapp.com/api/operators/mergeMap) and [switchMap](https://rxjs-dev.firebaseapp.com/api/operators/switchMap)

### Introduction to routing
* How to use the router by importing the router module
* How to configure the router using `RouterModule.forRoot`
* We created a navigation bar using the `RouterLink` directive instead of `href`
* We saw how to mark the current page in the nav bar by using the `RouterLinkActive` directive and some CSS
* We saw how to divide our app into modules, specifically how to create a routing module to encapsulate navigation logic

### Advanced routing
* We saw how to pass parameters to a routed component
* We saw how to use RxJS to create a component that responds to parameters change
* We saw how to create a guard that communicates with the authentication service to prevent entering a page without login in first
* We saw how to make the guard and authentication service, play together to allow redirecting to the desired page after login

### Class Exercise 3 - RxJS and Routing
[Here it is...](https://github.com/kobi2294/Course-032020-Public-Angular/wiki/Exercise-3-Questions-App)

