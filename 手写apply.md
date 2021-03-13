```javascript
Function.prototype.apply = Function.prototype.apply || function customApply (context, argsArray) {
    if (typeof argsArray === 'undefined' || argsArray === null) {
      argsArray = []
    }
    if (typeof context === 'undefined' || context === null) {
      context = window
    }
    context = new Object(context)
    // 这个key最好使用唯一值
    const key = Symbol('targetKey')
    // 隐式转换、把函数转为对象方法、那么执行时候自然this指向该对象
    context[key] = this
    const result = context[key](...argsArray)
    delete context[key]
    return result
}
```