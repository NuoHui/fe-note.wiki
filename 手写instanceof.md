```javascript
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