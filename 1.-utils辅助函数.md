后面需要用到的辅助函数
* forEach
* each
* assign
* toArray
* toJson

```javascript
  // for array|arrayLike
  function forEach(arrayLike, fn) {
    if (!arrayLike) return
    for (var i = 0; i < arrayLike.length; i++) {
      fn.call(this, arrayLike[i], i)
    }
  }

  // for array|object|string|number => []
  function each(list, fn) {
    var array = [], i = 0, rs
    if (list instanceof Array || typeof list === 'string') {
      while (i < list.length) {
        rs = fn.call(this, list[i], i, i++)
        array.push(rs)
      }
    } else if (typeof list === 'number') {
      while (i++ < list) {
        rs = fn.call(this, i, i, i)
        array.push(rs)
      }
    } else {
      for (var key in list) {
        if (list.hasOwnProperty(key)) {
          rs = fn.call(this, list[key], key, i++)
          array.push(rs)
        }
      }
    }
    return array
  }

  // obj extend ... => obj
  function assign(obj) {
    forEach(arguments, function (arg, i) {
      i > 0 && each(arg, function (value, key) {
        obj[key] = value
      })
    })
    return obj
  }

  // arrayLike => array
  function toArray(arrayLike, start) {
    var array = [], i = arrayLike.length
    while (i--) array[i] = arrayLike[i]
    return array.slice(start)
  }

  // val => json
  function toJson(val) {
    if (val && typeof val === 'object') {
      var items = each(val, function (item, key) {
        return '"' + key + '": ' + toJson(item)
      })
      return '{' + items.join(',\n') + '}'
    }
    if (val instanceof Array) {
      return '[' + each(val, toJson).join(',\n') + ']'
    }
    if (typeof val === 'string') {
      return '"' + val + '"'
    }
    return String(val)
  }
```