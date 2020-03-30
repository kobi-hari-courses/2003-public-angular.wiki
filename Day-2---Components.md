## Day 2 - Components
### Projects:
|     |     |
| --- | --- |
| [notepad](https://github.com/kobi2294/Course-032020-Public-Angular/tree/master/Day%2002/notepad) | Demonstrating selection, and components input and output |
| [ex2-pop-quiz](https://github.com/kobi2294/Course-032020-Public-Angular/tree/master/Day%2002/ex2-pop-quiz) | The solution to the class exercise practicing components |
| [fun-with-components](https://github.com/kobi2294/Course-032020-Public-Angular/tree/master/Day%2002/fun-with-components) | Using ng-content in components |

### Introduction to Grid Layout
* We have seen the Grid layout, and how to use it to create modren responsive UI layout
* We have seen how to declare grid lines using `grid-template-rows` and `grid-template-columns` on the container
* We have seen how to place grid children on a specific row or columns using `grid-row` and `grid-column` properties
* for more information, see the [complete guide to grid on CSS TRICKS](https://css-tricks.com/snippets/css/complete-guide-grid/): 
* Learn Grid by playing a game: [Grid Garden](https://cssgridgarden.com/)

### The notepad app
* We have created a responsive layout using css grid
* We have created a view model holding the lists of colors, fonts and sizes and the selected item in each array
* We have added actions that modify the selected color, font and size
* We have created a list of items in the HTML, and allowed to select color, size and font
* We have used fancy CSS to decorate it and make the app look nice
* We have learned about [class.XXX] and [style.XXX] directives

### Class Exercise 2 - Pop Quiz
* See the details of the exercise here: [Exercise 2 - Pop Quiz](https://github.com/kobi2294/Mataf/wiki/Exercise-1---Pop-Quiz)
* See the solution here: [pop-quiz](https://github.com/kobi2294/Course-032020-Public-Angular/wiki/Exercise-2-Pop-Quiz)

### Componantization of the notepad component
* We agreed that writing full scale applications in one component is difficult to maintain, which is why angular was built to support multi-component applications
* We created a `title-presneter` component that presents a title
* We have used the `@Input` Decorator to add input properties that may be passed through the HTML
* We saw the difference between passing data using `[prop]="expression"` syntax and `prop="text"` syntax. Where the first is used to bind data from the view model, and the second is used to pass a hard coded string.
* We used the cli to auto-generate components using `ng g c components/component-name`. See more details [Here](https://angular.io/cli/generate#component)
* We used the `@Output` Directive and the `EventMitter<T>` class to create our own events and raise them in our components
* We used the `(event)="action()"` Syntax to respond to an event in the container component
* We used the `$event` keyword to access event data

### Using ng-content in our components
* We created the [Fun With Components](https://github.com/kobi2294/Course-032020-Public-Angular/tree/master/Day%2002/fun-with-components) project. 
* We have created an expander component that displays a header and a content, and allows to toggle the content visibility.
* We used `<ng-content>` to inject the content into the template
* We used `<ng-content select="selector">` syntax to inject specific parts of the content into our template
* We used the `<ng-content select="[attribute]">` syntax to select content parts by attribute
* We used the `@ContentChild` Decorator to inject child component to it's parent and apply logic to it.
* We also saw the `@ViewChild` Decorator to inject an element from the view (template) to the typescript class

### Homework
* Attached is a presentation and a video that present an exercise and its solution
* [The presentation](https://www.dropbox.com/s/rkhx8ge3lj5um6t/Description.pptx?dl=0)
* [The Video](https://www.dropbox.com/s/8ybqibl7geul9bm/Solution.mp4?dl=0)

Good Luck :-)

### Next week, we will
* Learn about angular Dependency Injection
* Learn how to build services
* Learn how to develop asynchronous code in JS using Promises
* Get introduced to RxJS (!!!) - probably the most important part of the course

