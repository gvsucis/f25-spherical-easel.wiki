# Spherical Easel Sprint 1 Report #
Prepared by Jacob Koronkiewicz, Sawyer Rogers, & Anderson Yeakey

## Intended Progress ##
### Overview ###
The primary focus of this first sprint is to get a few easy test classes out of the way so that we can acclimate ourselves to the testing environment and get a feeling for the workflow. The deliverables for this sprint are lower in quantity, but serve as learning experiences.

### Jacob Koronkiewicz ###
Jacob’s goal for this first sprint was to finish the tests for Line.ts and develop a better understanding of the existing code. Ideally, reaching 80% coverage for the Line file.

### Sawyer Rogers ###
Sawyer’s goal for this sprint was to complete tests for Label.ts and Ellipse.ts. As the stretch goal for this project is to achieve 80% test coverage, getting both of these classes to at least 80% test coverage is the plan for this sprint. 

### Anderson Yeakey ###
Anderson’s goal for sprint 1 was to finish tests for Circle.ts and help finish/review any other testing that was otherwise planned to be completed for the sprint. Coverage goal was 80% for each tested file.

## Progress Reflection ##
### Overview ###
Sprint 1 was a learning-focused sprint that gave the team valuable experience with the testing framework, mocks, and the overall structure of the Spherical Easel codebase.
We have not made any completed merges into our main branch yet. As such, there will be no commit tagged "sprint1." 

### Jacob Koronkiewicz ###
Jacob successfully created a set of tests for Line.ts with most of the major functions covered. There are still some edge cases to cover, but the current tests verify things such as line construction, visibility toggles, and styling. Coverage landed at 52% when completed, which serves as a strong jumping off point to create more tests in the next sprint. The majority of the time spent during this sprint was learning the ins and outs of the existing application, so hopefully for future sprints tests can be produced much faster.

### Sawyer Rogers ###
Sawyer is somewhat pleased with the progress made during this sprint. Both of the classes (Label.ts and Ellipse.ts) now have tests and mocks, with Label.spec.ts now being in what is likely its final state with 72% coverage. However, Ellipse.spec.ts has very low test coverage for reasons that will be covered in the Problems Encountered section. This 37% test coverage is not nearly enough, and continued work on this is expected in later sprints as time is found to resolve the issues that caused this.

### Anderson Yeakey ###
Anderson made a decent amount of soft progress this sprint, in terms of getting familiar with the testing environment and actually understanding the structure of the project overall. The tests for Circle.ts were almost completed as well, but a few functions that were intended to have testing weren’t completed by the end of the sprint (and so code coverage hasn’t quite reached 80% yet), and code review still needs to be completed (which could potentially lead to fixes later).

## Problems Encountered ##
### Overview ###
This sprint was anticipated as the most difficult, as there would be a steep learning curve to work with the testing framework and mocks in particular. This led to a relatively low number of tests being completed, with many hours being lost to debugging and experimentation.

### Jacob Koronkiewicz ###
Jacob’s first main challenge was deciding when to actually mock vs use the actual objects, with many early attempts leading to wasted time, as Jacob attempted to mock components that could have been tested with their real implementations. Thankfully, this confusion was cleared up at a client meeting with Dr Dulimarta which will allow for a more streamlined testing process in the future. Jacob also ran into a couple difficulties regarding certain edge cases, as certain helper functions were not easy to directly test.

### Sawyer Rogers ###
The largest issue Sawyer encountered was the mocks for the Ellipse.ts file. In the Stylize() function, which accounts for the majority of the lines that require testing, there was an error removing the dashes while stylizing. Several hours were spent on this issue alone, which was not resolved during this sprint. As this accounts for the majority of the testable lines, code coverage for Ellipse.ts is very lacking until this issue is resolved. 

### Anderson Yeakey ###
A significant amount of time was spent in the first part of this sprint with Anderson studying the codebase and learning how to use the testing framework, mocks, and wrappers available in the testing code. This resulted in a lot of sprint time being spent on things that didn’t result in pushable code, but the hope is that the time spent now will allow for more fruitful work in later sprints.

## Projected Progress ##
### Overview ###
Now that the team is more comfortable with the testing workflow, Sprint 2 should be more productive in terms of deliverables. Each member has backlogged tests to refine and finish, but the foundation laid in this sprint should allow us to hit higher coverage targets in the future. In addition to testing, Sprint 2 will also see the implementation of new features, specifically the user preference defaults for the boundary circle color and fill style.

### Jacob Koronkiewicz ###
Jacob’s next steps will be to finish expanding the coverage of Line.ts tests hopefully reaching that 80% mark. This should not affect the other work planned for sprint 2 too much, as the testing process has become much faster recently. Also, Jacob is certain he will have a little more spare time to work on this project for the next sprint, which should help quite a bit.

### Sawyer Rogers ###
Sawyer’s incompletion of the test for Ellipse.ts makes that a problem that will still need to be addressed, though it is still in progress. This should not have a profound effect on Sawyer’s velocity going forward, though it should still be taken into consideration for planning and scheduling, likely meaning more hours will be allocated to this project for the second sprint.
As for general workload, there is still a fair amount of headspace that can be filled with work for this project, as Sawyer had multiple other projects and tests during this sprint in other classes, which there are fewer of during the second sprint, along with a short list of personal obligations that got in the way of work that will not be interfering going forward.

### Anderson Yeakey ###
While work on Circle.ts tests didn’t finish by the end of the first sprint, if that backlog can be finished early in sprint 2, the hope is that work on the projected objectives for that sprint will still be completed on time. Testing was intended to be worked on throughout the project sprints, so there should still be available time to complete the unfinished backlog of sprint 1 while still moving on to other test files (and actually implementing the intended features).

## Burn Down Chart ##
<img width="1020" height="423" alt="Sprint 1 Burndown Chart" src="https://github.com/user-attachments/assets/6bff8442-c5df-4969-bb10-535c60e27105" />

## Teamwork Reflections ##
### Jacob Koronkiewicz ###
Jacob believes the overall team communication is going well, and is thankful for the weekly client meetings that act as a sort of progress check in as well as providing an opportunity to talk to the professor. These meetings have helped keep the group aligned on expectations and allowed issues to be clarified quickly.


### Sawyer Rogers ###
Sawyer is pleased with the teamwork so far. As this is a primarily siloed project, the Slack channel is not very active, but still has some back and forth when someone has questions or things that require clarification. Sawyer was not present for the second client meeting during this sprint, but the other group members took notes that covered the important subjects, so not much value was lost.

### Anderson Yeakey ###
Anderson is grateful for the team/client meetings, as they give a chance every week to discuss possible issues and clarification in-person both between team members and with the client. Also, it seems to him that team members are doing a good job so far of warning before there is a possible impedance to work, and everyone seems to be on the same page most of the time throughout the sprint.

## Conclusion ##
The team has a much better understanding of the Spherical Easel codebase now than they did before the sprint, and this foundational knowledge will help us to produce tests more quickly in future sprints. While coverage goals were not met by the end of this sprint, the work completed by each member represents meaningful progress towards those goals. Importantly, each team member has a plan to improve their test coverage, while not taking up so much time that other objectives begin to fall behind schedule. The combination of better familiarity with the code and clearly defined plans for improvement provides a strong foundation for accelerating progress into sprint 2 and beyond.