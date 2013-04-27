A fundamental need of any asynchronous system is to defer actions until the necessary input is ready. Reactor addresses this need by providing an efficient assignment and dispatching mechanism so that an `Action<T>` can be assigned to a `Selector` and, at some point in the future, the action is dispatched with the appropriate input value. This is an example of the **deferment** of an action. But simply deferring an action isn’t always sufficient. Sometimes one needs to defer a **value** instead. 

If a library service method is called by a user to perform some action and the result of the computation may not be immediately available, then the library code must return some form of a `Promise` to the user. A `Promise`, then, is simply a thread-safe way for the user to be notified of the value when it’s available.

### What is a Promise promising?

It’s not always clear what a `Promise` implementation is actually promising. For our purposes, a `Promise` could be defined as: a programmatic guarantee that at some point in the future either a value or an `Exception` will be delivered to the `Promise` and it will transition out of a “waiting” to a “completed” state that may be further defined as either “success” or “failure”. A failed state means the value of the Promise is an Exception. Once a Promise has been set, it can’t be reset or reused and the actions assigned to it will never be invoked again after the first time.

### Therein lies the Wub

(...[an obscure reference](http://en.wikipedia.org/wiki/Beyond_Lies_the_Wub) to my favorite SciFi author [Phillip K. Dick](http://en.wikipedia.org/wiki/Philip_K._Dick), if you were wondering ;) If a `Promise` were just the above, then things would be very simple indeed. Unfortunately, expectations around what a `Promise` can do are murky. If an action can be assigned to a `Promise`, then _how many_ actions can be assigned? If more than one action is to be taken, do they all have to take the same initial input parameter? Do they run synchronously or asynchronously? Do they return values? If they do return values, does that value go into the next action as its input parameter for the purpose of value chaining?

### Promises/A+

In Reactor, we’ve taken a best-effort approach to implement the [Promises/A+ spec](http://promises-aplus.github.io/promises-spec/). This spec defines a Javascript-based `Promise` API that is, language differences notwithstanding, an easy-to-use and reasonably complete specification for how user code should interact with a Promise to be properly notified of success or failure. It is rather Javascript-centric, as one might expect, so it may not feel as comfortable to pure Java developers. That’s why the discussion about how actions are assigned (and subsequently invoked) is an important one to have.

The spec defines a method called `then` that takes two parameters: an `Action<T>` as the success or value action, and a possibly null `Action<Throwable>` error handler. The spec also defines a composition scenario in which return values from handlers are passed on to the next handler in the chain and so on.

The problem with this approach from the Java perspective is that there is no such concept as a strongly-typed Promise in Javascript. In Java, however, the Promise should be strongly-typed to its value. So a `Promise<T>` should only accept actions that will operate on (or optionally ignore) the `<T>`.

### Composition or Iteration

Given three actions to take when a result is available: A<sub>1</sub>, A<sub>2</sub>, and A<sub>3</sub>, there should be a way to compose those actions together such that their invocation occurs in the order in which they were assigned and that their input values are identical (which will be the value that is populating the `Promise` itself) and it should be possible to block the calling thread until all actions have been completed--especially if those actions are occurring in a different thread than the caller.

Simply maintaining a `List<A>` of actions to take would result in an iterative approach to action execution. As it is currently implemented, however, a Promise’s actions are composed by nesting calls to actions one within another to guarantee that by submitting the top-level action to the Dispatcher, the call will cascade through the various assigned actions in the proper thread.

Optionally, a `Promise` should not necessarily prevent the assignment of arbitrary actions that don’t care about the value--maybe it’s only important that the action be triggered when the value is available but it doesn’t matter to the action what that actual value is because it will be used later by another component.

### Being all things to all users

The expectations around a `Promise` abstraction are understandably high because it is one of the most important components in an asynchronous system. That’s why it’s important for each user that expects to leverage a `Promise` to weigh in with their use cases and wish lists so we can try as hard as we can to come up with a `Promise` API that really can be all things to all users. If it’s not possible to create a single component, then the worst case scenario is that we actually have two interoperable components: a `Promise` for deferring values and a `Composition` for composing arbitrary actions together that can be waited on.