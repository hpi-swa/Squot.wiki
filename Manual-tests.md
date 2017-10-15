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