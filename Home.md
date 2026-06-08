Angular Interview Questions 

### 1. Pipes in angular [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

It transforms the data. It takes the input and gives us the output.
A) Pure Pipe, B) Impure Pipe

Pure pipes are only executed when the input value changes, while impure pipes are executed on every change detection cycle, regardless of whether the input value has changed.

2. Asyn Pipe
The async pipe is a pipe that essentially does these three tasks: It subscribes to an observable or a promise and returns the last emitted value. Whenever a new value is emitted, it marks the component to be checked. That means Angular will run the Change Detector for that component in the next cycle.

### 2. Angular App Work [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)


Angular Project Workflow (Simplified)</strong></h3><p data-start="135" data-end="217">An Angular project is structured and follows a defined flow. Here’s how it starts:</p><ol data-start="219" data-end="504"><li data-start="219" data-end="504"><strong data-start="222" data-end="258">Configuration (The Start Point):</strong><ul data-start="264" data-end="504"><li data-start="264" data-end="362">The <code data-start="270" data-end="284">angular.json</code> file is the first thing the Angular CLI (command-line interface) refers to.</li><li data-start="366" data-end="504">This file tells Angular where the main file (<code data-start="413" data-end="422">main.ts</code>) is located and includes other configurations like styles, scripts, and assets.</li></ul></li></ol><hr data-start="506" data-end="509"><ol start="2" data-start="511" data-end="908"><li data-start="511" data-end="908"><strong data-start="514" data-end="547">Main Entry Point (<code data-start="534" data-end="543">main.ts</code>):</strong><ul data-start="553" data-end="908"><li data-start="553" data-end="649">The project starts from the <code data-start="583" data-end="592">main.ts</code> file, which is the <strong data-start="612" data-end="627">entry point</strong> of the application.</li><li data-start="653" data-end="830">Here, Angular sets up the environment for the app to run in the browser using the line:<pre class="!overflow-visible" data-start="750" data-end="830"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-[5px] h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">typescript</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy code</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-typescript"><span><span class="hljs-title function_">platformBrowserDynamic</span>().<span class="hljs-title function_">bootstrapModule</span>(<span class="hljs-title class_">AppModule</span>);
</span></code></div></div></pre></li><li data-start="834" data-end="908">This line tells Angular to load the <strong data-start="872" data-end="887">root module</strong>, called <code data-start="896" data-end="907">AppModule</code>.</li></ul></li></ol><hr data-start="910" data-end="913"><ol start="3" data-start="915" data-end="1198"><li data-start="915" data-end="1198"><strong data-start="918" data-end="948">Root Module (<code data-start="933" data-end="944">AppModule</code>):</strong><ul data-start="954" data-end="1198"><li data-start="954" data-end="1026">The <code data-start="960" data-end="971">AppModule</code> is where the core of the application comes together.</li><li data-start="1030" data-end="1198">It declares all the components of the application, imports necessary Angular modules (like <code data-start="1123" data-end="1138">BrowserModule</code>), and bootstraps the <strong data-start="1160" data-end="1178">root component</strong> (<code data-start="1180" data-end="1194">AppComponent</code>).</li></ul></li></ol><hr data-start="1200" data-end="1203"><ol start="4" data-start="1205" data-end="1549"><li data-start="1205" data-end="1549"><strong data-start="1208" data-end="1244">Root Component (<code data-start="1226" data-end="1240">AppComponent</code>):</strong><ul data-start="1250" data-end="1549"><li data-start="1250" data-end="1325">The <code data-start="1256" data-end="1270">AppComponent</code> acts as the <strong data-start="1283" data-end="1297">foundation</strong> for the application’s UI.</li><li data-start="1329" data-end="1477">It has:<ul data-start="1346" data-end="1477"><li data-start="1346" data-end="1415">A <strong data-start="1350" data-end="1362">selector</strong> (e.g., <code data-start="1370" data-end="1382">&lt;app-root&gt;</code>) that is used in <code data-start="1400" data-end="1412">index.html</code>.</li><li data-start="1421" data-end="1477">A <strong data-start="1425" data-end="1437">template</strong> (HTML structure) and optional styles.</li></ul></li><li data-start="1481" data-end="1549">This is the first component Angular loads and renders on the page.</li></ul></li></ol><hr data-start="1551" data-end="1554"><ol start="5" data-start="1556" data-end="1876"><li data-start="1556" data-end="1876"><strong data-start="1559" data-end="1588">Host File (<code data-start="1572" data-end="1584">index.html</code>):</strong><ul data-start="1594" data-end="1876"><li data-start="1594" data-end="1680">The <code data-start="1600" data-end="1612">index.html</code> file is the single HTML file that Angular uses to render the app.</li><li data-start="1684" data-end="1770">The <code data-start="1690" data-end="1702">&lt;app-root&gt;</code> tag, which is the selector of the <code data-start="1737" data-end="1751">AppComponent</code>, is placed here.</li><li data-start="1774" data-end="1876">When Angular runs, it replaces <code data-start="1807" data-end="1819">&lt;app-root&gt;</code> with the actual content defined in <code data-start="1855" data-end="1875">app.component.html</code>.</li></ul></li></ol><hr data-start="1878" data-end="1881"><ol start="6" data-start="1883" data-end="2140"><li data-start="1883" data-end="2140"><strong data-start="1886" data-end="1907">Rendering the UI:</strong><ul data-start="1913" data-end="2140"><li data-start="1913" data-end="2031">Once all the components, styles, and scripts are loaded, the browser displays the content of <code data-start="2008" data-end="2028">app.component.html</code>.</li><li data-start="2035" data-end="2140">This is where Angular takes over to manage data binding, event handling, and dynamic updates in the UI.</li></ul></li></ol><hr data-start="2142" data-end="2145"><h3 data-start="2147" data-end="2166">


