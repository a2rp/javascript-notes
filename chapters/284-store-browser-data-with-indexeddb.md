| [Previous: Use Testing and Code Quality Tools](283-use-testing-and-code-quality-tools.md) | [Next: Communicate with WebSockets and Server-Sent Events](285-communicate-with-websockets-and-server-sent-events.md) |
| --- | ---: |

# 284 - Store Browser Data with IndexedDB

**Course section:** Modern JavaScript and runtime tools  
**Prerequisites:** Objects, promises, events, and browser storage.  
**Core idea:** IndexedDB stores structured data in a browser database and reads or writes it asynchronously through transactions.

## Open a database and create a store

~~~js
const openRequest = indexedDB.open("StudyNotes", 1);

openRequest.onupgradeneeded = (event) => {
    const database = event.target.result;
    if (!database.objectStoreNames.contains("notes")) {
        database.createObjectStore("notes", {
            keyPath: "id",
            autoIncrement: true,
        });
    }
};

openRequest.onsuccess = () => {
    const database = openRequest.result;
    console.log("Database opened", database.name);
};

openRequest.onerror = () => {
    console.error("Could not open the database", openRequest.error);
};
~~~

The version controls schema upgrades. `onupgradeneeded` runs when a database is first created or opened with a higher version. Keep schema changes in this upgrade event.

An object store holds records. A key path tells IndexedDB which property supplies each record's key. An auto-incrementing key is useful when each record needs a generated numeric ID.

## Add data in a transaction

~~~js
function saveNote(database, title) {
    const transaction = database.transaction("notes", "readwrite");
    const store = transaction.objectStore("notes");
    store.add({ title, createdAt: new Date().toISOString() });

    transaction.oncomplete = () => console.log("Note saved");
    transaction.onerror = () => console.error("Save failed", transaction.error);
}
~~~

Reads and writes happen in transactions. Use `readwrite` for changes and `readonly` for reading. A transaction can contain several related store requests and commits when its work completes.

Transactions are short-lived. Queue database requests immediately or from their request event handlers. Do not wait for unrelated network work inside a transaction, because it may become inactive between event-loop tasks.

## Read records

~~~js
function readNotes(database) {
    const transaction = database.transaction("notes", "readonly");
    const request = transaction.objectStore("notes").getAll();

    request.onsuccess = () => {
        console.log(request.result);
    };
    request.onerror = () => console.error("Could not read notes");
}
~~~

IndexedDB is a low-level API. Libraries can provide a Promise-based interface, but understanding object stores, indexes, upgrades, and transactions helps when debugging it.

## Find records through an index

Create an index during a schema upgrade. This version change adds a `by-title` index to the `notes` store:

~~~js
const openRequest = indexedDB.open("StudyNotes", 2);

openRequest.onupgradeneeded = (event) => {
    const database = event.target.result;
    const store = openRequest.transaction.objectStore("notes");

    if (!store.indexNames.contains("by-title")) {
        store.createIndex("by-title", "title", { unique: false });
    }
};
~~~

Use the index to find all notes with a particular title:

~~~js
function findNotesByTitle(database, title) {
    const transaction = database.transaction("notes", "readonly");
    const index = transaction.objectStore("notes").index("by-title");
    const request = index.getAll(title);

    request.onsuccess = () => console.log(request.result);
    request.onerror = () => console.error("Could not search notes", request.error);
}
~~~

An index can make lookups by a chosen field convenient. Use a unique index only when duplicate values must be rejected.

## Plan schema upgrades

When records need a new index, increase the database version and create the index inside `onupgradeneeded`. Other open tabs may block an upgrade, so close connections when a `versionchange` event occurs.

~~~js
database.onversionchange = () => {
    database.close();
    console.log("Database connection closed for an upgrade");
};
~~~

Handle transaction errors as well as request errors when the whole group of operations matters:

~~~js
transaction.onabort = () => {
    console.error("Transaction was cancelled", transaction.error);
};
~~~

## Solved review

1. **Where do you create an object store?** In the database open request's `upgradeneeded` event.
2. **Where do IndexedDB reads and writes happen?** Inside a transaction.
3. **Why use `readonly`?** It declares that the transaction only reads data.

## Solved exercise

Read one record by its key and handle a missing result:

~~~js
const transaction = database.transaction("notes", "readonly");
const request = transaction.objectStore("notes").get(1);
request.onsuccess = () => console.log(request.result ?? "Note not found");
~~~

The request returns the record with key `1`, or `undefined` when no such record exists.

## Solved coding challenge

Add a note and report the transaction result, including a failed transaction:

~~~js
function addNote(database, title) {
    const transaction = database.transaction("notes", "readwrite");
    transaction.objectStore("notes").add({
        title,
        createdAt: new Date().toISOString(),
    });
    transaction.oncomplete = () => console.log("Note saved");
    transaction.onabort = () => console.error("Save failed", transaction.error);
}
~~~

The transaction's `complete` event confirms that the write group committed. Its `abort` event reports that the group did not commit.

| [Previous: Use Testing and Code Quality Tools](283-use-testing-and-code-quality-tools.md) | [Next: Communicate with WebSockets and Server-Sent Events](285-communicate-with-websockets-and-server-sent-events.md) |
| --- | ---: |
## References

- [IndexedDB API](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)
