## 1. Components Directives

Components of the basic example of component directive

**_Basic Directive implementing file_**

`<p appBasicHighlight> Basic Directive</p>`

**_Building appBasicHighlight direcive_**

`import {Directive, ElementRef, OnInit} from '@angular/core';`

`@Directive({`
`selector: '[appBasicHighlight ]'`
`})`

`export class BasicHighLIghtDirective implements OnInit {`

`constructor(private elementRef: ElementRef){`
`}`

`onInit(){`
`this.elementRef.nativeElement.style.backgroundColor = 'green';`
  `}`
`}`

## 2. Structural Directives

### *ngFor

Used to repeating the component

_ex:_

`*ngFor="let item of Items"`

### *ngIf

Used to display a component with condition

## 3. Attribute Directives

Used to change the attributes of a component with condition

### [ngStyle]

used to set style to element

_ex:_

`[ngStyle]="{'color':isOn === 'on' ? 'true' : 'false'}"`

### [ngClass]

used to set class to element

_ex:_

`[ngClass]="{'text-success':person.country === 'UK'}"`