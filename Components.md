- [Why Components?](#why-components)
- [React Intl Components](#react-intl-components)
  - [Intl Provider Component](#intl-provider-component)
  - [Date Formatting Components](#date-formatting-components)
  - [Number Formatting Components](#number-formatting-components)
  - [String Formatting Components](#string-formatting-components)

## Why Components?
[answer: https://github.com/yahoo/react-intl/issues/117]

## React Intl Components

_something about them being rendered to elements._

### Intl Provider Component

#### `<IntlProvider>`


### Date Formatting Components

React Intl provides three components to format dates:

- [`<FormattedDate>`](#formatteddate)
- [`<FormattedTime>`](#formattedtime)
- [`<FormattedRelative>`](#formattedrelative)

Both `<FormattedDate>` and `<FormattedTime>` use [`Intl.DateTimeFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) which allows them to provide the following formatting options:

```js
type DateTimeFormatOptions = {
    localeMatcher: 'best fit' | 'lookup' = 'best fit',
    formatMatcher: 'basic' | 'best fit' = 'best fit',

    timeZone: string,
    hour12  : boolean,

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

#### `<FormattedDate>`

This component uses the [`formatDate`](API#formatdate) and [`Intl.DateTimeFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) APIs and has `props` that correspond to the `DateTimeFormatOptions` specified above.

**Props Types:**
```js
props: DateTimeFormatOptions & {
    value: any,
    format?: string,
    children?: (formattedDate: string) => ReactElement,
}
```

By default `<FormattedDate>` will render the formatted date into a `<span>`. If you need to customize rendering, you can either wrap it with another React element (recommended), or pass a function as the child.

**Example:**
```js
<FormattedDate value={new Date(1459832991883)}/>
```
```html
<span>4/5/2016</span>
```

#### `<FormattedTime>`

This component uses the [`formatTime`](API#formattime) and [`Intl.DateTimeFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DateTimeFormat) APIs and has `props` that correspond to the `DateTimeFormatOptions` specified above, with the following defaults:

```js
{
    hour: 'numeric',
    minute: 'numeric',
}
```

**Props Types:**
```js
props: DateTimeFormatOptions & {
    value: any,
    format?: string,
    children?: (formattedDate: string) => ReactElement,
}
```

By default `<FormattedTime>` will render the formatted time into a `<span>`. If you need to customize rendering, you can either wrap it with another React element (recommended), or pass a function as the child.

**Example:**
```js
<FormattedTime value={new Date(1459832991883)}/>
```
```html
<span>1:09 AM</span>
```

#### `<FormattedRelative>`

This component uses the [`formatRelative`](API#formatrelative) API and has `props` that correspond to the following relative formatting options:

```js
type RelativeFormatOptions = {
    style?: 'best fit' | 'numeric' = 'best fit',
    units?: 'second' | 'minute' | 'hour' | 'day' | 'month' | 'year',
};
```

**Prop Types:**
```js
props: RelativeFormatOptions & {
    value: any,
    format?: string,
    updateInterval?: number,
    initialNow?: any,
    children?: (formattedDate: string) => ReactElement,
}
```

By default `<FormattedRelative>` will render the formatted relative time into a `<span>`, **and update it a maximum of every 10 seconds**. If you need to customize rendering, you can either wrap it with another React element (recommended), or pass a function as the child.

**Example:**
```js
<FormattedRelative value={Date.now()}/>
```
```html
<span>now</span>
```
…10 seconds later:
```html
<span>10 seconds ago</span>
```
…60 seconds later:
```html
<span>1 minute ago</span>
```

**Note:** You can adjust the maximum interval that the component will re-render by setting the `updateInterval` in `ms`. A falsy value will turn off auto-updating. The updating is smart and will schedule the next update for the next _interesting moment_.

### Number Formatting Components

React Intl provides two components to format numbers:

- [`<FormattedNumber>`](#formattednumber)
- [`<FormattedPlural>`](#formattedplural)

#### `<FormattedNumber>`

This component uses the [`formatNumber`](API#formatnumber) and [`Intl.NumberFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat) APIs and has `props` that correspond to the following number formatting options:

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
```

**Props Types:**
```js
props: NumberFormatOptions & {
    value: any,
    format?: string,
    children?: (formattedNumber: string) => ReactElement,
}
```

By default `<FormattedNumber>` will render the formatted number into a `<span>`. If you need to customize rendering, you can either wrap it with another React element (recommended), or pass a function as the child.

**Example:**
```js
<FormattedNumber value={1000}/>
```
```html
<span>1,000</span>
```

#### `<FormattedPlural>`

This component uses the [`formatPlural`](API#formatplural) API and has `props` that correspond to the following plural formatting options:

```js
type PluralFormatOptions = {
    style?: 'cardinal' | 'ordinal' = 'cardinal',
};
```

**Props Types:**
```js
props: PluralFormatOptions & {
    value: any,

    other: ReactElement,
    zero?: ReactElement,
    one?: ReactElement,
    two?: ReactElement,
    few?: ReactElement,
    many?: ReactElement,

    children?: (formattedPlural: ReactElement) => ReactElement,
}
```

By default `<FormattedPlural>` will select a [plural category](http://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html) (`zero`, `one`, `two`, `few`, `many`, or `other`) and render the corresponding React element into into a `<span>`. If you need to customize rendering, you can either wrap it with another React element (recommended), or pass a function as the child.

**Example:**
```js
<FormattedPlural
    value={10}
    one='message'
    other='messages'
/>
```
```html
<span>messages</span>
```

### String Formatting Components

- [`<FormattedMessage>`](#formattedmessage)
- [`<FormattedHTMLMessage>`](#formattedhtmlmessage)

#### `<FormattedMessage>`

#### `<FormattedHTMLMessage>`
