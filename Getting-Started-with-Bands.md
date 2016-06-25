### Intro

Quick simplification before getting into technical definitions. You're going to see 3 terms thrown around a lot: `Band`, `Payload`, and `PayloadHandler`. While their technical definitions are important, keep in mind that it boils down to:

* `Payload` - a class that contains data properties and/or behavior

* `PayloadHandler` - a method that accepts a payload and does things with it

* `Band` - a class that allows you to specify what you want to do before the `PayloadHandler` is called, and after the `PayloadHandler` is executed.

### Definitions:

`Payload` - an object that contains some information required to execute the functionality within a `PayloadHandler`. All payloads inherit from `IPayload`.

`TPayload` - Bands are built with generic classes and payload handlers. `TPayload` will be used in this documentation to represent the concrete type of `Payload` that a `Band` or a `PayloadHandler` is capable of processing.

`PayloadHandler` - a method representing the innermost wrapped functionality. This method accepts a `Payload` of concrete type `TPayload` as a parameter. The `PayloadHandler` is defined when the `Action<TPayload>` constructor of a `Band<TPayload>` is called.

`IBand<TPayload>` - a generic interface to `Band<TPayload>' and defines the `Enter(TPayload payload)` behavior.

`Band<TPayload>` - an abstract generic wrapper that requires a `PayloadHandler` or an `IBand<TPayload>` for constructor initialization of any derived bands. Many `Band<TPayload>`s can be stacked before providing the `PayloadHandler`. All derived types must implement `OnEnter(TPayload payload)` and `OnExit(TPayload payload)`.

* When the `PayloadHandler` is supplied to the constructor of a `Band<TPayload>`, the `InnerMostBand<TPayload>` is initialized where the `Enter(TPlayload payload)` method executes the `PayloadHandler`. 

* If a `Band<TPayload>` derived type is supplied to the constructor of a band, it is initialized as the `InnerBand`. With this option, bands can be stacked on top of each other until an `Action<TPayload>` (`PayloadHandler`) is supplied and `InnerMostBand<TPayload>` is created.

* Each band, except for the `InnerMostBand<TPayload>`, has an `InnerBand` property. When `Enter(TPayload payload)` is executed, `InnerBand.OnEnter(TPayload payload)` is used to pass the payload to the next inner band.

* The `InnerMostBand<TPayload>` is a special band that is created for wrapping the `PayloadHandler`. When the `Enter(TPayload method)` of the `InnerMostBand<TPayload>` instance is executed, the payload is passed to the `PayloadHandler`.

* When `Enter(TPayload payload)` is called on any band, the band execute it's `OnEnter(TPayload payload)`, then call `Enter(TPayload payload)` of it's `InnerBand`. This continues until the `InnerMostBand<TPayload> is reached and the `PayloadHandler` is executed. Afterwards, the call stack will trace back up through the `Enter(TPayload payload)` methods, calling `OnExit(TPayload payload)` for each band on the way back up the stack.


##Example:

