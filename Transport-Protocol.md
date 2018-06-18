## Overview

The __Transport Protocol__ is divided into the following layers:

1. The __Connection Layer__: The layer that establishes a two-way, kept-alive, stateless connection between the __Client__ and the __Server__, and allows __FRAMES__ to be transported.
1. The __Section Layer__: The layer that allows the performant, ordered, safe transportation of __SECTIONS__.
1. The __Data Layer__: The layer that allows the transportation of _JSONs_. __Heartbeat__ happens here.

The __Transport Protocol__ demands that applications provide an __Handshake JSON__ to send directly after the connection is opened. This _JSON_ must be provided when opening the connection.

## Interface

The Interface of the __Client__-side `Connection`.

Note that this is not the documentation of the actual implementation in `bilibili-danmaku-client`. This section only describes the exposed interface of the __Transport Protocol__ to __Clients__ and __Servers__ in pseudocode. Also, the implementation might not 100% conform to this interface. For the implementation documentation, see [the code](https://github.com/std4453/bilibili-danmaku-client/blob/master/src/transport/index.js).

### `open()`

```
    function open(options: ServerConnectionOptions | ClientConnectionOptions): Connection
```

Open a new `Connection`.
- param `options`: The options used to open the connection. Required.
- return: The `Connection` construted. Non-null.

### `ConnectionOptions`

```
    class ConnectionOptions {
        url: String,
        handshakeJson: Object,
    }
```
- property `url`: The URL representing the __Server__ to connect to. Required.
- property `handShakeJson`: The __Handshake JSON__ to send to the __Server__. Required.

### `Connection`

Methods are listed seperately.

```
    class Connection {
        url: String,
        state: String,
    }
```

- property `url`: The URL representing the __Server__ that this `Connection` connects to. Read-only.
- property `state`: The string representing the state of this `Connection`. Read-only. See [lifecycle](#lifecycle).

### `Connection.close()`

```
    function Connection.close(): void
```

If `Connection` is in __Opening State__ or __Opened State__, switch state to `closing` and request `Connection` to close. The `Connection` will only be closed after the `close` event. See [lifecycle](#lifecycle).

### `Connection.send()`

```
    function Connection.send(data: Object): void
```

If `Connection` is in __Opened State__, send given `data` to the other side of this `Connection`.
- param `data`: The data to send. Required.

### `Connection.on()`

```
    function Connection.on(event: String, callback: Function): void
```

Add `callback` as listener to `event`. Recommended to call this right after `open()`. Listeners will be called on order of `on()`, if the former listener throws an error, behavior is undefined. For event definitions see [events](#events).

## Lifecycle

The __Transport Protocol__ defines the following states:

1. __Opening State__: When the connection is opening, when any of the 3 layers haven't finished setting up.
1. __Opened State__: When the connection is established and the __Data Layer__ is ready to send data.
1. __Closing State__: When the connection is closing, after `Connection.close()` is called and closing is reqested.
1. __Closed State__: When the connection is closed.

The states transfers as follows:

- Start from __Opening State__: Right after `open()`.
- From __Opening State__
  - to __Closing State__: When `Connection.close()` is called before the connection is opened.
  - to __Closed State__: When an error occurs while opening. Emit event `close`. Emit event `error` with the error thrown.
  - to __Opened State__: When the connection is successfully established. Emit event `open`.
- From __Opened State__
  - to __Closing State__: When `Connection.close()` is called.
  - to __Closed State__: When any of the layers closed or thrown an error automatically. Emit event `close`. If an error was thrown, emit event `error` with the error thrown.
- From __Closing State__:
  - to __Closed State__: When connection is successfully closed. Emit event `close`.
- End in __Closed State__.

## Connection Layer

The __Connection Layer__ is rather simple. Currently, the __Transport Procotol__ simply uses a _WebSocket_ under scema `wss:` and transports __FRAMES__ by transporting their binary data with [binary data frames](https://tools.ietf.org/html/rfc6455#section-5.6).

On receiving a _data frame_, if it is a _binary data frame_, the frame is passed on to the __Section Layer__. Otherwise, discard it.

In __Opening State__, the __Connection Layer__ initializes first and tries to establish a _WebSocket_ connection using `Connection.url`. If an error occurs, the __Connection Layer__ fails to initialize.

In __Opened State__, the __Connection Layer__ accepts errors and close requests from the __Server__, according to the [WebSocket Protocol](https://tools.ietf.org/html/rfc6455). On errors the __Connection Layer__ throws the error. On __Server__-requested close, the __Connection Layer__ closes.

In __Closing State__, the __Connection Layer__ closes the underlying _WebSocket_ using the _1006 Going Away_ code and reason. The __Connection Layer__ closes after the _WebSocket_ is closed.

## Section Layer

The __Section Layer__ introduces __FRAME__ and __SECTION__.

A __FRAME__ is an array of __SECTIONs__. The binary data of a __FRAME__ is the _concatenation_ of the binary data of its __SECTIONs__. Here _concatenation_ means appending the bytes of the operands in encounter order.

A __SECTION__ has 2 parts: a __HEADER__ part and a __DATA__ part. The binary data of a __SECTION__ is the _concatenation_ of the binary data of the __HEADER__ part and the __DATA__ part.

The __HEADER__ is has 4 properties: 
- `length: int`: The length of the whole __SECTION__, the __HEADER__ included.
- `protoVer: int`: The version of the current __Transport Protocol__. Currently 2.
- `controlFlag: boolean`: Whether this __SECTION__ is used for controlling and not data transporting.
- `opCode: int`: The operation code of this __SECTION__.
- `binaryFlag: boolean`: Whether this __SECTION__ contain non-JSON data.

Its binary data, with 16 bytes is represented as:

```
    0                             1
    0  1  2  3  4  5  6  7  8  9  0  1  2  3  4  5
    LL LL LL LL VV VV 00 0C PP PP PP PP 00 00 00 0B
```

Where:
- `L` means `length`, encoded as 32-bit Big-Endian unsigned integer.
- `V` means `protoVer`, encoded as 16-bit Big-Endian signed integer.
- `C` means `controlFlag`, encoded `1` for `true` and `0` for `false`.
- `P` means `opCode`, encoded as 32-bit Big-Endian signed integer.
- `B` means `binaryFlag`, encoded `1` for `true` and `0` for `false`.

The __DATA__ part is a arbitrary array of bytes, named `data`. Its binary data is exactly its byte array.

In __Opening State__ and __Closing State__, the __Section Layer__ does nothing special.

### Bundling and debundling

If the __Data Layer__ want's to transfer several __SECTIONs__ in a short period of time, the __Section Layer__ can choose to _bundle_ these __SECTIONs__ together into one single __FRAME__ to take advantage of system resources. When and how do _bundling_ take place is for the implementation to decide.

On receiving a __FRAME__ from the __Connection Layer__, it should be _debundled_ into one or more __SECTIONs__, which MUST be implemented. The _debundling_ process happens as follows:
1. Let `offset` be 0.
2. Try to read 16 bytes from `offset` and form a __HEADER__ part, call it `header`. On error, throw it.
3. Try to read `header.length - 16` bytes from `offset + 16` and form a __DATA__ part, call it `data`. On error, throw it.
4. Form a __SECTION__ with `header` and `data`, pass the __SECTION__ to the __Data Layer__.
5. Set `offset` to `offset + header.length`. Jump to step 1.

If the _debundling_ process throws an error, the __Section Layer__ throws the error.

## Data Layer

This section only describes the __Data Layer__ on the client side.

The __Data Layer__ introduces 5 types of __SECTIONs__.

|                           | controlFlag | opCode | binaryFlag |        data        |
| ------------------------- | ----------- | ------ | ---------- | ------------------ |
| __Handshake Section__     |    `true`   |   `7`  |   `false`  |       custom       |
| __Handshake ACK Section__ |    `true`   |   `8`  |   `true`   |        `[]`        |
| __Data Section__          |   `false`   |   `5`  |   `false`  |       custom       |
| __Heartbeat Section__     |    `true`   |   `2`  |   `true`   | `'[object Object]'`|
| __Heartbeat ACK Section__ |    `true`   |   `3`  |   `true`   |    `[0x00 * 4]`    |

And defines 3 processes: the __Handshake Process__, the __Convertion Process__, and the __Heartbeat Process__. All processes run on the __Data Layer__.

### Handshake Process

In the __Handshake Process__, the __Client__ makes a handshake with the __Server__ and establish the connection.

In __Opening State__, a __Handshake Section__ is sent with the `handshakeJson` param passed to `open()`. If no __Handshake ACK Section__ is received after a period of time, the __Data Layer__ fails with an error. Otherwise, it finished opening.

### Convertion Process

On receiving a __SECTION__ from the __Section Layer__, the __Data Layer__ compares its HEADER with these 5 __SECTIONs__. On match, it tries to convert the __SECTION__ to the matching one as follows:
1. If the target __SECTION__ is _binary_, return `data` of the __DATA__ part directly.
1. Try to convert `data` of the __DATA__ part of the __SECTION__ to string `text` using _UTF-8_ encoding. On error, throw it.
1. Try to convert `text` to an _JSON Object_, `obj`. On error, throw it.
1. Return `obj`.

After that, the converted __SECTION__ is routed according to its type:
- __Handshake Section__ and __Handshake ACK Section__: offered to the __Handshake Process__.
- __Data Section__: offered to the application by emitting event `data` with `data` of the __DATA__ part.
- __Heartbeat Section__ and __Heartbeat ACK Section__: offered to the __Heartbeat Process__.

If the convertion throws an error, the __Data Layer__ throws the error in whatever state. If the convertion finishes, use `obj` to construct the matching __SECTION__.

On sending a __SECTION__, send a __SECTION__ with the same __HEADER__ part and a __DATA__ part with `data` being the result of running the convertion as follows:
1. If the __SECTION__ is binary, return `data` of its __DATA__ part.
1. Let `text` be running _JSON stringify_ on `data` of the __DATA__ part.
1. Let `bytes` be the result of encoding `text` with _UTF-9_ encoding.
1. Return `bytes`.

### Heartbeat process

In the __Heartbeat Process__, the __Client__ sends heartbeats regularly to the __Server__ to remain the connection open.

In __Opened State__, a __Heartbeat Section__ is sent every 30 seconds. If no __Heartbeat ACK Section__ is received after a period of time, the __Data Layer__ throws an error. In other states, it stops sending heartbeats.

## Events

### `open`

Emitted when the `Connection` has successfully opened.

### `close`

Emitted when the `Connection` is closed.

### `error`

Emitted when a error was thrown in __Opening State__ or __Opened State__.
- param `err: Error`: The error thrown.

### `data`

Emitted when a __Data Section__ is received with valid _JSON_ data.
- param `data: Object`: The data received.
