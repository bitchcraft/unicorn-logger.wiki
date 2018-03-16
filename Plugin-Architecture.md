# UnicornLogger Plugin Architecture

**Work in progress**

## Summary

As a plugin/middleware developer you

* have to write a plugin that can be instantiated (new MyPlugin)
* you can optionally expose `initalize()` and `call()` methods
	* `initalize(donkeycorn: UnicornLoggerInstanceOrMutator)` gives you the option to register new methods
	* `call(methodName: string, next: (args: Array<*>) => void, args: Array<*>)`

## UnicornLoggerInstanceOrMutator

* `registerMethod(methodName: string)`
* `applyMiddlewares(methodName: string, args: Array<*>)`
* `use(middleware: MiddlewareOrPluginInstance)`

```js
const applyMethod = (methodName) => (args) => {
    this.applyMiddlewares(methodName, args);
    return this;
}

class UnicornLogger {
	static globalMiddlewares = new Immutable.OrderedSet()
	middlewares = new Immutable.OrderedSet()
	
	// …
	registerMethod(methodName: string) {
		if (this[methodName]) return typeof this[methodName] === 'function';
		this[methodName] = applyMethod(methodName);
		return true;
	}

	static registerMethod(methodName: string) {
		if (UnicornLogger.hasOwnProperty(methodName)) return typeof UnicornLogger.prototype[methodName] === 'function';
		UnicornLogger.prototype.methodName = applyMethod(methodName);
		return true;
	}

	use(middleware: MiddlewareOrPluginInstance) {
		this.middlewares.add(middleware);
	}

	static use(middleware: MiddlewareOrPluginInstance) {
		UnicornLogger.globalMiddlewares.add(middleware);
	}

	applyMiddlewares(methodName: string, args: Array<*>) {
		if (!this.iterator) {
			const middlewares = new Immutable.OrderedSet(
				Array.from(UnicornLogger.globalMiddlewares)
					.concat(Array.from(this.middlewares))
			);
			this.iterator = middlewares.entries();
		}
		const nextMiddleware = this.iterator.next().value;
		const next = () => this.applyMiddlewares(methodName, args);
		if (typeof nextMiddleware.call === 'function') {
			nextMiddleware.call(methodName, next, args);
		} else next();
	}
}
```

## UnicornLoggerMiddleware
```js
interface middleware {
	initialize?(logger: UnicornLoggerInstanceOrMutator): void;
	call?(methodName: string, next: (args: Array<*>) => void, args: Array<*>);
}
```
### Example Middleware
```js
class ExamplePlugin {
	setup(logger) {
		logger.registerMethod('sample');      
	}

	log(args) {
		console.log('example', ...args);
	}

	call(method, next, ...args) {
		if (method === 'sample') {
			this.log(args);
			return next('Sampled!', ...args);
		}
		return next();
	}
} 
```