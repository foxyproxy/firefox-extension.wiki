Since FoxyProxy 7.5, you can now import proxy lists by copying/pasting them into this screen:

![import-bulk](https://user-images.githubusercontent.com/5875610/87834644-2e682880-c848-11ea-9c53-6ee0d7da6c78.jpg)

# Simple Format
With this format, you can quickly specify a list of proxy servers by IP address/DNS name, port, and optional username/password. The format is:

`ip:port:username:password`

For example:<br>
`192.1681.1.1:3128`<br>
`192.1681.1.2:666:johnConnor:hunterKiller2`<br>
`foo.foxyproxy.com:8711`<br>
`bar.foxyproxy.io:19001`

# Complete Format
With this format, you can specify all aspects of proxy settings. The only required parameters are _protocol_ and _server_.

> `protocol://username:password@server:port?color=00ff00&title=some%20title&proxyDns=false&enabed=false&countryCode=DE&country=Germany&patternIncludesAll=false&patternExcludesIntranet=false`

| name 	| description 	| required 	| example 	| default 	| notes 	|
|-	|-	|-	|-	|-	|-	|
| protocol 	| proxy server type 	| yes 	| proxy:// 	| none 	| **proxy**: http proxy server<br>**http**: http proxy server<br>**https**: ssl/tls proxy server<br>**ssl**: ssl/tls proxy server<br>**socks**: SOCKS5 proxy server<br>**socks5**: SOCKS5 proxy server<br>**socks4**: SOCKS4 proxy server 	|
| username 	| proxy server username, if any 	| no 	| johnConnor 	| none 	|  	|
| password 	| proxy server password, if any 	| no 	| hunterKiller 	| none 	|  	|
| server 	| proxy server ip address or DNS name 	| yes 	| 192.168.1.1 	| none 	|  	|
| port 	| proxy server port 	| no 	| port=666 	| http proxy server: 3128<br>socks proxy server: 1080<br>ssl/tls proxy server: 443 	|  	|
| color 	| HTML hex code to use for proxy color 	| no 	| color=663300 	| none 	| Do not include leading #<br>Example: **663300** not **#663300** 	|
| title 	| proxy title/name 	| no 	| title=My%20Work%20Proxy 	| server IP address or DNS name 	| URL escaping required 	|
| proxyDns 	| for SOCKS servers, true if DNS lookup<br>should be done through proxy server 	| no 	| proxydns=false 	| true 	| Only valid for SOCKS servers 	|
| enabled 	| true/false if the proxy server<br>should be enabled 	| no 	| enabled=false 	| true 	| Can also use *active* instead of *enabled* 	|
| cc 	| Flag to display for this proxy server 	| no 	| cc=GB 	| none 	| Format is<br>[ISO 3166-1 alpha-2](https://wikipedia.org/wiki/ISO_3166-1_alpha-2).<br>Can also use *countryCode* instead of *cc* 	|
| country 	| Country name for this proxy server 	| no 	| country=Deutschland 	| none 	| Country name to display when hovering over country flag 	|
| patternIncludesAll 	| Add the wildcard pattern _*_ to match all<br>URLs for this proxy server 	| no 	| patternIncludesAll=false 	| true 	|  	|
| patternExcludesIntranet 	| Add patterns to exclude all intranet<br>URLs and intranet IP addresses from matching<br>this proxy server 	|  	| patternExcludesIntranet=false 	| true 	|  	|