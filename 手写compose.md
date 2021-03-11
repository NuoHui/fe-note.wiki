```javascript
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
```