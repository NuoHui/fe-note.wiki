```javascript
Function.prototype.bind = Function.prototype.bind || function customBind (context) {
  var func = this
  var outerArgs = Array.prototype.slice.call(arguments, 1)
  return function bounding () {
    var innerArgs = Array.prototype.slice.call(arguments)
    var finalArgs = outerArgs.concat(innerArgs)
    return func.apply(context, finalArgs)
  }
}
```