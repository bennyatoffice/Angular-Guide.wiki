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

**_tsFile_**


`import { ActivatedRoute } from '@angular/router';`

`constructor(private route: ActivatedRoute) {}`

`ngOnit() {`
`  this.id = this.route.snapshot.params['id']`
`}`


