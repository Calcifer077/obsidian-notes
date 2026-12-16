---
title: Callbacks and Events
created: 2026-12-06
tags:
  - nodejs
---
In synchronous programming, we see code as a series of consecutive computing steps that solve a specific problem. Every operation is blocking, which means that only when a  operation is completed, it is possible to execute the next one.

On the other side, in asynchronous programming, some operations, such as reading from a file or performing a network request, are launched and then executed "in background". When we invoke an asynchronous operations, the instruction that follows is executed immediately, even if the previous asynchronous operation has not finished yet. We need to get notified when an asynchronous operations completes, so that we can do something with that result. The most basic mechanism to get notified is **callback**, which is nothing more than a function invoked by the runtime with the result of an asynchronous operation. 

# The Callback pattern 

Callbacks are functions that are invoked to propagate the result of an operation. 

## The continuation-passing style 

In JS, a callback is a function that is passed as an argument to another function and is invoked with the result when the operation completes. In functional programming, this way of propagating the result is called **continuation-passing style (CPS)**. It simply means that a result is propagated by passing it to another function (the callback), instead of directly returning it to the caller.

### Synchronous CPS 

Let's take a look at a simple synchronous function:

```js
function add (a, b) {
	return a + b
}
```

The result is passed back to the caller using the `return` instruction. This is also called **direct style**, and it represents the most common way of returning a result in synchronous programming. 

The equivalent CPS of the preceding function would be as follows:

```js
function addCps (a, b, callback){
	callback(a + b)
}
```

The `addCps()` function is a synchronous CPS function. It's synchronous because it will complete its execution only when the callback completes its execution too. The following code demonstrates this statement:

```js
console.log('before')
addCps(1, 2, result => console.log(`Result: ${result}`))
console.log('after')
```

Since `addCps()` is synchronous, the previous code will trivially print the following:

```
before
Result: 3
after
```

### Asynchronous CPS 

Let's consider a case where the `addCps()` function is asynchronous:

```js
function additionAsync (a, b, callback) {
	setTimeout(() => callback(a, + b), 100)
}
```

We used `setTimeout()` to simulate an asynchronous invocation of the callback, `setTimeout()` adds a task to the event queue that is executed after the given number of milliseconds. 

```js
console.log('before')
addCps(1, 2, result => console.log(`Result: ${result}`))
console.log('after')
```

Output: 

```
before 
after 
Result: 3
```

Since `setTimeout()` triggers an asynchronous operation, it doesn't wait for the callback to be executed; instead, it returns immediately, giving the control back to `additionAsync()`, and then back again to its caller. 

![](../../../assets/Pasted%20image%2020261215224824.png)

### Non-CPS callbacks 

There are several circumstances in which the presence of a callback argument might make us think that a function is asynchronous or is using a CPS. That's not always true. Let's take, for example, the `map()` method of an Array object:

```js
const result = [1, 5, 7].map(el => el - 1)
console.log(result) // [0, 4, 6]
```

Clearly, the callback is used just to iterate over the elements of the array, and not to pass the result of the operation. The difference from CPS callback is that CPS callback will not return the result but call the callback instead.

## Synchronous or asynchronous?

### An unpredictable function 

You shouldn't have a API that behaves synchronously under certain conditions and asynchronously under others. Here's a code example:

```js
import { readFile } from "fs";

const cache = new Map();

function inconsistentRead(filename, cb) {
  if (cache.has(filename)) {
    // invoked synchronously
    cb(cache.get(filename));
  } else {
    // asynchronous function
    readFile(filename, "utf8", (err, data) => {
      cache.set(filename, data);
      cb(data);
    });
  }
}
```

### Unleashing Zalgo 

Zalgo is what you get when a function behaves **synchronously in some cases and asynchronously in others**

Now, let's discuss how the use of above defined unpredictable function can easily break the application. Consider the following code:

```js
function createFileReader(filename) {
  const listeners = [];
  inconsistentRead(filename, (value) => {
    listeners.forEach((listener) => listener(value));
  });
  return { onDataReady: (listener) => listeners.push(listener) };
}
```

Let's see how to use the `createFileReader()` function:

```js
const reader1 = createFileReader("data.txt");
reader1.onDataReady((data) => {
  console.log(`First call data: ${data}`);
  // ...sometime later we try to read again from
  // the same file
  const reader2 = createFileReader("data.txt");
  reader2.onDataReady((data) => {
    console.log(`Second call data: ${data}`);
  });
});
```

The preceding code will print the following:

```
First call data: some data 
```

As you can see, the callback of the second reader is never invoked, Let's see why:

**What happens with reader1**

- The first time, the file is not in the cache.
- So `inconsistentRead` has to go and read the file, which takes some time.
- Meanwhile, the code keeps moving. `createFileReader` finishes, and you add your listener with `onDataReady`.
- When the file finally loads, your listener is already waiting, so it gets called. It prints "First call data".

**What happens with reader2**

- The second time, the file is already in the cache.
- So `inconsistentRead` doesn't wait. It gives you the data **instantly**, before `createFileReader` has even finished.
- At that moment, nobody has added a listener yet, so the data is sent to nobody.
- After that, `createFileReader` finishes and you add your listener, but it's too late. The data has already gone by, and it will never be sent again.

### Using synchronous APIs

The lesson to learn from *Unleashing Zalgo* is that either your API should be fully synchronous or asynchronous. 

In the above example, you could have used `fs.readFileSync()` function in place of its asynchronous counterpart. The code would become as follows:

```js
import { readFileSync } from "fs";

const cache = new Map();

function consistentReadSync(filename) {
  if (cache.has(filename)) {
    return cache.get(filename);
  } else {
    const data = readFileSync(filename, "utf-8");
    cache.set(filename, data);
    return data;
  }
}
```

### Guaranteeing asynchronicity with deferred execution 

Another alternative for fixing our `inconsistentRead()` function is to make it purely asynchronous. The trick here is to schedule the synchronous callback invocation to be executed "in the future" instead of it being run immediately in the same event loop cycle. In Node.js, this is possible with `process.nextTick()`, which defers the execution of a function after the currently running operation completes. 

Our above function can be made asynchronous as follows:

```js
import { readFile } from "fs";

const cache = new Map();

function consistentReadSync(filename) {
  if (cache.has(filename)) {
    process.nextTick(() => {
      return cache.get(filename);
    });
  } else {
    readFile(filename, (err, data) => {
      if (err) throw err;
      cache.set(filename, data);
      return data;
    });
  }
}
```

To know more about `nextTick`, refer here: [[../../Node.js Event Loop.md#|Node.js Event Loop]]
## Node.js callback conventions 

### The callback comes last