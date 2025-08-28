Open redirects occur when a developer mistrusts attacker-controlled
input to redirect to another site, usually via a URL parameter, HTML
<meta> refresh tags, or the DOM window location property.

identifiers:
https://www.google.com/?redirect_to=https://www.gmail.com
<meta http-equiv="refresh" content="0; url=https://www.google.com/">
window.location = https://www.google.com/
window.location.href = https://www.google.com
window.location.replace(https://www.google.com)

Hackerone Reports:
https://www.hackerone.com/reports/111968/
https://www.hackerone.com/reports/101962/
https://www.hackerone.com/reports/103772/

Lab: 
DOM-based open redirection
https://portswigger.net/web-security/dom-based/open-redirection/lab-dom-open-redirection


Vulnerable Code Snippet:
<a href='#' onclick='returnURL' = /url=https?://.+)/.exec(location); if(returnUrl)location.href = returnUrl[1];else location.href = "/"'>Back to Blog</a>

Mitigated Code Snippet:
Instead of redirecting to full URLs, use relative paths and validate them or if using external URL's then maintain a whitelist.

const allowedPaths = ['/blog', '/home', '/dashboard'];
const params = new URLSearchParams(location.search);
const target = params.get('url');

if (allowedPaths.includes(target)) {
  location.href = target;
} else {
  location.href = '/';
}





