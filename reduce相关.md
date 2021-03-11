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
```