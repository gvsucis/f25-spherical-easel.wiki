# Meeting Report – September 4, 2025
## Project Overview
Joint project with Prof. Dickenson (currently on sabbatical).

Next meeting with another professor will include a model demonstration.

Application is being developed using Vue 3.0 (previously Vue 2.0). The switch caused testing to fall behind.

Vue was chosen over React due to ease of learning, cleaner code, and clear separation of template, logic, etc.

Project goal is to focus on backend development, with testing and user preference management as key priorities.

## Development Status
### Testing:

Current test cases are significantly behind due to focus on adding new features.

Tests need to be written for both old and new features.

Firebase should be mocked for testing, rather than using the live environment.

First assignment: write one test for the user preferences section (can mimic pre-existing tests).

Using the current App online:

- Public version is available at[ easelgeo.app](https://easelgeo.app/?utm_source=chatgpt.com) (based on deployment branch).



### Application Structure
- Views: Easel, Settings, AccountLogin, etc. (defined in src/router/index.ts).

- Settings.vue contains translation mappings (value:translation).

- UI templates currently contain 3 tabs in User Settings.

UI and backend store files are separated:

- accountStore is under accounts.ts.

- Use ref for reactive UI updates.

- Content from the previous team is stored in Firebase.

## Current Features & Priorities
### User Profile & Preferences:

- Project focus will be on user profile management and app preferences.

- Preferences currently do not persist; connecting to Firebase is a priority.

## Roles & Teacher Features:

### Feature under development: allow teachers to broadcast work to students.

This is a future feature, not a current priority.

## Project Context
App is public and globally accessible, not limited to GVSU.

Originally started as a Java Applet in 2005.

Converted into a senior project during COVID.

## Current scope:

Strengthen testing framework.

Ensure user preferences are saved properly.


## Meetings & Communication
Weekly meetings:

- Thursdays at 11:00 (no class days).

- Thursdays at 11:20 (class days).

Slack channel will be the primary communication method.

Meeting recordings will be shared.

Professor will add team members to Firebase and Slack.

## Next Steps

Write at least one test for the user preferences section.

Catch up on missing tests for both legacy and new features.

Begin connecting app preferences to Firebase.

Continue backend-focused development.