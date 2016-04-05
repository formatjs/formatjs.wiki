This page contains doc snippets that need to be refined and organized.

----

#### Safari Compatibility
As the "Intl" window object is not available in Safari, enabling compatibility requires the "intl" polyfill: https://www.npmjs.com/package/intl 

**Note:** You will need to separately load the base data for each language you intend to use from this polyfill (via require or import) in addition to using addLocaleData() to get data for these languages from react-intl

----