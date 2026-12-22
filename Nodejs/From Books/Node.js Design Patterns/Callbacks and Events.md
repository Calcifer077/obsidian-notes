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

There are some conventions  followed by Node.js core API, and also by majority of the userland modules and applications when it comes to CPS APIs and callbacks.

### The callback comes last

The standard convention is that when a function accepts a callback as input, this has to be passed as the last argument. It is true even in the presence of optional arguments. The reason for this convention is that the function call is more readable in case the callback is defined in place. 

```
readFile(filename, [options], callback)
```

### Any error always comes first 

In CPS, errors are propagated like any other type of result, which means using callbacks. In Node.js, any *error* produced by a CPS function is *always passed as the first argument of the callback*, and any actual result is passed starting from the second argument. If the operation succeeds without errors, the first argument will be `null` or `undefined`. 

```js
readFile('foo.txt', 'utf-8', (err, data) => {
	if(err) {
		handleError(err)
	} else {
		processData(data)
	}
})
```

It is best practice to always check for the presence of an error. 

### Propagating errors 

Propagating errors in synchronous, direct style functions is done with the well-known `throw` statement, which causes the error to jump up  in the call stack until it is caught.

In asynchronous CPS, however, proper error propagation is done by simply passing the error to the next callback in the chain. The typical pattern looks as follows:

```js
import { readFile } from "fs";
function readJSON(filename, callback) {
  readFile(filename, "utf8", (err, data) => {
    let parsed;
    if (err) {
      // propagate the error and exit the current function
      return callback(err);
    }
    try {
      // parse the file contents
      parsed = JSON.parse(data);
    } catch (err) {
      // catch parsing errors
      return callback(err);
    }
    // no errors, propagte just the data
    callback(null, parsed);
  });
}
```

Use `callback` to propagate errors in asynchronous operations. If we have some synchronous operation, use a `try...catch` block around it, and than use the `callback` to propagate the error. Lastly, if everything goes well, invoke `callback` with `null` as the first argument to indicate that there are no errors. 

We refrained from invoking `callback` from within the `try` block. This is because doing so would catch any error thrown from the execution of the callback itself.

### Uncaught exceptions 

Sometimes, it can happen that an error is thrown and not caught within the callback of an asynchronous function. This could happen if, for example, we had forgotten to surround `JSON.parse()` with a `try...catch` statement in the `readJSON()` function we defined above. Throwing an error inside an asynchronous callback would cause the error to jump up the event loop. Node will print the stack trace and crash the process (exit code 1). 

To demonstrate this, remove the `try...catch` block surrounding `JSON.parse()` from the `readJSON()` function we defined above:

```js
function readJSONThrows (filename, callback) {
	readFile(filename, 'utf-8', (err, data) => {
		if(err) {
			return callback(err)
		}
		callback(null, JSON.parse(data))
	})
}
```

If there is any error in `JSON.parse`, we don't have any way of catching that. If you try to parse any invalid JSON file with it, it will result in the application being abruptly terminated. The exception will travel from our callback, up the call stack, and then straight into the event loop. 

This means that wrapping the invocation of `readJSONThrows()` with a `try...catch` block will not work.

As mentioned previously, the application will abort the moment an exception reaches the event loop. However, we still have the chance to perform some cleanup or logging before the application terminates. When this happens, Node.js will emit a special event called `uncaughtException`, just before exiting the process. The following code shows a sample use case:

```js
process.on("uncaughtException", (err) => {
  console.error("There was an uncaught error", err);
  process.exit(1); //mandatory (as per the Node.js docs)
});
```

The last line `process.exit(1)` is mandatory, otherwise your application would still be running. If you don't do so, you application might be inconsistent. For example, there might still be incomplete I/O requests running. That's why it is always advised, especially in production, to never leave the application running after an uncaught exception is received. Instead, the process should exit immediately (can do after some cleanup). This is also known as **fail-fast** approach.

# The Observer pattern 

The Observer pattern defines an object (called subject) that can notify a set of observers (or listeners) when a change in its state occurs. 

