# How to Configure the Ankr Docs Repo

<aside> 💡 &nbsp;Instructions for setting up your Github account and cloning the Ankr Docs repository. </aside>

## 0️0 Requirements

1. **Github account (sign up [here](https://github.com/signup?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F&source=header-home))**; <br>
    a. Sign up using your `my-name@ankr.com*` email address. <br>
2. **Visual Studio Code (get it [here](https://code.visualstudio.com/download))** <br>

## 01 Setting Up the Personal Directory

1. Launch VSCode on your desktop, and close the _“Welcome”_ page. <br>
2. From the menu bar at the top of the page, select: **Terminal > New Terminal**. <br>
3. Create a new directory (folder) to store repositories, then move into it: `mkdir my-repos && cd my-repos`<br>
4. Install the essential command line tools and packages: <br>
    ```shell
    # Install Git, NodeJS, and Yarn 
    npm i git@latest && npm i nodejs@latest && npm i yarn@latest
    
## 02 Configuring the Repository

### 2.1 Fork the Ankr Docs Repo
1. Open the [Ankr Docs repo](https://github.com/Ankr-network/ankr-docs) in your browser. <br>
2. In the upper right-hand corner, click **`Fork`** _(this will create an exact copy of the repo in your personal Github account)._ <br>
![Fork Button - Github](https://i.imgur.com/USJncWkm.png)

### 2.2 Use Docusaurus to Clone the Repo

1. A new header now show at the top of the page as `username/ankr-docs` - _(confirm **"forked from [Main Repo URL]"** is displayed below the header)._ <br>
    ![Forked Repo - Github](https://i.imgur.com/UoDIlM5m.png) <br>
2. Click on the **`Code`** drop-down, and copy the fork URL. <br>
    ![Copy and Clone Repo - Github](https://i.imgur.com/JePp3mbm.png) <br>
3. Clone the fork by running **Docusaurus** in the terminal: <br> 
    ```shell
    npx create-docusaurus@latest ankr-docs [Fork URL]   # Clones your forked repo
    cd ankr-docs    # Moves into the forked repo
    ```
    ```shell
    # Example
    npx create-docusaurus@latest ankr-docs https://github.com/johnsmith-ankr/ankr-docs.git 
    cd ankr-docs
    ```   
    ```
4. Configure **Git**: <br>
    a. Username: `git config --global user.name [Github Username]` <br>
    b. Email address: `git config --global user.email [Github Email]` <br>
    ```shell
    # Example
    git config --global user.name johnsmith-ankr 
    git config --global user.email john.smith@ankr.com
    ```
5. Build the static components: `yarn build`

## 03 Setting the Remote Origin and Upstream

1. Set your _forked_ repo as the **origin**:  `git remote add origin [Fork URL]` <br>
2. Set the _Ankr Docs_ repo as the **upstream**: `git remote add upstream [Docs Repo URL]`<br>     
    ```shell
    # Example
    git remote add origin https://github.com/johnsmith-ankr/ankr-docs.git 
    git remote add upstream https://github.com/Ankr-network/ankr-docs.git
    ```
    
2. Sync the latest changes from the Ankr Docs (upstream) repo: <br>
    a. Save the file: `git commit -m "[My message]"` <br>
    b. Pull the latest changes: `git pull upstream main` <br>

## 04 Editing and Previewing Your Changes

### 4.1 Amend the Source Code

1. In VSCode, go to the menu bar and select **File > Open Folder**. <br>
2. Select **my-repos > ankr-docs** and click **`Open`**. <br>
3. When prompted&nbsp; **`Do you trust the authors of this file?`**: <br>
    a. Tick the checkbox: `Trust the authors of all files`. <br>
    b. Click `Yes, I trust the authors`. <br>
4. From the sidebar, locate and open the file you want to ammend (e.g., **docs > About**). <br>
5. Make your changes to the file. <br>
6. Save your changes: `git add -A && git commit -m "[Comments]"` <br>

## 4.2 Previewing Changes with the Web Server

1. Preview changes in real-time while amending the file: <br>
    1. In VSCode, select **Terminal > New Terminal**. <br>
    2. Type `yarn start`, and press **`Enter`**. <br> 
        i. _A new webpage will open @ `http://localhost:3000/docs/`._<br>
        ii. _Changes to the source code will automatically be reflected on the webpage._<br>