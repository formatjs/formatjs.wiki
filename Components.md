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

- [`<FormattedDate>`](#formatteddate)
- [`<FormattedTime>`](#formattedtime)
- [`<FormattedRelative>`](#formattedrelative)

#### `<FormattedDate>`

#### `<FormattedTime>`

#### `<FormattedRelative>`


### Number Formatting Components

React Intl provides two components to format numbers:

- [`<FormattedNumber>`](#formattednumber)
- [`<FormattedPlural>`](#formattedplural)

#### `<FormattedNumber>`

This component uses the [`formatNumber`](https://github.com/yahoo/react-intl/wiki/API#formatnumber) and [`Intl.NumberFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat) APIs and has `props` that correspond to the following number formatting options:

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

This component uses the [`formatPlural`](https://github.com/yahoo/react-intl/wiki/API#formatplural) API and has `props` that correspond to the following plural formatting options:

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
