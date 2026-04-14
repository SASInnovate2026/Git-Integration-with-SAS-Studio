![Global Enablement & Learning](https://gelgitlab.race.sas.com/GEL/utilities/writing-content-in-markdown/-/raw/master/img/gel_banner_logo_tech-partners.jpg)

# SAS Studio - Git Integration Setup
* [Exercise Description](#exercise-description)
* [Create Personal Access Token for GitHub](#create-personal-access-token-for-github)
* [Confirm your Email Settings for GitHub](#confirm-your-email-settings-for-github)
* [Create a Fork of a GitHub Repository](#create-a-fork-of-a-github-repository)
* [Create a Git Domain in SAS Environment Manager](#create-a-git-domain-in-sas-environment-manager)
* [Create Credentials for the Git Domain](#create-credentials-for-the-git-domain)
* [Create a Git Profile in SAS Studio](#create-a-git-profile-in-sas-studio)
* [Create a Folder for the Local Copy of the Repository](#create-a-folder-for-the-local-copy-of-the-repository)
* [Add Repository in SAS Studio](#add-repository-in-sas-studio)
* [Review Git Repository](#review-git-repository)
* [Execute SAS Program](#execute-sas-program)
* [Edit and Execute SAS Program](#edit-and-execute-sas-program)
* [Push the Changed Program to the External Git Repository](#push-the-changed-program-to-the-external-git-repository)
* [Demo Completed](#demo-completed)

<br>

## Exercise Description
In this demonstration, I will show you how to set up the integration between a GitHub repository and SAS Studio.  The cloning of the repository in this exercise is done using HTTPS.  For an example using SSH, review <a href="https://communities.sas.com/t5/SAS-Communities-Library/How-to-Clone-a-GitHub-Repository-in-SAS-Studio-Using-SSH/ta-p/872728" target="_blank">this post</a>.

<br>
<br>

## Create Personal Access Token for GitHub
1. In *Google Chrome*, navigate to <a href="https://github.com/maquee-sas/SASStudioWorkshop" target="_blank">https://github.com/maquee-sas/SASStudioWorkshop</a>.
1. Click **Sign in** to sign in with your *GitHub* credentials.

     > &#9755; If you do not already have *GitHub* credentials, then click **Sign Up** and follow the instructions to create them.  Please do the sign-up portion on a browser on your actual PC rather than the course image.  You can return to the course image if you want after the sign-up process or continue to work in GitHub on your PC.

1. Select your account picture **&#10132; Settings**.

    ![](images/GitHub_SignIn.png)

1. Scroll down and select **<> Developer settings**.
1. Select **Personal access tokens &#10132; Tokens(classic)**.

    ![](images/PersonalAccessTokens.png)

1. Select **Generate new token &#10132; Generate new token (classic)**.

    ![](images/GenerateNewToken.png)

1. Enter the following information:
   - *Note*:  **My Token for SAS Studio class**
   - *Expiration*: **30 days**
   - *Select scopes*: ![](images/SelectedCheckbox.png) **repo**  and  ![](images/SelectedCheckbox.png) **user**

    ![](images/GenerateToken.png)

    > &#9998; **user** section is not displayed in this screenshot.

1. Scroll down and click **Generate token**.

    ![](images/GenerateToken2.png)

1. Select ![](images/Copy.png) to copy the token.

     > &#9888; Make sure to copy your personal access token now. You won’t be able to see it again!

     ![](images/CopyToken.png)

1. Paste the token in *Notepad++* and save it.

      > &#9998; There is an icon on the taskbar for the application.

    ![](images/SavedToken.png)

1. Select ![](images/GitHubImage.png) to return to your *GitHub dashboard*.

<br>
<br>

## Confirm your Email Settings for GitHub
1. Select your account picture **&#10132; Settings**.
1. Select **Emails**.
1. Make note of your **primary email address**.

     > &#9998; You will need this for your Git Profile in SAS Studio.

1.  Ensure that the option to **Block command line pushes that expose my email** is unchecked.

    ![](images/GitEmailSettings.png)

1. Select ![](images/GitHubImage.png) to return to your *GitHub dashboard*.

<br>
<br>

## Create a Fork of a GitHub Repository

1. Enter **maquee-sas/SASStudioWorkshop** in the *Search* area.
1. Press **Enter** key to perform the search.

    ![](images/GitHubSearch.png)

1. Select the hyperlink for the **maquee-sas/SASStudioWorkshop** repository.
1. Select **Fork &#10132; Create a new fork**.

     ![](images/CreateNewFork.png)

     > &#9998; If you have previously created a fork of this repository, then click the hyperlink for the existing fork.  Select ![GitHub Settings](images/GitHubSettings.png), scroll down and click **Delete this repository**.  Complete the deletion process for the existing fork, then create a new fork.

1. Keep the default settings and click **Create fork**.

     ![](images/CreateFork.png)

     > &#9998; This process can take a few minutes depending upon the size of the repository.

1. Once the creation of the fork is complete, then select **Code**.

     ![](images/CodeButton.png)

1. On the *Local* tab, make sure **HTTPS** is selected, and then select ![](images/Copy.png) to copy the path to *clone* this fork of the repository.

     ![](images/CloneRepository.png)

1. Paste the URL in the *Notepad++* file you saved in the token in.

    ![](images/CloneURL.png)

<br>
<br>

## Create a Git Domain in SAS Environment Manager

> &#9998; Only a SAS Administrator can create Domains in *SAS Environment Manager*.

1. Open the **Google Chrome** browser on your Windows RACE Image.
1. Select the **SAS Viya** bookmark.
1. Enter the following:
   - User ID: **sasadm**
   - Password: **lnxsas**

1. Click **Sign In**.
1. Select **Yes** to opt-in to the *SAS Administrators* group.
1. Select ![Viya Menu Selector](images/HamburgerMenu.png) **&#10132; Manage Environment** to open *SAS Environment Manager*.
1. Select ![Domains](images/DomainsIcon.png) to open the **Domains** page.

    ![](images/DomainsPage.png)

1. Select ![](images/NewDomainIcon.png) to create a new domain.
1. Enter the following:
   - ID: **GitClassAuth**
   - Type: **Authentication (password)**
   - Description: **GitHub Domain for Class**

    ![](images/NewDomainInfo.png)

1. Click **Save** to save the new domain information.
1. Select ![](images/SASAdminLogin.png) **&#10132; Sign out** to sign out of SAS Viya as the SAS Administrator.

    ![](images/SignOutDomain.png)

<br>
<br>

## Create Credentials for the Git Domain

> &#9998; Each user who needs to use Git in *SAS Studio* needs to save their credentials for the Git Domain created by the Administrator.

1. Click **Sign in**.
1. Sign in to SAS Viya and enter the following:
   - User ID: **Alex**
   - Password: **lnxsas**

1. Click **Sign In**.
1. Select ![](images/MyCredentialsIcon.png) to open the **My Credentials** page in *SAS Environment Manager*.

    ![](images/MyCredentialsPageAlex.png)

1. Select ![](images/NewDomainIcon.png) to create a new credential for a domain.
1. Select the **GitClassAuth** domain.
1. Enter the following information:
   - User ID: ***&lt;your GitHub user name&gt;***
   - Password: ***&lt;paste saved Personal Access Token for GitHub&gt;***

     > &#9998; You created and saved it earlier in this exercise.

     ![](images/AlexGitCredentials.png)

1. Click **Save** to save the credentials.

    ![](images/AlexSavedGitCredentials.png)

<br>
<br>

## Create a Git Profile in SAS Studio
1. Select ![Viya Menu Selector](images/HamburgerMenu.png) **&#10132; Develop Code and Flows** to open *SAS Studio*.

    ![](images/SASStudio_2025-12-17-14-19-12.png)

1. Select **Options &#10132; Manage Git Connections**.
1. On the *Manage Git Connections* window, select the **Profiles** tab.
1. Select ![](images/AddIcon.png) to add a profile.

    ![](images/AddGitProfile.png)

1. Select **HTTPS** tab and enter the following information:
   - Profile name: **MyGitHubProfile**
   - Commit author name: ***&lt;your GitHub user name&gt;***
    - Commit author email: ***&lt;your GitHub primary email address&gt;***
    - Domain ID: **GitClassAuth**


    ![](images/HTTPSGitProfile.png)

1. Click **OK** to create the profile.

    ![](images/SavedGitProfile.png)

1. Click **Close**.


<br>
<br>

## Create a Folder for the Local Copy of the Repository
1. Select ![](images/ExplorerIcon.png) to view the **SAS Server** tab in *SAS Studio*.

    ![](images/SASServerTab.png)

1. Navigate to **SAS Server &#10132; (/) &#10132; gelcontent** and select ![](images/NewFolderIcon.png) **&#10132; Folder**.

    > &#9998; The folder for a Git Repository must exist on the **SAS Server** and be an empty folder.

    ![](images/CreateNewFolderGit.png)

1. Enter the Name **MyGitClone**.

    ![](images/NewGitFolder.png)

1. Select **OK** to create the folder.
1. Right-click the *MyGitClone* folder and select **Add folder shortcut**.

    ![](images/AddShortcutGit.png)

1. Click **OK** to create a shortcut to the folder.
1. Expand the **Folder Shortcuts** section.
1. Expand the **My Shortcuts** section to confirm the shortcut was created.

    ![](images/MyGitCloneFolderShortcut.png)

<br>
<br>

## Add Repository in SAS Studio
1. Select **Options &#10132; Manage Git Connections**.
1. On the *Manage Git Connections* window, select the **Repositories** tab.
1. Select ![](images/AddIcon.png) **&#10132; Clone a repository** to add a cloned repository.

    ![](images/AddRepository.png)

1. Enter the following information:
    - Repository: ***&lt;paste saved URL for cloned (forked) Git repository&gt;***

        > &#9998; You saved this URL earlier in this exercise.

    - Server location: **/gelcontent/MyGitClone**

        > &#9755; Select ![](images/FileIcon.png) to navigate to **SAS Server &#10132; (/) &#10132; gelcontent &#10132; MyGitClone** or **Folder Shortcuts &#10132; Shortcut to MyGitClone**.

         > &#9998; This must be an empty folder location on *SAS Server*.

    - Profile: **MyGitHubProfile**.

    ![](images/CreateCloneRepository.png)

1. Click **Clone** to clone the repository in the location specified.
1. Click **Close**.

<br>
<br>

## Review Git Repository
1. Select ![](images/ExplorerIcon.png) to view the **SAS Server** tab in *SAS Studio*.
1. Expand **Folder Shortcuts &#10132; Shortcut to MyGITClone** to view the contents of the cloned repository.

     ![](images/GitRepositoryContents.png)

1. Select ![](images/GITIcon.png) to view the **GIT Repositories** tab in *SAS Studio*.
1. Double-click **MyGitClone** to open it in a tab.

    ![](images/MyGITCloneTab.png)

      > &#9998; This is where you can view the staged/unstaged changes in your local repository and pull/push changes to the external Git repository.

1. Click **x** to close the *MyGitClone* tab.

## Execute SAS Program
1. Open the **Google Chrome** browser on your Windows RACE Image.
1. Select the **SAS Viya** bookmark.
1. Enter the following:
   - User ID: **Alex**
   - Password: **lnxsas**

1. Click **Sign In**.
1. Select ![Viya Menu Selector](images/HamburgerMenu.png) **&#10132; Develop Code and Flows** to open *SAS Studio*.
1. Select ![](images/ExplorerIcon.png) to view the **SAS Server** tab in *SAS Studio*.
1. Navigate to **Folder Shortcuts &#10132; My Shortcuts &#10132;Shortcut to MyGitClone** and view its contents.

     ![](images/RepositoryContents.png)

1. Double-click the *SAS Program* **TopNCategories.sas** to open the file.

     ![](images/TopNProgram.png)

1. Click ![](images/Run.png) to run the program to create a report for the Top N models by MPG_City for each region of Origin.

     > &#9998; N should be set to 10.

     ![](images/Top10Results.png)

1. Select the **Log** tab to view the log for the executed program.

     ![](images/Top10Log.png)

      > &#9998; There should be no errors or warnings.

1. Select **Notes** to view the notes in the log.

     ![](images/Top10Notes.png)

1. Select **Clear &#10132; Log** to clear the log.

     ![](images/Top10ClearLog.png)



<br>
<br>

## Edit and Execute SAS Program
1. In the *TopNCategories.sas Code*, change **n** from *10* to **5**.
1. Select ![](images/SaveIcon.png) to save the change to the program.

     ![](images/SavedTopN.png)

1. **Run** the program and view its results.

     ![](images/Top5Results.png)

     > &#9998; The results now should be the Top 5 instead of 10.

1. Close the *TopNCategories.sas* program tab.

<br>
<br>

## Push the Changed Program to the External Git Repository
1. Select ![](images/GITIcon.png) to view the **GIT Repositories** tab in *SAS Studio*.
1. Double-click **MyGitClone** to open it in a tab.

     ![](images/MyGitUnstaged.png)

     > &#9998; The changed program is listed in the *Unstaged Changes* section.

1. Select the **TopNCategories.sas** in the *Unstaged Changes* section to view the change(s) to the file.

     ![](images/FileChanges.png)

1. Select ![](images/StageIcon.png) to stage the selected file.

     ![](images/StagedFile.png)

1. Select ![](images/PullMainIcon.png) **&#10132; Pull** to pull any changes that may have happened in the main repository since you cloned it.

     > &#9998; This a good practice to do before you push any changes.

      ![](images/PullMain.png)

1. Enter **Changed N from 10 to 5** for the *commit comment*.
1. Select **Commit** to commit the staged change(s).

     ![](images/CommitChanges.png)

1. Select ![](images/PushMainIcon.png) to push the committed changes to the main repository.
1. In *Google Chrome*, navigate to <a href="https://github.com/maquee-sas/SASStudioWorkshop" target="_blank">https://github.com/maquee-sas/SASStudioWorkshop</a>.
1. Click **Sign in** to sign in with your *GitHub* credentials.
1. Select **Fork** and then select your fork of the repository.

     ![](images/RepositoryFork.png)

1. The **TopNCategories.sas** file should have your commit comment listed.

      ![](images/UpdatedFork.png)

      > &#9998; If you were working on a real project, then you would select **Sync fork** and create a merge request to have the changed file updated in the original main project, but do NOT do this for this repository!

## Demo Completed

The demo for **Git Integration with SAS Studio** has been completed.

**THANK YOU FOR ATTENDING THIS SESSION!**

**PLEASE COMPLETE THE SESSION EVALUATION!**