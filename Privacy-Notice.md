The BzDeck team respects your privacy.

## Things you should know

### Bugzilla API

BzDeck requires your Bugzilla user name to offer you a personalized Bugzilla experience. When BzDeck retrieves bugs, Ajax requests will be directly sent from your browser to the Bugzilla API server, and downloaded data will be locally stored in your browser using [IndexedDB](https://developer.mozilla.org/docs/IndexedDB/Using_IndexedDB). 

If you'd like to make changes to bugs, like leaving a comment or attaching files, you have to give BzDeck your [Bugzilla API Key](https://bugzilla.mozilla.org/userprefs.cgi?tab=apikey) to [authenticate against the Bugzilla API](http://bugzilla.readthedocs.org/en/latest/api/core/v1/general.html#authentication).

When you sign into the app, your Bugzilla account name (email address) and API key will be sent from Bugzilla to the BzDeck server through URL parameters as a result of the [Bugzilla Authentication Delegation](http://bugzilla.readthedocs.org/en/latest/integrating/auth-delegation.html) flow, and the information along with your IP address will be logged as part of the server's standard access log. We will never use or disclose your personally identifiable information to anyone else. You can revoke your API key anytime on [Bugzilla](https://bugzilla.mozilla.org/userprefs.cgi?tab=apikey).

### Bugzilla activities

Note that most of your Bugzilla activities are publicly available on [bugzilla.mozilla.org](https://bugzilla.mozilla.org/). See also [Mozilla's Websites Privacy Notice](https://www.mozilla.org/privacy/websites/) for your privacy.

### Gravatar

BzDeck shares your email address with [Gravatar](https://en.gravatar.com/) to retrieve your avatar and profile.

### Optional features

BzDeck may implement an ability to [sync your preferences](https://github.com/bzdeck/bzdeck/issues/30) across multiple devices in the future. We'll announce a change to our privacy policy if we introduce such an opt-in feature.

### Web analytics

We are currently not using any Web analytics tool, but there's a plan to [install Piwik](https://github.com/bzdeck/bzdeck/issues/350) on our server.

### Contact

If you have any questions, feel free to drop us a line at support@bzdeck.com.
