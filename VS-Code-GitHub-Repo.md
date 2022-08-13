## Configure VS Code and GitHub Repo

1. [Download/Configure VS Code & Extensions](#1-downloadconfigure-vs-code--extensions)
2. [Create GitHub Repository](#2-create-github-repository)
3. [Clone GitHub Repository](#3-clone-github-repository)
4. [Visual Studio Code - Make updates and push changes to GitHub Repo](#4-visual-studio-code---make-updates-and-push-changes-to-github-repo)

### 1. Download/Configure VS Code & Extensions/Tools

1. Download/Install **Visual Studio Code** from [here.](https://code.visualstudio.com/)

2. Download/Install **Bicep extension for Visual Studio code** from [here.](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-bicep)

3. Download/Install **Azure Cli** from [here.](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-windows?tabs=azure-cli )

4. Launch **Visual Studio Code** and in **Terminal** window type following command to **Install Bicep**.
    
    `az bicep install`

5. Download and install **git** from [here.](https://git-scm.com/downloads)


### 2. Create GitHub Repository

1.  On GitHub.com, in the upper-right corner of any page, use the  drop-down menu, and select **New repository**.

    ![](./media/github/0-create-repo-1.jpg)

2. Select **Owner** and then provide a short, memorable **Repository name**. For example, **eslz-a2g**.

3. Optionally, add a **Description** of your repository. For example, "This is my repo"

4. Choose a repository visibility. 

5. Under **Initialize this repository with:** select **Adda READEME f ile** .

    ![](./media/github/0-create-repo-2.jpg)

6. Click **Create repository**.

### 3. Clone GitHub Repository

When you create a repository on GitHub.com, it exists as a remote repository. You can clone your repository to create a local copy on your computer and sync between the two locations.

1. On GitHub.com, navigate to the main page of the repository.

2. Above the list of files, click **Code**.

3. Copy the URL for the repository. To clone the repository using HTTPS, under **HTTPS**, click .

    ![](./media/github/0-clone-repo-1.jpg)

4. Launch VS Code and then click on **View** --> **Command Palette** --> type **git clone** and press **Enter**.

5. **Paste** the URL you copied earlier.

7. Press **Enter** and **Select Repository Folder** to create your local clone.


### 4. Visual Studio Code - Make updates and push changes to GitHub Repo

1. Launch **Visual Studio Code** and open folder containig your local repo. 

2. Once your are done with changes to your files/folders, save all the changes (**File** --> **Save All**).

3. In **Terminal** window type following command to **Add file contents to the index** and press **Enter**.

    `git add .`

4. Type following command to **Record changes to the repository** and press **Enter**. 

    **Note** - Make sure to provide meaningful commit message by replacing `<message>` before running command.

    `git commit -m '<message>'`

5. Type following command to **Update remote refs along with associated objects** and press **Enter**.

    `git push`