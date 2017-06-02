This article describes some technical background of [BzDeck](https://github.com/bzdeck/bzdeck).

# Challenges

* Making the most of modern Web standards: HTML5, WAI-ARIA 1.1, Microdata, CSS3, DOM4, ECMAScript 6/7, Web Components and more
* No third-party frameworks nor polyfills
* Mobile support: touch friendly UI and swipe browsing for Android phones and tablets
* Offline support: Service Workers, IndexedDB, etc.
* Performance: asynchronous and multi-process architecture using Promise and Workers
* Accessibility: complete WAI-ARIA support, comprehensive keyboard shortcuts
* Localization (l10n) and Internationalization (i18n)
* Enhanced usability: Ajaxy modern UI, attaching files with drag &amp; drop, push notifications, "mid-air collision" prevention
* Complete wish list can be found on our [issue tracker](https://github.com/bzdeck/bzdeck/labels/enhancement)

# Under the Hood

So, what makes BzDeck awesome? Here's a comprehensive list of what and how modern Web technologies are implemented in the demonstrating BzDeck app and the underlying [FlareTail.js](https://github.com/bzdeck/flaretail.js) library.

## HTML5

### Implemented

* [Canvas](https://developer.mozilla.org/en-US/docs/HTML/Canvas) — Firefox 1.5 — Used in conjunction with CSS `-moz-element` to draw reordering table columns.
* [`Element.contentEditable`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement.contentEditable) property — Firefox 3
* [Online and offline events](https://developer.mozilla.org/en-US/docs/Online_and_offline_events) — Firefox 3
* [`hashchange`](https://developer.mozilla.org/en-US/docs/Web/Reference/Events/hashchange) event — Firefox 3.6 — Enables history support.
* `placeholder` attribute and constraint validation on [forms](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Forms_in_HTML) — Firefox 4
* [Sections and outlines](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Sections_and_Outlines_of_an_HTML5_document) — Firefox 4
* [History API](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/Manipulating_the_browser_history) — Firefox 4 — Together, we make the history.
* [`navigator.onLine`](https://developer.mozilla.org/en-US/docs/Web/API/NavigatorOnLine.onLine) property — Firefox 4 — Actualy it's not working due to a [bug](https://bugzilla.mozilla.org/show_bug.cgi?id=654579).
* [`window.postMessage`](https://developer.mozilla.org/en-US/docs/Web/API/window.postMessage) method — Firefox 6 — Used as a [zero timeout](http://dbaron.org/log/20100309-faster-timeouts) to enable multi-threaded script executions.
* [`HTMLCanvasElement.toBlob`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toBlob) method — Firefox 19
* `sandbox` attbute on the [`iframe`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe) element — Firefox 20 — For attachment browser.
* [`location.origin`](https://developer.mozilla.org/en-US/docs/Web/API/window.location) property — Firefox 21
* [`main`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/main) element — Firefox 21
* [`time`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/time) element — Firefox 22
* [`HTMLTableElement.createTBody`](https://bugzilla.mozilla.org/show_bug.cgi?id=813034) method — Firefox 25

### Unimplemented

## DOM, CSSOM and Selectors API

### Implemented

* [`document.elementFromPoint`](https://developer.mozilla.org/en-US/docs/Web/API/document.elementFromPoint) — CSSOM, Firefox 3 — Detects an element at a specified position.
* [`Element.children`](https://developer.mozilla.org/en-US/docs/Web/API/ParentNode.children) property — Firefox 3.5
* [`Element.firstElementChild`](https://developer.mozilla.org/en-US/docs/Web/API/ParentNode.firstElementChild) property — Firefox 3.5
* [`Element.nextElementSibling`](https://developer.mozilla.org/en-US/docs/Web/API/ChildNode.nextElementSibling) property — Firefox 3.5
* [`Element.previousElementSibling`](https://developer.mozilla.org/en-US/docs/Web/API/ChildNode.previousElementSibling) property — Firefox 3.5
* [`Element.querySelector`](https://developer.mozilla.org/en-US/docs/Web/API/element.querySelector) method — Selectors API, Firefox 3.5
* [`Element.querySelectorAll`](https://developer.mozilla.org/en-US/docs/Web/API/element.querySelectorAll) method — Selectors API, Firefox 3.5
* [`Element.classList`](https://developer.mozilla.org/en-US/docs/Web/API/element.classList) property — Firefox 3.6
* [`MozScrolledAreaChanged`](https://developer.mozilla.org/en-US/docs/Web/Reference/Events/MozScrolledAreaChanged) event — Firefox 3.6, non-standard — Detect when a DOM element is resized with hidden iframes
* [`Element.dataset`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement.dataset) property — Firefox 6
* [`MediaQueryList`](https://developer.mozilla.org/en-US/docs/Web/API/MediaQueryList) and the [`window.matchMedia`](https://developer.mozilla.org/en-US/docs/Web/API/window.matchMedia) method — CSSOM, Firefox 6 — Changes the layout responsively.
* [`Element.parentElement`](https://developer.mozilla.org/en-US/docs/Web/API/Node.parentElement) property — Firefox 9
* [`CustomEvent`](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent) — Firefox 11
* [`MutationObserver`](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver) — Firefox 14 — Used to observe item selections on list controls and adjust the height of custom scrollbars.
* [`MouseEvent.buttons`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent.buttons) property — Firefox 15
* [`KeyboardEvent.getModifierState`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/getModifierState) — Firefox 15
* [`Element.scrollTopMax`](https://bugzilla.mozilla.org/show_bug.cgi?id=766937) property — Firefox 16
* [`wheel`](https://developer.mozilla.org/en-US/docs/Web/Reference/Events/wheel) event — Firefox 17
* [`Element.remove`](https://developer.mozilla.org/en-US/docs/Web/API/ChildNode.remove) method — Firefox 23
* [`DocumentFragment`](https://developer.mozilla.org/en-US/docs/Web/API/DocumentFragment) constructor — Firefox 24
* [`KeyboardEvent.key`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key) — Firefox 29
* [`Element.getBoxQuads`](https://hacks.mozilla.org/2014/03/introducing-the-getboxquads-api/) method — Firefox 31 — Replaces [`Element.getBoundingClientRect`](https://developer.mozilla.org/en-US/docs/Web/API/Element.getBoundingClientRect)
* [`CSS.escape`](https://developer.mozilla.org/en-US/docs/Web/API/CSS.escape) — CSSOM, Firefox 31
* [Iterable `StyleSheetList`](https://bugzilla.mozilla.org/show_bug.cgi?id=738196) — Firefox 31
* [Iterable `CSSRuleList`](https://bugzilla.mozilla.org/show_bug.cgi?id=995664) — Firefox 32
* [`Element.matches`](https://developer.mozilla.org/en-US/docs/Web/API/Element.matches) method — Selectors API, unprefixed with Firefox 34
* [`Element.closest`](https://developer.mozilla.org/en-US/docs/Web/API/Element.closest) — Firefox 35
* `element.style` property accessor — CSSOM extension, Firefox 35
* [`element.scrollIntoView`](https://developer.mozilla.org/en-US/docs/Web/API/Element.scrollIntoView) options — Firefox 36
* [Iterable `URLSearchParams`](https://bugzilla.mozilla.org/show_bug.cgi?id=1085284) — Firefox 44
* [`Element.insertAdjacentElement`](https://developer.mozilla.org/en-US/docs/Web/API/Element/insertAdjacentElement) method — Firefox 48
* [`rel=noopener`](https://bugzilla.mozilla.org/show_bug.cgi?id=1222516) — Firefox 52
* [`focusin`/`focusout` events](https://bugzilla.mozilla.org/show_bug.cgi?id=687787) — Firefox 52
* [Construct `URLSearchParams` from array](https://bugzilla.mozilla.org/show_bug.cgi?id=1330678) — Firefox 53
* [Construct `URLSearchParams` from object](https://bugzilla.mozilla.org/show_bug.cgi?id=1331580) — Firefox 54

### Unimplemented

* [`CSS.supports`](https://developer.mozilla.org/en-US/docs/Web/API/CSS.supports) — CSSOM, Firefox 23
* [`navigator.languages`](https://developer.mozilla.org/en-US/docs/Web/API/NavigatorLanguage/languages) — Firefox 32 — for better l10n
* [Font Loading API](https://developer.mozilla.org/en-US/docs/Web/API/CSSFontLoading_API) — Firefox 35

## ECMAScript

### Implemented

* [`Function.call`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call) method — Firefox 1
* [`EventListener.handleEvent`](https://developer.mozilla.org/en-US/docs/Web/API/EventListener) method — Firefox 1 — This is relatively obscure but convenient "catch-all" event handler.
* [`Date.toLocaleFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleFormat) method — Firefox 1, non-standard — Used to simply format dates.
* [Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/New_in_JavaScript/1.7#Destructuring_assignment_%28Merge_into_own_page.2Fsection%29) — Firefox 2 — Used in an array sort function and a column reordering function.
* [`Iterator`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator) — Firefox 2 — While it's not included in the latest ECMAScript 6 spec, this constructor is really useful to make any objects iterable.
* [`let`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let) statement — Firefox 2
* [Expression closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/New_in_JavaScript/1.8#Expression_closures_%28Merge_into_own_page.2Fsection%29) — Firefox 3
* [Native JSON](https://developer.mozilla.org/en-US/docs/Using_native_JSON) — Firefox 3.5
* [Strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions_and_function_scope/Strict_mode) — Firefox 4
* [`Object.create`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/create) method — Firefox 4
* [`Object.defineProperties`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperties) method — Firefox 4
* [`Object.keys`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys) method — Firefox 4
* [`Array.isArray`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray) method — Firefox 4
* [`Function.bind`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) method — Firefox 4
* [`WeakMap`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap) — Firefox 6
* [`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) — Firefox 13
* [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) — Firefox 13
* [`for...of`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of) statement — Firefox 13 — This is useful but [slow in Firefox](https://bugzilla.mozilla.org/show_bug.cgi?id=874580).
* [Default parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/default_parameters) — Firefox 15 — Already familiar in Python, PHP, etc.
* [Rest parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions_and_function_scope/rest_parameters) — Firefox 15
* [`Number.isNaN`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/isNaN) method — Firefox 15
* [Spread operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator) of array — Firefox 16
* `Map` and `Set` iteration — Firefox 17
* [`String.startsWith`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith) method — Firefox 17
* [`String.contains`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/contains) method — Firefox 18
* [`Proxy`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) — Firefox 18 — This is really useful to observe properties in objects and arrays.
* [`Map.keys`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/keys) — Firefox 20
* [Arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/arrow_functions) — Firefox 22 — This is really useful, not only making functions simpler but also avoiding the hell of the `this` keyword without having to rely on `Function.bind`.
* [`Number.parseFloat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/parseFloat) method — Firefox 25
* [`Number.parseInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/parseInt) method — Firefox 25
* [`Array.prototype.find`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find), [`Array.prototype.findIndex`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex) — Firefox 25
* [Spread operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator) of function calls — Firefox 27 — Replaces `Function.apply`.
* [`Array.entries`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries) — Firefox 28
* [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) — Firefox 29
* [Internationalization API](https://bugzilla.mozilla.org/show_bug.cgi?id=837963) — Firefox 29
* [Array comprehensions](https://bugzilla.mozilla.org/show_bug.cgi?id=979865) — ES6 compliant with Firefox 30 — Replaces [`Array.map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) and [`Array.filter`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter).
* [Object initializer: shorthand property names](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer#Property_definitions) — Firefox 33
* [Template Literals](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/template_strings) — Firefox 33
* [Object initializer: computed property names](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer#Computed_property_names) — Firefox 34
* [Object initializer: shorthand method names](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer#Method_definitions) — Firefox 34 — in classes
* [`Object.assign`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign) — Firefox 34
* [`Symbol.iterator`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol) — Firefox 36
* [`Object.entries`](https://bugzilla.mozilla.org/show_bug.cgi?id=1208464) — Firefox 45
* [Classes](https://bugzilla.mozilla.org/show_bug.cgi?id=837314) — Firefox 45
* [Default values in destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Setting_a_function_parameter%27s_default_value) — [Firefox 47](https://bugzilla.mozilla.org/show_bug.cgi?id=932080)
* ES6 compatible [`const`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const) — Firefox 51
* [Internationalization API time zone support](https://bugzilla.mozilla.org/show_bug.cgi?id=837961) — Firefox 52
* [Async functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) — Firefox 52

### Unimplemented

* [Async Iteration](https://bugzilla.mozilla.org/show_bug.cgi?id=1331092) — Firefox 55, currently Nightly only
* [Modules](https://bugzilla.mozilla.org/show_bug.cgi?id=568953) — Firefox future

## CSS

### Implemented

* [`border-radius`](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) property — Firefox 1
* [`-moz-user-select`](https://developer.mozilla.org/en-US/docs/Web/CSS/user-select) property — Firefox 1, non-standard
* [`:-moz-window-inactive`](https://developer.mozilla.org/en-US/docs/Web/CSS/:-moz-window-inactive) pseudo-class — Firefox 1, non-standard — Behaves like native desktop apps.
* [`::-moz-selection`](https://developer.mozilla.org/en-US/docs/Web/CSS/::selection) pseudo-element — Firefox 1, non-standard
* [`-moz-image-rect`](https://developer.mozilla.org/en-US/docs/Web/CSS/-moz-image-rect) functional notation — Firefox 1, non-standard — Clips images easily.
* [`:-only-child`](https://developer.mozilla.org/en-US/docs/Web/CSS/:only-child) pseudo-class — Firefox 1.5
* [`rgba`](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#rgba%28%29) functional notation — Firefox 3
* [Web fonts](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face) — Firefox 3.5
* [Media queries](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Media_queries) — Firefox 3.5
* [Transforms](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Using_CSS_transforms) — Firefox 3.5
* [`box-shadow`](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow) property — Firefox 3.5
* [`pointer-events`](https://developer.mozilla.org/en-US/docs/Web/CSS/pointer-events) property — Firefox 3.6
* [`background-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) property — Firefox 3.6
* [`-moz-touch-enabled`](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Media_queries#-moz-touch-enabled) media feature — Firefox 3.6, non-standard — Detects touch-enabled devices.
* [`background-clip`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-clip) property — Firefox 4
* [`:-moz-focusring`](https://developer.mozilla.org/en-US/docs/Web/CSS/:-moz-focusring) pseudo-class — Firefox 4, non-standard
* [`:-moz-any`](https://developer.mozilla.org/en-US/docs/Web/CSS/:any) pseudo-class — Firefox 4
* [`calc`](https://developer.mozilla.org/en-US/docs/Web/CSS/calc) functional notation — Firefox 4 — Remember, the never standardized [JSSS](http://www.w3.org/Submission/1996/1/WD-jsss-960822) spec had this feature (as well as variables and basic media queries) in 1996! A part of the black history of the Web.
* [`-moz-element`](https://developer.mozilla.org/en-US/docs/Web/CSS/element) functional notation — Firefox 4 — Used in conjunction with Canvas to draw reordering table columns. That visual effect cannot be done with DOM manipulations. Really cool.
* [`rem`](https://developer.mozilla.org/en-US/docs/Web/CSS/length#Relative_length_units) unit — Firefox 4
* [Transitions](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Using_CSS_transitions) — Firefox 4
* [Animations](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Using_CSS_animations) — Firefox 4 — Used for loading icons aka throbbers.
* [`text-decoration-color`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-decoration-color) property — Firefox 6
* [`text-overflow`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-overflow) property — Firefox 7
* [`::-moz-placeholder`](https://developer.mozilla.org/en-US/docs/Web/CSS/::-moz-placeholder) pseudo-element — Firefox 19
* [Flexible boxes](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Flexible_boxes) — Firefox 22
* [`box-sizing`](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing) property — Unprefixed with Firefox 29
* [`position:sticky`](https://bugzilla.mozilla.org/show_bug.cgi?id=886646) — Firefox 31
* [Variables](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_variables) — Firefox 31
* [`filter`](https://developer.mozilla.org/en-US/docs/Web/CSS/filter) property — Firefox 35
* [`object-fit`](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit) property — Firefox 36

### Unimplemented

* [Multi-column layouts](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Using_multi-column_layouts) — Firefox 1.5
* [`page-break-inside`](https://developer.mozilla.org/en-US/docs/Web/CSS/page-break-inside) property — Firefox 19 — Can be used in the Settings page combined with a multi-column layout.
* [`background-blend-mode`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-blend-mode) — Firefox 30
* [`mix-blend-mode`](https://developer.mozilla.org/en-US/docs/Web/CSS/mix-blend-mode) — Firefox 32
* [`will-change`](https://developer.mozilla.org/en-US/docs/Web/CSS/will-change) property — Firefox 36
* [`display:content`](https://bugzilla.mozilla.org/show_bug.cgi?id=907396) — Firefox 37
* [`@media (pointer: coarse)`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/pointer) — Firefox future — Detect touch devices, can replace non-standard `(-moz-touch-enabled: 1)`
* [`attr`](https://developer.mozilla.org/en-US/docs/Web/CSS/attr) function — Firefox future — the CSS3 syntax allows replacing inline styles with `data` attributes.
* [`:has`](https://bugzilla.mozilla.org/show_bug.cgi?id=418039) pseudo class

## Misc.

### Implemented

* [SVG](https://developer.mozilla.org/en-US/docs/Web/) — Firefox 1.5 — For fallback avatar images.
* [Drag and drop](https://developer.mozilla.org/en-US/docs/DragDrop/Drag_and_Drop) — Firefox 3.5 — Attach files.
* [`ProgressEvent`](https://developer.mozilla.org/en-US/docs/Web/API/ProgressEvent) — Firefox 3.5 — Attach files.
* [File API](https://developer.mozilla.org/en-US/docs/Using_files_from_web_applications) — Firefox 3.6 — Attach files.
* [`X-Frame-Options`](https://developer.mozilla.org/en-US/docs/HTTP/X-Frame-Options) HTTP response header — Firefox 3.6.9
* [IndexedDB](https://developer.mozilla.org/en-US/docs/IndexedDB) — Firefox 4
* [WebSockets](https://developer.mozilla.org/en-US/docs/WebSockets) — Firefox 4 — Supports [Bugzilla Change Notification System](https://wiki.mozilla.org/BMO/ChangeNotificationSystem).
* [`URL.createObjectURL`](https://developer.mozilla.org/en-US/docs/Web/API/URL.createObjectURL) — Firefox 4
* [HTTP Strict Transport Security](https://developer.mozilla.org/en-US/docs/Web/Security/HTTP_strict_transport_security) — Firefox 4
* [Touch events](https://developer.mozilla.org/en-US/docs/Web/Guide/Events/Touch_events) — Firefox 6 on Android — Enables swipe browsing.
* [Fullscreen API](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/Using_full_screen_mode) — Firefox 9
* [Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/Guide/User_experience/Using_the_Page_Visibility_API) — Firefox 10 — Stop the datetime updater when the document is not visible.
* [App manifest](https://developer.mozilla.org/en-US/Apps/Developing/Manifest) and the [`navigator.mozApps`](https://developer.mozilla.org/en-US/docs/Web/API/navigator.mozApps) property — Firefox 11, non-standard — Makes BzDeck an [Open Web App](https://developer.mozilla.org/en-US/Apps).
* [Network Information API](https://developer.mozilla.org/en-US/docs/Web/API/Network_Information_API) — Firefox 12 — Provides an option to show attachments inline only over Wi-Fi
* [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob) constructor — Firefox 13 — Attach files.
* [Clipboard API](https://developer.mozilla.org/en-US/docs/Web/API/ClipboardEvent.clipboardData) — Firefox 22
* [Notifications](https://developer.mozilla.org/en-US/docs/Web/API/Notification) — Firefox 22 — [Notifies](https://developer.mozilla.org/en-US/Apps/Developing/Control_the_display/Notifying_users_via_the_Notification_and_Vibration) new bugs.
* [`template`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template) element — Web Components, Firefox 22
* [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/Security/CSP) — Firefox 23 (updated)
* [`URL`](https://developer.mozilla.org/en-US/docs/Web/API/URL.URL) constructor — Firefox 26
* [`URLSearchParams`](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams) — Firefox 29
* [Shared Worker](https://developer.mozilla.org/en-US/docs/Web/API/SharedWorker) — Firefox 29 — Read local files for upload; decode attachments; send XHR requests. Separate the business logic from the UI (in-progress).
* [WOFF 2.0](https://developer.mozilla.org/en-US/docs/Web/Guide/WOFF) — Firefox 35
* [`MediaDevices.getUserMedia`](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) — Firefox 36 — Access camera to scan QR code for a seamless sign-in experience on mobile
* [Broadcast Channel API](https://developer.mozilla.org/en-US/docs/Web/API/Broadcast_Channel_API) — Firefox 38
* [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) — Firefox 39
* [Channel Messaging API](https://developer.mozilla.org/en-US/docs/Web/API/Channel_Messaging_API) — Firefox 41
* [Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorker_API) — Firefox 41 — Re-enable the offline support.
* [Directory Upload API](https://bugzilla.mozilla.org/show_bug.cgi?id=1164310) — Firefox 42 — Select a folder to upload all files in it.
* [Permissions API](https://developer.mozilla.org/en-US/docs/Web/API/Permissions_API) — Firefox 45
* [`FileReader`](https://developer.mozilla.org/en-US/docs/Web/API/FileReader) on worker — Firefox 46
* [Web Animations API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API) — Firefox 48 — Replace the CSS-based tricky marquee effect on the threads.
* [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) — Firefox 54 — Defer loading of avatars and attachments.
* [WAI-ARIA](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA) — This is not just an accessibility spec but also a kind of a Web application markup language. It's the heart of BzDeck. We have a variety of app widgets in the [FlareTail.js](https://github.com/bzdeck/flaretail.js) library including tabs, grids, menus, trees and scrollbars. While some widgets have been added to HTML5, WAI-ARIA-driven widgets give us maximum flexibility in design and control.
* [Schema.org](http://schema.org/) (Microdata) — Enables structured data markup.

### Unimplemented

* [Navigation Timing API](https://developer.mozilla.org/en-US/docs/Navigation_timing) — Firefox 7
* [Vibration API](https://developer.mozilla.org/en-US/docs/Web/Guide/API/Vibration) — Firefox 11 — [Notifies](https://developer.mozilla.org/en-US/Apps/Developing/Control_the_display/Notifying_users_via_the_Notification_and_Vibration) new bugs.
* [FileHandle API](https://developer.mozilla.org/en-US/docs/WebAPI/FileHandle) — Firefox 15
* [Web Audio API](https://developer.mozilla.org/en-US/docs/Web_Audio_API) — Firefox 23 — Notifies new bugs.
* [Canvas 2D API on worker](https://bugzilla.mozilla.org/show_bug.cgi?id=801176) — Firefox 47, behind a pref
* [Selection Events API](https://bugzilla.mozilla.org/show_bug.cgi?id=1309612) — Firefox 52
* [`requestIdleCallback`](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestIdleCallback) — Firefox 55
* [Resize Observer API](https://bugzilla.mozilla.org/show_bug.cgi?id=1272409) — Firefox future — [for the custom scrollbar widget](https://github.com/bzdeck/flaretail.js/issues/44).
* [Pointer Events API](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events) — Firefox future
* [Web Components](https://bugzilla.mozilla.org/show_bug.cgi?id=811542) — Firefox future — This will completely [change the way we build apps](https://hacks.mozilla.org/2013/05/speed-up-app-development-with-x-tag-and-web-components/).
* Other [WebAPIs](https://developer.mozilla.org/en-US/docs/WebAPI) if possible

# Dependencies

## Firefox

Though Web applications should be cross-browser in nature, Firefox is the only browser currently supported by BzDeck due to the lack of resources. This decision won't be a problem for the meantime as the target user base of the app is Mozilla developers. We'll work on supporting other modern browsers once we implement the most of the planned features.

### Known bugs affecting BzDeck

Those are our blocker bugs.

* [Bug 654579 - navigator.onLine status for Offline Applications (navigator.onLine always returns true for desktop Firefox unless "work offline" is manually selected)](https://bugzilla.mozilla.org/show_bug.cgi?id=654579) — Fixed with Firefox 41
* [Bug 656164 - dragleave/dragexit not fired when dragging leaves the window](https://bugzilla.mozilla.org/show_bug.cgi?id=656164) — **Unresolved**, a workaround available
* [Bug 687758 - Any cross-origin requests fail if instantiated from offline cache even while online](https://bugzilla.mozilla.org/show_bug.cgi?id=687758) — Fixed with Firefox 37
* [Bug 706209 - have a way to style the selection in inactive windows (apply ::-moz-selection or add similar but different way)](https://bugzilla.mozilla.org/show_bug.cgi?id=706209) — **Unresolved**
* [Bug 739396 - The CSS rule "-moz-user-select: none" no longer disables text selection when using "Ctrl+a".](https://bugzilla.mozilla.org/show_bug.cgi?id=739396) — Fixed with Firefox 35, a workaround available
* [Bug 756364 - onoffline and ononline events should fire when connection status changes](https://bugzilla.mozilla.org/show_bug.cgi?id=756364) — Fixed with Firefox 40
* [Bug 779324 - Fullscreen requests from touch events are denied](https://bugzilla.mozilla.org/show_bug.cgi?id=779324) - **Unresolved**, breaks fullscreen support, a workaround available
* [Bug 781982 - IndexedDB does not function in private browsing mode](https://bugzilla.mozilla.org/show_bug.cgi?id=781982) - **Unresolved**
* [Bug 827346 - indexedDB is deactivated in WebAppRT](https://bugzilla.mozilla.org/show_bug.cgi?id=827346) — Fixed with Firefox 25
* [Bug 841920 - SVG inside of a Blob cannot access local references via <use> and paint-servers](https://bugzilla.mozilla.org/show_bug.cgi?id=841920) — **Unresolved**
* [Bug 874580 - IonMonkey: Optimize for .. of](https://bugzilla.mozilla.org/show_bug.cgi?id=874580) — Fixed with Firefox 25, a performance issue
* [Bug 894874 - document.selectedStyleSheetSet erroneously reports empty string](https://bugzilla.mozilla.org/show_bug.cgi?id=894874) — Fixed with Firefox 25, a workaround available
* [Bug 895223 - Can't JSON stringify a proxy to an array](https://bugzilla.mozilla.org/show_bug.cgi?id=895223) — Fixed with Firefox 40, a workaround available
* [Bug 895974 - document.firstElementChild is not defined](https://bugzilla.mozilla.org/show_bug.cgi?id=895974) — Fixed with Firefox 25, a workaround available
* [Bug 927349 - Delay effective start of CSS animations and transitions till after the rendering of their first frame](https://bugzilla.mozilla.org/show_bug.cgi?id=927349) — Fixed with Firefox 37, a performance issue
* [Bug 988993 - Ion-compile scripts containing arrow functions](https://bugzilla.mozilla.org/show_bug.cgi?id=988993) — Fixed with Firefox 31, a [performance issue](http://www.jandemooij.nl/blog/2014/04/11/fast-arrow-functions-in-firefox-31/)
* [Bug 989204 - Don't use bound functions for arrow functions](https://bugzilla.mozilla.org/show_bug.cgi?id=989204) — Fixed with Firefox 31, a [performance issue](http://www.jandemooij.nl/blog/2014/04/11/fast-arrow-functions-in-firefox-31/)
* [Bug 999021 - CSS position:sticky is buggy on B2G/Keon](https://bugzilla.mozilla.org/show_bug.cgi?id=999021) — **Unresolved**, a workaround available
* [Bug 1089095 - CSS transition is interrupted](https://bugzilla.mozilla.org/show_bug.cgi?id=1089095) — Fixed with Firefox 37?
* [Bug 1160418 - B2G: MouseEvent.buttons now returns 0 instead of 1](https://bugzilla.mozilla.org/show_bug.cgi?id=1160418) — **Unresolved**, a workaround available
* [Bug 1183897 - window.open() doesn't work on Android WebAppRT](https://bugzilla.mozilla.org/show_bug.cgi?id=1183897) — **Unresolved**

## Bugzilla API

BzDeck uses Bugzilla's [REST API](https://wiki.mozilla.org/Bugzilla:REST_API) and the real-time [Change Notification System](https://wiki.mozilla.org/BMO/ChangeNotificationSystem).

### Known bugs affecting BzDeck

* [Bug 1032307 - Bugzfeed update command returns a wrong date format](https://bugzilla.mozilla.org/show_bug.cgi?id=1032307) — **Unresolved**, a workaround available
* [Bug 1078009 - Changes/history now include some wrong field names](https://bugzilla.mozilla.org/show_bug.cgi?id=1078009) — **Unresolved**, a workaround available
* [Bug 1079596 - bugzfeed seems broken](https://bugzilla.mozilla.org/show_bug.cgi?id=1079596) — **Unresolved**
* [Bug 1169040 - Cannot retrieve multiple bugs/users when one or more entries are private or not found](https://bugzilla.mozilla.org/show_bug.cgi?id=1169040) — **Unresolved**
* [Bug 1169181 - The bug_user_last_visit method returns an empty array for old bugs](https://bugzilla.mozilla.org/show_bug.cgi?id=1169181) — **Unresolved**

### Enhancement requests

* [Bug 994896 - Add the ability to get comments and attachments using Bug.get](https://bugzilla.mozilla.org/show_bug.cgi?id=994896)
* [Bug 1051056 - The REST API needs to be versioned so that new changes can be made that do not break compatibility](https://bugzilla.mozilla.org/show_bug.cgi?id=1051056)
* [Bug 1138772 - Support QR code authentication](https://bugzilla.mozilla.org/show_bug.cgi?id=1138772)
* [Bug 1175643 - Rewrite auth delegation to use a server-side POST instead of a client-side GET to delegate API Key](https://bugzilla.mozilla.org/show_bug.cgi?id=1175643)
