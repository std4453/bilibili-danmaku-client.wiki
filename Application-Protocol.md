## Overview

The __Application Protocol__ describes how the __Client__ and the __Server__ transfer __Application Events__.

__Application Event__, or __Event__, is the way of notifying the connection counterpart the _happening_ of something.

The stateless __Application Procotol__ build on a connection established with the __Transport Protocol__. It hides this connection from applications completely and only exposes an interface as follows:

## Interface

The interface of the __Client__-side `Connection`.

Note that this is not the documentation of the actual implementation in `bilibili-danmaku-client`. This section only describes the exposed interface of the __Application Protocol__ to __Clients__ and __Servers__ in pseudocode. Also, the API might not 100% conform to this interface. For the API documentation, see [this page].

### `open()`

```
    function open(room: int): Connection
```

Opens the conection.
- param `room`: The ID of the __Live Room__ to connect to.
- return: The `Connection`. Non-null. Should be in `opening` state.

### `Connection`

```
    class Connection {
        room: int,
        state: String,
    }
```

- property `room`: The ID of the __Live Room__ that this `Connection` connects to. Read-only.
- property `state`: The current state of this `Connection`. See [lifecycle](#lifecycle).

### `Connection.close()`

```
    function Connection.close(): void
```

Same as [`Connection.close()` of the __Transport Procotol__](https://github.com/std4453/bilibili-danmaku-client/wiki/Transport-Protocol#connectionclose).

### `Connection.send()`

```
    function Connection.send(event: Event): void
```

Call [`Connection.send()` of the __Transport Procotol__](https://github.com/std4453/bilibili-danmaku-client/wiki/Transport-Protocol#connectionsend), with `event.toJson()`.
- param `event`: The `Event` to send. Required.

### `Connection.on()`

```
    function Connection.on(event: String, callback: Function): void
```

Add `callback` as listener to `event`. Recommended to call this right after `open()`. Listeners will be called on order of `on()`, if the former listener throws an error, behavior is undefined. For event definitions see [events](#events).

### `Event`

```
    class Event {
        name: String,
        abstract toJson(): Object,
    }
```

- property `name`: The name of this `Event`. Read-only.
- method `toJson()`: Get the _JSON_ representation of the data of this `Event`, send through the __Transport Protocol__.

`Event` is an abstract class and is often subclassed according to the actual event type. However, due to reason described [here](#why-another-page), `Event` subclasses are defined in [another Wiki page], with where the definitions are paired with their API documentation, so browsing will a lot easier there.

## Lifecycle

Since the __Application Protocol__ is statless, it uses the `Connection.state` property only to hide details of the __Transport Protocol__ from __Clients__ and __Servers__.

Therefore, the lifecycle of the __Application Protocol__ simply inherits [that of the __Transport Protocol__](https://github.com/std4453/bilibili-danmaku-client/wiki/Transport-Protocol#lifecycle).

## Events

The __Application Protocol__ inherits [all the _lifecycle events_ of the __Transport Protocol__](https://github.com/std4453/bilibili-danmaku-client/wiki/Transport-Protocol#lifecycle). (`open`, `close`, and `error`)

Moreover, the __Application Protocol__ defines a `event` event, emitted when an `Event` is received from the connection counterpart. Applications can use `Event.name` to distinguish  different types of events.

## The protocol

This section only describes the __Application Protocol__ on the __Client__ side.

Since the __Transport Protocol__ requires a __Handshake JSON__ to be specified upon opening the connection, the __Application Protocol__ specifies the __Handshake JSON__ as follows:

```
    {
        protover: int,
        platform: string,
        clientver: string,
        uid: int,
        roomid: int,
    }
```

- property `protover`: The version of the __Application Protocol__, currently 1.
- property `platform`: The string representing the running platform of the __Client__, probable value is currently only `web`.
- property `clientver`: The version of the implementation of the __Client__, currently '1.4.3'. Note that this is not necessarily equal to the version of the `bilibili-danmaku-client` package.
- property `uid`: The ID of the user that is using the __Client__. Currently 0.
- property `roomid`: The ID of the __Live Room__ that this `Connection` is connecting to. Value is `Connection.room`.

On sending an __Event__, `Event.toJson()` is used to convert it into _JSON_ and sent through the __Transport Protocol__.

On receiving an _JSON_, the __Application Protocol__ runs the following steps to try to convert it into an __Event__:
1. Verify that the _JSON_ received is a _JSON Object_. Otherwise, throw an error.
1. Read the `cmd` attribute of the received _JSON_. On error, throw it.
1. Compare the `cmd` with the entries in the __Events Registry__.
    1. On match, run the constructor of the matched subclass of `Event` to construct an `Event`.
    1. On no match, throw an error. 
    1. On error running the constructor, throw it.
1. Return the `Event`.

If this process returned an `Event`, feed it to the application by emitting the `event` event. If this process thrown an error, log the error and ignore the _JSON_. The connection SHOULD not close on such an error.

The __Events Registry__ is a map from event `cmd` values to subclasses of `Event`. Due to the reason described [here](#why-another-page), they are defined in [another Wiki page].

## Why another page

The key point is that events types are invented and deprecated frequently and their definitions are due to change at any time. On the contrary, the __Application Protocol__ does not, is not designed to be, and should not change very often.

Actually, in [the protocol details](#the-protocol) we can see that a `protover` is sent, which remains 1 however the event types evolves. This also shows that the __Application Protocol__ is more consistant and general.

And therefore, this Wiki page, named _Application Protocol_, should not contain those inconsistant information about the event types.

And therefore they should be placed in [another Wiki page].
