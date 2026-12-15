# UOL Deadline Planner — Lab Task 04 (Firebase CRUD)

Mobile Application Development (CS02310), Section T.
Submitted by Shaloom Raouf, SAP ID 70144112, BS Software Engineering, 7th Semester.

Each student signs in with their own account and keeps a private list of
deadline tasks in the Firebase Realtime Database under `users/<uid>/tasks`.
The app performs all four CRUD operations on that student's own data only.

## Firebase setup (do this once, with your own Firebase project)

1. In the [Firebase Console](https://console.firebase.google.com), create a
   project and add an Android app with package name
   `pk.edu.uol.deadlineplanner`.
2. Download `google-services.json` and place it in the `app/` folder.
   It is listed in `.gitignore` and must not be committed to GitHub.
3. **Authentication** → Sign-in method → enable **Email/Password**.
4. **Realtime Database** → create the database, then replace the test-mode
   rules with the per-user rules in `database.rules.json` and Publish.
5. Run the app. Create an account, then add tasks.

The `google-services` Gradle plugin is applied only when
`app/google-services.json` exists, so the project compiles before Firebase
is connected; the app itself needs the file to sign in.

## Database rules

```json
{
  "rules": {
    "users": {
      "$uid": {
        ".read": "auth != null && auth.uid === $uid",
        ".write": "auth != null && auth.uid === $uid"
      }
    }
  }
}
```

Each signed-in student may read and write only their own node.

## How the CRUD operations are done

| Operation | Where | Code |
|---|---|---|
| Create | `AddEditActivity.createTask()` | `push().getKey()` makes the id, `child(id).setValue(task)` writes it |
| Read | `MainActivity.readTasks()` | `orderByChild("dueDate")` + `addValueEventListener()`, children read with `getValue(StudyTask.class)` |
| Update | `AddEditActivity.updateTask()` | id arrives as the `TASK_ID` Intent extra, `child(id).updateChildren(map)` changes only the edited fields |
| Delete | `MainActivity.deleteTask()` | confirmation dialog, `child(id).removeValue()`, Snackbar UNDO writes the same object back with `setValue()` |

Login/register use `signInWithEmailAndPassword()` /
`createUserWithEmailAndPassword()`; the "Remember my email" CheckBox saves
the email in SharedPreferences; a signed-in user skips the login screen.
Logout in the app bar calls `signOut()`.

## Project structure

- `LoginActivity` — launcher, login/register, validation, remembered email
- `MainActivity` — live RecyclerView list, delete + UNDO, logout
- `AddEditActivity` — Add form and Edit mode (Spinner, DatePickerDialog, RadioGroup)
- `StudyTask` — model class (id, title, course, type, dueDate, status)
- `TaskAdapter` — RecyclerView adapter, static ViewHolder, listeners in the constructor
