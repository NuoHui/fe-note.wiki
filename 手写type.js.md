```javascript
function type (x, strict = false) {
  strict = !!strict
  const toString = Object.prototype.toString
  // fix typeof null === 'object'
  if (x === null) {
    return 'null'
  }
  const t = typeof x
  // t为基本数据类型 string number undefined symbol boolean
  if (t !== 'object') {
    return t
  }
  let cls, clsLow
  try {
    // IE6+以上使用toString检查
    cls = toString.call(x).slice(8, -1)
    clsLow = cls.toLowerCase()
  } catch (error) {
    // 兼容IE浏览器 activex 对象
    return 'object'
  }
  if (clsLow !== 'object') {
    // typeof String(1) ==== 'string'，但是 typeof new String(1) ==== 'object'
    if (strict && (clsLow === 'number' || clsLow === 'string' || clsLow === 'boolean')) {
      return cls
    }
    return clsLow
  }
  if (x.constructor === Object) {
    return clsLow
  }
  // Object.create(null)
  try {
    // __proto__ 早期火狐浏览器
    if (Object.getPrototypeOf(x) === null || x.__proto__ === null) {
      return 'object'
    }
  } catch (error) {
    //
  }
  // function A () {}
  // new A()
  try {
    const cname = x.constructor.name
    if (typeof cname === 'string') {
      return cname
    }
  } catch (error) {
    
  }
  return 'unknown'
}
```