## String Interpolation

Having in variable in the TS file and use `{{}}` in html file to display the value in the variable

## Property Binding

To assign value to DOM elements we use property Binding ex: `<button [disabled]="isActive">` is active is the variable which may contain any value.

## Event Binding

It is use to bind DOM elements events to a function in TS file ex: `<button (click)="changeName()">`

## Two Way Binding

Its a combination of Event Binding and Properties 

ex: `[(ngModel)]="serverName"`

to use the ngModel we will need to `import {FormsModule} from '@angular/forms'` in modules file