### ES6 támogatás

Tekintve hogy a böngészők elég korlátozottan tudják a legfrisebb javascript szabványokat önmagában nem tanácsos használni ezt.

#### Azonban használható és hasznos!

A BabelJS segítségével a legfrisebb szabványokat lehet követni. 

#### Ami miatt ajánlott a használata

##### Arrow és lexikális this

Az arrow lényegében a többi nyelvben Lamdbaként nevezett funkció, ami a felsőbb szintű this-t éri el, nincs sajátja. Támogat kifejezést és kifejtést is valamint tud osztozni a tároló paraméterein (arguments változó) amennyiben egy metóduson belül van.

**Példakód a lambdára**

```javascript
// Expression bodies
var odds = evens.map(v => v + 1);
var nums = evens.map((v, i) => v + i);

// Statement bodies
nums.forEach(v => {
  if (v % 5 === 0)
    fives.push(v);
});

// Lexical this
var bob = {
  _name: "Bob",
  _friends: [],
  printFriends() {
    this._friends.forEach(f =>
      console.log(this._name + " knows " + f));
  }
};

// Lexical arguments
function square() {
  let example = () => {
    let numbers = [];
    for (let number of arguments) {
      numbers.push(number * number);
    }

    return numbers;
  };

  return example();
}

square(2, 4, 7.5, 8, 11.5, 21); // returns: [4, 16, 56.25, 64, 132.25, 441]
```

##### Tényleges osztályok

Régebben (2015 előtt) a javascriptben nem volt könnyen megvalósítható az osztály, azonban mos megérkeztek az osztályok is a nyelvbe. Megjelent vele a super hívás, prototybe alapú leszármaztatás, példányosság, static metódusok és konstruktorok.

**Példa**

```javascript
class SkinnedMesh extends THREE.Mesh {
  constructor(geometry, materials) {
    super(geometry, materials);

    this.idMatrix = SkinnedMesh.defaultMatrix();
    this.bones = [];
    this.boneMatrices = [];
    //...
  }
  update(camera) {
    //...
    super.update();
  }
  static defaultMatrix() {
    return new THREE.Matrix4();
  }
}
let mesh = new SkinnedMesh(null,null);
```

##### Alapértelmezett paraméterek

```javascript
function f(x, y=12) {
  // y is 12 if not passed (or passed as undefined)
  return x + y;
}
f(3) == 15
```

##### Let és const

Block scope-ú változó, leváltja a **var**-t. A const egy konstans :smile:

##### for...of

Az eddigi for...in mellé jön be. Ez egy új iterátor, ami a C# IEnumerable vagy a Java Iterable-hoz hasonlóan használható

```javascript
let fibonacci = {
  [Symbol.iterator]() {
    let pre = 0, cur = 1;
    return {
      next() {
        [pre, cur] = [cur, pre + cur];
        return { done: false, value: cur }
      }
    }
  }
}

for (var n of fibonacci) {
  // truncate the sequence at 1000
  if (n > 1000)
    break;
  console.log(n);
}
```
##### Modulok

A példakód elmond mindent

```javascript
// lib/math.js
export function sum(x, y) {
  return x + y;
}
export var pi = 3.141593;
```

```javascript
// app.js
import * as math from "lib/math";
console.log("2π = " + math.sum(math.pi, math.pi));[
```

```javascript
// otherApp.js
import {sum, pi} from "lib/math";
console.log("2π = " + sum(pi, pi));
```



##### Promise

Késleltetett kódfutás (megvárja az eredményt)

```javascript
function timeout(duration = 0) {
    return new Promise((resolve, reject) => {
        setTimeout(resolve, duration);
    })
}

var p = timeout(1000).then(() => {
    return timeout(2000);
}).then(() => {
    throw new Error("hmm");
}).catch(err => {
    return Promise.all([timeout(100), timeout(200)]);
})
```