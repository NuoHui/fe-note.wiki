```javascript
const f1 = () => new Promise((resolve) => {
  setTimeout(() => {
    console.log('p1 run')
    resolve(1)
  }, 1000);
})

const f2 = () => new Promise((resolve) => {
  setTimeout(() => {
    console.log('p2 run')
    resolve(2)
  }, 1000);
})

const runPromiseInSequence = (array, value) => array.reduce(
  (promiseChain, currentFunction) => promiseChain.then(currentFunction)
  , Promise.resolve(value))


runPromiseInSequence([f1, f2], 'init')

const f = (a) => `f: ${a},`
const g = (b) => `g: ${b},`
const h = (c) => `h: ${c},`

const pipe = (...functions) => input => functions.reduce((acc, fn) => fn(acc), input)

console.log(pipe(f, g, h)('init'))

Array.prototype.reduce = Array.prototype.reduce || function customReduce(func, initValue) {
  var arr = this
  var acce = typeof func === 'undefined' ? arr[0] : initValue
  var startIndex = typeof func === 'undefined' ? 1 : 0
  arr.slice(startIndex).forEach(function(value, index) {
    acce = func(acce, value, index + startIndex, arr)
  })
  return acce
}

Function.prototype.bind = Function.prototype.bind || function customBind (context) {
  var func = this
  var outerArgs = Array.prototype.slice.call(arguments, 1)
  return function bounding () {
    var innerArgs = Array.prototype.slice.call(arguments)
    var finalArgs = outerArgs.concat(innerArgs)
    return func.apply(context, finalArgs)
  }
}

class EventEmitter {
  constructor () {
    this.events = {}
  }
  on (eventName, listener) {
    if (!Array.isArray(this.events[eventName])) {
      this.events[eventName] = []
    }
    this.events[eventName].push(listener)
  }
  once (eventName, listener) {
    function once () {
      listener.apply(this, arguments)
      this.off(eventName, listener)
    }
    this.on(eventName, once)
  }
  off (eventName, listener) {
    if (Array.isArray(this.events[eventName])) {
      const index = this.events[eventName].indexOf(listener)
      if (index !== -1) {
        this.events[eventName].splice(index, 1)
      }
    }
  }
  emit (eventName, ...args) {
    if (Array.isArray(this.events[eventName])) {
      this.events[eventName].forEach(cb => cb.apply(this, args))
    }
  }
}

const o = {
  a: 'a',
  b: 'b',
  c: 'c'
}

// 根据给定的属性筛选器，返回新对象
function only (obj = {}, keys) {
  if (typeof keys === 'string') {
    keys = keys.split(/ +/)
  }
  return keys.reduce(function (acce, key) {
    if (o[key] == null) {
      return acce
    }
    acce[key] = obj[key]
    return acce
  }, {})
}

console.log(only(o, ['a', 'b']), '==', only(o, 'a b'))

function reduxCompose (...funcs) {
  if (funcs.length === 0) {
    return arg => arg
  }
  if (funcs.length === 1) {
    return funcs[0]
  }
  return funcs.reduce((a, b) => (...args) => a(b(...args)))
} 

function lodashCompose (...funcs) {
  let length = funcs.length
  let index = length
  while (index--) {
    if (typeof funcs[index] !== 'function') {
      throw new TypeError('Expected a function')
    }
  }
  return function (...args) {
    let index = 0
    let result = length ? funcs.reverse()[index].apply(this, args) : args[0]
    while (++index < length) {
      result = funcs[index].call(this, result)
    }
    return result
  }
}

const a1 = (a) => {
  return "f1" + a;
};
const a2 = (a) => {
  return "f2" + a;
};
const a3 = (a) => {
  return "f3" + a;
};

console.log(reduxCompose(a1, a2, a3)("xyz"), '===', lodashCompose(a1, a2, a3)("xyz"));

Function.prototype.apply = Function.prototype.apply || function customApply (context, argsArray) {
  if (typeof argsArray == null) {
    argsArray = []
  }
  if (typeof context == null) {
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

// 模拟instanceof
function instanceofMock (a, A) {
  if (typeof a !== 'object') {
    return false
  }
  if (a.__proto__ === A.prototype) {
    return true
  }
  while (true) {
    if (a === null) {
      return false
    }
    if (a.__proto__ === A.prototype) {
      return true
    }
    a = a.__proto__
  }
}
```