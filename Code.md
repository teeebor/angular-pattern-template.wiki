### HTML

- Minden script a html aljára.

  ```html
  <!DOCTYPE html>
  <html lang="en">
  <head>
    <meta charset="utf-8">
    <title>MyApp</title>
  </head>
  <body>
    <div ng-app="myApp">
      <div ng-view></div>
    </div>
    <script src="angular.js"></script>
    <script src="app.js"></script>
  </body>
  </html>
  ```

- Angular direktívák legyenek a standard html attribútumok után.

  ```html
  <form class="frm" ng-submit="login.authenticate()">
    <div>
      <input class="ipt" type="text" placeholder="name" require ng-model="user.name">
    </div>
  </form>
  ```


### Elnevezések

| Elem       | Stílus         | Példa       | Használat   |
| ---------- | -------------- | ----------- | ----------- |
| Module     | kisNagyBetü    | angularApp  |             |
| Controller | Funkció+'Ctrl' | AdminCtrl   |             |
| Directive  | kisNagyBetü    | userInfo    |             |
| Filters    | kisNagyBetü    | userFilter  |             |
| Service    | NagyBetü       | User        | constructor |
| Factory    | kisNagyBetü    | dataFactory | egyéb       |



### Egyéb

- Használj

  - `$timeout`ot `setTimeout`  helyett
  - `$interval`t `setInterval` helyett
  - `$window`t `window` helyett
  - `$document`et `documen` helyett
  - `$http`t `$.ajax` helyett
  - `$location`t `window.location` vagy `$window.location` helyett
  - `$cookies`t `document.cookie` helyett

  Ezek használatával az esetleges unit tesztek könnyebben kivitelezhetőek lesznek és sok esetben megelőz váratlan viselkedést is. (például ha lemaradt a `$scope.$apply` a `setTimeout`ban)

- Automatizálj amit csak lehet

  - NPM
  - Grunt
  - Gulp
  - Yeoman
  - Bower

- Használj promise-okat (`$q`) callback helyett. Ezzel megkíméled magad a rengeteg callbacktől

- Használd a `$resource`t a `$http` helyett amikor csak lehet. A magasabb szintű absztrakció miatt kevesebb redundancia lesz.

