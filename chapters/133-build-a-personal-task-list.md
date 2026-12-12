# Chapter 133 - Build a Personal Task List

| Previous | Next |
| --- | --- |
| [Build a Button Event Lab](132-build-a-button-event-lab.md) | [Build an Accessible Modal Dialog](134-build-an-accessible-modal-dialog.md) |

Build a task list where a person can add tasks, mark them complete, and remove them. This combines form events, arrays, rendering, and event delegation.

## Complete working example

Save this as `index.html` and open it in a browser.

~~~html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Personal Task List</title>
</head>
<body>
    <main>
        <h1>Personal Task List</h1>
        <form id="task-form">
            <label for="task-title">New task</label>
            <input id="task-title" name="title" required maxlength="100">
            <button type="submit">Add task</button>
        </form>
        <p id="task-status" aria-live="polite">No tasks yet.</p>
        <ul id="task-list"></ul>
    </main>
    <script>
        const form = document.querySelector("#task-form");
        const titleInput = document.querySelector("#task-title");
        const taskList = document.querySelector("#task-list");
        const taskStatus = document.querySelector("#task-status");
        let tasks = [];
        let nextTaskId = 1;

        function renderTasks() {
            taskList.replaceChildren();

            for (const task of tasks) {
                const item = document.createElement("li");
                const title = document.createElement("span");
                const completeButton = document.createElement("button");
                const removeButton = document.createElement("button");

                title.textContent = task.title;
                title.dataset.taskTitle = "true";
                if (task.done) title.style.textDecoration = "line-through";

                completeButton.type = "button";
                completeButton.dataset.action = "toggle";
                completeButton.textContent = task.done ? "Mark active" : "Complete";

                removeButton.type = "button";
                removeButton.dataset.action = "remove";
                removeButton.textContent = "Remove";

                item.dataset.taskId = String(task.id);
                item.append(title, " ", completeButton, " ", removeButton);
                taskList.append(item);
            }

            taskStatus.textContent = `${tasks.length} task${tasks.length === 1 ? "" : "s"}`;
        }

        form.addEventListener("submit", (event) => {
            event.preventDefault();
            const title = titleInput.value.trim();
            if (!title) return;

            tasks.push({ id: nextTaskId, title, done: false });
            nextTaskId += 1;
            form.reset();
            renderTasks();
            titleInput.focus();
        });

        taskList.addEventListener("click", (event) => {
            const button = event.target.closest("button[data-action]");
            if (!button) return;

            const item = button.closest("li[data-task-id]");
            const taskId = Number(item.dataset.taskId);
            const task = tasks.find((entry) => entry.id === taskId);
            if (!task) return;

            if (button.dataset.action === "toggle") task.done = !task.done;
            if (button.dataset.action === "remove") {
                tasks = tasks.filter((entry) => entry.id !== taskId);
            }
            renderTasks();
        });
    </script>
</body>
</html>
~~~

The `tasks` array stores application state. `renderTasks()` rebuilds the visible list from that state. User text is assigned through `textContent`, and a single listener on the list handles its buttons.

## Exercises with answers

1. **Why does the form use `preventDefault()`?**

   It prevents the browser from navigating away when the form is submitted.

2. **What is the source of truth for task completion?**

   The `done` property on the matching object in the `tasks` array.

3. **Why use `textContent` for a task title?**

   It inserts the title as plain text rather than interpreting it as HTML.

### Coding challenge with solution

Add a function that counts active tasks and reports the count after each render.

~~~js
function countActiveTasks() {
    return tasks.filter((task) => !task.done).length;
}

// Add after the task count update in renderTasks():
taskStatus.textContent += `, ${countActiveTasks()} active`;
~~~

For example, with three tasks and one completed task, the status reads `3 tasks, 2 active`.

| Previous | Next |
| --- | --- |
| [Build a Button Event Lab](132-build-a-button-event-lab.md) | [Build an Accessible Modal Dialog](134-build-an-accessible-modal-dialog.md) |
## References

- [Document.createElement()](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement)
