# Mergerware Meteor Blaze Todo App

A Meteor + Blaze to-do app with:
- task categories (Work, Personal, Urgent, Other)
- drag-and-drop reordering
- hide completed tasks
- category filtering
- initial sample tasks for Mergerware-style workflows such as integration, onboarding, and urgent customer support

## Setup

1. Install Meteor properly on Windows.
   - Use the official installer from https://www.meteor.com/install
   - Or install via Chocolatey: `choco install meteor`

2. Use a supported Node version for Meteor.
   - Meteor 3.x works best with Node 18 or Node 20.
   - Node 25 is not officially supported and may cause install/runtime issues.

3. Run the app from the project root:

```sh
meteor
```

## Notes on the current state

- The app source is scaffolded in `client/`, `server/`, and `imports/api/`.
- If Meteor installation fails due to network or permission issues, try again with a stable network and elevated permissions.
- The drag-and-drop behavior swaps task positions when a task is dropped onto another task.
