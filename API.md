## API Layers

There are a few API layers that React Intl provides and is built on. When using React Intl you'll interacting with its API (documented here) and its React [components](https://github.com/yahoo/react-intl/wiki/Components).

1. [ECMAScript Internationalization API](#ecmascript-internationalization-api)
2. [FormatJS Internationalization Formatters](#formatjs-internationalization-formatters)
3. [React Intl API](#react-intl-api)
4. [React Intl Components](#react-intl-components)

## ECMAScript Internationalization API

**React Intl uses and builds on the [Internationalization API](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl) buit-in to JavaScript.**

Specifically, the built-in API is used used to format dates/times and numbers in React Intl. It's good to familiarize yourself with the following APIs, **especially their `options`:**

- [`Intl.DateTimeFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat)
- [`Intl.NumberFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat)

React Intl wraps these APIs in a consistent way making them easier to use, more performant through memoization, and gracefully fallsback when they throw errors.

## FormatJS Internationalization Formatters

Beyond number and date formatting, React Intl provides relative time and string/message formatting. These formatters are part of the [FormatJS](http://formatjs.io/) project, which React Intl is also a part of. These formatters were developed in the same style as the built-in formatters.

- [`IntlMessageFormat`](https://github.com/yahoo/intl-messageformat)
- [`IntlRelativeFormat`](https://github.com/yahoo/intl-relativeformat)

React Intl wraps these APIs in the same way it wraps the built-in Intl APIs.

## React Intl API

### Locale Data APIs

React Intl provides the following APIs relating to locale data:

#### `addLocaleData`

```js
type LocaleData = {
    locale: string,
    [key: string]: any,
}

function addLocaleData(data: LocaleData | Array<LocaleData>): void;
```

#### `defineMessages`

```js
type MessageDescriptor = {
    id: string,
    defaultMessage: string,
    description?: string,
};

type MessageDescriptorMap = {[key: string]: MessageDescriptor};

function defineMessages(messageDescriptors: MessageDescriptorMap): MessageDescriptorMap;
```

### Injection API

#### `injectIntl`

```js
function injectIntl(
    WrappedComponent: ReactClass,
    options?: {
        intlPropName?: string = 'intl',
        withRef?: boolean = false,
    }
): ReactClass;
```

#### `intlShape`

```js
type IntlConfig = {
    locale: string,
    formats: object,
    messages: {[id: string]: string},

    defaultLocale: string,
    defaultFormats: object,
};

type IntlFormat = {
    formatDate: (value: any, options?: object) => string,
    formatTime: (value: any, options?: object) => string,
    formatRelative: (value: any, options?: object) => string,
    formatNumber: (value: any, options?: object) => string,
    formatPlural: (value: any, options?: object) => string,
    formatMessage: (messageDescriptor: MessageDescriptor, values?: object) => string,
    formatHTMLMessage: (messageDescriptor: MessageDescriptor, values?: object) => string,
};

const intlShape: IntlConfig & IntlFormat & {now: () => number};
```

### Formatting API

_todo_

## React Intl Components

The React components provided by React Intl allow for a declarative, idiomatic-React way of providing internationalization configuration and format dates, numbers, and strings/messages in your app.

**See:** The [Components](https://github.com/yahoo/react-intl/wiki/Components) page.
