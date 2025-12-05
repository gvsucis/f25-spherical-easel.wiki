# Spherical Easel Final Report #
Prepared by Jacob Koronkiewicz, Sawyer Rogers, & Anderson Yeakey

## Abstract ##
The Spherical Easel is a web application built with Vue and TypeScript that allows users to model and explore spherical geometry by constructing directly on a virtual sphere. Rather than relying on static diagrams, the system provides an interactive workspace where geometric objects can be created, manipulated, and observed in real time. This allows for a more intuitive way to understand curvature and distance relationships that can be difficult to visualize using traditional methods.

The focus of this capstone project was to improve the application both as a user facing tool and as a software system. Development was centered on increasing customizability, strengthening reliability, and improving maintainability throughout an existing codebase. Persistent user preferences were added to support individual workflows, and testing practices were established to improve confidence as the application continues to develop.

This project has improved key areas of the Spherical Easel codebase while giving the team hands-on experience working with production level software. The result is a more flexible and customizable tool for end users, with a strong technical foundation for the future.

## Introduction ##
Features that will be new to users of the Spherical Easel project consist of the new suite of user preferences, allowing tweaks to the easel’s fill style, decimal precision, boundary color and width, messages filter, momentum decay, selection of tool tips, and default measurement mode. These preferences are added as a User Preferences object to the project’s preexisting Firestore, which was previously used to hold other user attributes and settings, like name and language preference. They were designed to be edited in the app’s settings page and then applied when navigating back to the main easel. 

Backend additions are added in the form of new tests, intended to be the beginning of a fully fledged test suite that will be added to the full project. The team hit several modules of the project to add introductory tests to, which will allow future teams to have a foundation to more efficiently complete the testing suite. Using the selected Vitest framework, the plottable and model modules were specifically targeted for adding tests. More thorough tests are also implemented for any new features/preferences added to the project.

## The Spherical Easel System ##
### Overall System Design ###
The Spherical Easel is implemented as a single-page web application using Vue and Typescript, with a component based architecture that separates interface logic from geometric computation. Most user facing behavior is handled through Vue components, while geometric behavior is handled by model classes that represent the state of objects on the sphere. Rendering is performed through plottable classes, which act as a connection between the models and the visual display.

Data persistence is managed using Firebase Firestore, which stores user specific settings and configurations. Authentication is integrated with Firestore to ensure that user preferences are isolated per each account.

### User Preferences System ###
The user preferences system is designed to give users control over how the application behaves and appears. While a framework existed before this project, it supported only a limited number of settings, and they had inconsistent behavior. This capstone extended that system by introducing additional preferences.

Preferences can be edited through a settings interface that allows users to customize the application. When changes are saved, updates are written to Firestore and later reloaded when the user returns to the application.

Supported preferences include:
- Visual fill mode
- Boundary color and width
- Decimal precision
- Measurement mode
- Tooltip toggles
- Notification filtering
- Momentum Decay

_Figure 1: Default App Preferences screen_

<img width="724" height="374" alt="Screenshot 2025-12-05 102149" src="https://github.com/user-attachments/assets/fe4977f3-be86-4931-9fa2-818f4eddec39" />

__Figure 2: Default easel with constructions_

<img width="737" height="401" alt="Screenshot 2025-12-05 102207" src="https://github.com/user-attachments/assets/9aa7d446-9e44-41a0-9613-551358b2a6fe" />

_Figure 3: App Preferences screen with settings changed_

<img width="734" height="424" alt="Screenshot 2025-12-05 102226" src="https://github.com/user-attachments/assets/a2a8f3ed-8d8c-409f-9b07-d30db253de19" />

_Figure 4: Easel changed to reflect new settings_

<img width="738" height="379" alt="Screenshot 2025-12-05 102243" src="https://github.com/user-attachments/assets/34e91437-acac-449d-a485-79633b6125ea" />

### Testing ###
Automated testing was introduced into the Spherical Easel project using the Vitest framework. Prior to this capstone, little formal testing structure existed for the codebase, making it difficult to verify correctness when modifying or adding features. One of the goals of this project was to establish a realistic testing foundation that future teams could expand on rather than attempting to achieve immediate full coverage.

Testing efforts were focused primarily on the model and plottable layers of the application, as these components house the system’s core logic and are most vulnerable to errors. Tests were written to verify that geometric models correctly update their internal state and that plottable objects respond appropriately to those changes. Tests ensured that visibility flags, rendering properties, and geometry calculations behaved as expected when interacting with the easel.

Due to many classes depending on external systems such as Three.js and Firestore, mocking was required to isolate testable logic. Custom mock objects were created to replace rendering components and other dependencies so that tests could execute quickly and consistently without requiring full application startup.

Care was taken to design the tests so they would be easy to extend. While overall coverage remains modest (approximately 19.7%), the testing framework now exists and can be built upon. The work completed during this project provides a good starting point for future testing and creates patterns that can be followed.

Figure 5: Test Coverage

<img width="608" height="66" alt="Screenshot 2025-12-05 102450" src="https://github.com/user-attachments/assets/54ff610d-c502-40cb-b10f-0c1189ee7a36" />

