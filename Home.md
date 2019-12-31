# Feature Requests

* Ability to add white, black, wildcard, regexp patterns in bulk by copying/pasting into a text area and/or file import. Textarea mockup is [here](https://f.xize.icu/7bc5b/qagEtEZiho470.png). [Mockup: How to add bulk pattern list to a proxy](https://f.xize.icu/7bc5b/TeCAXURiri185.png), Most recent request was in ticket 337195.

* Ability to add proxies in bulk by copying/pasting into a text area and/or file import. Should be able to select bulk patterns to apply (from above). Format

  **proxy://johnconnor:hunterkiller@78.205.12.1:21&color=#ff00bc&name=my%20special%20proxy**

  username, password, color, port, and name are all optional based on existing URL rules (if port is excluded then the proxy default port is used). It can be parsed with the existing javascript URL class. It supports future, optional parameters (e.g. if we want to add _white-patternset_ and _black-patternset_ URL parameters to specify a group of patterns to use with this proxy server) without breaking compatibility with an existing URL format. proxy types:
  *   _proxy_ or _http_ (http proxy server, default port 3128)
  *   _ssl_ or _https_ (ssl proxy server, default port ???)
  *   _socks_ or _socks5_ (socks5 proxy server, default port 1080)
  *   _socks4 (socks4 proxy server, default port 1080)

* Random proxy cycling
* Round-robin proxy cycling
