Welcome to the meta-programming wiki!
Ref:
- https://www.youtube.com/watch?v=_5X2aB_mNp4
- 2 branches:
    - Macros:
        - Create your own syntax -> extend your own dream language
        - Happens during compile-time (before the code runs)
    - Reflection ()
        - has some sub branches:
            - instrospection: 
                - the code connect, inspect itself during runtime 
### code
                - Ex: const keys =  Object.keys(hero)
const hero = {
  name: "Kale",
  health: 100,
};
keys = Object.keys(hero);
console.log(keys);
```
            - Self-modification: 
                - can change your code during runtime
            - Intercession: 
                - code can intercept and intervene with itself
                - ex: