# 1. Standalone components, directives, and pipes

**No need to declare components into NgModule anymore.**

* Instead use `standalone: true` into `@Component` arguments
* Quote from angular.io : "Existing applications can optionally and incrementally adopt the new standalone style without any breaking changes."

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
@Component({
    selector: 'sample',
    standalone: true, // <-------------- HERE
    imports: [
        // import standalone Components, Directives, and Pipes
        CommonModule // and NgModules
    ],
    template: `
        <div>{{name}}</div>
    `
})
export class SampleComponent {
    name = "Angular 14";
}

```

# 2. Typed Angular forms

**Types can now be set to FormControls when defining a FormGroup, providing type checking.**

```typescript
var contactForm = new FormGroup({
     name: new FormControl<string>('', { nonNullable: true }),
     email: new FormControl<string>('', { nonNullable: true }),
     contactNumber: new FormControl<number>(0, { nonNullable: false })
});
```
