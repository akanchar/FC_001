# FC 001
This challenge can be worked on in pairs of 2.
Focus for this challenge is on the topics we covered this week:
1. Basic UI 
2. Attributes 
3. Launcher 
4. AndroidManifest
## Github Classrooms
We will be using Github classroom to do in-class Friday Challenges.
You can make as many commits and as many pushes as needed to the main branch on your forked copy of the repo.
The notes about commits are still relevant here:
To be consistent, use the same styling for commit messages that was given in the Project I:
- PREFIX – Short description of the change
  A detailed description can be added to the commit in the long description, if needed.
  The following are the possible options for [Prefix]
- [FEAT] - For new features or major additions to the project.
  FEAT - Added button click-ability feature 
- [FIX] - For bug fixes, corrections, or revisions to the code.
  FIX - Corrected navigation bar alignment on mobile devices
- [STYLE] - For stylistic changes such as formatting, CSS modifications, or minor visual updates.
  STYLE - Updated color scheme for better contrast
- [DOCS] - For changes or additions to the documentation, including README files and comments in the code.
  DOCS - Added project description and setup instructions to README
- [SECURITY] - For changes related to improving the security of the website.
  SECURITY - Implemented input validation for contact form
- [REFACTOR] - For code refactoring that doesn’t change functionality but improves code quality or organization.
  REFACTOR - Organized attributes for button components files in Home layout.
- [TEST] - For adding tests or making changes to the testing suite.
  TEST - Added validation tests for login form input

### 5. Submitting your work
Once, you are sure that all the work is completed, go through the following steps for submission.
Push all your work onto the main branch. **Only the main branch** will be considered for grading.

## Project description
### Task 1: Modify UI Attributes Using UI Mode
The base project contains a button and a text label.
Using Design / UI mode in Android Studio (not direct XML editing), change at least three of the following:

1. text displayed on the screen for the label that is already present
2. text size of that label or the button
3. text color or button text color
4. background color of the entire screen
5. background of the button
6. alignment or positioning 
7. adding padding or margins for either components

_The change must be visibly noticeable when the app runs._
### Task 2: Change Button Behavior
A simple logic for the button click behavior is already provided, when clicked on the button it shows a toast message.

Modify what happens when the button is pressed.
Choose one:
1. Add a counter variable to display how many times the button is clicked
2. reset the coutner value after it reaches a limit 
3. toggle between two different messages alternatively on button click

### Task 3: Create a Second Activity

Create a new Empty views Activity in the project.

This Activity should: 
1. have its own layout,
2. display at least one piece of text indicating it is a different screen.

**Do not delete the original Activity.**

### Task 4: Change the Main (Launcher) Activity

Modify AndroidManifest.xml so that:

the new Activity becomes the launcher (main) activity,

the original Activity is no longer the first screen shown when the app starts.

When the app launches, the new Activity should appear first, it might not show a lot (that's ok!).

**Make sure to test that your app runs after making all the above changes**