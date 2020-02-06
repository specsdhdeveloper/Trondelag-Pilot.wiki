# DOCUMENTATION TRONDELAG(FRONT-END)

Analizaremos un poco la estructura del proyecto y cómo funciona angular.

### **Software**

* Angular CLI v7.3.5
* NodeJS v12.13.1
* Angular v7.2.8

### **Estructura proyecto**

Trondelag-Pilot
* .idea
* .dist
* e2e
* node_modules
* src
    * app
    * assets
    * environments


Destacamos node_modules, en esta carpeta se guardan todos los nuevos plugin o módulos instalados para nuevas funcionalidades.

La carpeta src/app guarda todos los nuevos scripts generados.
La carpeta src/assets es para guardar contenido multimedia en local.

La estructura de scripts sería visualmente así:

* src
    * app
        * component
            * component.html
            * component.scss
            * component.ts

Angular funciona a través de componentes formados por un html y un scss para la representación visual del contenido y un .ts(typescript) para gestionar las diferentes funcionalidades del componente. 

### **Componente**

`@Component({`
  `selector: 'app-destination-page',`
  `templateUrl: './destination-page.component.html',`
  `styleUrls: ['./destination-page.component.scss']`
`})`

Este sería un ejemplo de cómo se conectan los archivos del componente definido por el typescript.

En angular los componentes se pueden utilizar de forma muy versátil, pueden funcionar como una pequeña parte de una página web o como una página entera. Los componentes son como VISTAS dentro de la webapp y se pueden entremezclar con otros componentes o funcionar independientemente.
Un ejemplo:

`<app-header></app-header>`
 
`<div class="header embed-responsive">`
    `<video autoplay muted loop id="myVideo" oncanplay="this.play()" onloadedmetadata="this.muted = true" preload="auto">`
        `<source src="https://specs.owncube.com/index.php/s/dCM64UvY79Fj1vr/download?path=%2F&files=DestinationsLanding.mp4" type="video/mp4">`
    `</video>`
`</div>`
 
`<app-destinationComponent></app-destinationComponent>`
`<app-storyComponent></app-storyComponent>`


En la imagen vemos 3 componentes app-header, app-destinationComponent y app-storyComponent, todos ellos dentro de otro componente visual más grande.
Dependerá del routing que configuremos como se verán y qué componentes se cargan.

Podemos tener archivos TypeScript independientes con funcionalidades independientes a cualquier componente, que pueden ser importados por éstos de la siguiente manera:

`import { SpreadsheetService } from '../services/spreadsheet.service';`

Además un componente puede importar módulos independientemente de los otros del proyecto:

`import { ActivatedRoute } from "@angular/router";`

y lo aplicaremos en el constructor de la clase del typescript para poder utilizar sus funcionalidades:

`export class nameClass implements OnInit {`
  `constructor(private route: ActivatedRoute) {}`
`}`


### **Module**

En src/app encontramos el archivo app.module.ts donde añadiremos todos los módulos o plugins externos que vayamos integrando en el proyecto y todos los componentes nuevos que creemos.
Por ejemplo si tenemos un componente que se llama landing-Page con la siguiente estructura de archivos:

**src/app/landing-Page:**
* **landing-Page.component.html**
* **landing-Page.component.scss**
* **landing-Page.component.ts**

El .ts tiene la siguiente configuración:

`@Component({`
  `selector: 'app-landing-page',`
  `templateUrl: './landing-page.component.html',`
  `styleUrls: ['./landing-page.component.scss']`
`})`
`export class LandingPageComponent implements OnInit {`
  `constructor(private route: ActivatedRoute) {}`
`}`

Entonces lo importamos en app.module.ts:

`import { landingPageComponent} from './landing-page/landing-Page.component';`

Y después añadimos la clase para que se tenga en cuenta en la sección de “declarations”:

`@NgModule({`
    `declarations: [`
        `AppComponent,`
        `LandingPageComponent`
    `],`
    `imports: [`
    `],`
    `exports: [`
    `],`
    `providers: [],`
    `bootstrap: [AppComponent]`
`})`
`export class AppModule { }`


### **Routing**

Configuraremos las rutas(URLs) desde el archivo app.routing.ts que se encuentra en src/app
Siguiendo el ejemplo de antes y el componente landing-Page hace referencia visual a una página o ruta dentro del proyecto, la incluiremos de la siguiente manera:

Primero tenemos que importar el componente.

`import { LandingPageComponent } from './landing-page/landing-page.component';`

Ahora tenemos que darle un nombre a la ruta o URL.

`const routes: Routes = [`
    `{ path: '', redirectTo: 'landing', pathMatch: 'full'},`
    `{ path: 'landing', component: LandingPageComponent }`
`];`

Creamos una constante ROUTES ya importado en el script

`import { Routes, RouterModule } from '@angular/router';`

Ahora solo queda añadir la variable routes:

`@NgModule({`
    `imports: [`
        `CommonModule,`
        `BrowserModule,`
        `RouterModule.forRoot(routes)`
    `],`
    `exports: [`
    `],`
`})`
`export class AppRoutingModule { }`

Ahora si pones en el navegador esta ruta mostrará lo que diga el componente landing-page y su html.

Podemos utilizar parámetros en la url, por ejemplo:

`const routes: Routes = [`
    `{ path: '', redirectTo: 'landing', pathMatch: 'full'},`
    `{ path: 'landing', component: LandingPageComponent },`
    `{ path: 'landing/:id', component: LandingPageParmeterComponent }`
`];`


El valor del parámetro se recoge en el .ts del componente con la siguiente línea de código:

`const myID = parseInt(this.route.snapshot.paramMap.get('id'))`