- Használj AngularJS elő-minify-olót ([ng-annotate](https://github.com/olov/ng-annotate)) abban az esetben ha nem az alábbi formátumban írtad meg a kódot

    ```javascript
    angular.module('pelda').controller(['$timeout',function($timeout){

    }])
    ```

- Kerüld a globális változókat. Inkább függőségekkel old meg amit szeretnél.

- Ne szemeteld a `$scope`ot.  Csak azok legyenek hozzáadva amik ténylegesen használva is vannak a felületen.

- Amennyire lehet kerüld az ngInit-et, inkább controllerben hozd létre a változót. A kifejezés ami az ngInitben van át kell mennie a generátoron, parse-oláson, futtatáson. Ez a következőkhöz vezet:

    - Sebességlassulás, mivel az interpreter javascriptben van implementálva
    - nincs cache-elés
    - nincs editor support, hibajelzés
    - nem képez run-time errort

- ne használj `$` karaktert a változók, metódusok neveiben. Ez a prefix az angularnak van fenntartva

- ne használj jQuery kódot angularon belül. Ha kell a funkcionalitás ott van a `JQLite` az `angular.element`ben

- Függőségek felsorolásakor ajánlott típus szerinti sorrendet tartani. Először az angular beépített moduljai aztán a sajátok

    ```javascript
    module.factory('Service', function ($rootScope, $timeout, MyCustomDependency1, MyCustomDependency2) {
      return {
        //Something
      };
    });
    ```


### Modulok

A modulok kisNagyBetü szabvánnyal vannak használva. Abban az esetben ha az `a` a `b` része, az alábbi módon lehet összefűzni: `a.b`

Kétféle megoldás van a modulok struktúrálására:

- Funkcionalitás alapján
- Komponens típus alapján

Nincs sok különbség a kettő között azt leszámítva hogy az első átláthatóbb.

### Kontrollerek

- Ne manipuláld a DOM-ot mert megnehezíti a tesztelhetőséget és ellentmegy a [SoC](https://en.wikipedia.org/wiki/Separation_of_concerns)-nak. Erre a célra a direktívák valók

- Elnevezésüknek tükröznie kell a funkcionalitást (pl admin, homepage, cart) és a `Ctrl` szöveget a végén.

- A kontrollerek natív Javascript construktorok valójában, így az elnevezésüknek is tükrözni kell (`AdminCtrl`,`HomePageCtrl`, `CartCtrl`)

- Használd a `controller as` megoldást és a `this`t

  ```html
  <div ng-controller="MainCtrl as main">
     {{ main.things }}
  </div>
  ```

  ```javascript
  app.controller('MainCtrl', function ($http) {
    var self = this;
    //A self egy egyértelmű kifejezés arra hogy a controllert szeretnénk
    self.title = 'Some title';
    self.description = 'Some description';

    $http.get('/api/main/things').then(function (response) {
        self.things = response.data.things; // Propertyként való hozzáadás a kontrollerhez
    });
  });
  ```

  Semmiképp ne használd a `this`-t direktbe mivel az mindig az épp aktuális local scope-ra hivatkozik. pl:

  ```javascript
    app.controller('MainCtrl', function ($http) {
      this.title = 'Some title';
      this.description = 'Some description';

      $http.get('/api/main/things').then(function (response) {
          // Az itt szereplő this nem egyezik a fentebbivel
          this.things = response.data.things;
      });
    });
  ```

- A főbb előnyei ennek a módszernek:

  - Egy elkülönített régiót tesz lehetővé - ezek nem részei a `$scope`nak . Ez egy jó megoldás a `$scope` prototípus öröklés miatt, ami nagy hátrányossága az angularnak (valószínűleg ezért is került ki az Angular 2-ből):
    - Nehéz követni hogy honnan jött az adat
    - Scope változások nem várt helyeken is tudnak változásokat okozni
    - Nehezebb refaktorálni
    - Túl könnyen felülírható a változó
  - Közelebb áll a natív Javascript szintaxishoz

- A paraméterek felsorolásánál ajánlott az eredeti nevet használni

  ```javascript
  module.controller('MyCtrl', ['$log', '$http', function MyCtrl(l, h) {
    // ...
  }]);
  ```

  annyira nem egyértelmű mint:

  ```javascript
  module.controller('MyCtrl', ['$log', '$http', function MyCtrl($log, $http) {
    // ...
  }]);
  ```

- A kontrollerek legyenek minél tisztábbak, a közös funkcionalitást `service`ekbe ajánlott vinni

- Semmilyen aklalmazás logika ne legyen a kontrollerben pl:

  ```javascript
  angular.module('Store', [])
  .controller('OrderCtrl', function () {
    var vm = this;

    vm.items = [];

    vm.addToOrder = function (item) {
      vm.items.push(item);//-->Business logic
    };

    vm.removeFromOrder = function (item) {
      vm.items.splice(vm.items.indexOf(item), 1);//-->Business logic
    };

    vm.totalPrice = function () {
      return vm.items.reduce(function (memo, item) {
        return memo + (item.qty * item.price);//-->Business logic
      }, 0);
    };
  });
  ```

  Ha ez ki van csoportosítva modellbe így fog kinézni:

  ```javascript
  angular.module('Store', [])
  .controller('OrderCtrl', function (order) {
    var vm = this;

    vm.items = order.items;

    vm.addToOrder = function (item) {
      order.addToOrder(item);
    };

    vm.removeFromOrder = function (item) {
      order.removeFromOrder(item);
    };

    vm.totalPrice = function () {
      return order.total();
    };
  ```

  Miért rossz logikát vinni a kontrollerekbe?

   - A kontrollerek minden egyes alkalommal létre vannak hozva ha az adott felület betölt és vele együtt meg is szűnik
   - Nem használhatóak újra
   - Nem injektálásra lettek kitalálva

 - Eseményekkel ajánlott kommunikálni kontrollerek közt (`$emit`, `$broadcast`, `$on`). Viszont a lehető legkevesebb számban

 - Ajánlott figyelni az események neveire amikor használjuk a(z) `$emit`, `$broadcast` hívásokat, mivel alkalmazás szintű a kulcsuk

 - Adatszűrést filterekbe kell csoportosítani

   ```javascript
   module.filter('myFormat', function () {
     return function () {
       // ...
     };
   });
   module.controller('MyCtrl', function ($scope, myFormatFilter) {
     // ...
   });
   ```

### Direktívák

- Az elnevezésük kisNagyBetű
- Használj `scope`ot `$scope` helyett a link metódusba. (Ez a stílus van használva az Angular forrásában is)
- Használj egyedi prefixeket a névütközés elkerülése végett
- Ne használd az `ng`, `md`, `ui` prefixeket mivel ezek foglaltak az Angular, Material Design és az AngularUI miatt
- Csak itt szabad DOM műveleteket végrehajtani
- Különítsd el a scope-ot ha újrahasználható komponenst szeretnél
- Használd a direktívákat attribútumként vagy elemként és ne class-ként. (olvashatóbb)
- `scope.$on('$destroy',fn)`  esemény használható takarításra
- `$sce` használata szükséges 'nem megbízható' forrásból származó tartalom felhasználására

### Filterek

- Az elnevezésük kisNagyBetű
- Legyen minél kisebb, mivel ezek még a `$digest` fázisban futnak le így le is tudják lassítani az alkalmazást
- Egyszerre egy dolgot csinálj a filterben. Komplex szűréseket pipe-al meglévő szűrőkkel ajánlott csinálni

### Szervíz, Factory

- Az elnevezésük kisNagyBetű
- Munkamenet idejű cache-re használható a `$cacheFactory`. Ez eltárolja az eredményeket ami hasznos lehet hosszú idelyig futó kódoknál

### Konfig

Lehetséges az angularban alkalmazásszintű konstans létrehozására

```javascript
app.config('GYŰJTŐKULCS',{
  'a':'b'
})
```

Majd ezt később az alkamazásban így lehet felhasználni:

```javascript
app.controller('Sample',function(GYŰJTŐKULCS){
  console.log(GYŰJTŐKULCS.a)
})
```

Itt a csupa nagy betű a preferált név. Így egyértelmű hogy konstans.

### Template 

- Amennyiben el szeretnéd kerülni a villogó tartalmakat használd az `ng-bind` vagy `ng-cloak` attribútumokat a szimpla `{{ }}` helyett
- Kerüld a komplex kiértékeléseket a felületen
- Ne használd a `href`et dinamikus url-re, arra van az `ng-href` 
- Ne használd a `src`t dinamikus url-re, arra van az `ng-src`
- Ne használd a `style`t dinamikus stílusra, arra van az `ng-style`
  - Ez még problémát is okozhat, mivel IE egy az egyben berakja az angular kifejezést kiértékelés nélkül

### Optimalizálás

- Csak a gyakran változó változókat figyeltesd a kóddal `$watch`

- Ami csak egyszer lesz létrehozva és sosem fog változni, egyszeri bind használata javasolt. Erre nem fog létrejönni eseménykezelő és semmilyen változás nem fog látszódni a felületen.

  ```html
   <div>
     {{ ::main.things }}
   </div>
  ```

- A `$watch`ba minél kevesebb erőforrás igényes kód kerüljön mivel ez az egész alkalmazásra kihathat. (Javascript csak 1 szálon fut)

- Gyűjteményt mélyen nem ajánlott watch-olni. Erre van a `$watchCollection`, ami felszínes tesztekkel figyeli a változást.

- Állítsd be a harmadik paraméterét a `$timeout`nak false-ra. Ez kihagyja a `$digest` ciklust amikor az érintett változó nem változik.