###  3. Directives in angular [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Directives are defined as classes that can add new behavior to the elements in the template or modify existing behavior. The purpose of Directives in Angular is to maneuver the DOM, be it by adding new elements to DOM or removing elements and even changing the appearance of the DOM elements.

#### Component directive
#### Structural directives(ngif, ngswitch, ngFor)
#### Attribute directive (ngStyle, ngClass, ngModel)


### 4. Decorators  [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Decorators are a TypeScript feature that allows us to add metadata to classes, properties, and methods. Angular makes extensive use of decorators to define components, services, directives, pipes, and modules.
Here are some of the most commonly used decorators in Angular:
@Component(): - This decorator defines a class as an Angular component.

@Injectable(): - This decorator defines a class as an Angular service.
@Directive(): - This decorator defines a class as an Angular directive.
@Pipe(): - This decorator defines a class as an Angular pipe.
@NgModule(): - This decorator defines a class as an Angular module.


### 5. **Deep Copy and Shallow Copy** [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Shallow copy creates a new object but copies nested objects and arrays by reference. Therefore, changes to nested properties in the copied object can affect the original object.

Deep copy creates a completely independent clone of the object, including all nested levels. No references are shared, so changes in the copied object do not impact the original object.

In JavaScript, spread operator (...) and Object.assign() create shallow copies, while structuredClone() creates a deep copy. Deep copies are commonly used when working with complex state management in Angular and React applications.


### 6. Debounce vs throttle rxjs. [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Debouncing is a technique used to ensure that a function is not called repeatedly in a short period, typically by delaying its invocation until after a certain time has elapsed since the last invocation.
<img width="1568" height="966" alt="image" src="https://github.com/user-attachments/assets/535c8db3-0617-4f2c-8cdf-8ed17e69199e" />


Throttling is a technique used to limit the rate at which a function is called, typically by ensuring that it is called at most once per specified interval, regardless of how many times it is invoked.
<img width="720" height="212" alt="image" src="https://github.com/user-attachments/assets/68613561-d6e2-4cd5-afe6-b4a737e10ecd" />
<img width="876" height="1112" alt="image" src="https://github.com/user-attachments/assets/8b4f21b5-b114-4b95-81a9-b194e919113d" />

### 7. Defer [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)
Components like analytics charts and reports were large and not immediately required. We used Angular 17's @defer blocks to lazy-load these sections. This reduced the initial JavaScript bundle size and allowed critical content to render faster,



### 8. forEach() Method:  [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

purpose: forEach() is used for iterating over each element of an array and performing a specified operation or side effect (such as printing or modifying the elements) for each item in the array.

Return Value:forEach() does not return a new array. It returns undefined. It is primarily used for its side effects, like updating variables outside the loop or making changes to the array elements in place.

### 9. map() Method:   [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Purpose: map() is used for creating a new array by applying a function to each element in the original array. It transforms the elements of the array and returns a new array with the transformed values.

