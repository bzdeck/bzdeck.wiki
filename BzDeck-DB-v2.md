The design of the new BzDeck key-value store ([IndexedDB](https://developer.mozilla.org/en-US/docs/IndexedDB)) that supports multiple accounts and sync.

# Global DB

* DB name: `global`
* Object stores: `bugzilla`, `users`
* This will be `BzDeck.model.db.global` in JS

## bugzilla

* The config can be found at [/bzapi/configuration](https://bugzilla-dev.allizom.org/bzapi/configuration). Not yet available in the native REST API.
* API endpoints are subject to change, so those should not be saved, rather be in the code.

```js
[
  {
    'host': 'https://bugzilla.mozilla.org',
    'config': { ... },  // Needs refresh (when?)
  },
  {
    'host': 'https://bugzilla-dev.allizom.org',
    'config': { ... },  // Needs refresh (when?)
  },
]
```

## users

* The name (email address) can be used with multiple Bugzilla instances so it's not unique. A host+name combination should be unique.
* The key will be auto increment (use the `autoIncrement` flag).

```js
[
  {
    'host': 'https://bugzilla.mozilla.org',
    'name': 'kohei.yoshino@gmail.com',  // NOT unique
    'token': '123456-mtvGu2ngDs',  // Provided by user or Bugzilla
    'active': true,  // Signed-in
  },
  {
    'host': 'https://bugzilla-dev.allizom.org',
    'name': 'kohei.yoshino@gmail.com',  // NOT unique
    'token': '789012-LfzS4F2RPk',  // Provided by user or Bugzilla
  },
]
```

# Per-account DB

* DB name: host ID and user name, e.g. `https://bugzilla.mozilla.org::kohei.yoshino@gmail.com`
* Object stores: `bugs`, `bug-annotations`, `users`, `prefs`
* This will be `BzDeck.model.db.account` in JS

## bugs

* The content of bugs can be different depending on user's privilege. That's why bugs belong to each account, not to the instance.
* The data is Provided by Bugzilla.

```js
[
  {
    'id': 952880, // inline key
    'summary': 'Deploy production change notification system',
    ...
  },
]
```

## bug-annotations

* Includes BzDeck specific data.
* This object store will be subject to sync.

```js
[
  {
    'id': 952880, // Inline key
    'starred_comments': [7509603, ...],
    'collapsed_comments': [8224474, ...],
    'last_viewed_time': 1396191070393,  // Used to mark unread comments
  },
]
```

## users

* The data is provided by Bugzilla except the icon.

```js
[
  {
    'id': 232883,  // Inline key
    'name': 'kohei.yoshino@gmail.com',  // Unique but the email address can be altered
    'real_name': 'Kohei Yoshino [:kohei]',  // Needs refresh (when?)
    'image': 'data:image/png;base64,iVBORw0KGgoAAAANSU ...',  // Provided by Gravatar, cached as a base64 string (or blob) for offline use, needs refresh (when?)
  },
]
```

## user-annotations

* Includes BzDeck specific data.
* This object store will be subject to sync.

```js
[
  {
    'id': 232883,  // Inline key
    'starred': true, // For Address Book
  },
]
```

## prefs

* Users may want to have different preferences per account, depending on how they are working with that Bugzilla instance.
* This object store will be subject to sync.

```js
[
  {
    'name': 'ui.home.layout',  // Inline key
    'value': 'vertical',
  },
  {
    'name': 'ui.theme.selected',  // Inline key
    'value': 'Light',
  },
  ...
]
```
