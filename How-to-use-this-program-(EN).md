🤔 How to use this program?
The program is automatic, meaning that it does not require any action from you while it is running. In order to avoid the GitHub API request limit, you must use your account token in order to use this program. (A version without token may come in the future)

🐱 Getting my GitHub token
Login to your GitHub account

Click on your profile picture in the top right corner, and click on Settings

Go to the Developer settings menu, then Personal access tokens

Click on Generate new tokens.

Enter a note to remind you of the purpose of the token, you don't need any particular permission, so it is not necessary to touch the permissions

Click on Generate token

Copy this token to a location where you can find it and use it for the program

You now have your token, you can move on!

📚 Set up and use the program
Download the ZIP of the project and unzip it to the location of your choice

Open a terminal in the project folder
(On Windows, you can do Shift+Right click then Open PowerShell window here, or manually navigate from a terminal)

Enter this command to initialize the project:

npm install
Run the program with the following command:
node index
If everything goes well, the program should ask you for your GitHub token, enter the token you got earlier.
Then the program should download the files, organize them and compress them into a file named pack.zip which will be present in the root of the program.

If you have any problems, please report them here: https://github.com/Lunyyx/AtmosphereVanillaFetcher/issues
(If users or developers want to clarify what I said, please do not hesitate)