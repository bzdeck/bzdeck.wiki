### What is BzDeck?

BzDeck is an experimental Web application in the form of a Bugzilla client. It aims to improve the usability of Bugzilla, a popular bug tracking system from Mozilla, on both desktop and mobile. Our mission is increasing the productivity of Mozilla developers by offering a premier Bugzilla client and eliminating spam-ish bug mails. BzDeck also demonstrates the modern Web standard technologies such as HTML5, CSS3, WAI-ARIA and ECMAScript Harmony.

### What features are in BzDeck?

BzDeck provides a handy list of bugs related to you, smart timeline, Ajaxy bug browser, quick search, mobile support and more. See our [introduction](https://github.com/bzdeck/bzdeck/wiki) for more details on the features, wish list, and under the hood.

### What's the difference from other Bugzilla clients?

First of all, BzDeck is a Web application. It makes the best use of modern Web technologies instead of relying any existing JavaScript library or framework. BzDeck seeks better user experience especially for Mozilla developers by providing a personalized bug list and streamlining their workflow. It supports Firefox OS as well.

### Is BzDeck a Mozilla project?

No, BzDeck is not affiliated with or endorsed by Mozilla. It's just one of third-party Bugzilla clients, not a prototype of a future version of Bugzilla. We thank Mozilla for Keon and Flame, [Firefox OS developer phones](https://developer.mozilla.org/en-US/Firefox_OS/Phone_guide) we have received for free.

### Why Bzdeck asks my Bugzilla user name?

BzDeck searches your user name (email address) against Bugzilla to provide a handy list of bugs you're involved: CCed, reported, assigned, and QA Contact. See our [screenshots](https://www.facebook.com/BzDeck/photos_stream) in action. The sign-in process is not a user authentication, thus you don't have to provide your password.

### Do I have to provide my Bugzilla password?

No. Your email address is enough to retrieve bugs related to you. If you'd like to make changes to bugs, like leaving a comment or attaching files, you have to give BzDeck your [Bugzilla API Key](https://bugzilla.mozilla.org/userprefs.cgi?tab=apikey) to [authenticate against the Bugzilla API](http://bugzilla.readthedocs.org/en/latest/api/core/v1/general.html#authentication).

### Does BzDeck store my data?

When you sign into the app, your Bugzilla account name (email address) and API key will be sent from Bugzilla to the BzDeck server through URL parameters as a result of the [Bugzilla Authentication Delegation](http://bugzilla.readthedocs.org/en/latest/integrating/auth-delegation.html) flow, and the information along with your IP address will be logged as part of the server's access log. We will never use or disclose your personally identifiable information to anyone else. You can revoke your API key anytime on [Bugzilla](https://bugzilla.mozilla.org/userprefs.cgi?tab=apikey).

### Does BzDeck work on my browser?

As BzDeck actively leverages the latest technologies, the app requires [Firefox Developer Edition](https://www.mozilla.org/firefox/developer/) or [Firefox Nightly](http://nightly.mozilla.org/) for desktop or mobile to run. The same applies to Firefox OS; BzDeck requires the preview version of Firefox OS based on the latest Nightly build.

BzDeck doesn't work with other browsers, because it intentionally uses Firefox-specific features for performance, including the [`Iterator`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator) object, the [`MozScrolledAreaChanged`](https://developer.mozilla.org/en-US/docs/Web/Events/MozScrolledAreaChanged) event, the [`Date.toLocaleFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleFormat) method and the undocumented `IDBObjectStore.mozGetAll` method. The main targets of the app are Mozilla developers, so it won't be a problem so far. We'd like to support other browsers in the future.

### Does BzDeck work on mobile?

Yes, BzDeck runs on the mobile and tablet versions of Firefox. You can also install it to your Android or Firefox OS device as an Open Web App. Further mobile optimization is coming.

### Does BzDeck work in offline mode?

Offline browsing was in an earlier version of BzDeck but has been disabled due to a [networking bug in Firefox](https://bugzil.la/687758). We'll enable and enhance our offline support once this bug is fixed, as we think it's one of the essential features of BzDeck.

### Is BzDeck available for free?

Yes. In the future, we might have an affordable [premium version](https://github.com/bzdeck/bzdeck/issues/261) in order to cover our hosting, domain and other costs, but anyway we have no plan to monetize the app. The basic features are always free.

### Is BzDeck available from The Firefox Marketplace?

Yes, you can get the app from the [Firefox Marketplace](http://mzl.la/BzDeck).

### Is BzDeck available in my language?

BzDeck currently supports English only, but Localization (l10n) and internationalization (i18n) are planned. The main developer of BzDeck is a Japanese guy who is experienced in l10n.

### Is BzDeck available for my Bugzilla instance?

BzDeck uses the [BzAPI](https://wiki.mozilla.org/Bugzilla:BzAPI) extension of bugzilla.mozilla.org in addition to Bugzilla's [native REST API](https://wiki.mozilla.org/Bugzilla:REST_API). Once we can drop the dependency on BzAPI, the app will be able to support your own Bugzilla instance, but our priority is low.

### Where can I find the privacy policy of BzDeck?

We have our basic privacy policy in the [Firefox Marketplace](https://marketplace.firefox.com/app/bzdeck/privacy).

### Where can I find the source of BzDeck?

The source code can be found on [GitHub](https://github.com/bzdeck/bzdeck).

### What kind of technologies are used in BzDeck?

See our [Tech Notes](https://github.com/bzdeck/bzdeck/wiki/Tech-Notes) for details.

### The user interface is awkward. The performance is terrible.

Please note that BzDeck is at an early stage. It will be constantly improved. Thank you for your patience.

### Who is behind BzDeck?

BzDeck has been developed by [Kohei Yoshino](https://mozillians.org/u/kohei.yoshino). He is an active Mozilla community member since 2002, and worked for Mozilla Japan from 2004 to 2012 as a full-time employee.

### How can I get the updates on BzDeck?

You can like us on [Facebook](https://www.facebook.com/BzDeck) and follow us on [Twitter](https://twitter.com/BzDeck) or [Google+](https://www.google.com/+BzDeck).

### How can I provide feedback to BzDeck?

We'd like to improve the work flow of Bugzilla users. Your comments and suggestions are important to us, so please share your thoughts from [Facebook](https://www.facebook.com/BzDeck), [Twitter](https://twitter.com/BzDeck) or [Google+](https://www.google.com/+BzDeck). Or just drop us a line at [feedback@bzdeck.com](mailto:feedback@bzdeck.com).