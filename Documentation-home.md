# Quicksands

Quicksands are created in the project's [`quicksandrehydrated/registry/QuicksandRegistry`](https://github.com/Theyoungster/Quicksand-Rehydrated/blob/1.20.1-develop/src/main/java/net/mokai/quicksandrehydrated/registry/QuicksandRegistry.java) class. Each one is constructed by a base class extended from [`QuicksandBase`](https://github.com/Theyoungster/Quicksand-Rehydrated/blob/1.20.1-develop/src/main/java/net/mokai/quicksandrehydrated/block/quicksands/core/QuicksandBase.java) or [`FlowingQuicksandBase`](https://github.com/Theyoungster/Quicksand-Rehydrated/blob/1.20.1-develop/src/main/java/net/mokai/quicksandrehydrated/block/quicksands/core/FlowingQuicksandBase.java), and a [`QuicksandBehavior.`](https://github.com/Theyoungster/Quicksand-Rehydrated/blob/1.20.1-develop/src/main/java/net/mokai/quicksandrehydrated/block/quicksands/core/QuicksandBehavior.java)

* QuicksandBase is the default quicksand.
* FlowingQuicksandBase is gravity-affected and is composed of layers, similar to Snow. It will attempt to spread outward to adjacent blocks more than one layer lower, ultimately forming a pyramid shape.

It is only recommended you make new classes if you need new behavior that doesn't exist in the base class, such as Tar creating strands; instead, most behavior is defined in the `QuicksandBehavior`.


## QuicksandBehavior

`QuicksandBehavior` acts as a collection of [`DepthBasedValue`](https://github.com/Theyoungster/Quicksand-Rehydrated/blob/1.20.1-develop/src/main/java/net/mokai/quicksandrehydrated/util/DepthBasedValue.java)s that the `QuicksandBase` is registered with and pulls from when an entity gets stuck.

Constructing a `QuicksandBehavior` can be done completely in the initial definition. as the `setter` methods return the `QuicksandBehavior` with the new change.

```
>>> QuicksandBehavior A = new QuicksandBehavior().setCoverageTexture("my_custom_coverage_texture").setWalkSpeed(.1)

>>> System.out.println(A.getCoverageTexture())
<<< my_custom_coverage_texture
```


Each QuicksandBehavior holds these values:

- include list of values, along with their defaults



## DepthBasedValue

Each value in a `QuicksandBehavior` is actually a `DepthBasedValue`, and has multiple different setters that create a `DepthBasedValue` based on the value(s) put in. Each one is treated as a curve between 0 and 1, interpolating based on how deep the entity is submerged in the quicksand; 0 when they first step in, and 1 once the top of their hitbox sinks under.

- List the different type of DepthBasedValues