The main difference from the callback pattern is that the subject can actually notify multiple observers, while a traditional CPS callback will usually propagate its result to only one listener, the callback.

## The EventEmitter 

The Observer pattern is built into the core and is available through the `EventEmitter` class. The `EventEmitter` class allows us to register one or more functions as listeners, which will be invoked when a particular event type is fired.

![](../../../assets/Pasted%20image%2020261218180838.png)

The `EventEmitter` is exported from the `events` core module. The following code shows how we can obtain a reference to it:

```js
import { EventEmitter } from 'events'
const emitter = new EventEmitter()
```

The essential methods of the `EventEmitter` are as follows:

- `on(event, listener)`: This method allows us to register a new listener (a function) for the given event type (a string)
- `once(event, listener`: This method registers a new listener, which is then removed after the event is emitted for the first time.
- `emit(event, [args1], [...])`: This method produces a new event and provides additional arguments to be passed to the listeners.
- `removeListener(event, listener)`: This method removes a listener for the specified event type.

All the preceding methods will return the `EventEmitter` instance to allow chaining. The `listener` function has the signature `function([arg1], [...])`, so it simply accepts the arguments provided at the moment the event is emitted.

## Creating and using the EventEmitter 

Let's now see how we can use an `EventEmitter` in practice. The simplest way is to create a new instance and use it immediately.

```js
import { EventEmitter } from "events";
import { readFile } from "fs";

function findRegex(files, regex) {
  const emitter = new EventEmitter();
  for (const file of files) {
    readFile(file, "utf8", (err, content) => {
      if (err) {
        return emitter.emit("error", err);
      }

      emitter.emit("fileread", file);
      const match = content.match(regex);
      if (match) {
        match.forEach((elem) => emitter.emit("found", file, elem));
      }
    });
  }
  return emitter;
}
```

The function we just defined returns an `EventEmitter` instance that will produce three events:
- `fileread`, when a file is being read 
- `found`, when a match has been found 
- `error`, when an error occurs during reading the file 

Let's see how we can use this function:

```js
findRegex(["file1.txt", "file2.txt"], /some-regex/g)
  .on("fileread", (file) => console.log(`Read file: ${file}`))
  .on("found", (file, match) => console.log(`Found match in ${file}: ${match}`))
  .on("error", (err) => console.error(`Error: ${err.message}`));
```

In the above code, we just register listeners for each of the three event types.

## Propagating errors 

As with callbacks, the `EventEmitter` can't just `throw` an exception when an error condition occurs. Instead, the convention is to emit a special event, called `error`, and pass an `Error` object as an argument. 

## Making any object observable 

Normally, you wouldn't just use `EventEmitter` on its own. Instead, you would see it being extended by other classes. This enables a class to inherit the capabilities of the `EventEmitter`.

```js
import { EventEmitter } from "events";
import { readFile } from "fs";

class FindRegex extends EventEmitter {
  constructor(regex) {
    super();
    this.regex = regex;
    this.files = [];
  }

  addFile(file) {
    this.files.push(file);
    return this;
  }

  find() {
    for (const file of this.files) {
      readFile(file, "utf8", (err, content) => {
        if (err) {
          return this.emit("error", err);
        }
        this.emit("fileread", file);
        const match = content.match(this.regex);
        if (match) {
          match.forEach((elem) => this.emit("found", file, elem));
        }
      });
    }
    return this;
  }
}
```

> Always remember to use `super()` in the constructor to initialize the `EventEmitter` internals. 

The following is an example of how to use the `FindRegex` class we just defined:

```js
const findRegexInstance = new FindRegex(/hello \w+/);
findRegexInstance
  .addFile("fileA.txt")
  .addFile("fileB.json")
  .find()
  .on("found", (file, match) =>
    console.log(`Matched "${match}" in file 
${file}`),
  )
  .on("error", (err) => console.error(`Error emitted ${err.message}`));
```

You will now notice how the `FindRegex` object also provides the `on()` method, which is inherited from the `EventEmitter`. 

## EventEmitter and memory leaks 

