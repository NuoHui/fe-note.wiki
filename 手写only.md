```javascript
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
```