# Chapter 174 - Request a Location with Geolocation

| Previous | Next |
| --- | --- |
| [Understand Web APIs](173-understand-web-apis.md) | [Handle Mouse, Pen, and Touch with Pointer Events](175-handle-mouse-pen-and-touch-with-pointer-events.md) |

The Geolocation API can request the device's approximate or precise position. The browser requires an appropriate secure context and user permission. The visitor can deny the request, and location data is sensitive.

## Request the current position

~~~js
const locationButton = document.querySelector("#find-location");
const locationOutput = document.querySelector("#location-output");

locationButton.addEventListener("click", () => {
    if (!("geolocation" in navigator)) {
        locationOutput.textContent = "Location is not supported here.";
        return;
    }

    navigator.geolocation.getCurrentPosition(
        (position) => {
            const { latitude, longitude, accuracy } = position.coords;
            locationOutput.textContent = `Approximate position: ${latitude}, ${longitude} (accuracy ${Math.round(accuracy)} m).`;
        },
        (error) => {
            locationOutput.textContent = `Location unavailable: ${error.message}`;
        },
        { timeout: 10000, maximumAge: 60000 },
    );
});
~~~

`getCurrentPosition()` is asynchronous. Position objects include coordinates and a timestamp. The error callback distinguishes permission denial, unavailable position, and timeout through `error.code`.

## Watch and stop updates

`watchPosition()` reports position changes and returns an identifier. Pass that identifier to `clearWatch()` when updates are no longer needed. Continuous tracking should be clearly requested, useful, and easy to stop.

~~~js
const watchId = navigator.geolocation.watchPosition(onPosition, onError);
// Later:
navigator.geolocation.clearWatch(watchId);
~~~

## Exercises with answers

1. **Should a page request location without explaining why?** No, explain the purpose and ask as part of a clear user action.
2. **What does `getCurrentPosition()` return immediately?** It does not return the position; it calls success or error asynchronously.
3. **How do you stop a position watch?** Call `navigator.geolocation.clearWatch(id)`.

### Coding challenge with solution

Add a button that requests a location and reports permission or availability failures.

~~~js
const result = document.querySelector("#result");
document.querySelector("#locate").addEventListener("click", () => {
    if (!navigator.geolocation) {
        result.textContent = "This browser does not provide location access.";
        return;
    }

    navigator.geolocation.getCurrentPosition(
        ({ coords }) => {
            result.textContent = `Latitude ${coords.latitude}, longitude ${coords.longitude}.`;
        },
        ({ message }) => {
            result.textContent = `Could not get location: ${message}`;
        },
    );
});
~~~

| Previous | Next |
| --- | --- |
| [Understand Web APIs](173-understand-web-apis.md) | [Handle Mouse, Pen, and Touch with Pointer Events](175-handle-mouse-pen-and-touch-with-pointer-events.md) |
## References

- [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)