When subscribing to events with a long life span, it is extremely important that we **unsubscribe** our listeners once they are no longer needed. This allows us to release the memory used by the objects in a listener's scope and prevent **memory leaks**. Unreleased `EventEmitter` listeners are the main source of memory leaks in Node.js.

A memory leak is a software defect whereby memory that is no longer needed is not released, causing the memory usage of an application to grow indefinitely. For example, consider the following code:

```js
const thisTakesMemory = 'A big string...'
const listener = () => {
	console.log(thisTakesMemory)
}
```

The variable `thisTakesMemory` is referenced in the listener and therefore its memory is retained until the listener is released from `emitter`, or until `emitter` itself is garbage collected, which can only happen when there are no more active references to it, making it unreachable.

This means that if an `EventEmitter` remains reachable for the entire duration of the application, all its listeners do too, and with them all the memory they reference. If for example, we register a listener to a "permanent" `EventEmitter` at every incoming HTTP request and never release it, then we are causing a memory leak. The memory will grow indefinitely, eventually crashing the application. To prevent such a situation, we can release the listener with the `removeListener()` method of the `EventEmitter`:

```js
emitter.removeListener('an_event', listener)
```

When the count of listeners registered to an event exceeds a specific amount (by default 10), the `EventEmitter` will produce a warning. We can adjust this limit by using the `setMaxListeners()` method of `EventEmitter`. 

We can also use `once(event, listener)` instead of `on(event, listener)` to automatically unregister a listener after the event is received for the first time. However, if the event we specify is never emitted, then the listener is never released, causing a memory leak.

## Synchronous and asynchronous events 

As with callbacks, events can also be emitted synchronously and asynchronously. It is crucial that we never mix the two approaches in the same `EventEmitter`, but even more importantly, we should never emit the same type using a mix of synchronous and asynchronous code. 

## EventEmitter versus callbacks 

A common dilemma when defining an asynchronous API is deciding whether to use an `EventEmitter` or simply accept a callback. The general differentiating rule is semantic: callbacks should be used when a result must be returned in an asynchronous way, while events should be used when there is a need to communicate that something has happened. 

You can achieve the same thing using both. Consider the following code as an example:

```js 
import { EventEmitter } from "events";

function helloEvents() {
  const eventEmitter = new EventEmitter();
  setTimeout(() => eventEmitter.emit("complete", "hello world"), 100);
  return eventEmitter;
}

function helloCallback(cb) {
  setTimeout(() => cb(null, "hello world"), 100);
}

helloEvents().on("complete", (message) => {
  console.log(message);
});

helloCallback((err, message) => console.log(message));
```

The two functions `helloEvents()` and `helloCallback` can be considered equivalent in terms of functionality. The first communicates the completion of the timeout using an event, while the second uses a callback. But what really differentiates them is the readability, the semantics, and the amount of code that is required for them to be implemented or used. 

Below are some hints, which you can use to decide which method to use:

- The `EventEmitter` should be used when the same event can occur multiple times, or may not occur at all. A callback, in fact, is expected to be invoked exactly once, whether the operation is successful or not. 
- An API that uses callbacks can notify only one particular callback, while using an `EventEmitter` allows us to register multiple listeners for the same event. 

## Combining callbacks and events

There are some particular circumstances where the `EventEmitter` can be used in conjunction with a callback.

One example of this pattern is offered by the `glob` package, a library that performs glob-style file searches. The main entry point of the module is the function it exports, which has the following signature:

```js
const eventEmitter = glob(pattern, [options], callback)
```

The function takes a `pattern` as the first argument, a set of `options`, and a `callback` that is invoked with the list of all the files matching the provided pattern. At the same time, the function returns an `EventEmitter`, which provides a more fine-grained report about the state of the search process. For example, it is possible to be notified in real time when a match occurs by listening to the `match` event, to obtain the list of all the matched files with the `end` event, or to know whether the process was manually aborted by listening to the `abort` event. The following code shows what this looks like in practice:

```js
import glob from "glob";

glob("data/*.txt", (err, files) => {
  if (err) {
    return console.error(err);
  }
  console.log(`All files found: ${JSON.stringify(files)}`);
}).on("match", (match) => console.log(`Match found: ${match}`));
```
