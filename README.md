# TaskLink Mobile

> **Status: in development — initial repository setup.**

Mobile companion to [TaskLink Web](https://github.com/Ragnorosss/task_link), a real-time team and project management application. The mobile app is planned for iOS and Android using React Native, Expo, TypeScript and Firebase.

## Planned scope

- Firebase Authentication and account management
- Workspaces, projects and member permissions (RBAC)
- Task lists, Kanban, assignments, priorities and deadlines
- Real-time Firestore synchronization with TaskLink Web
- Responsive mobile navigation and loading, empty and error states
- Automated tests and independent CI/CD

## Architecture

The web and mobile applications are separate clients of the same Firebase project. The existing web repository remains the source of truth for Firestore data models, security rules and indexes. Mobile changes must preserve compatibility and existing authorization boundaries.

Development should use the Firebase Emulator Suite or a dedicated test environment before connecting to production. Never commit service account credentials, private keys or signing secrets.

## Getting started

The Expo application has not been initialized yet. Setup instructions, environment variable examples and test commands will be documented after the initial implementation.

## Related links

- [TaskLink Web source](https://github.com/Ragnorosss/task_link)
- [TaskLink Web demo](https://task-link-nine.vercel.app/)
