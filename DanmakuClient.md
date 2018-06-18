## Overview

`DanmakuClient` is the only open API to applications. In most cases, the need could be met using only this class explicitly and with help of other pages in this Wiki. Therefore, documentation of other classes in `bilibili-danmaku-client` is not listed in the Wiki. Reading [the code](https://github.com/std4453/bilibili-danmaku-client/tree/master) is preferred.

## `DanmakuClient` class

```typescript
    class DanmakuClient {
        room: Number,
        state: String,
    }
```
- property `room`: The id of the __Live Room__ that this `DanmakuClient` listens to.
- property `state`: The state of this `DanmakuClient`. See [lifecycle](#lifecycle).

## `new DanmakuClient()` constructor

```typescript
    new DanmakuClient(room: Number, options: any)
```

Construct a new `DanmakuClient` instance.
- param `room`: The id of the __Live Room__ that the new `DanmakuClient` listens to.
    - Note that the __Room__ id must be the original __Room__ id, that is, the short __Room__ id is not accepted.
    - For example, one of the official __Live Rooms__, https://live.bilibili.com/1, possesses the original __Room__ id 5440.
    - In this case, trying to connect to __Room__ 1 would not work properly, the correct way is to connect to __Room__ 5440.
    - One way to get the original __Room__ id is, type `window.BilibiliLive.ROOMID` into the console of an opened __Live Room Page__.
- param `options`: The options to setup the `DanmakuClient`.
    - This param is unnecessary in most cases.
    - You should know that you're doing if you are using this.
    - See [in-code documentation](https://github.com/std4453/bilibili-danmaku-client/blob/master/src/index.js) for details.

## `DanmakuClient.prototype.start()`

```typescript
    function start(): void
```

Starts this `DanmakuClient`.

Before invoking this method, the connection is not actually started, which leaves time for applications to do configuration on the `DanmakuClient` instance. Meanwhile, the `state` property remaing `idle`. See [lifecycle](#lifecycle) for more information.

This method returns immediately. Listen to the `open` event to act on the opening of the __Client__. See [events](#events) for more information.

Calling this method when the `state` is not `idle` will have no effect.

## `DanmakuClient.prototype.terminate()`

```typescript
    function terminate(): void
```

Requests termination of thie `DanmakuClient`.

In `opening` and `opened` state, this method can be used to request the `DanmakuClient` to terminate. Otherwise, this method will have no effect.

Thie method returns immediately. Listen to the `close` event to act on the termination of the __Client__. See [events](#events) for more information.

## `Danmaku.prototype.on()`

```typescript
    function on(name: string, listener: Function): void
```

Add an listener which listens to event with given name on this `DanmakuClient`.

If multiple listeners have been bound to the same event, they will be invoked in bound order. If a listener throws an `Error`, behavior of other listeners will be undefined.

The `listener` function is invoked with a list of zero or more parameters. The number and type of parameters is defined by the type of event.

For a list of listenable events and their parameters, see [events](#events).

- param `name`: The name of event to listen to.
- param `listener`: The listener used to listen to the event.

## `ApplicationEvent` class

```typescript
    class ApplicationEvent {
        name: String,
        content: any,
    }
```

An `ApplicationEvent` instance represents an __Application Event__.

It is used as the parameter type of event `event`, and is a simple data class with no method.

The `content` property contains data specific to the type of the __Application Event__. Applications can use `name` to determine the type and read `content` accordingly. See [Events](Events) for a list of __Application Events__ and structure of their corresponding `content` property.

Note that the `ApplicationEvent` class is not exported by `bilibili-danmaku-client`, so `something instanceof ApplicationEvent` will not work.

Also note that the __Application Event__ is not same to the event listened by `DanmakuClient.prototype.on()`. The __Application Event__ is defined in the [Application Protocol](Application-Protocol).

- property `name`: The name of this `ApplicationEvent`, used to distinguish between different types of __Application Events__.
- property `content`: The content of the __Application Event__.

## Lifecycle

`DanmakuClient` has the following states:

1. __Idle State__: When the connection is not yet started.
1. __Opening State__: When the connection is opening.
1. __Opened State__: When the connection is established is ready to receive data.
2. __Closing State__: When the connection is closing, after `client.termiante()` is called and closing is reqested.
3. __Closed State__: When the connection is closed.

The states transfers as follows:

- Start from __Idle State__: Right after `new DanmakuClient()`.
- From __Idle State__:
  - to __Opening State__: When `client.start()` is called.
- From __Opening State__
  - to __Closing State__: When `client.terminate()` is called before the connection is opened.
  - to __Closed State__: When an error occurs while opening. Emit event `close`. Emit event `error` with the error thrown.
  - to __Closed State__: When the connection is closed by the __Server__. Emit event 'close'.
  - to __Opened State__: When the connection is successfully established. Emit event `open`.
- From __Opened State__
  - to __Closing State__: When `client.terminate()` is called.
  - to __Closed State__: When an error occurs. Emit event `close`. Emit event `error` with the error thrown.
- From __Closing State__:
  - to __Closed State__: When connection is successfully closed. Emit event `close`.
- End in __Closed State__.

## Events

### Event `open`

Emitted when the connection with the __Server__ is successfully established and the `DanmakuClient` is ready to receive `ApplicationEvent`s.

At this event, the `state` of the `DanmakuClient` is always `opened`.

This event has no param.

### Event `close`

Emitted when the connection is closed.

After closing, the `DanmakuClient` instance cannot be reused, and applications should open a new one to support keeping alive.

At this event, the `state` of the `DanmakuClient` is always `closed`.

This event has no param.

### Event `error`

Emitted when an error occurs.

An error can occur in both `opening` and `opened` state. An error is mostly network failure.

An `error` event is always emitted after an `close`, and at this event, the `state` of the `DanmakuClient` is always `closed`.

This event has a param of type `Error`.

### Event `event`

Emitted when an `ApplicationEvent` is received from the __Server__.

At this event, the `state` of this `DanmakuClient` is always `opened`.

This event has a param of type `ApplicationEvent`, which is the event received from the __Server__.
