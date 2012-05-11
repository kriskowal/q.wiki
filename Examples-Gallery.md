[Q + Mongoose](https://gist.github.com/2660323), as an example of adapting Node code. Based on [this Stack Overflow question](http://stackoverflow.com/questions/10545087/how-to-use-module-q-to-refactoring-mongoose-code/).

[Flickr API Experiments](https://gist.github.com/2626708), as an example of adapting jQuery Ajax promises for a JSONP API. Uses deferreds, the `get` utility, `Q.all`, and chaining.

[Basic Chaining Example](https://gist.github.com/2431341), showing how promises compose. Also illustrates `Q.ncall` as an alternative to using deferreds when working with Node.

[Promises in a UI Context](https://gist.github.com/1604916), a somewhat extensive and complicated "real world" example from @domenic's work at Barnes & Noble.com. Includes some helper functions to create alert/confirm/prompt dialogs that communicate their results via promises; adapts jQuery Ajax promises; and shows how to intercept and "re-throw" rejections at system boundaries.