Para acceder a otra ruta o URL desde la web utilizaremos la siguiente instrucción en el html:

`<a [routerLink]="['/landing]">`

Con parámetro:

`<div class="card-image img rounded img-raised wrapper" [routerLink]="['/destination/', item.id]"></div>`

De esta manera navegaremos por todas la rutas que tengamos configuradas con o sin parámetros.

### **Resolve y Service**

Resolve y Service son componentes de angular independientes que nos ayudan a configurar llamada http con las diferentes páginas de nuestro proyecto. Los dos componentes son script con las siguiente nomenclaturas:

nameService.service.ts donde nameService es el nombre que hayamos escogido.
nameResolve.resolve.ts donde nameResolve es el nombre que hayamos escogido.

Los Service se pueden utilizar para crear cualquier funcionalidad dentro del proyecto, ya que es un script independiente que solo hace falta importarlo en nuestros componentes para utilizar sus métodos o funciones.

Resolve es una funcionalidad de angular para hacer llamadas http de forma independiente desde cualquier componente individualmente.
Si tenemos dos páginas llamadas “landing” y otra “destinations” respectivamente, cada una quiere cargar un contenido diferente de nuestra base de datos, la librería resolve nos ayuda a realizar esta tarea de la siguiente manera.

Primero creamos un .ts individual sin ser un componente que nos ayude a cargar el contenido de la base de datos, este .ts será un “service”, un service es un script con una funcionalidad concreta totalmente independiente a cualquier componente. En este caso crearemos un service para llamar a la DB y coger el Json de retorno y poder utilizarlo.

Creamos la clase Service en el script nuevo que hemos creado en el proyecto.

`import { Injectable } from '@angular/core';`
`import { Observable, Subscription, forkJoin  } from 'rxjs';`
`import { HttpClient } from '@angular/common/http';`
`import { map } from 'rxjs/operators';`
 
`@Injectable({`
    `providedIn: 'root'`
  `})`
`export class nameClass {`
 
`}`

Creamos un método http para hacer nuestras llamada a la DB y que nos retorne un Json.

`public getJSON(url, arrayTemp : Array<any>, value): Observable<any> {`
      `return this.http.get(url)`
        `.pipe(`
          `map((res: any) => {`
            `const data = res.feed.entry;`
            `arrayTemp = new Array;`
            `if (data && data.length > 0) {`
              `data.forEach(entry => {`
                `const obj = {};`
                `for (const x in entry) {`
                  `if (x.includes('gsx$') && entry[x].$t) {`
                    `obj[x.split('$')[1]] = entry[x]['$t'];`
                  `}`
                `}`
                `arrayTemp.push(obj);`
              `});`
            `}`
            `return arrayTemp;`
          `}`
        `)`
      `);`
    `}`

Ahora crearemos otro método que hará todas las consultas a base de datos que necesitemos con la url correspondiente.

`    public GetAllInformationDB() : Observable<any[]> {`
      `let call1 = this.getJSON(this._jsonURLPage1, array1);`
      `let call2 = this.getJSON(this._jsonURLPage2, array2);`
      `let call3 = this.getJSON(this._jsonURLPage3, array3);`
      `return forkJoin([call1, call2, call3]);`
    `}`

Importante que vemos en estos dos métodos es son “Observable”, un requisito para el buen funcionamiento del Resolve.
También importante es saber exactamente que quieres cargar en cada web de tu proyecto y así determinaremos el número de Resolve que necesitaremos.
El resultado del script Resolve será el siguiente:

`import { Injectable } from '@angular/core';`
`import { Resolve  } from '@angular/router';`
`import { Observable } from 'rxjs';`
 
`@Injectable()`
`export class nameClass implements Resolve<Observable<any[]>> {`
    `constructor(private variable: Service) {}`
    `resolve() { `
        `return this.variable.GetAllInformationDB();`
    `}`
`} `

Ahora lo aplicamos en nuestras rutas para que cargue los datos cada vez que accedemos a una ruta específica.
Primero importamos el resolve al script de app.routing.ts

`import { nameClassResolve } from './resolveComponents/resolveComponent.resolve'`

Después se relacion con una unica ruta. En caso que queramos asociarlo a más rutas solo tendremos que añadirlo a todas las que queramos, o crear un nuevo Resolve por cada ruta.


`const routes: Routes = [`
    `{ path: '', redirectTo: 'landing', pathMatch: 'full'},`
    `{ path: 'landing', component: LandingPageComponent, resolve : { landing : nameClassResolve } },`
    `{ path: 'landing/:id', component: LandingPageParmeterComponent }`
`];`

De esta manera ya tenemos todo configurado

Ahora cuando carguemos la página veremos que se llama al método GetAllInformationDB() y podremos coger toda la información necesaria desde nuestros componentes del proyecto.

Ponemos un ejemplo:

Creamos una variable que guarda el Json que nos devuelve el método getJson() puesto anteriormente.

`json : any;`

Solo tenemos que importar a nuestro componente el Service y podremos acceder a la variable. Por ejemplo en el siguiente componente:

`import { service } from '../services/service.service';`
`import {ActivatedRoute, Router} from '@angular/router';`
 
`@Component({`
  `selector: 'app-header',`
  `templateUrl: './header.component.html',`
  `styleUrls: ['./header.component.scss'],`
  `providers: []`
`})`
`export class HeaderComponent implements OnInit {`
 
`arrayJson : any;`
 
`constructor(private variable: service, private route: ActivatedRoute, public router: Router) {}`
 
`ngOnInit() {`
	`this.arrayJson = this.variable.json;`
 	`Console.log(this.arrayJson);`
`}`
`}`

Y ya tendremos acceso a toda la información de la base de datos.
