Angular Interview Questions 

### 1. Pipes in angular     [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

It transforms the data. It takes the input and gives us the output.
A) Pure Pipe, B) Impure Pipe

Pure pipes are only executed when the input value changes, while impure pipes are executed on every change detection cycle, regardless of whether the input value has changed.

2. Asyn Pipe
The async pipe is a pipe that essentially does these three tasks: It subscribes to an observable or a promise and returns the last emitted value. Whenever a new value is emitted, it marks the component to be checked. That means Angular will run the Change Detector for that component in the next cycle.

###  2. Directives in angular [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Directives are defined as classes that can add new behavior to the elements in the template or modify existing behavior. The purpose of Directives in Angular is to maneuver the DOM, be it by adding new elements to DOM or removing elements and even changing the appearance of the DOM elements.

#### Component directive
#### Structural directives(ngif, ngswitch, ngFor)
#### Attribute directive (ngStyle, ngClass, ngModel)

### 2.1 Decorators  [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Decorators are a TypeScript feature that allows us to add metadata to classes, properties, and methods. Angular makes extensive use of decorators to define components, services, directives, pipes, and modules.
Here are some of the most commonly used decorators in Angular:
@Component(): - This decorator defines a class as an Angular component.

@Injectable(): - This decorator defines a class as an Angular service.
@Directive(): - This decorator defines a class as an Angular directive.
@Pipe(): - This decorator defines a class as an Angular pipe.
@NgModule(): - This decorator defines a class as an Angular module.

### 3. forEach() Method:  [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

purpose: forEach() is used for iterating over each element of an array and performing a specified operation or side effect (such as printing or modifying the elements) for each item in the array.

Return Value:forEach() does not return a new array. It returns undefined. It is primarily used for its side effects, like updating variables outside the loop or making changes to the array elements in place.

### 4. map() Method:   [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Purpose: map() is used for creating a new array by applying a function to each element in the original array. It transforms the elements of the array and returns a new array with the transformed values.

Return Value: map() returns a new array containing the results of applying the specified function to each element in the original

map returns an array with the same length, filter as the name implies, it returns an array with less items than the original array. reduce returns a single value (or object) find returns the first items in an array that satisfies a condition.

### 5. **Deep Copy and Shallow Copy** [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

A deep copy means that all of the values of the new variable are copied and disconnected from the original variable.

A shallow copy means that certain (sub-) values are still connected to the original variable. To really understand copying, you have to get into how JavaScript stores values.

### 6. Temporal zone[^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Temporal Dead Zone is the period of time during which the let and constant declarations cannot be accessed. Temporal Dead Zone starts when the code execution enters the block which contains the let or const declaration and continues until the declaration has executed.

### 7. Local session and session storage in JavaScript?   [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Session Storage is similar to localStorage; the difference is that while data in localStorage doesn't expire, data in sessionStorage is cleared when the page session ends. Whenever a document is loaded in a particular tab in the browser, a unique page session gets created and assigned to that particular tab.

### 8. Debounce vs throttle rxjs. [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Debouncing is a technique used to ensure that a function is not called repeatedly in a short period, typically by delaying its invocation until after a certain time has elapsed since the last invocation.

Throttling is a technique used to limit the rate at which a function is called, typically by ensuring that it is called at most once per specified interval, regardless of how many times it is invoked.


### 9. **Slice vs Splice.** [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Slice is used to get a new array from the original array whereas the splice is used to add/remove items in the original array. The changes are not reflected in the original array in the case of slice and in the splice, the changes are reflected in the original array.

### 10. Settimeout or promise will in javascript. [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Promises have a higher priority in the event loop queue compared to setTimeout callbacks. In other words, if a promise and a setTimeout callback are both scheduled at the same time, the promise will always execute first.

### 11. Sharing data between **sibling components**:   [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Sharing data between siblings can be done by using points 1 and 2. First share data between the child to parent using output decorator and EventEmitter. Once received data in the parent component share it with another child component using Input decorator. So siblings can talk to each other via parent components

### 12. There are 5 different ways to implement data communication in angular 
[^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)
Parent to child component using - @Input() decorator
Child to the parent component using  - @Output() decorator
Sharing data between sibling.  components using both @Input() & @Output() decorators

Sharing data using ViewChild() - decorator
Sharing data between not related components using Shared Service

### 13. Subject in angular and type of it? [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

The Subjects are special observable which acts as both observer & observable. They allow us to emit new values to the observable stream using the next method. All the subscribers, who subscribe to the subject will receive the same instance of the subject & hence the same values

1.Subject No initial value or replay available
2. BehaviouralSubject requires an initial value and emits current values to new subscribers
3. AsyncSubject Emits latest values to subscribers on completion of the async task
4. ReplaySubject replays a specified number of last values to new subscribers

### 14. Guard in angular?  [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Here are some types of Angular
guards:
CanActivate,
CanActivateChild,
CanLoad, CanDeactivate
Resolve

CanActivate: This guard is used to determine if a user can activate a route.

CanDeactivate: This guard is used to determine if a user can deactivate a route.

CanLoad: This guard is used to determine if a module can be loaded.


### 15. **For in** and for of. [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

The main difference between them is in what they iterate over. The for...in statement iterates over the enumerable string properties of an object, while the for... of statement iterates over values that the iterable object defines to be iterated over

### 16.** JSON and JSON Stringify** 
JSON.parse() [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)


JSON.parse() takes a JSON string and transforms it into a JavaScript object.
let userStr ='{"name":"Sammy","email","plan":"Pro"}';
let userObj = JSON.parse(userStr);
console.log(userObj);

JSON.stringify() takes a JavaScript object and transforms it into a JSON string



### 17. Reactive Form and  template driven from [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Template-Driven Forms rely on Angular directives within the HTML template, offering simplicity for small-scale applications. On the other hand, Reactive Forms provide a programmatic approach, empowering developers with dynamic control over complex forms in Angular applications.

### 18. **Singleton classes**? [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Singleton classes are classes that have only one instance across the application lifecycle. In Angular, services are singleton by default when provided in the root injector.

### Multiple APIs simultaneously, and how will you configure them? [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)
Using forkJoin from RxJS, you can call multiple APIs and wait for all of them to complete.

Example:

import { forkJoin } from 'rxjs';
import { HttpClient } from '@angular/common/http';

export class AppComponent {
  constructor(private http: HttpClient) {}

  fetchData() {
    const api1 = this.http.get('https://api.example.com/data1');
    const api2 = this.http.get('https://api.example.com/data2');

    forkJoin([api1, api2]).subscribe(([data1, data2]) => {
      console.log('Data from API 1:', data1);
      console.log('Data from API 2:', data2);
    });
  }
}

### 19. API Call one after another- RxJS Operators[^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)


switchMap:

Cancels the previous API call if a new one is triggered.
Use when you only care about the latest API request.

mergeMap:

Allows multiple API calls to run concurrently.
Use when you need results from all API calls, even if they overlap.

concatMap:

Executes API calls sequentially, waiting for the previous one to complete before starting the next.
Use when strict sequential execution is required.