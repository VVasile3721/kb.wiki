## General
- each script has hidden a instance for the Global Scope:
```javascript
let window = new Window();
function Window() {
}
```
- Lexical Environments:
1. { `this` } block-scope
2. Global Scope 
```html
<script>this</script>
```
3. Function Scope
```javascript
function f() { this; }
```
- Execution context:
1. Lexical Environments { scope }
2. Variable Environment
3. `this` binding

- Call Stack
```javascript
this.a = "Global Scope"

var object = {
   a: 1,
   method: function () {
      console.log(this.a);
   }
}
object.method(); // 1
var m = object.method();
m(); // "Global Scope"
```