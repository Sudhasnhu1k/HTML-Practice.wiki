Angular Interview Questions 

# Pipes in angular 

It transforms the data. It takes the input and gives us the output.
A) Pure Pipe, B) Impure Pipe

Pure pipes are only executed when the input value changes, while impure pipes are executed on every change detection cycle, regardless of whether the input value has changed.

2. Asyn Pipe
The async pipe is a pipe that essentially does these three tasks: It subscribes to an observable or a promise and returns the last emitted value. Whenever a new value is emitted, it marks the component to be checked. That means Angular will run the Change Detector for that component in the next cycle.

# Directives in angular

Directives are defined as classes that can add new behavior to the elements in the template or modify existing behavior. The purpose of Directives in Angular is to maneuver the DOM, be it by adding new elements to DOM or removing elements and even changing the appearance of the DOM elements.

### Component directive
###Structural directives(ngif, ngswitch, ngFor)
###Attribute directive (ngStyle, ngClass, ngModel)

