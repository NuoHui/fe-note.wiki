```javascript
function Promise(executor) {
  const self = this;
  this.status = "pending";
  this.value = null;
  this.reason = null;
  this.onfulfilledFunc = Function.prototype;
  this.onrejectedFunc = Function.prototype;

  // 因为resolve、reject可能在不确定环境下调用
  // 使用箭头函数保证this执行的正确性
  const resolve = (value) => {
    if (value instanceof Promise) {
      return value.then(resolve, reject);
    }
    // 不建议使用setTimeout，因为需要保证promise属于微任务，可以使用MutationObserver模拟promise
    setTimeout(() => {
      if (this.status === "pending") {
        this.value = value;
        this.status = "fulfilled";
        // 异步执行时候手动触发
        this.onfulfilledFunc(this.value);
      }
    });
  };

  const reject = (reason) => {
    // 不建议使用setTimeout，因为需要保证promise属于微任务，可以使用MutationObserver模拟promise
    setTimeout(() => {
      if (this.status === "pending") {
        this.reason = reason;
        this.status = "rejected";
        // 异步执行时候手动触发
        this.onrejectedFunc(this.reason);
      }
    });
  };
  executor(resolve, reject);
}

Promise.prototype.then = function (onfulfilled, onrejected) {
  onfulfilled =
    typeof onfulfilled === "function" ? onfulfilled : (data) => data;
  onrejected =
    typeof onrejected === "function"
      ? onrejected
      : (error) => {
          throw error;
        };
  if (this.status === "fulfilled") {
    onfulfilled(this.value);
  }
  if (this.status === "rejected") {
    onrejected(this.reason);
  }

  // 支持executor内执行异步逻辑
  if (this.status === "pending") {
    this.onfulfilledFunc = onfulfilled;
    this.onrejectedFunc = onrejected;
  }
};

// test code

let p = new Promise((resolve, reject) => {
  resolve("data");
  // reject('reason')
  // setTimeout(() => {
  //   resolve("reason");
  // }, 2000);
});

p.then(
  (data) => console.log(data),
  (reason) => console.log(reason)
);

console.log("start");

```