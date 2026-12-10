---
title: Callbacks and Events
created: 2026-12-06
tags:
  - nodejs
---
In synchronous programming, we see code as a series of consecutive computing steps that solve a specific problem. Every operation is blocking, which means that only when a  operation is completed, it is possible to execute the next one.

On the other side, in asynchronous programming, some operations, such as reading from a file or performing a network request, are launched and then executed "in background". When we invoke an asynchronous operations, the instruction that follows is executed immediately, even if the previous asynchronous operation has not finished yet. We need to get notified when an asynchronous operations completes, so that we can do something with that result. The most basic mechanism to get notified is **callback**, which is nothing more than a function invoked by the runtime with the result of an asynchronous operation. 

# The Callback pattern 

