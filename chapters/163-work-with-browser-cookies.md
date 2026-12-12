# Chapter 163 - Work with Browser Cookies

| Previous | Next |
| --- | --- |
| [Use Browser Dialogs Carefully](162-use-browser-dialogs-carefully.md) | [Request Data with Fetch](164-request-data-with-fetch.md) |

Cookies are small name-value records associated with a site. Browsers can send matching cookies with HTTP requests, which makes them useful for server-managed sessions and preferences. JavaScript reads and writes accessible cookies through `document.cookie`.

## Set a cookie

~~~js
const expires = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000).toUTCString();
document.cookie = `theme=dark; expires=${expires}; path=/; SameSite=Lax; Secure`;
~~~

`Secure` requires HTTPS. `SameSite=Lax` helps limit cross-site sending. Cookie attributes include `expires` or `max-age`, `path`, and `domain`. A script cannot set the `HttpOnly` attribute. Use server responses to create sensitive cookies with `HttpOnly`, `Secure`, and suitable `SameSite` settings.

## Read and remove

`document.cookie` returns a semicolon-separated string of cookies visible to the current page. Setting a cookie with the same name, path, and domain replaces it. Expire it using the same path and domain scope.

~~~js
function readCookie(name) {
    const prefix = `${encodeURIComponent(name)}=`;
    const item = document.cookie.split("; ").find((cookie) => cookie.startsWith(prefix));
    return item ? decodeURIComponent(item.slice(prefix.length)) : null;
}

function removeCookie(name) {
    document.cookie = `${encodeURIComponent(name)}=; max-age=0; path=/; SameSite=Lax; Secure`;
}
~~~

Cookies are not a secure place for secrets when JavaScript can access them. Do not store passwords or sensitive tokens in a script-readable cookie.

## Exercises with answers

1. **How does JavaScript access cookies?** Through `document.cookie`.
2. **Can JavaScript add `HttpOnly` to a cookie?** No. A server must set that attribute in a response header.
3. **How do you delete a cookie?** Set it expired or give it `max-age=0` with the same path and domain scope.

### Coding challenge with solution

Save a non-sensitive display preference and read it back.

~~~js
function saveDisplayMode(mode) {
    const allowed = ["light", "dark"];
    if (!allowed.includes(mode)) throw new Error("Unknown display mode");
    document.cookie = `displayMode=${encodeURIComponent(mode)}; max-age=2592000; path=/; SameSite=Lax; Secure`;
}

function getDisplayMode() {
    const entry = document.cookie.split("; ").find((cookie) => cookie.startsWith("displayMode="));
    return entry ? decodeURIComponent(entry.slice("displayMode=".length)) : "light";
}

saveDisplayMode("dark");
console.log(getDisplayMode());
~~~

| Previous | Next |
| --- | --- |
| [Use Browser Dialogs Carefully](162-use-browser-dialogs-carefully.md) | [Request Data with Fetch](164-request-data-with-fetch.md) |
## References

- [Document.cookie](https://developer.mozilla.org/en-US/docs/Web/API/Document/cookie)
