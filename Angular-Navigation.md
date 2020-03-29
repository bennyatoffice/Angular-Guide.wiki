## Navigation

### Template Navigation

**_ex:_**

`<a [RouterLink]="server"></a>`

or

`<a RouterLink="server"></a>`


**_Relative Path :_**
In the above example path specified is relative.Relative path means it the path from the current component.

**_Absolute Path_**
 If you want to make it absolute. (ie: form the root), you can give "/server"

### Programmatic  Navigation

**_ex:_**

`import { Router } from '@angular/router';`

`constructor(private router: Router) {}`

`goPlaces() {`
  `this.router.navigate(['/red-pill']);`
`}`

# Navigation data

## Route with parameter

**_RouterModule_**
`{path:"server/:id",component: servercomponent}`

**_RouterLink_**
`<a [RouterLink]="server/21445"></a>`

**_tsFile to read the id_**


`import { ActivatedRoute } from '@angular/router';`

`constructor(private route: ActivatedRoute) {}`

`ngOnit() {`

`  this.id = this.route.snapshot.params['id']`

_In the above case if :id changed and we are already in the component the component will not refresh. we could instead use_

`  this.id = this.route.params['id']`

`}`


## Route with queryparams

**_RouterModule_**
`{path:"server/:id",component: servercomponent}`

**_RouterLink_**
`<a [RouterLink]="server/21445" [queryParams]="{allowEdit:1}" fragment="loading"></a>`

**_tsFile to set queryparams_**


`import { Router} from '@angular/router';`

`constructor(private router: Router) {}`

`onLoadServer(id:number){`

`this.router.navigate(['/server',id,'edit'],{queryParams: {allowEdit:1},fragment: 'loading'})`

`}`

**_tsFile to get queryparams_**


`import { ActivatedRoute } from '@angular/router';`

`constructor(private route: ActivatedRoute) {}`

`onLoadServer(id:number){`

`this.route.snapshot.queryparams.subscribe()`

`this.route.snapshot.fragment.subscribe()`

`}`


