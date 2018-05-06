# Release Tests

## Tracking a Package

1. Create a new category for the new package in the System Browser. Add a new class in it. Add a method to it.
1. Create an empty folder in the filesystem.
1. In the Git Browser, right click in the Projects list and choose 'Add project'. _You are prompted to enter the new project's name._
1. Enter 'releasetest1' as the new project's name and click 'accept'. _Another dialog appears, prompting to select a folder._
1. Choose the empty folder created previously, and click 'ok'. _The new project should show up in the project list in the Git Browser._
1. Right-click on the new project *releasetest1*. Choose 'Start tracking packages'. _A dialog prompting for a selection of categories opens._
1. Select the newly created category and click accept. _Another dialog appears, prompting to select a folder. The root of the folder tree is the previously selected project location, the empty folder you created previously._
1. Choose the root folder in the dialog and click 'ok'. _No more dialogs appear._
1. In the Git Browser, click 'Commit' while the project 'releasetest1' is selected. _A window opens which allows you to view the to-be-committed changes and to enter the commit message. The tree of to-be-committed changes lists your package name, followed by '.package' as a top node._
1. Expand all nodes in the tree of changes. Then enter a message and click 'Commit'. _A new commit is created. It appears in the list of commits in the Git Browser while the project 'releasetest1' is selected. Its message equals the message you have previously entered. The list of objects in the Git Browser includes an item with your package's name, followed by '.package'._

## Different ways of assigning a path to a package

1. Add the package in the root folder. _A subfolder \<root>/PackageName.package should be created after the package was first saved._
2. Add the package in a subfolder that is not named like the package. _Another subfolder inside the chosen subfolder should be created, named \<chosenSubfolder>/PackageName.package after the package was first saved._
3. Add the package in a subfolder that is already named like the package: 'PackageName.package'. _The package will be put into the selected folder, no intermediary folders will be added._

In each case, the path of the package should be stable after the first save of the package. Subsequent saves should show the correct changes between the already saved package version and the currently loaded edition.

## Clone an existing Squeak project that uses Squot from GitHub

How about https://github.com/hpi-swa-teaching/Gana.git?

1. In the Git Browser, right-click on the projects list and choose 'Clone project'.
2. Enter the URL of the repository at GitHub. Choose a local folder to store the git repository in.
3. Checkout tip commit from the master branch.

# Git Browser

## Tracking a Workspace

1. Create a new working copy (in the Projects list) called test1. _It should show up in the project list in the Git Browser._
1. Explore the SquotWorkingCopy via the popup menu of test1. _An ObjectExplorer opens on the test1 working copy._
1. Open a new workspace. This will be the tracked object. Create some formatted text in it. Accept its contents (Cmd-s). Inspect the model of the Workspace SystemWindow (e.g., by yellow-clicking on the title bar, inspect model). _The opened inspector should show the entered text in the contents variable._
1. Open another workspace. Change the working copy ObjectExplorer to an Inspector via the inspect button in the lower right corner. Drag `self` from that inspector to the new workspace. Then drag `self` from the inspector of the to-be-tracked workspace into the new workspace. _The new workspace should now include two variables that refer to the dropped objects._
1. Edit the text of the new workspace to be something like: `squotWorkingCopy1455685 add: workspace1686309 at: 'workspace'`. Do it. _No error should be signalled. The tracked workspace appears in the working copy's store. You can check this with the inspector on the working copy, which you may also change back into an ObjectExplorer._ Leave this workspace open for later steps.
1. With the test1 project selected, click the Commit button in the Git Browser. _The "Select changes and message for the new version" dialog should appear. It contains a single item in the tree on the left side, which is labelled "workspace"._
1. Click on the "workspace" item. _No error should be signalled. The text field on the right side of the window should show something about adding that workspace._
1. Enter a commit log message and click Commit. _The commit succeeds and appears in the versions list at the top of the Git Browser. With that version selected, an entry "workspace" appears in the object list in the lower-right corner of the Git Browser._
1. Edit the text in the tracked workspace and accept the changes. Then click Commit again in the Git Browser. _The select changes window appears again._
1. Click the workspace tree item in the change selection window. _To its right, some text about reassigning the contents variable appears._
1. Enter a commit log message and click Commit. _The commit succeeds and appears in the versions list at the top of the Git Browser._
1. In the popup menu of the first created commit, click Checkout objects. _The "Select changes to load" window appears._
1. Accept the changes as they are. _The contents of the tracked workspace should change back to appear like it was when the first commit was created. If the visible text does not change, pretend to cancel (Cmd-l) changes in the workspace. The text from the first version should now appear._
1. Checkout the workspace from the second (newer) version similar to the previous steps. _The workspace contents should change to be like when creating the second commit._
1. Close the tracked workspace and its inspector. In the other workspace (where you added the tracked workspace to the working copy), enter something like: `squotWorkingCopy1455685 remove: workspace1686309` and do it. _No error should be signalled._
1. Click Commit in the Git Browser again. _The select changes window appears. It contains the "workspace" tree item as before._
1. Click on the "workspace" tree item. _The text to the right should show something about removing the workspace._
1. Enter a commit log message and click Commit. _The commit succeeds and appears in the Git Browser's version list._
1. Select the latest version in which the workspace has been removed. _The objects list in the lower-right corner of the Git Browser should not contain the "workspace" entry any more._
1. In the popup menu of the first version that added the workspace, click Checkout objects. _The select changes window appears with the workspace in the tree._
1. Accept the changes. _No error is signalled. The store of the working copy should contain the workspace again._
1. In the other workspace, enter something like: `workspace1686309 openLabel: 'Workspace'` and do it. _The tracked workspace should appear on the screen again, like it was saved in the first commit._
1. Close the tracked workspace. Checkout the latest commit, in which the workspace has been removed. _No errors should be signalled. The workspace has disappeared again from the working copy's store._

# Future

## Clone an existing Squeak project that does NOT use Squot from GitHub