[All API bugs](https://bugzilla.mozilla.org/buglist.cgi?product=Bugzilla&component=WebService&resolution=---)

* Put everything on /bug/ including the comments, history and attachments, like the legacy BzAPI ([Bug 994896](https://bugzilla.mozilla.org/show_bug.cgi?id=994896))
* Provide comprehensive Bugzilla configurations, like the legacy BzAPI ([Bug 504937](https://bugzilla.mozilla.org/show_bug.cgi?id=504937))
* Provide duplicates list on /bug/ ([Bug 880163](https://bugzilla.mozilla.org/show_bug.cgi?id=880163))
* Support Markdown syntax ([Bug 1080840](https://bugzilla.mozilla.org/show_bug.cgi?id=1080840))

Bug fixes:
* Cannot retrieve multiple bugs/users when one or more entries are private or not found ([Bug 1169040](https://bugzilla.mozilla.org/show_bug.cgi?id=1169040)) - [workaround](https://github.com/bzdeck/bzdeck/issues/361)
* The bug_user_last_visit method returns an empty array for old bugs ([Bug 1169181](https://bugzilla.mozilla.org/show_bug.cgi?id=1169181))
* Loading /rest/bug/field takes too long ([Bug 1251047](https://bugzilla.mozilla.org/show_bug.cgi?id=1251047))
* Loading /rest/product takes too long ([Bug 1251064](https://bugzilla.mozilla.org/show_bug.cgi?id=1251064))
* Bugzfeed update command returns a wrong date format ([Bug 1032307](https://bugzilla.mozilla.org/show_bug.cgi?id=1032307))

For personal preference sync:

* Saved searches ([Bug 903436](https://bugzilla.mozilla.org/show_bug.cgi?id=903436))
* Component watching (extension)
* [Tags on bugs](https://www.bugzilla.org/docs/4.2/en/html/query.html#individual-buglists)
