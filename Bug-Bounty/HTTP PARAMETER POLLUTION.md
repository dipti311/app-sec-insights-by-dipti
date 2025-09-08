--Just Try to Inject additional paramters in the request---

HTTP parameter pollution (HPP) is the process of manipulating how a website treats the parameters it receives during HTTP requests. The vulnerability occurs when an attacker injects extra parameters into a request and the target website trusts them, leading to unexpected behavior.

In server-side HPP, you send the servers unexpected information in an attempt to make the server-side code return unexpected results.

identifiers:

https://www.bank.com/transfer?from=12345&to=67890&amount=5000
It’s possible the bank could assume that it will receive only one from parameter. But what happens if you submit two, as in the following
URL:
https://www.bank.com/transfer?from=12345&to=67890&amount=5000&from=ABCDEF

Client-side HPP vulnerabilities allow attackers to inject extra
parameters into a URL to create effects on a user’s end (client side is a common way of referring to actions that happen on your computer,often via the browser, and not on the site’s servers).

identifiers:
http://host/page.php?par=123%26action=edit


Reports:
https://hackerone.com/reports/105953
https://blog.mert.ninja/twitter-hpp-vulnerability/

Labs:
https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-query-string

Expert Lab:
https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-rest-url
