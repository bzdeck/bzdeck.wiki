# General

* Indents: 2 spaces
* Line breaks: 120 characters 

# Markup

* HTML5
* WAI-ARIA, at least the `banner`, `main` and `contentinfo` roles
* [Viewport](https://developer.mozilla.org/en-US/docs/Mozilla/Mobile/Viewport_meta_tag)
* [Canonical URL](https://support.google.com/webmasters/answer/139066)
* Favicon
* Schema.org esp. [WebPage](http://schema.org/WebPage) and [Article](http://schema.org/Article)
* Google meta data: [logo](https://developers.google.com/structured-data/customize/logos) and [social profiles](https://developers.google.com/structured-data/customize/social-profiles)
* [Twitter Cards](https://dev.twitter.com/cards)
* Facebook meta data: [Open Graph](https://developers.facebook.com/docs/sharing/opengraph), [ogp.me](http://ogp.me/)
* Google+ meta data: [snippet](https://developers.google.com/+/web/snippet/), [publisher](https://developers.google.com/+/web/badge/)

# CSS

* Use single quotations.

# ECMAScript

* Use `const` for namespaces.
* Use `let` per variable for a better readability and *diffability*. Don't use `const` for variables because it's confusing.
* Never use camel case for variables.
* Use single quotations for strings. Use backticks for [template strings](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/template_strings). Use double quotations for selectors.
* Object property names are *not* quoted so [shorthand property names](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer#Property_definitions) can be easily combined.

```js
// Bad
let obj = { 'foo': 1, 'bar': 2 'baz': baz },
    arr = [],
    str = 'a',
    num = 1,
    a, b;
```
```js
// Good
let obj = { foo: 1, bar: 2, baz };
let arr = [];
let str = 'a';
let num = 1;
let a;
let b;
```
