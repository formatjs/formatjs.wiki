## API Layers

There are a few API layers that React Intl provides and is built on. When using React Intl you'll interacting with its API (documented here) and its React [components](https://github.com/yahoo/react-intl/wiki/Components).

1. [ECMAScript Internationalization API](#ecmascript-internationalization-api)
2. [FormatJS Internationalization Formatters](#formatjs-internationalization-formatters)
3. [React Intl API](#react-intl-api)
  - [Locale Data APIs](#locale-data-apis)
  - [Injection API](#injection-api)
  - [Date Formatting APIs](#date-formatting-apis)
  - [Number Formatting APIs](#number-formatting-apis)
  - [String Formatting APIs](#string-formatting-apis)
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

This function is exported by the `react-intl` package and provides a way to register locale data with the library.

```js
import {addLocaleData} from 'react-intl';
import frLocaleData from 'react-intl/locale-data/fr';

addLocaleData(frLocaleData);
```

**Note:** This function mutates a shared locale data registry which is used by all importers of the module instance.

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

This function is exported by the `react-intl` package and is simply a _hook_ for the [babel-plugin-react-intl](https://github.com/yahoo/babel-plugin-react-intl) package to use when extracting default messages defined in JavaScript source files. This function simply returns the Message Descriptor map object that's passed-in.

```js
import {defineMessages} from 'react-intl';

const messages = defineMessages({
    greeting: {
        id: 'app.home.greeting',
        description: 'Message to greet the user.',
        defaultMessage: 'Hello, {name}!',
    },
});
```

### Injection API

React Intl provides an API to _inject_ the imperative formatting API into a React component via its `props`. This should be used when your React component needs to format data to a string value where a React element is not suitable; e.g., a `title` or `aria` attribute, or for side-effect in `componentDidMount`.

#### `injectIntl`

```js
function injectIntl(
    WrappedComponent: ReactClass,
    options?: {
        intlPropName: string = 'intl',
        withRef: boolean = false,
    }
): ReactClass;
```

This function is exported by the `react-intl` package and is a High-Order Component (HOC) factory. It will wrap the passed-in React component with another React component which provides the imperative formatting API into the wrapped component via its `props`. (This is similar to the connect-to-stores pattern found in many Flux implementations.)

By default, the formatting API will be provided to the wrapped component via `props.intl`, but this can be overridden when specifying `options.intlPropName`. The value of the prop will be of type [`intlShape`](#intlshape), defined in the next section.

```js
import React, {PropTypes} from 'react';
import {injectIntl, intlShape, FormattedRelative} from 'react-intl';

const Component = ({date, intl}) => (
    <span title={intl.formatDate(date)}>
        <FormattedRelative value={date} />
    </span>
);

Component.propTypes = {
    date: PropTypes.any.isRequired,
    intl: intlShape.isRequired,
};

export default injectIntl(Component);
```

#### `intlShape`

```js
type IntlConfig = {
    locale: string,
    formats: object,
    messages: {[id: string]: string},

    defaultLocale: string = 'en',
    defaultFormats: object = {},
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

This function is exported by the `react-intl` package and provides an object-shape [React prop validator](http://facebook.github.io/react/docs/reusable-components.html#prop-validation) that can be used in conjunction with the [`injectIntl`](#injectintl) HOC factory function.

The definition above shows what the `props.intl` object will look like that's injected to your component via `injectintl`. It's made up of three parts:

- __`IntlConfig`:__ The intl metadata passed as props into the parent `<IntlProvider>`.
- __`IntlFormat`:__ The imperative formatting API described below.
- __`now`:__ A function that returns the current time.

### Date Formatting APIs

React Intl provides three functions to format dates:

- [`formatDate`](#formatdate)
- [`formatTime`](#formattime)
- [`formatRelative`](#formatrelative)

These APIs are used by their corresponding `<FormattedDate>`, `<FormattedTime>`, and `<FormattedRelative>` components and can be [injected](#injectintl) into your component via its `props`.

Each of these APIs support custom named formats via their `format` option which can be specified on `<IntlProvider>`. Both `formatDate` and `formatTime` use [`Intl.DateTimeFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) which allows them to provide the following formatting options:

```js
type DateTimeFormatOptions = {
    localeMatcher: 'best fit' | 'lookup' = 'best fit',
    formatMatcher: 'basic' | 'best fit' = 'best fit',

    timeZone: string,
    hour12  : bool,

    weekday     : 'narrow' | 'short' | 'long',
    era         : 'narrow' | 'short' | 'long',
    year        : 'numeric' | '2-digit',
    month       : 'numeric' | '2-digit' | 'narrow' | 'short' | 'long',
    day         : 'numeric' | '2-digit',
    hour        : 'numeric' | '2-digit',
    minute      : 'numeric' | '2-digit',
    second      : 'numeric' | '2-digit',
    timeZoneName: 'short' | 'long',
};
```

**See:** The [`Intl.DateTimeFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) docs for details on each of these options.

#### `formatDate`

```js
function formatDate(
    value: any,
    options?: DateTimeFormatOptions & {format: string}
): string;
```

This function will return a formatted date string. It expects a `value` which can be parsed as a date (i.e., `isFinite(new Date(value))`), and accepts `options` that conform to `DateTimeFormatOptions`.

```js
formatDate(Date.now(), {
    year: 'numeric',
    month: 'numeric',
    day: 'numeric',
}); // "3/4/2016"
```

#### `formatTime`

```js
function formatTime(
    value: any,
    options?: DateTimeFormatOptions & {format: string}
): string;
```

This function will return a formatted date string, but it differs from [`formatDate`](#formatdate) by having the following default options:
```js
{
    hour: 'numeric',
    minute: 'numeric',
}
```

It expects a `value` which can be parsed as a date (i.e., `isFinite(new Date(value))`), and accepts `options` that conform to `DateTimeFormatOptions`.

```js
formatTime(Date.now()); // "4:03 PM"
```

#### `formatRelative`

```js
type RelativeFormatOptions = {
    style: 'best fit' | 'numeric' = 'best fit',
    units: 'second' | 'minute' | 'hour' | 'day' | 'month' | 'year',
};

function formatTime(
    value: any,
    options?: RelativeFormatOptions & {format: string, now: any}
): string;
```

This function will return a formatted relative time string (e.g., "1 hour ago"). It expects a `value` which can be parsed as a date (i.e., `isFinite(new Date(value))`), and accepts `options` that conform to `RelativeFormatOptions`.

```js
const now = Date.now();
formatRelative(now); // "now"
formatRelative(now - 1000); // "1 second ago"
formatRelative(now + 1000 * 60 * 60); // "in 1 hour"
formatRelative(now - 1000 * 60 * 60 * 24); // "yesterday"
formatRelative(now - 1000 * 60 * 60 * 24, {style: 'numeric'}); // "1 day ago"
formatRelative(now - 1000 * 60 * 60 * 24, {units: 'hour'}); // "24 hours ago"
```

By default, the `value` is compared with the current time at the time the function is called, but this reference time value can be explicitly specified via the `now` option.

**Note:** The reason [`intlShape`](#intlshape) has a `now` function is to allow both `<IntlProvider>` and `<FormattedRelative>` components to provide an `initialNow` prop. This allows for the current time to be fixed for things like testing or server-side rendering in an isomorphic/universal React app.

### Number Formatting APIs

React Intl provides two functions to format numbers:

- [`formatNumber`](#formatnumber)
- [`formatPlural`](#formatplural)

These APIs are used by their corresponding `<FormattedNumber>`, and `<FormattedPlural>` components and can be [injected](#injectintl) into your component via its `props`.

#### `formatNumber`

This function uses [`Intl.NumberFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat) which allows them to provide the following formatting options:

```js
type NumberFormatOptions = {
    localeMatcher: 'best fit' | 'lookup' = 'best fit',

    style: 'decimal' | 'currency' | 'percent' = 'decimal',

    currency       : string,
    currencyDisplay: 'symbol' | 'code' | 'name' = 'symbol',

    useGrouping: boolean = true,

    minimumIntegerDigits    : number = 1,
    minimumFractionDigits   : number,
    maximumFractionDigits   : number,
    minimumSignificantDigits: number = 1,
    maximumSignificantDigits: number,
};

function formatNumber(
    value: any,
    options?: NumberFormatOptions & {format: string}
): string;
```

This function will return a formatted number string. It expects a `value` which can be parsed as a number, and accepts `options` that conform to `NumberFormatOptions`.

```js
formatNumber(1000); // "1,000"
formatNumber(0.5, {style: 'percent'}); // "50%"
formatNumber(1000, {style: 'currency', currency: 'USD'}); // $1,000
```

#### `formatPlural`

```js
type PluralFormatOptions = {
    style: 'cardinal' | 'ordinal' = 'cardinal',
};

function formatPlural(
    value: any,
    options?: PluralFormatOptions
): 'zero' | 'one' | 'two' | 'few' | 'many' | 'other';
```

This function will return a plural category string: `"zero"`, `"one"`, `"two"`, `"few"`, `"many"`, or `"other"`. It expects a `value` which can be parsed as a number, and accepts `options` that conform to `PluralFormatOptions`.

This is a low-level utility whose output could be provided to a `switch` statement to select a particular string to display.

```js
formatPlural(0); // "other"
formatPlural(1); // "one"
formatPlural(2); // "other"
formatPlural(2, {style: 'ordinal'}); // "two"
formatPlural(3, {style: 'ordinal'}); // "few"
formatPlural(4, {style: 'ordinal'}); // "other"
```

**Note:** This function should only be used in apps that only need to support one language. If your app supports multiple languages use [`formatMessage`](#formatmessage) instead.

### String Formatting APIs

```js
type MessageDescriptor = {
    id: string,
    defaultMessage: string,
    description?: string,
};
```

#### `formatMessage`

```js
function formatMessage(
    messageDescriptor: MessageDescriptor,
    values?: object
): string;
```

#### `formatHTMLMessage`

```js
function formatHTMLMessage(
    messageDescriptor: MessageDescriptor,
    values?: object
): string;
```

## React Intl Components

The React components provided by React Intl allow for a declarative, idiomatic-React way of providing internationalization configuration and format dates, numbers, and strings/messages in your app.

**See:** The [Components](https://github.com/yahoo/react-intl/wiki/Components) page.
