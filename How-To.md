Jooby Setup How To - Last Modified 03/25/2017

This should cover the basics of getting the environment set up for Jooby to run (Note: This was created for Windows, Linux/Mac process should be similar if not exactly the same).


* Github - https://github.com/themixhub/mixhub-open-source
	1) Make sure you've forked the Github Repo on your Github account
* Git Bash (Or another git client) - https://git-scm.com/downloads
	1) Download & Install.
	2) Create a folder as the home directory of the git project.
	3) Hold shift and right click on explorer while inside of the folder to open "Git Bash Here".
		- If above doesn't work, open "Git Bash" with the search in windows start menu and type "cd <directory_path>".
	4) Type "git init". //this will initialize the folder to be a git project.
	5) Go to your Github account and find your repo fork then type "git remote add master https://github.com/<github_username>/mixhub-open-source.git". //Replace with your github username
	6) Type "git pull master master"
	7) The newly created directory is now going to be the path you use for your Eclipse project in the steps below.
	8) You'll need to now set your identifier for Git
		- Type "git config --global credential.helper wincred". //This saves your password so you don't need to type it again
		- Type "git config --global user.name '<firstname lastname>'". //replace with your actual name
		- Type "git config --global user.email '<valid_email>'". //replace with your mixhub email	
	
	-- This part is after you've set up the Eclipse project --
	
	9) You'll need to pull whenever there has been a change done to the repo, to update your local version type "git pull master master".
	10) Whenever you've done a change and are ready to push the changes
		- Type "git add *" //NOTE: There is probably a better way to refresh the files to be added, but this is how I do it.
		- Type "git commit -m '<commit_message>'" //Make sure the commit message is short
		- Type "git push master master".
			+ You'll be prompted for login on your first git push, simply login with your github credentials.
	11) Read up on your Git cheat sheets - https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf
* JDK 8 - http://www.oracle.com/technetwork/java/javase/downloads/index.html
	1) Download & Install.
	2) Environment path - More about this below.
* Maven - https://maven.apache.org/download.cgi
	1) Download and open the zip file.
	2) Ensure Java/JDK Environment path is set. (CMD.exe > echo %JAVA_HOME%)
		- If it's not set, set it - http://maven.apache.org/install.html
	3) Ensure maven works via CMD.exe > "mvn -v"
* MySQL - https://dev.mysql.com/downloads/mysql/
	1) Download & Install MySQL Server.
	2) Download & Install MySQL WorkBench. https://www.mysql.com/products/workbench/ //highly recommended if you're going to touch the database at all
* Eclipse - http://www.eclipse.org/
	1) Download & Install (Java SE NOT EE).
	2) Open Eclipse and install the Maven plugin for Eclipse - http://download.eclipse.org/technology/m2e/releases/ (Help > Install New Software...)
		- You may need to enable it so ensure it's ticked on.
	3) In Eclipse click "File > New > Java Project" and create a project using the folder from the git. It should automatically fill in the settings.
	4) Right click "pom.xml" and select "Run As > Maven Run".
		- Once you do this a new window will pop up, under "Goals:" you need to put "jooby:run", so it's like - http://i.imgur.com/LLSnwHr.png

	-- There are 2 ways to run Jooby. One is through Maven. The other is through Eclipse/Java with a main class. --

	Option A - Maven) This is used for development purposes, it detects changes made by Eclipse and hotswaps the classes to allow changes without restarting.
		1) Simply open the mixhub git directory in CMD.exe (cd C:/whatever/path/to/mixhub)
		2) Type "mvn jooby:run".

	Option B - Eclipse/Java) This is used for production purposes, it executes like a normal JSE program would. It requires a public static main function and class.
		+ Cool fact: This allows us to deploy the entire web app as a single jar!
		1) Simply open the project in Eclipse like stated above.
		2) Press run, navigate to the main class and run it.
		
	5) Hopefully by now this bad boy is running. Navigate to http://localhost:8080/ to verify that.

* NOT BUILDING OR NOT RUNNING?
	- Try running "mvn eclipse:clean".
	- Try running "mvn clean".
	- Try closing Eclipse then running "mvn eclipse:eclipse".
	- Make sure you're running the commands inside the correct directory.

* WANT TO ADD MAVEN LIBRARIES?
	- After you edit the pom.xml, open CMD.exe and navigate to your mixhub git directory (C:/whatever/path/to/mixhub).
		+ Close Eclipse.
		+ Then you simply type "mvn eclipse:eclipse".
		+ Reopen Eclipse.

* Useful Links
	- http://jooby.org/modules/
	- http://jooby.org/guides/
	- http://jooby.org/community/