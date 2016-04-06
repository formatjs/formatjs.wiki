**Welcome to React Intl's Wiki! This is the place to find React Intl's docs for v2** (v1 docs are [here](http://formatjs.io/react/v1/)). This wiki is open, if you see a typo or bad link just fix it. Also, feel free to contribute to the docs to make them better.

- [Getting Started](#getting-started)
- [Core Concepts](#core-concepts)
- [Example Apps](#example-apps)

## Getting Started

- [Intro Guides](#intro-guides)
- [I18n in JavaScript](#i18n-in-javascript)
- [The `react-intl` Package](#the-react-intl-package)
  - [Module Bundlers](#module-bundlers)
- [The React Intl Module](#the-react-intl-module)
- [Loading Locale Data](#loading-locale-data)

### Intro Guides

Internationalizing web apps is an involved and complex task. If you're new to i18n in JavaScript, it's recommended that you start by reading the following guides:

- [Basic Internationalization Principles](http://formatjs.io/guides/basic-i18n/)
- [Runtime Environments](http://formatjs.io/guides/runtime-environments/)

### I18n in JavaScript

**React Intl uses and builds on the [Internationalization API](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl) buit-in to JavaScript.**

These APIs are in all modern browsers (except Safari, but it's in the [Safari Technology Preview](https://developer.apple.com/safari/technology-preview/)!) and Node.js since 0.12.

For older browsers and Node you might need to polyfill the `Intl` APIs. The [Runtime Environments guide](http://formatjs.io/guides/runtime-environments/) provides an overview of doing this, and here's some specific info:

- For older browsers (and current Safari) we recommend using the [`intl`](https://www.npmjs.com/package/intl) package on npm. Which can be used via [npmcdn](https://npmcdn.com/) or [polyfill.io](http://cdn.polyfill.io/v2/docs/).

- By default Node only ships with English locale data. You can however [build a Node binary with all locale data](https://github.com/nodejs/node/wiki/Intl). We recommend doing this if you control the container your Node app runs in, otherwise you'll want to [polyfill `Intl` in Node](http://formatjs.io/guides/runtime-environments/#server).

- When polyfilling `Intl` in a browser, you'll want to dynamically load the locale data for the current user's locale. The Intl polyfill contains this data as separate `.js` files from the core implementation. In Node, the polyfill loads all locale data into memory by default.

### The `react-intl` Package

The [`react-intl` npm package](https://www.npmjs.com/package/react-intl) distributes the following modules (links from [npmcdn](https://npmcdn.com/)):

- [__CommonJS__](https://npmcdn.com/react-intl@latest/lib/index.js):
  unbundled dependencies, `"main"` in `package.json`, warnings in dev.
- [__ES6__](https://npmcdn.com/react-intl@latest/lib/index.es.js):
  unbundled dependencies, `"jsnext:main"` in `package.json`, warnings in dev.
- [__UMD dev__](https://npmcdn.com/react-intl@latest/dist/react-intl.js):
  bundled dependencies (except `react`), browser or Node, warnings.
- [__UMD prod__](https://npmcdn.com/react-intl@latest/dist/react-intl.min.js):
  minified, bundled dependencies (except `react`), browser or Node, no warnings.
- [__UMD Locale Data__](https://npmcdn.com/react-intl@latest/locale-data/):
  grouped by language, browser or node, `index.js` contains all locales.

**Note:** React Intl's locale data is in a directory at the package's root. This allows the locale data to be `import`-ed or `require`-d relative to the package. For example:

```js
import englishLocaleData from 'react-intl/locale-data/en';
```

#### Module Bundlers

We've made React Intl work well with module bundlers like: Browserify, Webpack, or Rollup which can be used to bundle React Intl for the browser:

- The `"browser"` field in `package.json` is specified so that only English locale data is included when bundling. This way when using the `"main"` module in Node all locale data is loaded, but ignored when bundled for the browser.

- An ES6 version of React Intl is provided as `"jsnext:main"` in `package.json` and can be used Rollup.

- Development-time warnings are wrapped with `process.env.NODE_ENV !== 'production'`, this allows you to specify `NODE_ENV` when bundling and minifying to have these code blocks removed.

### The React Intl Module

Whether you use the ES6, CommonJS, or UMD version of React Intl, they all provide the same named exports:

- [`addLocaleData`](API#addlocaledata)
- [`intlShape`](API#intlshape)
- [`injectIntl`](API#injectintl)
- [`defineMessages`](API#definemessages)
- [`IntlProvider`](Components#intlprovider)
- [`FormattedDate`](Components#formatteddate)
- [`FormattedTime`](Components#formattedtime)
- [`FormattedRelative`](Components#formattedrelative)
- [`FormattedNumber`](Components#formattednumber)
- [`FormattedPlural`](Components#formattedplural)
- [`FormattedMessage`](Components#formattedmessage)
- [`FormattedHTMLMessage`](Components#formattedhtmlmessage)

**Note:** When using the UMD version of React Intl _without_ a module system, it will expect `react` to exist on the global variable: __`React`__, and put the above named exports on the global variable: __`ReactIntl`__.

### Loading Locale Data

_**TODO:** Add details for each of these:_

- Node vs Browser
- `ReactIntlLocaleData`
- `addLocaleData()` API

## Core Concepts

_**TODO:** Add details for each of these:_

- Locale data
- Formatters (Date, Number, Message, Relative)
- Provider and Injector
- API and Components
- Message Descriptor
- Message Syntax
- Defining default messages for extraction

## Examples Apps

There are several [**runnable example apps**](https://github.com/yahoo/react-intl/tree/master/examples) in this Git repo. These are a great way to see React Intl's [core concepts](#core-concepts) in action in simplified applications.