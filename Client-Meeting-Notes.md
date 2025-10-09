# **Meeting Report – September 4, 2025**

### **Project Overview**

* Joint project with **Prof. Dickenson** (currently on sabbatical).

* Next meeting with another professor will include a **model demonstration**.

* Application is being developed using **Vue 3.0** (previously Vue 2.0). The switch caused testing to fall behind.

* Vue was chosen over React due to **ease of learning, cleaner code**, and clear **separation of template, logic, etc.**

* Project goal is to **focus on backend** development, with testing and user preference management as key priorities.

### **Development Status**

* **Testing**:

  * Current test cases are significantly behind due to focus on adding new features.

  * Tests need to be written for both **old and new features**.

  * Firebase should be **mocked for testing**, rather than using the live environment.

  * **First assignment:** write one test for the **user preferences section** (can mimic pre-existing tests).

* **Using the current App online**:

  * Public version is available at [**easelgeo.app**](https://easelgeo.app?utm_source=chatgpt.com) (based on deployment branch).

### **Application Structure**

* **Views**: Easel, Settings, AccountLogin, etc. (defined in `src/router/index.ts`).

* **Settings.vue** contains translation mappings (`value:translation`).

* UI templates currently contain 3 tabs in User Settings.

* UI and backend store files are separated:

  * `accountStore` is under `accounts.ts`.

  * Use **`ref`** for reactive UI updates.

* Content from the previous team is stored in **Firebase**.

### **Current Features & Priorities**

* **User Profile & Preferences**:

  * Project focus will be on **user profile management** and **app preferences**.

  * Preferences currently do not persist; connecting to **Firebase** is a priority.

* **Roles & Teacher Features**:

  * Feature under development: allow teachers to **broadcast work to students**.

  * This is a **future feature**, not a current priority.

### **Project Context**

* App is **public and globally accessible**, not limited to GVSU.

* Originally started as a **Java Applet** in 2005\.

* Converted into a **senior project during COVID**.

* Current scope:

  * Strengthen **testing framework**.

  * Ensure **user preferences are saved properly**.

---

### **Meetings & Communication**

* **Weekly meetings**:

  * Thursdays at **11:00** (no class days).

  * Thursdays at **11:20** (class days).

* **Slack channel** will be the primary communication method.

* Meeting recordings will be shared.

* Professor will add team members to **Firebase** and **Slack**.

---

 **Next Steps**

1. Write at least one test for the **user preferences section**.

2. Catch up on missing tests for both legacy and new features.

3. Begin connecting **app preferences to Firebase**.

4. Continue backend-focused development.

# 

# **Meeting Report – September 11, 2025**

## **Questions From Us:**

1. Structure to pull requests  
   1. Go with a feature/, fix/, and test/  
   2. Use main as our development branch, and when we are ready to merge that into live, put it into Deployment  
      1. So we should do branches and merge into main  
      2. After that, we merge Main into Deployment  
         1. This should be done at Dr. D’s discretion, and we may not necessarily do this at the end of the semester  
2. Priorities for Testing  
   1. User preferences Testing is the main priority  
   2. We want to test the tools  
      1. We only have some tools with tests, so we’d like to make more of those  
      2. These are the trickiest, however, as:  
         1. We try to emulate user-clicks, which is pretty hard because we have to figure out how we actually do that  
         2. This would be similar to something like   
         3. /test/eventhandlers/…  
         4. One file per tool is the idea  
         5. [antipodal.spec.ts](http://antipodal.spec.ts) is an example of a test for the antipodal tool  
      3. User preference will have some tests in the view, and some tests in the components  
3. Refactoring Of Code For Tests  
   1. Professor Engelsma brought up in our last meeting that we may need to refactor the code to allow for effective testing  
   2. However, Dr. D has already accounted for this, as we are able to track the state of the view  
      1. This lets us test for stuff like “When we create a line, make sure there is a line in the store after”  
4. Testing Practices  
   1. Make sure we make both positive and negative tests  
      1. Such as making sure that creating two intersection lines actually intersect, as well as another test for creating two lines that don’t intersect  
5. User Preferences  
   1. Message Settings  
      1. “Add settings to control the display of messages in the message center” appears in our project description  
      2. What specifically should we let them change?  
         1. We should let them choose the type of message, from:  
            1. Warning, info, error, etc.  
            2. There is an enum for those in src/components/MessageHub as:  
               type AlertType \= "success" | "info" | "error" | "warning";  
   2. Manage Decimal Display Information  
      1. Just let the user choose how many decimals of precision they’d like (should be pretty simple)  
      2. Note that we’ll also have to change the tools “Management Group,” to allow for variable precision

# **Meeting Report – September 18, 2025** #

## **Agenda:**

1. Record meeting, assign notetaker  
2. Talk About Sprint 1 Plan  
3. Questions from Team:  
- What is normal vs glowing display? (plottables)  
4. Questions from Client  
5. Final Comments, Schedule Next Meeting

## **Sprint 1 Plan:** 

- The team has started writing tests, sprint 1 may be slower because the workflow is just starting.  
- Each team member writes their own tests for specific classes.  
- Demonstrated the test writing to Dr. Dulimarta to ensure correctness with mock writing and general test file format.  
- Encountered an issue with access protection on certain variables, annotating “label.” to the beginning stops compiler error but we need to see if it works in actual testing.  
- Plottables that will be affected by user preferences will be AngleMarker and possibly Label.  
- TODO: Bump up AngleMarker tests in priority in Jira.  
- Point.ts tests may also be a simpler place to start.  
- If we add tests for stores, we only add tests for side effects (ex: whatever a tool does is updated in a store).  
- Testing commands will be testing if items are added into a store.  
- Tests are unneeded for extensions. Low priority for models (tested with stores).  
- toSVG and glowing/normal display functions are low priority in testing.  
- Alter vitest.config.mts to include our test folders.

## **Questions from Team:** 

- Is updating the codebase okay?: Efficiencies are okay, fixing code is a good idea as long as it works.  
- What is normal vs glowing display?: When the mouse hovers over a plottable and it gets highlighted.

## **From the Client:** 

- Vitest has a feature that allows the creation of mock functions (not just classes) called a Spy. Allows us to mock a function just to see if it gets passed the correct parameters.

**Meeting Report- September 25, 2025**

**Pre-existing tests:**

- Construction.loader and construction.list are going to be most similar in terms of test structure to the tests we are writing for plottables  
    
- git blame ‘filename’ allows for line by line viewing of a file’s history

**Wrappers:**

- When should wrappers be used?  
  Vue wrapper is used whenever testing a vue component  
    
- They are not needed for plottables tests, since they interact directly with the browser canvas.

- Vue updates asynchronously, use nextTick() to wait for a refresh before making assertions in UI tests

**Mocks:**

- Mocks are used to create controlled environments, replacing real functionality to avoid calling external resources  
  	Examples

		\> Mock firebase authentication to avoid real network calls  
		\> Use mock timers to avoid waiting in real time

- For testing plottables, do not check the visual output, instead check that the appropriate method was called with the correct parameters

**Pinia and Stores:**

- Pinia is the global state manager, for tests, use a test Pinia store so components can still connect

- Stores must be created before mounting a component that depends on them

**Testing Plottables**

- To test the plottables may need to use the models class

- Testing should focus on whether properties are updated correctly, not direct UI rendering

# **Meeting Report – September 25, 2025** #

## **Pre-Existing Tests:**

- Construction.loader and construction.list are going to be most similar in terms of test structure to the tests we are writing for plottables

- git blame ‘filename’ allows for line by line viewing of a file’s history

## **Wrappers:**

- When should wrappers be used? Vue wrapper is used whenever testing a vue component

- They are not needed for plottables tests, since they interact directly with the browser canvas.

- Vue updates asynchronously, use nextTick() to wait for a refresh before making assertions in UI tests

## **Mocks:**

- Mocks are used to create controlled environments, replacing real functionality to avoid calling external resources
Examples:
	> Mock firebase authentication to avoid real network calls
	> Use mock timers to avoid waiting in real time

- For testing plottables, do not check the visual output, instead check that the appropriate method was called with the correct parameters

## **Pinia and Stores:**

- Pinia is the global state manager, for tests, use a test Pinia store so components can still connect

- Stores must be created before mounting a component that depends on them

## **Testing Plottables:**

- To test the plottables may need to use the models class

- Testing should focus on whether properties are updated correctly, not direct UI rendering

# **Meeting Report – October 2, 2025** #

## **Updates:**

- We have gone from sprint one to sprint two

- We aren't fully done with our tests for sprint one, but we will be working on those this week and moving onto the proper things for this sprint

- Testing Framework
	- We are mostly new to this, which is giving some issues

## **Discussion:**

- Discussed benefits of testing and the history of testing at GV

## **Forecast:**

- Finish up what we didn’t in the first sprint, then move onto the new UI elements

## **Issues:**

- Dashes.clear() not defined
	- Turns out this is an issue with two.js, and there is a hack to fix it:
	- In the /patches directory, you can find the patch
	- The issue is that we overrode the original [key: number]: number; offset: number for dashes, but we overrode it to be an array of numbers
	- Reinvestigate this issue with this in mind

## **General Workflow:**

- We don’t need to test every class, just choose a few from each folder/category

- Once we get a few of each of those finished, we can move on to something else

- This lets us give a model for future testing development to do work

# **Meeting Report – October 9, 2025** #

## **General Updates:**

- Sawyer is working on fill preferences, Jacob is working on boundary preferences, Anderson is trying to catch us up on tests.

- We should continue implementing the user preferences in the way that Sawyer did for fill style (user app preferences page + editing option in the rightside toolbar on the main page).

- For Firebase implementation, we should store an object with the user preferences we add this semester. The object should be used for visual styles.

- Should we have a specific store for the user preferences we add? Or should they be added to the user store? -> Preferences object can be stored in the user store (so we don’t have to create a new one and pull from Firebase multiple times on server connect).

- We went over the user preference list we had planned for the rest of the semester again.

## **Bugs and Issues:**

- Sawyer found lots of console errors when loading the project on dev (CORS errors, etc.), they occur sometimes but not always (cause not determined yet)

- The tools don’t always show up when screen space is too narrow, this may be hard coded.

- We should file an issue about the zoom toolbar issue on the main (dulimarta) fork (Anderson will take care of this).

- If the page gets reloaded, you get logged out. (We now believe this is intended behavior)

- We had some issues with the app preferences page (the user settings page), this still has to be worked on.

- Having issues with shading and solid fill looking the exact same (shading just makes it slightly lighter). The shading should be giving a gradient.

## **Message Filter (to be implemented later):**

- Currently on live, the message center messages have an “empty” spot on the left where there is an unusable icon that should be interactable. This may need to be fixed at some point this semester.

- When we implement the message center filter, we should put the main page selection somewhere in the message center UI (not the tab where the other preferences are being put right now). Possibly some kind of carrot/nested dialog in the header/footer to pop out the filter settings. 

- Instead of buttons, an icon representing message types? More readable?

- Vue’s “Button Group” would be a good implementation.

- Message filter: there is a message hub component, messages can be pushed to its stack, when we enable the filter we should keep everything in the stack structure and just have the filter not display everything.