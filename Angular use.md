### Angular használata

#### module metódusok (controller, directive, service, factory)

Fontos figyelni arra hogy ne direktben legyenek használva a paraméterek a module metódusain mert minify közben átneveződnek és az angular ilyenkor nem fogja tudni a változóról hogy mi az. Erre az esetre találták ki a tömbös paraméterezést ahogy a példa is mutatja. Minify közben a  string érintetlen marad így használható is. A probléma azért létezik mert az angular kód nem egyből fut le, hanem a keretrendszer injektálja be a megfelelő helyekre.

**Ajánlott**

```javascript
angular.module('pelda').controller(['$timeout',function($timeout){
  
}])
```
**Nem ajánlott**

```javascript
angular.module('pelda').controller(function($timeout){
  
})
```


### Egyéb információk

- Projekt tervezésekor figyelni kell arra hogy angularban nincs strukturált osztály és leszármaztatás. 
- A leszármaztatás megoldható javascript class-al a kódszépség kárára.

```javascript
var BaseController = Class.extend({
 $scope:null,

 init:function($scope){
 this.$scope = $scope;
 this.defineListeners();
 this.defineScope();
 },

 defineListeners:function(){
 this.$scope.$on('$destroy',this.destroy.bind(this));
 },

 defineScope:function(){
 //OVERRIDE : Create all scope properties here to keep track of them.
 },

 destroy:function(event){
 //OVERRIDE : Remove all listeners, all timeouts and intervals
 }
})
BaseController.$inject = ['$scope'];
```

- Ajánlott minimalizálni a scope változókat, mivel az angular mindegyikre rak egy eventet ami lassítja a kódot.

### Elemei

#### Module

Kód elkülönítésre való. Ez a namespace angularos megfelelője lényegében.

#### Controller

Scope adatok összeszedésére és view logika elkülönítésére való. DOM eseményekre és adatok módosítására nem való!

#### Directive

Direktívákba kell foglalni a html elemekhez köthető logikákat. Ez felelős a felületi elemek vezérléséért. Lényegében ez egy mini kontroller az elemekre.

#### Model

A business logic helye. Adatfeldolgozásoknak ajánlott itt lennie, mivel könnyen megosztható lesz más controller-ekkel és service-ekkel.

- Egy példa:
```javascript

 var NotesModel = EventDispatcher.extend({
 [...]
 });


 var NotesModelProvider = Class.extend({

 instance: new NotesModel(),

 $get:['$location','$route','NotesService',function($location,$route,NotesService){
 //Configuring NotesModel before sending out the instance
 this.instance._routes = $route;
 this.instance._location = $location;
 this.instance._notesService = NotesService;
 return this.instance;
 }]
 })
 //Registering the module and its provider for Angular Usage
 angular.module('notes.NotesModel',[])
 .provider('NotesModel',NotesModelProvider);



 //Inject model anywhere after that
 var NotesController = BaseController.extend({

 [...]

 init:function($scope,NotesModel,Notifications,$route){
 this._super($scope)
 this._notifications = Notifications;
 
 //NotesModel is now available to for usage.
 this._notesModel = NotesModel;
 this._notesModel.loadSlides();
 }

 [...]
 })

 NotesController.$inject = ['$scope','NotesModel','Notifications','$route'];
```

- Másik példa:
 ```javascript
 angular.module('Store')
.factory('order', function () {
    var add = function (item) {
      this.items.push (item);
    };

    var remove = function (item) {
      if (this.items.indexOf(item) > -1) {
        this.items.splice(this.items.indexOf(item), 1);
      }
    };

    var total = function () {
      return this.items.reduce(function (memo, item) {
        return memo + (item.qty * item.price);
      }, 0);
    };

    return {
      items: [],
      addToOrder: add,
      removeFromOrder: remove,
      totalPrice: total
    };
});
 ```
#### Service

Service esetén a kód példányként jön létre és a this.XY = function(){} property-vel lehet hozzáadni metódusokat.

```javascript
app.controller('myServiceCtrl', function ($scope, myService) {
  $scope.artist = myService.getArtist();
});

app.service('myService', function () {
  var _artist = '';
  this.getArtist = function () {
    return _artist;
  }
});
```

#### Factory

Factory esetén egy objektumot kell visszaadni.

```javascript
app.controller('myFactoryCtrl', function ($scope, myFactory) {
  $scope.artist = myFactory.getArtist()
})

app.factory('myFactory', function () {
  var _artist = '';
  var service = {}

  service.getArtist = function () {
    return _artist
  }

  return service;
})
```

#### Provider

A provider az egyetlen service amit projekt induláskor fel lehet paraméterezni. Ezt akkor érdemes használni ha modulszintű beállíthatóságot szeretnénk egy szerviznek mielőtt elérhetővé válik.
```javascript
app.controller('myProviderCtrl', function ($scope, myProvider) {
  $scope.artist = myProvider.getArtist();
  $scope.data.thingFromConfig = myProvider.thingOnConfig;
});
app.provider('myProvider', function () {
  this._artist = '';
  this.thingFromConfig = '';

  //Only the properties on the object returned from $get are available in the controller.
  this.$get = function () {
    var that = this;
    return {
      getArtist: function () {
        return that._artist;
      },
      thingonConfig: that.thingFromConfig
    }
  }
});
app.config(function (myProviderProvider) {
  myProviderProvider.thingFromConfig = 'This was set in config()';
})
```
