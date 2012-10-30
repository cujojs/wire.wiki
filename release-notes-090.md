# 0.9.0

## Requirements

1. [when](https://github.com/cujojs/when) >= 1.5.0
1. [meld](https://github.com/cujojs/meld) >= 1.0.0 (formerly aop.js)

## Getting it

### Browser/AMD:

1. `git clone https://github.com/cujojs/wire`
1. `cd wire`
1. `git submodule init && git submodule update`

Or:

1. [download it](https://github.com/cujojs/wire/tags) as a zip.
1. You'll also need [when.js >= 1.5.0](https://github.com/cujojs/when) and [meld 1.0.0](https://github.com/cujojs/meld)

### Yeoman/Bower

1. `yeoman install wire` or `bower install wire`

### Node

1. `npm install wire`

### RingoJS

 1. `ringo-admin install cujojs/when`
 1. `ringo-admin install cujojs/meld`
 1. `ringo-admin install https://github.com/cujojs/wire/zipball/0.9.0`

## Changelog

* [All new documentation](wire/blob/master/docs/TOC.md)
* [Even more DOM support](wire/blob/master/docs/dom.md), including DOM event connections via the wire/on plugin, cloning DOM elements, and more.
* [Functions are first-class citizens](wire/blob/master/docs/functions.md) that can be used in very powerful ways.
* [Transform connections](#transform-connections) use functions to transform data as it flows through connections (including DOM event connections).
* Built on latest [cujo.js](http://cujojs.com) libs: [when](https://github.com/cujojs/when) >= 1.5.x, and [meld](https://github.com/cujojs/meld) >= 1.0.0