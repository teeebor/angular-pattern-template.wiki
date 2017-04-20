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

| Elem       | Stílus         | Példa       | használat   |
| ---------- | -------------- | ----------- | ----------- |
| Module     | lowerCamelCase | angularApp  |             |
| Controller | Funkció+'Ctrl' | AdminCtrl   |             |
| Directive  | lowerCamelCase | userInfo    |             |
| Filters    | lowerCamelCase | userFilter  |             |
| Service    | UpperCamelCase | User        | constructor |
| Factory    | lowerCamelCase | dataFactory | egyéb       |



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

- Kerüld a globális változókat. Inkább 'dependency injection'-al old meg amit szeretnél.

- Ne szemeteld a `$scope`ot.  Csak azok legyenek hozzáadva amik ténylegesen használva is vannak a felületen.

