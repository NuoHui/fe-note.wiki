实现红绿灯任务控制：红灯3s亮一次、绿灯1s亮一次、黄灯2s亮一次

```javascript
function red () {
  console.log('red')
}

function green () {
  console.log('green')
}

function yellow () {
  console.log('yellow')
}

// 实现红绿灯任务控制：红灯3s亮一次、绿灯1s亮一次、黄灯2s亮一次
function run (timer, light) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (light === 'red') {
        red()
      } else if (light === 'green') {
        green()
      } else if (light === 'yellow') {
        yellow()
      }
      resolve()
    }, timer)
  })
}

const step = async () => {
  await run(3000, 'red')
  await run(1000, 'green')
  await run(2000, 'yellow')
  step()
} 

step()
```