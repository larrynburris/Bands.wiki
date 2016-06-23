### Bands

An library attempting to provide a means of separating boilerplate logic from business logic without opinions about how the boilerplate logic should be implemented. Bands is intended for use with .NET 4.0+ libraries.

### Built-in Bands

Note: if you are unfamiliar with the terminology used below, see [Getting Started with Bands](https://github.com/larrynburris/Bands/wiki/Getting-Started-with-Bands) Wiki page.

`TimedBand` - determines the `TimeSpan` required for executing inner bands and/or payload handler. requires a payload type that inherits from `ITimedPayload`.

`TimedCollectionBand` - accepts a payload containing a collection and determines total `TimeSpan` for execution of entire payload as well as average `TimeSpan` based on the payload collection count. This band requires a payload type that inherits from `ITimedCollection`. 

`ValidationBand` - Performs validation prior to executing any inner bands and/or payload handler. If validation fail, a `ValidationException` is thrown. This band type requires that a `IValidator` instance is provided in the constructor and a payload type that inherits from `IValidatable`.

