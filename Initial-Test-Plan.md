# Test plan
## CiviWiki Accessibility
1. Verify that user can login when proper credentials are provided.
2. Verify that user cannot login when wrong credentials are provided.
3. Verify that user can log out.

## Settings
1.Verify that user can access the Setting menu.
2.Verify that user can change it’s first and last name.
3. Verify that user can change it’s location.
4. Verify that user cannot change it’s email or username.

## My Profile
1.Verify that user can access the My Profile menu.
2.Verify that user can edit it’s profile.

## My Feed
1.Verify that user can view a list of threads in My Feed section.
2. Verify that user can filter threads by 
category.
3. Verify that user can manage the categories shown.
4. Verify that user is able to view Trending Issues.

## Create thread
1. Verify that user is able to add new federal thread.
2. Verify that user is able to add new state thread.
3. Verify that user is able to add a problem to a thread.
4. Verify that user is able to add a cause to a problem.
5. Verify that user is able to add a solution to a cause.
6. Verify that causes are not visible when user selects Disagree for a problem.
7. Verify that causes are visible when user selects Agree for a problem.
8. Verify that solutions are not visible when user selects Disagree for a cause.
9. Verify that solutions are visible when user selects Agree for a cause.
10. Verify that user can add a comment to a problem.
11. Verify that user can add a comment to a cause.
12. Verify that user can add a comment to a solution.
13. Verify that deleting a problem deletes all causes and solutions connected to it.

## User profiles
1. Verify that user can open the profile of the creator of a problem.
2. Verify that user can Follow another user.

# Questions
1. How do I delete a thread?
2. How is the Solutions counter on My Feed section populated?
3. Why can't I follow another users?
4. What is the difference between AGREE/DISAGREE and the options before/after them?
5. Are there any bugs already opened? I managed to break the voting in a few different ways.
6. Which browsers do you support? Which one should I use for testing?

# Potential problems
1. On register page there is an error message: "You may only use lowercase characters or numbers." It's not clear which field the message refers to.
2. When registering, I allowed the browser to access my location. Then selected "Locate me" and received an Internal server error.
3. "Return" does not work on FF while signing in.
4. The user dropdown doesn't work on FF.
5. After I changed my visible categories, the categories bar refreshed and the arrow pointing down merged with the Manage button. I had to zoom out to use it.
6. If there is a problem with one cause and two solutions the total number of Civis is 4. If I delete the cause, the number of Civis changes to I suspect that in this case the solutions are not deleted.