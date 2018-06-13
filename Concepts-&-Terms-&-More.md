## Why this page?

First, _Bilibili_ is a Chinese company, whose business hasn't yet extended to outside China yet, so there aren't official translations to some core terms we use.

Second, when writing code and documents, a good naming convention can help people understand what how code behaves, while a bad one will confuse people and make them misuse the package.

Third, terms and concepts are often used in communications between authors, participants and fellow package users, an unified naming accelerate the communication process and make everyone happier.

## Definition and difference

__Concepts__ are uppercase one-or-multi-word phrases.

__Terms__ are one-word capitalized nouns, their form is used to distinguish them from their corresponding plain-English words.

_Terms_ are more technical, often representing an entity in an technical definition, while _concepts_ are more related to more abstract things. Of course, it would be hard to make a water-clear definition that can divide the world into concepts and terms.

## Meta-definition

_Concepts_ and _Terms_ are defined by:

- Using plain English.
- Referencing other _concepts_ and _terms_. (On cyclic definitions, use your common sence 😃)
- Importing from the page a _concepts_ or _term_ refer to.

The next section show an example of defining _concepts_ and _terms_.

## The __global__ concepts and terms 

In this project, we use the following _concepts_: (uwa = use without ambiguity)

- __Bilibili__: The Chinese company. (Nasdaq: BILI 🙄)
- __Bilibili Live__: Or __Bilibili Live Department__, the department in __Bilibili__ running its __Live Streaming Service__.
- __Bilibili Live Streaming Service__: Or __Live Streaming Service__, the service of __Bilibili Live__ enabling __Room Owners__ to __stream__ in __Live Rooms__.
- __Live Streaming__: Or __streaming__, the action of providing __Audiences__ with real-time videos.
- __Bilibili Live Room__: Or __Live Room__, or __Room__ (uwa), the place where __Room Owners__ __stream__.
- __Bilibili Live Room Owner__: Or __Room Owner__, or __Owner__ (uwa), the person who owns the __Room__. A __Room__ can have only one __Owner__.
- __Bilibili Live Room Audience__: Or __Room Audience__, or __Audience__ (uwa), the person who is watch a __Room__ that is __streaming__.
- __Bilibili Live Danmaku__: Or __Danmaku__ (uwa), the [Danmaku](https://ja.wikipedia.org/wiki/%E5%BC%BE%E5%B9%95#%E3%83%8D%E3%83%83%E3%83%88%E7%94%A8%E8%AA%9E%E3%81%A8%E3%81%97%E3%81%A6%E3%81%AE%E3%80%8C%E5%BC%BE%E5%B9%95%E3%80%8D) (Not found on English Wikipedia so read only when you can Japanese) sent by __Audiences__ or __OWner__ in a __streaming__ __Room__.
- __Bilibili Live Danmaku Service__: Or __Danmaku Service__, the service of __Bilibili Live__ enabling __Audiences__ and __Owner__ to send __Danmakus__ in a __streaming__ __Room__.
- __Bilibili Live Danmaku Interace__: Or __Danmaku Interface__, the technical interface provided for __Clients__ to support the __Danmaku Service__ and display __Danmakus__.
- __Bilibili Live Danmaku Client__: Or __Danmaku Client__, or __Client__ (uwa), the program that uses the __Danmaku Interface__ to get and display __Danmakus__ from the __Server__.
- __Bilibili Live Danmaku Server__: Or __Danmaku Server__, or __Server__ (uwa), the program / web server that sends __Danmakus__ to __Clients__.
- [__Bilibili Live Danmaku Transport Protocol__](https://github.com/std4453/bilibili-danmaku-client/wiki/Transport-Protocol): Or __Transport Protocol__, the protocol that both the __Client__ and the __Server__ uses to transfer JSON. It describes the whole process of connecting, encoding, decoding, sending heartbeat, managing connection lifecycle, proxying, etc.. It only exposes the start / stop / send / receive methods and lifecycle events to both sides.
- [__Bilibili Live Danmaku Application Protocol__]: Or __Application Protocol__, the protocol that both the __Client__ and the __Server__ uses to transfer __Application Messages__. It describes how to convert each __Application Action__ to and from JSONs.
- __Bilibili Live Danmaku Protocol__: Or __Procotol__ (uwa), the combination of __Transport Protocol__ and __Application Protocol__.

In this project, we do not define global terms.

## Ambiguity resolution

When resolving the correct _concept_ and _term_ on ambiguous cases, do:

- Favour _concepts_ and _terms_ defined in the same file.
- Let __Alias Index__ be the index of the required _concept_ or _term_ in the array of aliases of all possible candidates, Favour candidates with the smaller __Alias Index__.
- UYHiP! Using your head is permitted!

## Casing

Our decision on how to deal with casing in code and documentation is as follows:

- In code, use [lowerCamelCase](https://en.wikipedia.org/wiki/Camel_case) for variables & methods & properties & __node-style events__ and [upperCamelCase](https://en.wikipedia.org/wiki/Camel_case) for classes, like `function runTest()`, `const someVariable`, `{ aProperty: 42 }`, `client.emit('bigBang')` and `class DanmakuClient`.
  - When using _proper names_ and _concepts_, ignore their original casing and conform to _lowerCamelCase_, like `const bilibiliLiveDanmaku` and `class DanmakuClient`.
  - When using _abbreviations_ and _terms_, conform to _lowerCamelCase_, like `{ connectUrl: 'https://www.example.com' }` and `const httpServer`.
- In documentation, use common English with additionally:
  - When using _proper names_ and _concepts_, use _Uppercase_ for every word, like `Bilibili Live Danmaku Interface`.
    - __But__ if the _concept_ is verb and has only one word, use lowercase.
    - Add prefixes and postfixes and then hyphenize all the words together, like `Bilibili-Live-Danmaku-Interface-like structures` or `un-Bilibili-ish`.
    - Add the plural `s` directly, like `Bilibili Live Rooms`.
  - When using _abbreviations_ and _terms_, keep them as-is, like `return the URL`.
    - Add necessary prefixes and postfixes in lowercase with a hypen, like `pre-SECTOR` and `HEADER-ish`.
    - Add the plural `s` in lowercase, like `HEADERs`.
  - Uppercase first word of lever-2+ titles.
  - Uppercase all words of level-1 titles & Wiki page title.

## Styling

Our decision on how to deal with styling (italic & bold) in code and documentation is as follows:

- No styling in code and in in-code documentation. Casing is enough.
  - Apply styles to the whole _inline code_ of _Markdown_. Don't apply styles inside.
- Use __bold__ to define things.
- Use __bold__ to reference _concepts_ and _terms_.
- Use _italic_ when quoting inline.
- Use _italic_ when referencing anything other than _concepts_ and _terms_ inline.
  - But not to links since they already have a color.
- Use __bold__ to emphasize.