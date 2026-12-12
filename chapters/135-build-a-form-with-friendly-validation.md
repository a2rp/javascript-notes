# Chapter 135 - Build a Form with Friendly Validation

| Previous | Next |
| --- | --- |
| [Build an Accessible Modal Dialog](134-build-an-accessible-modal-dialog.md) | [Trace JavaScript Project History](136-trace-javascript-project-history.md) |

Build a profile form that checks required fields, email format, and minimum age. HTML validation provides useful constraints, while JavaScript decides what to do with valid input.

## Complete working example

Save this as `index.html` and open it in a browser.

~~~html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Profile Form</title>
    <style>
        body { font: 1rem system-ui, sans-serif; margin: 2rem auto; max-width: 36rem; padding: 1rem; }
        label { display: block; margin-block: 1rem 0.25rem; }
        input, button { font: inherit; padding: 0.55rem; }
        input { box-sizing: border-box; width: 100%; }
    </style>
</head>
<body>
    <main>
        <h1>Create a Profile</h1>
        <form id="profile-form" novalidate>
            <label for="full-name">Full name</label>
            <input id="full-name" name="fullName" autocomplete="name" required minlength="2">

            <label for="email">Email address</label>
            <input id="email" name="email" type="email" autocomplete="email" required>

            <label for="age">Age</label>
            <input id="age" name="age" type="number" min="13" max="120" step="1" required>

            <button type="submit">Save profile</button>
        </form>
        <p id="form-status" role="status" aria-live="polite"></p>
    </main>
    <script>
        const profileForm = document.querySelector("#profile-form");
        const formStatus = document.querySelector("#form-status");

        profileForm.addEventListener("submit", (event) => {
            event.preventDefault();

            if (!profileForm.checkValidity()) {
                profileForm.reportValidity();
                formStatus.textContent = "Check the highlighted fields and try again.";
                return;
            }

            const formData = new FormData(profileForm);
            const profile = {
                fullName: String(formData.get("fullName")).trim(),
                email: String(formData.get("email")).trim(),
                age: Number(formData.get("age")),
            };

            formStatus.textContent = `Profile ready for ${profile.fullName}.`;
            console.log(profile);
        });
    </script>
</body>
</html>
~~~

The `required`, `type`, `min`, `max`, and `step` attributes describe constraints. Because the form has `novalidate`, JavaScript controls when browser validation runs. `checkValidity()` checks all controls, and `reportValidity()` asks the browser to show its validation messages.

This example validates in the browser only. A real application must validate again on its server because client-side checks can be bypassed.

## Exercises with answers

1. **What does `type="email"` check?**

   It checks that the input has a browser-recognized email address format. It does not prove the address exists.

2. **Why validate data on a server as well?**

   Users can bypass or alter all client-side code, so the server must enforce important rules.

3. **What does `FormData` help collect?**

   It reads the named form control values as a set of key-value entries.

### Coding challenge with solution

Add a checkbox requiring consent before the profile can be saved.

~~~html
<label>
    <input name="consent" type="checkbox" required>
    I agree to the profile terms.
</label>
~~~

Because the checkbox is `required`, `checkValidity()` prevents submission until it is selected. To use the value after validation, read `formData.get("consent")` and confirm it is present.

| Previous | Next |
| --- | --- |
| [Build an Accessible Modal Dialog](134-build-an-accessible-modal-dialog.md) | [Trace JavaScript Project History](136-trace-javascript-project-history.md) |
## References

- [Constraint validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Constraint_validation)
