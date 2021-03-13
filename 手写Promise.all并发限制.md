```javascript
const delay = function delay(time, isReject = false) {
  return function () {
    return new Promise((resolve, reject) => {
      setTimeout(() => {
        if (isReject) {
          reject(time);
        } else {
          resolve(time);
        }
      }, time);
    });
  };
};

// tasks中的每一项都是一个请求任务
let tasks = [
  delay(1000),
  delay(100),
  delay(3000),
  delay(2300, false), //  delay(2300, true),
  delay(900),
  delay(1500),
];

function asyncPool(tasks = [], poolLimit) {
  let i = 0;
  poolLimit = poolLimit || 5;
  // 保存所有promise执行结果
  let execResult = [];
  // 保存正在执行中的promise
  let execQueue = [];
  const run = () => {
    // 递归结束条件
    if (i === tasks.length) {
      return Promise.resolve();
    }
    // 每次调用run，取出一个任务promise执行
    const task = tasks[i++]();
    // 存入
    execResult.push(task);
    // 重新包裹一层逻辑，执行完毕需要从执行队列删除
    const e = task.then(() => execQueue.splice(execQueue.indexOf(e), 1));
    execQueue.push(e);
    let r = Promise.resolve();
    // 如果执行队列已经大于并发上限，合并等待执行最快的再继续递归
    if (execQueue.length >= poolLimit) {
      r = Promise.race(execQueue);
    }
    // 递归调用
    return (r = r.then(() => run()));
  };
  // 所有promise执行完了，调用Promise.all返回
  return run().then(() => Promise.all(execResult));
}

asyncPool(tasks, 2)
  .then((res) => {
    // 都成功，整体结果才成功，按顺序存储结果
    console.log("成功", res);
  })
  .catch((err) => {
    // 只要有失败，则整体失败
    console.log("失败", err);
  });

```