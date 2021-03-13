```javascript
const o = {
  a: 'a',
  b: 'b',
  c: 'c'
}

// 根据给定的属性筛选器，返回新对象
function only (obj, keys) {
    if (typeof obj !== 'object' && obj !== null) {
        obj = {}
    }
    if (typeof keys === 'string') {
        keys = keys.split(/ +/)
    }
    return keys.reduce((acce, val) => {
        if (obj[val] === null) {
            // 跳过继续返回
            return acce
        }
        acce[val] = obj[val]
        return acce
    }, {})
} 

console.log(only(o, ['a', 'b']), '==', only(o, 'a b'))
```