Note: this code can be found in a working console application at [examples/Bands.GettingStarted](https://github.com/larrynburris/Bands/tree/master/examples/Bands.GettingStarted).

Define some behavior that should be available on a payload processed by a band

	public interface IIncrementable
	{
		int Counter { get; }
		void Increment();
		void Decrement();
	}

Create the payload interface with required behavior. Note: Concrete payload types must inherit from `IPayload` or an interface that inherits from `IPayload`.

	public interface IIncrementablePayload : IPayload, IIncrementable
	{
	}

Create the concrete payload type. We have the required behavior for the IncrementablePayload behavior that we defined previously. Note: I've also inherited from `WritablePayload`, a payload used for the `ConsoleBand`, which we will use to show how to stack bands and also to see the output and prove that it works. The `ToString()` override is a requirement of the `WritablePayload`.

	public class CounterPayload : WritablePayload,  IIncrementablePayload
	{
		public int Counter { get; private set; }

		public void Decrement()
		{
			Counter--;
		}

		public void Increment()
		{
			Counter++;
		}

		public void AddTwo()
		{
			Counter += 2;
		}

		public override string ToString()
		{
			return string.Format("Counter: {0}", Counter);
		}
	}

Create a band. A couple things to note here.

* **`IncrementableBand<TPayload> : Band<TPayload>`** All derived bands must inherit from `Band<TPayload>` so that `InnerBand` and `Enter(TPayload payload)` are inherited. 

* **`where TPayload : IIncrementablePayload`** Since bands are generic, you should specify the behavior you expect from `TPayload` by constraining `TPayload` to some interface. In this scenario we are going to use the `IIncrementalPayload` interface as the constraint. By providing this constraint, we gain access to `payload.Increment()` and `payload.Decrement()`.

* **`public IncrementableBand(Action<TPayload> action) : base(action) { }`** This constructor allows `IncrementableBand` to be initialized as the closest band to the `InnerMostBand`. If this constructor is used, the `Action<TPayload>` passed to an `InnerMostBand<T>(Action<T> action)` constructor and set as the `PayloadHandler`. Note: You can add initialization logic in the derived band constructor if required. It isn't required in this case so constructor code block is empty.

* **`public IncrementableBand(IBand<TPayload> innerBand) : base(innerBand) { }`** This constructor allows `IncrementableBand` to wrap around other bands. If this constructor is used, the `IBand<TPayload>` passed in will be initialized as the `InnerBand` which will be entered from this band. Note: You can add initialization logic in the derived band constructor. It isn't required in this case so the constructor code block is empty.

* **`public override void OnEnter(TPayload payload)`** The abstract Band<TPayload> that custom bands are derived from haave abstract methods `OnEnter(TPayload payload)` and `OnExit(TPayload payload)`. These methods are required to be implemented on any derived ban and derive the behavior entering and exiting any band.

```
	public class IncrementableBand<TPayload> : Band<TPayload> where TPayload : IIncrementablePayload
	{
		public IncrementableBand(Action<TPayload> action) : base(action) { }

		public IncrementableBand(IBand<TPayload> innerBand) : base(innerBand) { }

		public override void OnEnter(TPayload payload)
		{
			Console.WriteLine("Calling payload.Increment()");
			payload.Increment();
		}

		public override void OnExit(TPayload payload)
		{
			Console.WriteLine("Calling payload.Decrement()");
			payload.Decrement();
		}
	}
```

We know that we added the `Increment()` and `Decrement()` behaviors on the `IIncrementable` interface that is associated with our band constraint. In this band, the `OnEnter(TPayload payload)` method will call `Increment()` on the payload before passing it to the inner band. We also call `Decrement()` on the payload on exiting this band.

We've created a derived `Band` and a `Payload` already. Let's define a `PayloadHandler`. Remember, `PayloadHandler` is really just an `Action<TPayload>`, so that means we just need to write a method that accepts a `Payload` with type `TPayload` as a parameter.

	public static void CallAddTwo(CounterPayload payload)
	{
		Console.WriteLine("Calling payload.AddTwo()");
		payload.AddTwo();
	}

Recall that we also added an `AddTwo` method to the `CounterPayload`. The method `CallAddTwo(CounterPayload payload)` is going to write to the console and call `AddTwo` on the `Payload`. 

### Usage

The minimum requirements to use _Bands_ are a derived `Band`, a `PayloadHandler`, and a `Payload`. Let's see what we've got:

	          *Band*: IncrementableBand<TPayload> where TPayload : IIncrementablePayload
	       *Payload*: CounterPayload (which inherits from IncrementablePayload)
	*PayloadHandler*: CallAddTwo(CounterPayload payload)

We've got the minimum requirements. Ok, we can get started by creating an instance of the concrete payload class:

       var counterPayload = new CounterPayload();

Next, instantiate a band where `TPayload` is `CounterPayload`. Note: the parameter of the `PayloadHandler` must match the `Payload` type specified on the band at initialization. In our case, the `CallAddTwo` method meets that requirement.

       var band = new IncrementerBand<CounterPayload>(AddTwo);

Let's run it.

       band.Enter(counterPayload);

Ok, that's boring. What happened? Who knows, because we don't have any output. So let's get some output. Recall that we inherited from WritablePayload on CounterPayload as well. Doing so allows us to pass using `CounterPayload` with the `ConsoleWriterBand<TPayload>` band, which calls `ToString()` on the payload and passes that value to the console `OnEnter` and `OnExit`. We're going to stack `ConsoleWriterBand`s around our `IncrementableBand` so that we can see the state of our `CounterPayload` as we enter and exit each band.

	var innerConsoleBand = new ConsoleWriterBand<CounterPayload>(CallAddTwo);
	var incrementableBand = new IncrementableBand<CounterPayload>(innerConsoleBand);
	var outerConsoleBand = new ConsoleWriterBand<CounterPayload>(incrementableBand);

	var payload = new CounterPayload();
	outerConsoleBand.Enter(payload);

Firstly, `var innerConsoleBand = new ConsoleWriterBand<CounterPayload>(CallAddTwo);` creates a creates a `ConsoleWriterBand` whose `InnerBand` is the `InnerMostBand` which contains the `PayloadHandler`: `CallAddTwo`.

        Band: innerConsoleBand     Band: InnerMostBand
        ||                         ||
        1. OnEnter()               ||
        2. InnerBand.Enter()       ||
        ||                         3. CallAddTwo(payload)
        4. OnExit()                ||

Next, `var incrementableBand = new IncrementableBand<CounterPayload>(innerConsoleBand);` is wrapping `innerConsoleBand` with and `IncrementalBand`. Remember, passing an `IBand<TPayload>` to a derived band constructor sets the `IBand<TPayload>` parameter as the outer band's `InnerBand` variable. Let's see what that looks like.

        Band incrementableBand     Band: innerConsoleBand     Band: InnerMostBand
        ||                         ||                         ||
        1. OnEnter()               ||                         ||
        2. InnerBand.Enter()       ||                         ||
        ||                         3. OnEnter()               ||
        ||                         4. InnerBand.Enter()       ||
        ||                         ||                         5. CallAddTwo(payload)
        ||                         6. OnExit()                ||
        7. OnExit()                ||                         ||

Ok, we also want to see the initial and final state of the `CounterPayload`, so we wrap another `ConsoleWriterBand` around `incrmeentableBand` with the line `var outerConsoleBand = new ConsoleWriterBand<CounterPayload>(incrementableBand);`. Let's see the what our final band stack looks like.

        Band: outerConsoleBand     Band: incrementableBand     Band: innerConsoleBand     Band: InnerMostBand
        ||                         ||                         ||                          ||
        1. OnEnter()               ||                         ||                          ||
        2. InnerBand.Enter()       ||                         ||                          ||
        ||                         3. OnEnter()               ||                          ||
        ||                         4. InnerBand.Enter()       ||                          ||
        ||                         ||                         5. OnEnter()                ||
        ||                         ||                         6. InnerBand.Enter()        ||
        ||                         ||                         ||                          7. CallAddTwo(payload)
        ||                         ||                         8. OnExit()                 ||
        ||                         9. OnExit()                ||                          ||
        10. OnExit()               ||                         ||                          ||

To start the process, we initialize a concrete payload and call `Enter()` on the outermost band:

	var payload = new CounterPayload();
	outerConsoleBand.Enter(payload);

What should we expect? Our process starts with `outerConsoleBand.Enter(payload);` which is going to step into the `OnEnter` method of `outerConsoleBand`. We can follow the numbers in the diagram:

1. Output 'payload.ToString()' to console. `payload.Counter` value is initialized at 0 so we can expect that here.
2. Enter inner band: `incrementableBand`
3. Calls `Increment()` on `payload`
4. Enter inner band: `innerConsoleBand`
5. Output `payload.ToString()` to console. Because of the `Increment()` call, we can expect `payload.Counter` to be 1
6. Enter inner band: `InnerMostBand`
7. Pass `payload` to to the `PayloadHandler`. `CallAddTwo` is going to add 2 to `payload.Counter`
8. Step back out to `innerConsoleBand.OnExit()`. Output `payload.ToString()` which we can expect to be 3
9. Step back out to `incrementableBand.OnExit()` which calls `Decrement()` on `payload`
10. Step back out to `outerConsoleBand.OnExit()`. Output `payload.ToString()` which we caan expect to be 2.

All done!

Actual output of _Bands.GettingStarted_ console application:

	Getting started with Bands!
	Counter: 0
	Calling payload.Increment()
	Counter: 1
	Calling payload.AddTwo()
	Counter: 3
	Calling payload.Decrement()
	Counter: 2
	Kinda badass, right?
