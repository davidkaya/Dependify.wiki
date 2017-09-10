# Usage

Let's have following interface and class
```c#
public interface ICar {

}

public class Audi : ICar {

}
```

## Class Attributes

### Single interface 

If you want to add `Audi` as an implementation of `ICar` into `IServiceCollection` you just need to add `RegisterTransient`, `RegisterScoped` or `RegisterSingleton` attribute like

```c#
[RegisterTransient]
public class Audi : ICar {

}
```

### Multiple interfaces

If your class implements multiple interfaces, you can specify which one should be registered

```c#
[RegisterTransient(typeof(IFuelConsumer)]
public class Audi : ICar, IFuelConsumer {

}
```

## Factory method attributes

If you want to add `Audi` as an implementation of `ICar` using static factory method, you can do following
```c#
[RegisterTransientFactory(typeof(ICar))]
public static Audi CreateAudi(IServiceProvider provider) {
    return new Audi();
}
```

## Registration

To register all classes or factory methods marked with registration attributes call one of registration extension methods, e.g.

```c#
public void ConfigureServices(IServiceCollection services) {
    services.AutoRegister(); 
}
```
