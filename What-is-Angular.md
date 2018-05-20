* Angular is a **JavaScript Framework** which allows you to create reactive **Singular-page-Applications** (SPAs).


## Angular 6 vs Angular 5 vs Angular 2 Vs Angular 1
***

## DataBinding
Databinding is basically Communication. It's communication between your type script code and your template (html). There are two types of communication that can be done to **Output data** to HTML. 
* 1) **String Interpolation ( {{ data }})**
* 2) **Property Binding ([property] = "data")**
There is also communication from html to typescript that is done by **Event Binding ( (event) = "expression" )**
We can also do the combination of both: it's called **Two-Way-Binding ([(ngModel)] = "data")**


## String Interpolation:
```typescript
import { Component } from '@angular/core';
@Component({
    selector:'app-server',
    templateUrl: './server.component.html'
})

export class ServerComponent{
    serverId: number = 10;
    serverStatus: string = 'offline';

    getServerStatus(){
        return this.serverStatus;
    }


}
```

```html
<h3>Server with ID {{ serverId }} is {{ getServerStatus() }}</h3>

```
## Property Binding:
```typescript
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-servers',
  templateUrl: './servers.component.html',
  styleUrls: ['./servers.component.css']
})
export class ServersComponent implements OnInit {

  allowNewServer = false;


  constructor() {

      setTimeout( () => {
        this.allowNewServer = true;
      } , 2000);
   }

  ngOnInit() {
  }

}

```

```html
<button class="btn btn-primary" 
[disabled] = "!allowNewServer" >
 Add Server </button>
```