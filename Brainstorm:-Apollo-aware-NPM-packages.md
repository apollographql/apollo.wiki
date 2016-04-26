What kind of useful packages could be built with Apollo?  This is a related discussion from [#28 - Guidelines for Package Authors](https://github.com/apollostack/apollo/issues/28):

* Storage for APIs like GitHub, etc
  * Not 100% sure how things like GraphQL Hub affect this, haven't used it yet.
  * Client would query whatever subset it needs at the time
  * Server would
    * Store etags etc to be used on future polling requests
    * Retrieve new data on webhooks

* Crowd sourced translation like in http://messageformat.meteorapp.com/translate.

* `apollo-react-admin-panel` that other packages can plug into.

* Dashboard widgets showing metrics / charts / etc.

* Add-ons for an app like
  * Blog
  * CMS
  * Chat (with other users and/or with reps like liveperson)
  * Comments
  * Stars / ratings
  * User status / track visitors (as express & router middleware)

* Accounts-ui, accounts-password, accounts-facebook, etc.

* Widgets like the constellation minimongo package for pop-up editing in dev.

Yeah, for a lot of these, we'd need (as a different project) some type of router agnosticism to get the same kind of seamless experience we had in Meteor, and I guess agnostic local state.  But in general, I think packages like `apollo-react-xxx` will be quite prominent!

We can also get a list of all Meteor packages using mongo for more ideas, but obviously not all are relevant:

```sh
$ echo "SELECT DISTINCT(packageName) FROM versions WHERE content LIKE '%mongo%';" \
  | sqlite3 ~/.meteor/package-metadata/v2.0.1/packages.data.db | grep -v errors
```
