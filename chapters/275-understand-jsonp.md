| [Previous: Change the DOM with jQuery](274-change-the-dom-with-jquery.md) | [Next: Practice with JavaScript Examples](276-practice-with-javascript-examples.md) |
| --- | ---: |

# 275 - Understand JSONP

**Course section:** Web requests and legacy browser tools  
**Prerequisites:** Chapters 261 and 262, plus functions and script elements.  
**Core idea:** JSONP is a legacy cross-origin data technique that loads a script whose response calls a named global function with data.

## A JSONP response is executable JavaScript

~~~js
handleProfile({ name: "Ravi", level: 4 });
~~~

This is not plain JSON. A page defines `handleProfile`, then requests a script endpoint that wraps the data in a callback call.

## A simplified JSONP pattern

~~~js
function handleProfile(data) {
    document.querySelector("#name").textContent = data.name;
}

const script = document.createElement("script");
script.src = "https://api.example.test/profile?callback=handleProfile";
document.head.append(script);
~~~

The provider must support JSONP and generate the requested callback expression. JSONP is limited to GET-like script loading and has less control than Fetch.

## Prefer CORS and JSON APIs

For new systems, use an API that returns JSON and permits the intended origin through CORS, then request it with Fetch. Loading a remote script executes code in the page's context, so only trusted providers should be considered.

~~~js
const response = await fetch("https://api.example.test/profile");
if (!response.ok) throw new Error(`HTTP ${response.status}`);
const profile = await response.json();
~~~

## Solved review

1. **Is a JSONP response plain JSON?** No, it is executable JavaScript that calls a callback.
2. **Why is JSONP a security concern?** A remote script runs with the privileges of the page that loaded it.
3. **What is preferred for new APIs?** Fetch with JSON and a carefully configured CORS policy.

## Solved exercise

Write a callback function that reads a profile name as text:

~~~js
function showProfile(profile) {
    document.querySelector("#profile-name").textContent = profile.name;
}
~~~

The callback displays the name without interpreting it as markup.

## Solved coding challenge

Load a JSONP script with a one-time callback and clean it up:

~~~js
function requestLegacyData(url) {
    return new Promise((resolve, reject) => {
        const callbackName = `jsonp_${Date.now()}`;
        const script = document.createElement("script");
        const timeoutId = setTimeout(() => finish(new Error("JSONP timed out")), 5000);

        function finish(error, data) {
            clearTimeout(timeoutId);
            delete window[callbackName];
            script.remove();
            error ? reject(error) : resolve(data);
        }

        window[callbackName] = (data) => finish(null, data);
        script.onerror = () => finish(new Error("JSONP request failed"));
        const requestUrl = new URL(url);
        requestUrl.searchParams.set("callback", callbackName);
        script.src = requestUrl.href;
        document.head.append(script);
    });
}
~~~

This pattern handles timeout and load errors, but it still executes third-party script code. Use it only when a trusted legacy service requires JSONP.

| [Previous: Change the DOM with jQuery](274-change-the-dom-with-jquery.md) | [Next: Practice with JavaScript Examples](276-practice-with-javascript-examples.md) |
| --- | ---: |
## References

- [JSONP](https://developer.mozilla.org/en-US/docs/Glossary/JSONP)
