| [Previous: Store Browser Data with IndexedDB](284-store-browser-data-with-indexeddb.md) | [Next: Observe Changes in the DOM](286-observe-changes-in-the-dom.md) |
| --- | ---: |

# 285 - Communicate with WebSockets and Server-Sent Events

**Course section:** Browser communication and platform APIs  
**Prerequisites:** Events, promises, HTTP requests, and JSON.  
**Core idea:** WebSockets allow ongoing two-way messages, while Server-Sent Events stream updates from a server to a browser.

## Choose a communication pattern

Use a regular `fetch()` request for a one-time request and response. Choose WebSockets when both sides need to send messages over one ongoing connection, such as a chat or live game. Choose Server-Sent Events (SSE) when the browser mainly listens for ongoing server updates, such as notifications or a progress feed.

## Connect with a WebSocket

The browser's `WebSocket` object emits events as the connection changes. Use `wss://` for encrypted connections on a live site.

~~~js
const socket = new WebSocket("wss://example.com/live");

socket.addEventListener("open", () => {
    console.log("Connected");
});

socket.addEventListener("message", (event) => {
    console.log("Server message:", event.data);
});

socket.addEventListener("error", () => {
    console.error("WebSocket connection error");
});

socket.addEventListener("close", (event) => {
    console.log("Connection closed", event.code, event.reason);
});
~~~

The browser does not provide the server. A WebSocket server must accept the connection and agree on the message format.

## Send messages safely

Call `send()` after the `open` event. JSON is a common format for structured messages.

~~~js
function sendChatMessage(socket, text) {
    if (socket.readyState !== WebSocket.OPEN) {
        console.log("Wait for the connection before sending");
        return;
    }

    socket.send(JSON.stringify({ type: "chat", text }));
}
~~~

The `readyState` values include `CONNECTING`, `OPEN`, `CLOSING`, and `CLOSED`. `send()` queues data for transmission. Production applications should also consider the queued amount in `bufferedAmount`, validate message size, and handle server-side errors.

## Close a WebSocket connection

Close a connection when its page or feature no longer needs it:

~~~js
function stopLiveUpdates(socket) {
    if (socket.readyState === WebSocket.OPEN) {
        socket.close(1000, "View closed");
    }
}
~~~

WebSocket reconnect logic is application-specific. If reconnecting, use a limited retry count and increasing delays, and avoid sending duplicate actions after a reconnect. The server must authenticate and authorize clients, validate every message, and enforce suitable size and rate limits.

## Listen with Server-Sent Events

`EventSource` opens a persistent HTTP connection for server-to-browser messages. The endpoint must stream the `text/event-stream` format. A basic message is separated from the next one by a blank line:

~~~text
data: The first update

data: The second update

~~~

The client can listen for the default `message` event:

~~~js
const updates = new EventSource("/api/updates");

updates.addEventListener("open", () => {
    console.log("Listening for updates");
});

updates.addEventListener("message", (event) => {
    console.log("Update:", event.data);
});

updates.addEventListener("error", () => {
    console.log("Stream interrupted or reconnecting");
});
~~~

The browser attempts to reconnect after many connection interruptions. The server can send an `id` field so a reconnecting client can identify the last event it received. The server still needs to decide whether and how to replay missed updates.

## Listen for named events and close the stream

An SSE server can name an event. The client listens for that name with `addEventListener()`:

~~~text
event: progress
data: {"completed": 3, "total": 8}

~~~

~~~js
const stream = new EventSource("/api/progress");

stream.addEventListener("progress", (event) => {
    const progress = JSON.parse(event.data);
    console.log(`${progress.completed} of ${progress.total}`);
});

function stopProgressUpdates() {
    stream.close();
}
~~~

Native `EventSource` is designed for receiving events and does not provide a `send()` method. Send user actions with a separate `fetch()` request. Close the stream when it is no longer needed to release the connection.

## Compare the APIs

| Need | Suitable choice |
| --- | --- |
| One request and one response | `fetch()` |
| Messages in both directions over time | WebSocket |
| Ongoing updates from server to browser | Server-Sent Events |

## Solved review

1. **Which API supports messages in both directions?** WebSocket.
2. **Which API is intended for a server-to-browser event stream?** Server-Sent Events through `EventSource`.
3. **When can a WebSocket send a message?** After its `open` event, while its `readyState` is `WebSocket.OPEN`.
4. **How does the browser stop an EventSource connection?** Call its `close()` method.

## Solved exercise

Check a WebSocket before sending a JSON message:

~~~js
function sendStatus(socket, status) {
    if (socket.readyState !== WebSocket.OPEN) {
        return false;
    }

    socket.send(JSON.stringify({ type: "status", status }));
    return true;
}
~~~

The function returns `false` when the connection is not open and returns `true` after queuing a message.

## Solved coding challenge

Listen for named `notice` events and stop listening when requested:

~~~js
function watchNotices(url) {
    const source = new EventSource(url);

    source.addEventListener("notice", (event) => {
        const notice = JSON.parse(event.data);
        console.log(notice.message);
    });

    source.addEventListener("error", () => {
        console.log("The browser may retry the event stream");
    });

    return () => source.close();
}

const stopWatching = watchNotices("/api/notices");
// Call stopWatching() when the page no longer needs notices.
~~~

The returned function closes the persistent connection so the caller can clean up when the feature ends.

| [Previous: Store Browser Data with IndexedDB](284-store-browser-data-with-indexeddb.md) | [Next: Observe Changes in the DOM](286-observe-changes-in-the-dom.md) |
| --- | ---: |
## References

- [WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