Return Value: map() returns a new array containing the results of applying the specified function to each element in the original

map returns an array with the same length, filter as the name implies, it returns an array with less items than the original array. reduce returns a single value (or object) find returns the first items in an array that satisfies a condition.

### 10. Guard in angular?  [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Here are some types of Angular
guards:
* CanActivate - Check before navigating to a route.
* CanActivateChild - Check before navigating to child routes.
* CanDeactivate - Prevent leaving a route (e.g., unsaved changes).
* CanLoad - Prevent loading lazy-loaded modules if user not authorized.
* Resolve - Fetch data before route is activated.

### 11. Temporal zone[^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Temporal Dead Zone is the period of time during which the let and constant declarations cannot be accessed. Temporal Dead Zone starts when the code execution enters the block which contains the let or const declaration and continues until the declaration has executed.

### 12. Local session and session storage in JavaScript?   [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Session Storage is similar to localStorage; the difference is that while data in localStorage doesn't expire, data in sessionStorage is cleared when the page session ends. Whenever a document is loaded in a particular tab in the browser, a unique page session gets created and assigned to that particular tab.

### 13.LCP (Largest Contentful Paint )  [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Largest Contentful Paint (LCP) is a Core Web Vital metric that measures the time taken for the largest visible content element to render on the screen. It indicates how quickly users perceive the page as loaded. Lower LCP values improve user experience and SEO rankings.

### 14. Reactive Form and  template driven from [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Template-Driven Forms rely on Angular directives within the HTML template, offering simplicity for small-scale applications. On the other hand, Reactive Forms provide a programmatic approach, empowering developers with dynamic control over complex forms in Angular applications.

Template-Driven Forms and Reactive Forms. Template-Driven Forms use ngModel and are suitable for simple forms with minimal validation. Reactive Forms are created programmatically using FormGroup, FormControl, and FormArray, offering better scalability, validation, testing, and dynamic form support. In most enterprise applications, I use Reactive Forms because they provide greater control and maintainability.

* FormControl
`Represents a single field.`
`name = new FormControl('');`

* FormGroup
`Represents a group of controls.`
`profileForm = new FormGroup({`
  `firstName: new FormControl(''),`
  `lastName: new FormControl('')`
`});`

* FormArray
`Represents a dynamic collection of controls.`
`skills = new FormArray([`
  `new FormControl('')`
`]);`


### 15. Singleton classes? [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Singleton classes are classes that have only one instance across the application lifecycle. In Angular, services are singleton by default when provided in the root injector.

### Fork Join [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)
Using forkJoin from RxJS, you can call multiple APIs and wait for all of them to complete.

Example:

`import { forkJoin } from 'rxjs';`
`import { HttpClient } from '@angular/common/http';`

`export class AppComponent {`
  `constructor(private http: HttpClient) {}`

  `fetchData() {`
    `const api1 = this.http.get('https://api.example.com/data1');`
    `const api2 = this.http.get('https://api.example.com/data2');`

    `forkJoin([api1, api2]).subscribe(([data1, data2]) => {`
      `console.log('Data from API 1:', data1);`
      `console.log('Data from API 2:', data2);`
    `});`
  `}`
`}`

