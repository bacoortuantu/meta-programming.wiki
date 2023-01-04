Welcome to the meta-programming wiki!
Ref:
- https://www.youtube.com/watch?v=_5X2aB_mNp4
2 branches:
* **Macros**:
  - Create your own syntax -> extend your own dream language
  - Happens during compile-time (before the code runs)
* **Reflection**, has some sub branches: introspection, self-modification, intercession
### Introspection:
the code connect, inspect itself during runtime 
```javascript
const keys =  Object.keys(hero)
const hero = {
  name: "Kale",
  health: 100,
};
keys = Object.keys(hero);
console.log(keys);
```

### Self-modification:
can change your code during runtime
```javascript
const hero = {
  health: 100,
};

Object.defineProperty(hero, "status", {
  get: function () {
    if (this.health > 50) {
      return "fit like a champ";
    } else {
      return "badly hurt";
    }
  },
});

console.log(hero.status); // fit like a champ
```

### Intercession:
code can intercept and intervene with itself
```javascript
function grumsySum(a, b) {
  if (a > 5) {
    grumsySum = () => 0;
  }
  return a + b;
}

console.log(grumsySum(1, 1)); // 2
console.log(grumsySum(10, 1)); // 11
console.log(grumsySum(2, 3)); // 0
console.log(grumsySum(2, 100)); // 0
```

### Proxy
```javascript
function logAccessToProperties(obj) {
  return new Proxy(obj, {
    get(target, key) {
      console.log(`Accessed key`, key);
      return Reflect.get(target, key);
    },
    set(target, key, value) {
      console.log(`Updated key`, key, "to", value);
      return Reflect.set(target, key, value);
    },
  });
}
const hero = {
  health: 100,
};
const proxy = logAccessToProperties(hero);
console.log(proxy.health);
proxy.health = 99;
console.log(proxy.health);
```