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