### 16. Slice vs Splice [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Slice is used to get a new array from the original array whereas the splice is used to add/remove items in the original array. The changes are not reflected in the original array in the case of slice and in the splice, the changes are reflected in the original array.
![1000126655](https://github.com/user-attachments/assets/10806310-7cc3-44db-82dc-4b50748125b1)
<img width="400" height="940" alt="image" src="https://github.com/user-attachments/assets/fe507a76-a073-4e50-b8bd-f91a0b041a63" />


### 17. Settimeout or promise will in javascript. [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Promises have a higher priority in the event loop queue compared to setTimeout callbacks. In other words, if a promise and a setTimeout callback are both scheduled at the same time, the promise will always execute first.

### 18. Sharing data between **sibling components**:   [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

Sharing data between siblings can be done by using points 1 and 2. First share data between the child to parent using output decorator and EventEmitter. Once received data in the parent component share it with another child component using Input decorator. So siblings can talk to each other via parent components

### 19. Sharing Data [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

* Parent to child component using - @Input() decorator
1. Parent to Child Communication – @Input()
When a parent component needs to send data to a child component, we use the @Input() decorator.

`Parent component passes data:
<app-child [userName]="name"></app-child>
Child component receives data:
@Input() userName!: string;`

@Input() is used to pass data from a parent component to a child component. It enables one-way data flow from parent to child.

* Child to Parent Communication – @Output() and EventEmitter
When a child component needs to send data or notify the parent about an event, we use @Output() along with EventEmitter.
`Child Component:
@Output() userSelected = new EventEmitter<string>();
selectUser() {
  this.userSelected.emit('Sudhanshu');
}`

`Parent Component:
<app-child
  (userSelected)="onUserSelected($event)">
</app-child>`
@Output() and EventEmitter are used to send data from a child component to its parent component. It follows an event-driven communication pattern.

* Sharing data between sibling.  components using both @Input() & @Output() decorators

* Sharing data using ViewChild() - decorator
@ViewChild() is used when a parent component needs direct access to a child component's methods, properties, or DOM elements after the view is initialized.

* Sharing data between not related components using Shared Service:
When components are not related in the component hierarchy, a shared service is the preferred approach.

Typically, RxJS Subject or BehaviorSubject is used.
`Service:
@Injectable({
  providedIn: 'root'
})
export class DataService {
  private dataSource = new BehaviorSubject<string>('');
  currentData = this.dataSource.asObservable();

  updateData(data: string) {
    this.dataSource.next(data);
  }
}`

`Component A:
this.dataService.updateData('Hello');`

`Component B:
this.dataService.currentData.subscribe(data => {
  console.log(data);
});`

For communication between unrelated components, Angular services combined with RxJS Subjects or BehaviorSubjects are commonly used. The service acts as a centralized data-sharing mechanism.

### 20. Subject in angular and type of it? [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

The Subjects are special observable which acts as both observer & observable. They allow us to emit new values to the observable stream using the next method. All the subscribers, who subscribe to the subject will receive the same instance of the subject & hence the same values

*  Subject - No initial value or replay available
*  BehaviouralSubject - requires an initial value and emits current values to new subscribers
*  AsyncSubject Emits - latest values to subscribers on completion of the async task
*  ReplaySubject - replays a specified number of last values to new subscribers

### 21. **For in** and for of. [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)

The main difference between them is in what they iterate over. The for...in statement iterates over the enumerable string properties of an object, while the for... of statement iterates over values that the iterable object defines to be iterated over

### 22.** JSON and JSON Stringify** 
JSON.parse() [^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)


JSON.parse() takes a JSON string and transforms it into a JavaScript object.
let userStr ='{"name":"Sammy","email","plan":"Pro"}';
let userObj = JSON.parse(userStr);
console.log(userObj);

JSON.stringify() takes a JavaScript object and transforms it into a JSON string

# 23. Signal[^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)
In the Google Clover Project, I migrated traditional module-based components to Standalone Components and introduced Signals-based state management. Signals reduced unnecessary change detection cycles and improved UI responsiveness. Angular DevTools profiling showed approximately 20% fewer change detection cycles.

* What are Signals?
Answer:
Signals are Angular's reactive primitives introduced in Angular 16. They hold state and automatically notify consumers when the value changes. They provide fine-grained reactivity and reduce unnecessary change detection.

* Why were Signals introduced when RxJS already exists?
Answer:RxJS is excellent for asynchronous streams, but for simple component state it often requires extra boilerplate like subscriptions and BehaviorSubjects. Signals provide a simpler and more performant way to manage local state.

* What are the types of Signals?
Answer:
Signal: RxJS is excellent for asynchronous streams, but for simple component state it often requires extra boilerplate like subscriptions and BehaviorSubjects. Signals provide a simpler and more performant way to manage local state.
Computed : Computed signals derive values from other signals and automatically recalculate when dependencies change.
Effect : Effect is used for side effects such as logging, local storage updates, analytics tracking, or API triggers whenever dependent signals change
`count = signal(0);`

`doubleCount = computed(() => count() * 2);`

`effect(() => {
  console.log(count());
});`

### 24. API Call one after another- RxJS Operators[^](https://github.com/Sudhasnhu1k/HTML-Practice/wiki#wiki-pages-box)


switchMap:

* Cancels the previous API call if a new one is triggered.
* Use when you only care about the latest API request.

mergeMap:

* Allows multiple API calls to run concurrently.
* Use when you need results from all API calls, even if they overlap.

concatMap:

* Executes API calls sequentially, waiting for the previous one to complete before starting the next.
* Use when strict sequential execution is required.

