# Feature Requests

* Ability to add white, black, wildcard, regexp patterns in bulk by copying/pasting into a text area and/or file import. Textarea mockup is [here](https://f.xize.icu/7bc5b/qagEtEZiho470.png). [Mockup: How to add bulk pattern list to a proxy](https://f.xize.icu/7bc5b/TeCAXURiri185.png), Most recent request was in ticket 337195.

* Ability to add proxies in bulk by copying/pasting into a text area and/or file import. Should be able to select bulk patterns to apply (from above). Consider yaml and/or colon-delimited formats with NAME:PROXYTYPE:HOST:PORT:USER:PASS:[COLOR] User, password, and color are optional.

  **proxy://johnconnor:hunterkiller@78.205.12.1:21&color=#ff00bc&name=my%20special%20proxy**

  is slightly superior because it's more standard and username, password, color, port, and name are automatically all optional based on existing URL rules. It can be parsed with the existing javascript URL class. It supports future, optional parameters (e.g. if we want to add _patternset_) without breaking compatibility with an existing URL format.

* Random proxy cycling
* Round-robin proxy cycling
