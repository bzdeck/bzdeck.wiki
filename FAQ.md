### What is BzDeck?

BzDeck is an experimental Web application in the form of a Bugzilla client. It aims to improve the usability of Bugzilla, a popular bug tracking system from Mozilla, on both desktop and mobile. Our mission is increasing the productivity of Mozilla developers by offering a premier Bugzilla client and eliminating spam-ish bug mails. BzDeck also demonstrates the modern Web standard technologies such as HTML5, CSS3, WAI-ARIA and ECMAScript Harmony.

### What features are in BzDeck?

BzDeck provides a handy list of bugs related to you, Ajaxy bug browser, quick search, mobile support and more. See our [introduction](https://github.com/kyoshino/bzdeck/wiki) for more details on the features, wish list, and under the hood.

### What's the difference from other Bugzilla clients?

First of all, BzDeck is a Web application. It makes the best use of modern Web technologies instead of relying any existing JavaScript library or framework. BzDeck seeks better user experience especially for Mozilla developers by providing a personalized bug list and streamlining their workflow. It supports Firefox OS as well.

### Is BzDeck a Mozilla project?

No, BzDeck is not affiliated with or endorsed by Mozilla. It's just one of third-party Bugzilla clients, not a prototype of a future version of Bugzilla. We hope some of our features would be introduced into the official Bugzilla software, though.

### Why Bzdeck asks my Bugzilla user name?

BzDeck searches your user name (email address) against Bugzilla to provide a handy list of bugs you're involved: CCed, reported, assigned, and QA Contact. See our [screenshots](https://www.facebook.com/media/set/?set=a.271135819678801.63434.240285432763840&type=1) in action. The sign-in process is not a user authentication, thus *you don't have to provide your password*.

### Do I have to provide my Bugzilla password?

No. Your email address is enough to retrieve bugs related to you.

### Does BzDeck store my data?

We are using Google Analytics to see how many people are using the app.

Your requests to retrieve bugs will be directly sent from your browser to the Bugzilla API server, and your data downloaded to your browser will be stored locally using IndexedDB. BzDeck server is not collecting your email address.

### Does BzDeck work on my browser?

BzDeck currently requires Firefox for desktop or mobile to run. As BzDeck actively leverages the latest technologies, this requirement is subject to change. Our development environment is Nightly, the development version of Firefox.

BzDeck doesn't work with other browsers, because it intentionally uses Firefox-specific features for performance, including [`Iterator`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator) and [`Date.toLocaleFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleFormat). The main targets of the app are Mozilla developers, so it won't be a problem so far.

### Does BzDeck work on mobile?

Yes, BzDeck runs on the mobile and tablet versions of Firefox. You can also install it to your Android or Firefox OS device as an Open Web App. Further mobile optimization will be coming.

### Does BzDeck work in offline mode?

Offline browsing was in an earlier version of BzDeck but has been disabled due to a [networking bug in Firefox](https://bugzil.la/687758). We'll enable and enhance our offline support once this bug is fixed, as we think it's one of the essential features of BzDeck.

### Is BzDeck available for free?

Yes. We have no plan to monetize the app.

### Is BzDeck available from The Firefox Marketplace?

Yes, you can get the app from [The Firefox Marketplace](http://mzl.la/BzDeck).

### Is BzDeck available in my language?

BzDeck currently supports English only. Localization (l10n) and internationalization (i18n) are planned. The developer of BzDeck is a Japanese who is experienced in l10n.

### Is BzDeck available for my Bugzilla instance?

BzDeck is optimized to [BzAPI](https://wiki.mozilla.org/Bugzilla:REST_API) of bugzilla.mozilla.org. The Bugzilla team is planning to integrate BzAPI with the Bugzilla application itself. Once it happens, BzDeck will be able to support your own Bugzilla instance, but our priority is low.

### Where can I find the privacy policy of BzDeck?

We have our basic privacy policy in [The Firefox Marketplace](https://marketplace.firefox.com/app/bzdeck/privacy).

### Where can I find the source of BzDeck?

The source code can be found on [GitHub](https://github.com/kyoshino/bzdeck).

### What kind of technologies are used in BzDeck?

See the [Tech Notes](https://github.com/kyoshino/bzdeck/wiki/Tech-Notes) for details.

### The user interface is awkward. The performance is terrible.

Please note that BzDeck is at a very early stage. It will be constantly improved. Thank you for your patience.

### Why the CC list of bugs are not full user names?

The Bugzilla REST API called [BzAPI](https://wiki.mozilla.org/Bugzilla:REST_API) requires a user authentication to retrieve the full user names in the CC lists, while BzDeck have not implemented user auth yet. In other words, BzDeck is currently in a read-only mode.

### Who is behind BzDeck?

BzDeck has been developed by [Kohei Yoshino](https://mozillians.org/u/kohei.yoshino). He is a Mozilla community member since 2002, and worked for Mozilla Japan from 2004 to 2012 as a full-time employee.

### How can I get the updates on BzDeck?

You can like us on [Facebook](https://www.facebook.com/BzDeck) or follow us on [Twitter](https://twitter.com/BzDeck) or [Google+](https://www.google.com/+BzDeck).

### How can I provide feedback to BzDeck?

We'd like to improve the work flow of Bugzilla users. Your comments and suggestions are important to us, so please share your thoughts from [Facebook](https://www.facebook.com/BzDeck), [Twitter](https://twitter.com/BzDeck) or [Google+](https://www.google.com/+BzDeck). Or just drop us a line at [feedback&#64;bzdeck&#46;com](mailto:feedback&#64;bzdeck&#46;com).