### Project Demo ###
https://drive.google.com/file/d/1zFHgUlkrX9xmqfyFnP13UNUn_c6s7wzD/view?usp=drive_link 
## Repository Organization and Management ##
The code for the project was hosted on a shared Github repository, [f25-spherical-easel](https://github.com/gvsucis/f25-spherical-easel). This fork of the main Spherical Easel repository served as the development branch for the team throughout the semester. All additions made to the codebase took the form of new branches, separated into “feature,” “fix,” and “test” branches. This allowed the team to separate different work into different branches of the repository. For each feature/preference, the team worked in “silos,” in which a developer would create a whole feature from frontend to backend. This meant that frontend and backend were both changed in each feature branch, but the branch would be contained to work for a single preference or feature, which also allowed developers to gain experience working with code throughout the entire project. 

Once work on each branch was finished, a pull request would be made into the main branch of the repository which included review requests to both other team members. Once reviews were complete, the pull request would be approved and pulled into the main branch. This system allowed as few bugs and issues to make it to the main branch as possible. Once work finished for the semester, a final pull request was made into the main Spherical Easel repository, this time pending review from the client.

## Domain Research ##
The primary domains of the Spherical Easel project are spherical geometry and mathematical visualization. Spherical geometry can be difficult to visualize because it operates on a curved surface where the shortest path between two points follows a great circle rather than a straight line. Additionally, geometric behavior changes in other ways, such as triangle angle sums exceeding 180 degrees and the absence of truly parallel lines. These differences require visual tools like Spherical Easel to accurately reflect curved-space behavior

Traditional instruction in spherical geometry typically relies on static figures and symbolic equations, which makes it difficult for students to develop a better understanding of how shapes behave on a curved surface. These methods may be mathematically correct, but they limit the ability to explore geometric relationships in an experimental way. Tools such as Desmos and other similar web based graphing applications are very useful for modeling traditional Euclidian geometry, but they do not provide much support for spherical or curved space geometry. The lack of accessible, interactive tools for spherical geometry highlighted the value of Spherical Easel as an educational tool. 

## Areas of Technical Growth ##
### Jacob Koronkiewicz ###
Coming into this project, I had no experience with either Vue or Typescript and had only worked on codebases of a relatively small size from previous classes. This was also the first time that I had worked on a project in which there were multiple people modifying the same codebase over an extended period of time. Learning just how to navigate the project, understand existing code, and make changes without breaking other parts of the system was a major learning experience for me.

Testing was another big area of growth. Coming into this capstone, I had very little experience with unit testing and none using Vitest. The process of writing tests for the Spherical Easel project forced me to consciously think about the behavior of the code and how changes in one part of the system could affect others. Over time, I grew more comfortable with writing tests that not only improved coverage but actually helped catch errors and unintended behavior.

Learning Vue and Typescript while contributing to the project was challenging, but it helped me better understand how modern front-end applications are structured. 

### Sawyer Rogers ###
Outside of this project, testing is something that has been set aside and ignored both in my schooling as well as in my professional career. Because of this, I found myself having very little experience with writing tests, which would end up being the primary task of the whole capstone. Through the semester though, I spent many hours writing tests, finding ways to write better tests, both that they provide better results in coverage, better results for real applications, and better readability. This is in addition to being completely unfamiliar with Vitest and having minimal experience with Javascript, and none with Typescript. This project helped to grow my skills with writing tests substantially, and also offered a substantial increase in my Typescript skills.

To that effect, I have only used basic Javascript to add simple interactability to HTML-based front ends. As the non-testing work was done with Typescript and Vue, the Typescript was a somewhat difficult hurdle to get over. However, time spent working on these components helped me reach a point where I am fairly proficient with Typescript, and hopefully some of those skills are transferable to my occasional work in Javascript.

### Anderson Yeakey ###
Vue was new to me when coming into this project, although I did have some experience creating web applications using other frameworks. Vitest was also new, and this was one of my first times working on a project with unit tests as extensive as ours. The learning curve was certainly steep to start out with, especially in such a big project with so much already added to it, but throughout the semester I learned to use these tools effectively to add our contributions in our capstone.

I’ve used platforms similar to Vue and Vitest before, but getting to know their unique quirks and tools took a decent portion of the time to really get used to. My previous experience definitely guided me, though, and I was able to use them just as well as the tools I’ve used before within a month or two (specifically, I knew React and Jest previously). 

## Software Engineering Code of Ethics and Professional Practice ##
### 1.03 – Approve software only if they have a well-founded belief that it is safe, meets specifications, passes appropriate tests, and does not diminish quality of life, diminish privacy or harm the environment. ###
By writing tests for any newly developed features, we have ensured that any newly added features pass appropriate testing, and have assisted others in achieving this by creating a baseline test coverage for preexisting code. By holding weekly client meetings, we have ensured that the created software meets the specifications of our client.

### 2.01 – Provide service in their areas of competence, being honest and forthright about any limitations of their experience and education. ###
Throughout the project, we had weekly client meetings in which we discussed what work had been completed, what needed to be done, and what each team member’s strengths were when it came to the upcoming week’s work. All team members were very forthright about their experience with different systems, and that came into play when deciding workloads for everyone.

### 3.10 – Ensure adequate testing, debugging, and review of software and related documents on which they work. ###
All new code we wrote was tested, with the goal of 100% testing coverage for any new code. All branches for new features, big fixes, and new tests were put under review before pulling them into the main development branch.

### 3.11 – Ensure adequate documentation, including significant problems discovered and solutions adopted, for any project on which they work. ###
Each sprint finished with either a sprint report or a sprint presentation in which the team detailed their work, problems, and how they attained the solutions to those problems.

### 3.15 – Treat all forms of software maintenance with the same professionalism as new development. ###
A similar amount of work was contributed to both testing old parts of the software and developing new features. Professionalism was of utmost importance for both, as both were equally important to the client.

### 5.01 – Ensure good management for any project on which they work, including effective procedures for promotion of quality and reduction of risk. ###
A very clear branching guideline was set out from the beginning of the project, with bug fixing, testing, and new feature development being devoted to separate categories of branches, and each new section of work being devoted to its own branch. Completed work was also put under review so it was less likely that unfinished or non-functional code would be pushed into the main development branch.

### 5.04 – Assign work only after taking into account appropriate contributions of education and experience tempered with a desire to further that education and experience. ###
As stated, our client meetings served as places of discussion on previous experiences of team members and their hope for the work to do on the capstone. Work early in the project was spread very equally for learning, while members dove further into their branches of work as the project reached closer to its end.

### 8.01 – Further their knowledge of developments in the analysis, specification, design, development, maintenance and testing of software and related documents, together with the management of the development process. ###
As Grand Valley’s Computing program offers little in the way of education on testing software, this project helped the members of this group further develop skills with testing a system, particularly one that is already existing.

### 8.04 – Improve their understanding of the software and related documents on which they work and of the environment in which they will be used. ###
In order to properly work on this project, we were required to do independent research on the documentation of both Vue and Vitest. This helped to increase our formal knowledge of the documentation relating to these platforms. For the Spherical Easel project, having a look behind how it is written offered us greater insight as to how exactly it works, improving our understanding of the system as a whole.

## Teamwork Reflection ##
Weekly client meetings and well-organized siloing of work remained the highlights of the group’s teamwork throughout the semester. Having a scheduled time to communicate in-person every week, both with the client and with each other, allowed team members to better understand how each person’s work was progressing throughout each sprint, and allowed better problem-solving when it came to parts of development that the team had many questions about for the client. Silos allowed good teamwork without too many worries about conflicting work or merge conflicts, although sometimes bigger silos (like the preference/feature development) lasted multiple weeks, which could have been broken down more. Slack and online communication was hit or miss throughout the semester, but communication during pressure periods (like at the beginning/end of sprints or for client meetings) was solid. Overall, teamwork was generally good and consistent, and allowed the major setbacks to be contained to coding/development challenges.

## Conclusion ##
This capstone improved the Spherical Easel application both technically and structurally. Extending the user preference system improved the usability of the application while expanding the testing coverage significantly strengthened system reliability.

### Major Difficulties Encountered ### 
Understanding the existing codebase was difficult at first, requiring significant time and experimentation. Tracing how data moved across various components was especially challenging. Adding tests to a codebase not originally designed with testing in mind introduced other difficulties. The creation of mock objects for certain dependencies such as Three.js components required some trial and error, often requiring debugging of the tests themselves.

### Future Work ###
This project laid a solid foundation of a testing framework for this project, but future development can help to make the coverage much more comprehensive. With the test coverage we reached of 19.53%, there is still a fair amount more tests that can be written to further improve the confidence of the codebase. As has been mentioned, our work acts as a model that can be followed for future development, making their work less strenuous than ours. 
 
Additionally, our client has expressed an interest in expanding the application to work between multiple devices, allowing there to be an “Instructor” with many “Students” that can connect to a given session, wherein the instructor may manipulate the canvas, and students may view this canvas in real time. This feature along with future development of user preferences offers a large amount of new feature work that can be done.

### Keys to Success ###
The GVSU curriculum did a very good job of preparing us for this project. The various languages we have been exposed to throughout our classes have made learning new languages and platforms easier, as we have “learned to learn.” Additionally, having required electives pushed us to expand the breadth of our knowledge. In the case of two of our members, this led to exposure to Web-app development, which was very helpful for this project. Having weekly meetings with our client kept him up to date with our progress, and kept us up to date with client expectations, and offered very regular feedback. For these reasons, we believe that it is very important to hold regular meetings. This helps to hold group members accountable, and helps to make sure the vision of the client stays in line with what is being developed. 

The only shortcoming of the GVSU curriculum for this project, as has been mentioned on multiple occasions prior to this, there is very little education on testing beyond being told that it is a good practice. If in earlier coding classes we were given more lessons on testing methodologies along with practical assignments, that may have helped to ease the learning curve. Additionally, this would offer many of the positive insights we gained from writing tests to all of our students, which would be a very valuable skill to have in their toolbox.[text](url)[text](url)