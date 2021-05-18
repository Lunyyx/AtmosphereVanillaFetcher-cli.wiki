# 🤔 How to use this program?

The program is automatic, meaning that it does not require any action from you while it is running.
In order to avoid the GitHub API request limit, you must use your account token in order to use this program. (A version without token may come in the future) 

## 🐱 Getting my GitHub token

1. Login to your GitHub account

2. Click on your profile picture in the top right corner, and click on **Settings**

3. Go to the **Developer settings** menu, then **Personal access tokens**

4. Click on **Generate new tokens**.

5. Enter a note to remind you of the purpose of the token, you don't need any particular permission, so it is not necessary to touch the permissions

6. Click on **Generate token**

7. Copy this token to a location where you can find it and use it for the program

You now have your token, you can move on!

## 📚 Set up and use the program

1. Download the ZIP of the project and unzip it to the location of your choice

2. Open a terminal in the project folder<br>
(On Windows, you can do **Shift+Right click** then **Open PowerShell window here**, or manually navigate from a terminal)

3. Enter this command to initialize the project:
```
npm install
```

4. Run the program with the following command:
```
node index
```
If everything goes well, the program should ask you for your GitHub token, enter the token you got earlier.<br>
Then the program should download the files, organize them and compress them into a file named **pack.zip** which will be present in the root of the program.

If you have any problems, please report them here: https://github.com/Lunyyx/AtmosphereVanillaFetcher/issues<br>
(If users or developers want to clarify what I said, please do not hesitate)
