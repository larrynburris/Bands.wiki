## Getting Started with Bands

`Payload` - an object that contains some information required to execute the functionality within a `PayloadHandler`. All payloads inherit from `IPayload`.

`TPayload` - Bands are built with generic classes and payload handlers. `TPayload` will be used in this documentation to represent the concrete type of `Payload` that a `Band` or a `PayloadHandler` is capable of processing.

`PayloadHandler` - a method representing the innermost wrapped functionality. This method accepts a `Payload` of concrete type `TPayload` as a parameter. The `PayloadHandler` is defined when the `Action<TPayload>` constructor of a `Band<TPayload>` is called.

`IBand<TPayload>` - a generic wrapper of another `Band<TPayload>` and/or a `PayloadHandler`. Each `Band<TPayload>` has a `Run(TPayload payload)` method.

`Band<TPayload>` - a band requires an `PayloadHandler` or an `IBand<TPayload>` for constructor initialization. Many `Band<TPayload>` can be stacked before providing the `PayloadHandler`.

* When the `PayloadHandler` is supplied to the constructor of a `Band<TPayload>`, the `InnerMostBand<TPayload>` is initialized where the `Run(TPlayload payload)` method executes the `PayloadHandler`. 

* If a `Band<TPayload>` is supplied to the constructor, it is initialized as the `InnerBand`. With this option, bands can be stacked on top of each other until an `Action<TPayload>` (`PayloadHandler`) is supplied and `InnerMostBand<TPayload>` is created.

* Each band, except for the `InnerMostBand<TPayload>`, has an `InnerBand` property. When `Run(TPayload payload)` is executed, `InnerBand.Run()` is used to pass the payload to the next inner band.

* The `InnerMostBand<TPayload>` is a special band that is created for wrapping the `PayloadHandler`. When the `Run(TPayload method)` of the `InnerMostBand<TPayload>` instance is executed, the payload is passed to the `PayloadHandler`.

##Example:

Define some behavior that should be available on a payload processed by a band

	public interface IIncrementable
	{
		void Increment();
		void Decrement();
	}

Create the payload interface with required behavior

	public interface IIncrementablePayload : IPayload, IIncrementable
	{
	}

Create the concrete payload type

	public class CounterPayload : IIncrementablePayload
	{
		public int Counter { get; set; }

		public void Increment()
		{
			Counter++;
		}

		public void Decrement()
		{
			Counter--;
		}
	}

Create a band. Bands are generic, so you specify the behavior you expect by constraining `TPayload` to some interface. In this scenario we are going to use the `IIncrementalPayload` interface as the constraint. Note: `TPayload` must inherit from `IPayload`.

	public class IncrementerBand<TPayload> where TPayload : IIncrementablePayload
	{
		public IncrementerBand(Action<TPayload> payloadHandler) : base(payloadHandler) { }

		public IncrementerBand(IBand<TPayload> innerBand) : base(innerBand) { }

  		public override void Run(TPayload payload)
  		{
  			payload.Increment();
			InnerBand.Run(payload);
			payload.Decrement();
   		}
	}

We know that we added the `Increment()` behavior on the `IIncrementable` interface that is associated with our band constraint. In this band, the `Run(TPayload payload)` method will call `Increment()` on the payload before passing it to the inner band.

**Note:** notice that the `Run(TPayload payload)` method is marked with the `override` modifier. This is necessary for any custom bands that are created with the intention of stacking. If `override` modifier is not set, then the band cannot be used as an `InnerBand`.

### Usage

To use a band, the minimum requirements are a band, a payload handler, and a payload. Let's define a payload handler. Note: the parameter of the payload handler must match the payload type specified on the band at initialization.

	public void AddTwo(CounterPayload payload)
	{
		payload.Counter += 2;
	}

Now, lets create a paylaod:

       var counterPayload = new CounterPayload();

Lastly, instantiate a band where `TPayload` is `CounterPayload`:

       var band = new IncrementerBand<CounterPayload>(AddTwo);

Let's run it.

       band.Run(counterPayload);

### What will happen?

The `CounterPayload` instance `Counter` parameter was initialized to `0` by default. On entering the `IncrementerBand.Run()` method, `counterPayload.Increment()` is called increasing it to `1`. Next, `InnerBand.Run()` is executed, which calls the `InnerMostBand.Run()` and executes the payload handler `AddTwo()` method. `Counter` is increased to `3`. When `AddTwo()` is completed, the call stack returns to `InnerMostBand.Run()`. Since no further action is required in this method, the call stack returns to the `IncrementerBand.Run()` method. The next step in the `IncrementerBand.Run()` method is to call `Decrement()` which decreases the value of `Counter` to `2`. After that step is complete, the call stack returns to the top level where `band.Run()` was called.

### Visualized


	1 \\------IncrementerBand------// 6
	   2 \\----InnerMostBand----// 5
	      3 \\-PayloadHandler-// 4

The execution starts at the top band entry point, or `IncrementerBand.Run()` method in this example, and goes deeper into the call stack until it reaches the `PayloadHandler` and then steps it's way back out until it's completed the top band entry point method. Any number of bands can be stacked.