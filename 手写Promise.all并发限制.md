```javascript
function createRequestAll(tasks, poolLimit) {
  poolLimit = poolLimit || 5;
  // 保存task每个promise执行的结果
  const execResult = [];
  // 保存正在执行的promise
  const executing = [];
  let i = 0;
  const enqueue = function () {
    // 退出条件
    if (i === tasks.length) {
      return Promise.resolve();
    }
    // 每掉一次enqueue，就取出下一个任务
    const p = tasks[i++]();
    // 存入promise数组
    execResult.push(p);
    // promise执行完毕后，从executing移除
    const e = p.then(() => executing.splice(executing.indexOf(e), 1));
    executing.push(e);
    let r = Promise.resolve();
    // 如果达到并发上限，使用Promise.race看哪个快，就执行哪个r的回调
    if (executing.length >= poolLimit) {
      r = Promise.race(executing);
    }
    // 递归遍历完tasks
    return r.then(() => enqueue());
  };
  // Promise.all(execResult)是在所有promise执行完了返回
  return enqueue().then(() => Promise.all(execResult));
}

const delay = function delay(time) {
  return function () {
    return new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(time);
      }, time);
    });
  };
};

// tasks中的每一项都是一个请求任务
let tasks = [
  delay(1000),
  delay(100),
  delay(3000),
  delay(2300),
  delay(900),
  delay(1500),
];

createRequestAll(tasks, 2)
  .then((res) => {
    // 都成功，整体结果才成功，按顺序存储结果
    console.log("成功", res);
  })
  .catch((err) => {
    // 只要有失败，则整体失败
    console.log("失败", err);
  });

```