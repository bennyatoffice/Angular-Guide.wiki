# Communication between Parent and Child Component

## Parent to Child communication

**_Parent Component ts_**

`name: string = Joe`

**_Parent Component html_**

`<chlidComponent [childname]="name">`

**_Child Component ts_**

`@Input() childname:string;`

## Child to Parent communication

**_Child Component ts_**

`@Output() childname = new EventEmitter<name:string>();`

`onNameChange(){`
`this.childname.emit('joe');`

**_Parent Component ts_**

`name: string = Joe`

`onChildNamechangefromChild(data:string){`
`this.name= data`
`}`

**_Parent Component html_**

`<(childname)="onChildNamechangefromChild($event)">`






