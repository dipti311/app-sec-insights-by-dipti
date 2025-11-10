A cross-site request forgery (CSRF) attack occurs when an attacker can make a target’s browser send an HTTP request to another website. That website then performs an action as though the request were valid
and sent by the target. Such an attack typically relies on the target
being previously authenticated on the vulnerable website where the
action is submitted and occurs without the target’s knowledge. When a
CSRF attack is successful, the attacker is able to modify server-side
information and might even take over a user’s account. Here is a basic
example, which we’ll walk through shortly:
1. Bob logs into his banking website to check his balance.
2. When he’s finished, Bob checks his email account on a different
domain.
3. Bob has an email with a link to an unfamiliar website and clicks the
link to see where it leads.
4. When loaded, the unfamiliar site instructs Bob’s browser to make
an HTTP request to Bob’s banking website, requesting a money
transfer from his account to the attacker’s.
5. Bob’s banking website receives the HTTP request initiated from
the unfamiliar (and malicious) website. But because the banking
website doesn’t have any CSRF protections, it processes the
transfer.

As an example, a name/value pair in a cookie could be
sessionId=9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
and the cookie could have a domain of .site.com. Consequently, the
sessionId cookie will be sent to every .<site>.com site a user visits, such as
foo.<site>.com, bar.<site>.com, www.<site>.com, and so on.

When a
cookie contains the secure attribute, browsers will only send that cookie
when visiting HTTPS sites. For example, if you visited http://www.
<site>.com/ (an HTTP site) with a secure cookie, your browser wouldn’t
send the cookie to that site. The reason is to protect your privacy,
because HTTPS connections are encrypted and HTTP connections
are not. The httponly attribute, which will become important when you
learn about cross-site scripting in Chapter 7, tells the browser to read a
cookie only through HTTP and HTTPS requests. Therefore, browsers
won’t allow any scripting languages, such as JavaScript, to read that
cookie’s value

Prevention:
CSRF prevention relies on two key mechanisms: CSRF tokens and the SameSite cookie attribute. CSRF tokens are unique, server-generated values embedded in forms or requests, ensuring that state-changing actions (like POST) originate from the legitimate site. In contrast, SameSite=Strict is a browser-enforced cookie policy that blocks cookies from being sent with cross-origin requests—effectively preventing passive CSRF attacks via elements like <img> or <iframe>. While CSRF tokens validate intent at the server level, SameSite restricts cookie exposure at the browser level. Together, they form a layered defense: one verifies the source, the other limits the reach.

CSRF attacks using POST requests depend heavily on the request's content-type. If the request uses application/x-www-form-urlencoded, text/plain, or multipart/form-data, browsers do not send a preflight OPTIONS request, allowing attackers to silently submit forms and exploit the user's session. However, when the content-type is application/json, browsers do send a preflight OPTIONS request as part of CORS protection, which checks if the origin is trusted before allowing the actual POST. This mechanism helps block unauthorized cross-origin requests, making CSRF attacks harder unless the server misconfigures CORS or skips CSRF token validation.

identifiers:

Get Request can be triggered by <img> 
Post Request can be triggered by submitting the form through js.

Prevention against CSRF:
