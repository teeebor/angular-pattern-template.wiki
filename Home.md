### Erősen ajánlott programok

- [NodeJS NPM](http://npmjs.org)

- [BabelJS](https://babeljs.io/)

  ```
  npm install -g babel
  ```

- [Grunt](https://gruntjs.com)

  ```
  npm install -g grunt
  ```

- [Bower](http://bower.io)
  ```
  npm install -g bower
  ```

### Projekt létrehozása

#### NodeJS csomagkezelő beállítása

Projekt mappájában nyissunk egy parancssort, majd írjuk be a következőt:

```
npm init
```

Vigyük végig a kérdéseket, ami után létrejön a packages.json nevű file. Ez kezeli  a NodeJS modulokat amik kellenek majd a buildelési folyamathoz.

#### Bower csomagkezelő beállítása

```
bower init
```

Itt szintén lesz pár kérdés amire választ kell adni. Amint végeztünk vele, létrejön a bower.json nevű file.

#### Grunt automatizált build és deploy készítő beállítása

Létre kell hozni a **Gruntfile.js** nevű filet, majd benne kézzel (ha tudja az IDE akkor azzal) beállítani a folyamatokat. Használatáról leírást a [Grunt](https://gruntjs.com) weboldalán találni.

### Angular projekt felépítése

```
bower.json
packages.json
Gruntfile.js
src
|-- app.js
|-- config
|   |-- language.XY.js
|   |-- config.js
|-- modul1
|   |-- Modul1Controller.js
|   |-- Modul1Directive.js
|   |-- Modul1Service.js
|-- modul2
```

