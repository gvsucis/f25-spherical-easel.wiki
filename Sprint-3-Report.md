# Spherical Easel Sprint 3 Report #
Prepared by Jacob Koronkiewicz, Sawyer Rogers, & Anderson Yeakey

## Intended Progress ##
### Overview ###
The team was mainly focused on user preferences this week. Sawyer and Jacob had goals of completing the previous sprint’s preferences (boundary circle and fill), along with testing if there was time, and Anderson began writing a new user preference for decimal precision.

### Jacob Koronkiewicz ###
Jacob’s goal for this sprint was initially to finish the boundary circle color and line thickness preferences before moving onto tests for the mathematical line model. However, after the last client meeting it was decided that he would continue modifying the boundary circle preferences to achieve the final desired look. This took priority over the new tests as Jacob wanted the new features to be complete before they were added to the app.

### Sawyer Rogers ###
Sawyer’s goal for this sprint shifted from adding more tests to cleaning up his backlog. This was not the originally intended plan from the onset, but this seemed a more pressing concern, especially as we rapidly approached our intended test coverage for the project.

### Anderson Yeakey ###
Anderson’s goal for the sprint was to work on the decimal precision preference and, given there being time, write up tests for the decimal precision preference once it was written. Extra time was to be devoted to testing, as is likely to be with the rest of the project, so the team can hit their coverage goal.

## Progress Reflection ##
### Overview ###
The team’s progress was less than was hoped for at the beginning of the sprint, with most of the goals not quite being completed by the end of the sprint. This led to a lot of backlog being pushed to sprint 4, as most of these are high-priority user preference implementations. Some extra work was able to be done during the sprint, including some working ahead and some backlog management, but that led to a low number of main goals completed by the end of the sprint.

### Jacob Koronkiewicz ###
Looking back with the benefit of hindsight, Jacob wishes he had designed the boundary circle preferences correctly the first time as that would have saved time rewriting the feature in a new location, but he was definitely happy with the end result. Jacob wishes he had more time to work on the Line model tests but believes this should be accomplished early into sprint 4.

### Sawyer Rogers ###
Sawer is somewhat displeased with his progress for this sprint. The plan from earlier was for this sprint to be dedicated to making more tests for preexisting classes (i.e., similar to what had been done for sprint 1). However, his growing backlog was becoming a problem, so that became the focus. This involved cleaning up problems with the default fill, such as making the structure of preferences a collection of attributes on the user, rather than having an attribute for each individual preference. This also included a turnaround to complete tests for Ellipse.ts.
Overall, the lack of actual forward movement is less than preferable.

### Anderson Yeakey ###
Anderson’s progress was significant this sprint. He was able to mostly complete decimal precision preference, with the only thing left to do being finalising the Firebase storage to match with what was discussed in a previous client meeting. There was a bit of delay in implementing this, but once some other preferences are completed this shouldn’t serve as a large time sink for sprint 4. While Anderson wasn’t able to complete tests for decimal precision yet, as he is waiting to write a majority of those for when the preference is 100% complete and pushed, he was able to begin working on unit tests for SEAnglerMarker.ts, the AngleMarker “model.” This essentially served as a head start for sprint 4, meaning that hopefully more can be done for that sprint. Anderson was also able to submit a couple important issues to the main project’s GitHub.

## Problems Encountered ##
### Overview ###
The primary challenges faced this sprint were a combination of technical environment issues, time management constraints, and learning of unfamiliar sections of the codebase. Some team members lost time resolving testing and tooling conflicts, others faced scheduling limitations. Overall these factors significantly slowed progress but did not introduce any long term blockers that will cause too much of a problem in the next sprint.


### Jacob Koronkiewicz ###
The main problem Jacob encountered was initially a matter of style preference, which unfortunately slowed down the intended progress for other tests. When working on the new test cases, Jacob experienced a few issues involving [three.js](http://three.js/) and vitest, running incorrectly in the node environment.

### Sawyer Rogers ###
The problems that Sawyer encountered were not a result of technical difficulties, but rather a failure in time management. An over-prioritization of other classes, work, and personal activities built up to putting forward progress on hold. 

### Anderson Yeakey ###
The only problems encountered were expected, and had to do with parsing the codebase to understand the extent of the Firebase calls and Vue usage, as this was Anderson’s first sprint working with the frontend of the project (and doing the user preferences). However, these problems were not substantial and didn’t slow down work more than expected.

## Projected Progress ##
### Overview ###
The team will have to put in extra work during sprint 4 in order to catch up for sprint 5, the last sprint of the project. This is especially true as the last sprint has a significant amount of final deliverable material to be finished, meaning much less time will be able to be devoted to actual codebase work. So, the team should put themselves in a position where all high-priority backlog is completed by the end of sprint 4. This includes all user preferences up to this point and as much testing as can be completed to come closer to the intended goal of 25% total line coverage in testing.

### Jacob Koronkiewicz ###
Jacob is feeling quite confident that the boundary circle preferences have been finished and will not be a problem for further sprints. Jacob is feeling good about progress into sprint 4 as he already has a few working tests for the Line model, and the rest should be finished relatively early into the sprint.

### Sawyer Rogers ###
The lack of forward progress nets this sprint as a relative zero for Sawyer. His backlog has been cleaned, but this, in theory, pushes what should have been sprint 3 progress into sprint 4. Despite this, test coverage rapidly approaches the client’s target, and as such, this is not an utter failure, and this progress may be discarded. Sprint four is dedicated just to new feature development for Sawyer, so spare time will be given to doing the forward progress that sprint 3 should have had.

### Anderson Yeakey ###
Assuming the other user preferences are fully pushed soon, decimal precision should be able to be completed and have testing fully underway early into sprint 4. That will allow the majority of the sprint to write tests for decimal precision, SEAngleMarker.ts, and future test files in /models.

## Burn Down Chart ##
<img width="1028" height="508" alt="Screenshot 2025-10-29 102907" src="https://github.com/user-attachments/assets/9f2780e1-6b67-45ad-9041-8adef455be74" />

The burn-up chart, used so that tasks placed “under review” may be included as complete.

## Teamwork Reflections ##
### Jacob Koronkiewicz ###
Jacob was very glad for the input provided by the client meetings, as they allowed for feedback from the rest of the team and Professor Dulimarta regarding style choices when implementing the new boundary circle preferences. 

### Sawyer Rogers ###
The benefit of the client meetings continues to show itself, as it allows for rapid feedback to be given twice a sprint. This came in use as Professor Dulimarta pointed out some changes he would like to have changed before the end of the sprint, particularly as it pertains to how user preferences are stored. Additionally, this worked well for spitballing future development. During this sprint, we discussed the features that would need to be addressed for the task I have for sprint 4, which saves even more time, as we are already on the same page as the client.

### Anderson Yeakey ###
Overall communication seemed low this sprint, as team members were working on their separate preferences. Anderson sees great value in the client meetings every week, as this brings the team together with the client to keep everyone on the same page. He believes that communication will be more vital going into the last sprints so that the team doesn’t fall behind on the final deliverable.

## Conclusion ##
This sprint saw some slower progress than the team had initially hoped for, however the test coverage goal continues to get closer and is now more in reach than ever. The newly added features continue to be developed and changed as needed, and should be pushed soon.  Each team member recognizes what could have gone better this sprint and has a plan going forward for how to achieve the newly upcoming objectives.