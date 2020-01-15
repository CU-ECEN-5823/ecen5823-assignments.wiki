This page is intended for use by Student Assistants and Instructors to document the process of upgrades between Silicon Labs SDK and Bluetooth SDK versions at the start of each semester.

It was last updated for Simplicity Studio 4.1.13.0, Gecko SDK Suite version 2.7, and Bluetooth BLE SDK version 21.2.0

# Upgrade Simplicity Studio
Start by upgrading Simplicity Studio components to the latest available versions using the "Help->Update Software" menu.

# Setting Up Example Empty Project with Latest SDK
Next, we are going to use Simplicity Studio to create a new ecen5823-assignments project with default content for the latest SDK version.  See the screenshots below for the example sequence.

## Use the AppBuilder Project under File->New->Project
![image](https://user-images.githubusercontent.com/227565/71769740-2535f080-2ee2-11ea-8d0a-d8f24e7d54d6.png)
## Select Bluetooth SDK Latest Version Available
![image](https://user-images.githubusercontent.com/227565/71769755-4696dc80-2ee2-11ea-8bc3-37b0ab20c3c8.png) 
![image](https://user-images.githubusercontent.com/227565/71769762-57475280-2ee2-11ea-9a19-457fa98350eb.png)
## Select SOC - Empty Project
![image](https://user-images.githubusercontent.com/227565/71769773-6928f580-2ee2-11ea-8dc2-2554a0cfda92.png)
## Set Project Name ecen5823-assignments
![image](https://user-images.githubusercontent.com/227565/71769778-7e9e1f80-2ee2-11ea-83bd-2a04f0d1c854.png)
## Use Project Setup for BRD4014A and part EFR32BG13P632F512GM48 With Latest GNU ARM Toolchain
![image](https://user-images.githubusercontent.com/227565/71769782-8b227800-2ee2-11ea-869c-090ce2a5ef4d.png)

Rename the directory ecen5823-assignments-simplicity-studio-latest-empty to avoid conflicts with the following steps.

# Setting Up Existing ecen5823-assignments repo

Next we will modify the default content of the ecen5823-assignments repository to use the latest available SDK content.  

1. Start by cloning the most recent SDK master branch for the ecen5823-assignments repository into your workspace directory and importing into Simplicity Studio using File->Import.  Close the project.
2. Check out the silicon-labs-latest branch (`git checkout silicon-labs-latest`).  This branch is intended to always be identical in the ecen5823-assignments and ecen5823-assignments-complete-private repositories for ease of upgrades/merges.
3. Delete all the current contents of the repo, using `rm -rf *` from the ecen5823-assignments repository directory
4. Copy over the contents of the latest empty project setup using:
```
cp -r ../ecen5823-assignments-simplicity-studio-latest-empty/* .
cp -r ../ecen5823-assignments-simplicity-studio-latest-empty/.project .
cp -r ../ecen5823-assignments-simplicity-studio-latest-empty/.cproject .
```
5. Checkout the files specific to ECEN5823 from the current master branch
```
git checkout src questions LICENSE README.md
git checkout questions
```
6. Copy the emlib files from the latest silicon labs SDK installation directory.  Set the path appropriately in `copy-emlib-files.sh` based on the latest SDK version and path to Silicon Labs installation directory, then run using git bash.
7. At this point you can use `git show` and `git ls-files -d` to sanity check that you've included the appropriate files from the SiliconLabs SDK directories to match the files already in the master branch of the repository.  Add any needed additional files/paths to the `copy-emlib-files.sh` script and re-run as necessary.
8. In hal-config.h, add a line to the header #include list `#include src/hal-config-ecen5823.h` to pull in ecen5823 specific HAL content (specifically display support).
9. Try a build.  The first build will probably fail due to missing paths to header files for the files added by `copy-emlib-files.sh`.  Add these paths in the "Project Properties->C/C++ Build->Settings->GNU ARM C Compiler->Includes->Include Paths" configuration, making sure to use relative paths based on workspace and project location.  Here are the paths you need to add as of SDK version 2.7
```
"${workspace_loc:/${ProjName}/platform/middleware/glib/dmd}"
"${workspace_loc:/${ProjName}/platform/middleware/glib}"
"${workspace_loc:/${ProjName}/platform/middleware/glib/glib}"
```
9. Fix any remaining build errors, by copying in necessary files from the SDK directories using `copy-emlib-files.sh`, adding include paths, or making any other changes based on the changes made between SDK versions.
10. Make a commit with the changes to support build on this SDK version and push to the ecen5823-assignments branch silicon-labs-latest.
12. Make a new branch for the sdk merge using `git checkout -b sdk-<version>-bluetooth-sdk-<version>`.
13. Merge master into this branch using `git merge master`, create a pull request for this branch targeting the `master` branch.
14. Test on hardware.
15. Complete pull request.
16. Checkout the assignment9 branch, checkout to a <previous-semester>-assignment9 branch and push to the git repo.  This will save the full commit history for a given semester in this branch.
17. Checkout the assignment2 branch.
18. Rebase on the master branch using `git rebase master`
  * Fix any conflicts.  Use `git rebase --skip` to skip applying patches which change project files (if needed, these changes should be made to the project file, ideally in earlier branches).
19. Repeat the steps above for assignment3 to assignment9 branch, rebasing on the previous assignment branch `git rebase assignmentX` where X is the previous assignment branch.
20. Force push each assignment branch using `git push -f origin assignmentX` for assignment branches 2 through 9

# Upgrading Private Assignment Solution Repository
1. Clone the ecen5823-assignments-complete-private repository
2. Add the assignments base public remote using `git remote add assignments-base-public git@github.com:CU-ECEN-5823/ecen5823-assignments.git`
3. Fetch from the assignments base public remote using `git fetch assignments-base-public`
4. Checkout the silicon labs latest branch updated above using `git checkout --track assignments-base-public/silicon-labs-latest`
5. Make a new branch for the sdk merge using `git checkout -b sdk-<version>-bluetooth-sdk-<version>`.
6. Merge the assignments-complete-base branch into this branch using `git merge assignments-complete-base`
7. Fix any merge issues. Use `git checkout silicon-labs-latest -- <file>` to use the file as-is from silicon labs
8. Create a pull request for this branch targeting assignments-complete-base.
9. Test on hardware.
10. Complete pull request.
11. Checkout the assignment9-complete branch, checkout to a <previous-semester>-assignment9-complete branch and push to the git repo.  This will save the full commit history for a given semester in this branch.
12. Checkout the assignment2-complete branch.
13. Rebase on the master branch using `git rebase assignments-complete-base`
  * Fix any conflicts.  Use `git rebase --skip` to skip applying patches which change project files (if needed, these changes should be made to the project file, ideally in earlier branches).
14. Test the assignment branch to ensure it still works properly.
15. Repeat the steps above for assignment3 to assignment9 branch, rebasing on the previous assignment branch `git rebase assignmentX-complete` where X is the previous assignment branch.
16. Force push each assignment branch using `git push -f origin assignmentX-complete` for assignment complete branches 2 through 9