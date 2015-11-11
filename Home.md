**BzDeck** is a **useful, experimental Bugzilla client** aiming to improve the usability and productivity of the popular bug tracking system from Mozilla, on both **desktop** and **mobile**, by bringing various UX enhancements. BzDeck also demonstrates modern Web standard technologies such as HTML5, CSS3, WAI-ARIA 1.1 and ECMAScript 6.

We bring Bugzilla to the 21st century!

![BzDeck screenshot](https://pbs.twimg.com/media/BlOQQwjCQAEfB27.png:large)

# Features

This release is at an **early stage** of the project. The features, performance, user interface, code are still all unrefined, but here are some highlights:

* **Quick Sign-in**: Thanks to the [Bugzilla Auth Delegation](http://bugzilla.readthedocs.org/en/latest/integrating/auth-delegation.html) and QR code authentication on mobile, you can easily get started with the app.
* **Personalized Inbox**: You can quickly find bugs related to you with personalized bug lists, which you've been CCed, reported, assigned, QA Contact, mentor and requested a review/info. Bugs with unread changes will be highlighted on your Inbox.
* **Smart timeline**: Each bug page in a two pane layout makes it easier to follow the comments and changes while watching the metadata. Media attachments are displayed inline. Timelines are updated realtime so you don't have to worry about "mid-air collisions", thanks to Bugzilla's Bugzfeed push notification service.
* **Easy comments & uploads**: You can post a comment to a bug without page refresh. You can also attach multiple files by selecting them or dragging & dropping a folder, files, text or link.
* **Mobile support**: BzDeck runs on the mobile and tablet versions of Firefox. You can also install the app to your desktop, Android or [Firefox OS](http://www.mozilla.org/en-US/firefox/os/) device as a standalone app.
* **Attachment browser**: You can now spot attached files at a glance with the enhanced UI and colored Patch Viewer.
* **Easy browsing**: With an Ajaxy UI, now you can browse bugs without having to leave your search results.
* **Starring bugs**: Keep your favorite bugs.
* **Quick Search**: Find a right bug as you type.
* **Offline support**: Browse bugs even when your device is not connected to the Internet. We'll provide a richer offline experience in the future.
* **Settings**: Choose your preferred theme, time zone, font, sort order of comments, and more.

A bunch of exciting features are planned, including:

* Notification Center
* Smart and powerful search
* Bug editor & reporter
* Component watching & saved search
* Markdown support
* Online storage service integration
* Personal and Project Dashboard
* Sync
* Better accessibility, performance and mobile support

See [our issue tracker](https://github.com/bzdeck/bzdeck/labels/enhancement) for our future plans.

# Background

This project was originally started in 2006 but later has been interrupted for years. The recent technology breakthrough enables to build modern Web applications much easier, that made us decide to resume the development. Actually we've rebuilt the app from scratch. Our code uses no JavaScript library because we'd like to take full advantage of those technologies especially [ECMAScript 6](https://developer.mozilla.org/en-US/docs/Web/JavaScript/ECMAScript_6_support_in_Mozilla). It's worth mentioning that we also have been inspired by the [Make Bugzilla Pretty Contest](https://wiki.mozilla.org/Bugzilla:Pretty) in 2011.

# Getting Started

As BzDeck leverages the latest technologies as described above, it requires [Firefox Developer Edition](https://www.mozilla.org/firefox/developer/) or [Firefox Nightly](http://nightly.mozilla.org/) to run. BzDeck is currently optimized for [Mozilla's Bugzilla](https://bugzilla.mozilla.org/) and its latest [REST API](https://wiki.mozilla.org/Bugzilla:REST_API). Other browsers and Bugzilla instances will be supported in the future.

Visit [bzdeck.com](https://www.bzdeck.com/) to sign in today. We welcome your feedback!

# See Also

* [FAQ](https://github.com/bzdeck/bzdeck/wiki/FAQ)
* [Screenshots](https://www.facebook.com/BzDeck/photos_stream)
* [Issue and wish list](https://github.com/bzdeck/bzdeck/issues)
* [Tech Notes](https://github.com/bzdeck/bzdeck/wiki/Tech-Notes)
* [FlareTail.js](https://github.com/bzdeck/flaretail.js)

# Keep in Touch

* [Twitter](https://twitter.com/BzDeck)
* [Facebook](https://www.facebook.com/BzDeck)
* [Google+](https://www.google.com/+BzDeck)