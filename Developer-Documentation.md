Here's how you can recreate the development environment for this project.

### SDKs & Tools

* Install .NET SDK Version 10+ from the official downloads page [.NET SDK downloads page](https://dotnet.microsoft.com/en-us/download) or through the proper packages in your version of Linux.
* Install Git from the official page https://git-scm.com/ or through the proper packages in your version of Linux.

### Clone the repository
* Run the following command to clone the repository to your local development environment: `git clone https://github.com/catholicbatman/CS690-FinalProject`

### Testing for the project
* Be sure you are in the project directory/folder
* First, change directory into the solution folder of the project
	* `cd final-project`
* Second, run the test command
	* `dotnet test`

### Running the project
* Be sure you are in the project directory/folder
* First, change directory into the solution folder of the project
	* `cd final-project`
* Second, change directory into the project folder
	* `cd main`
* Third, use the run command
	* `dotnet run`

### Development
The repository is protected so you can not commit to the main branch directly. To contribute to the project please follow these directions:
* Create a branch
* Make the changes you would like to see
* Test locally first to see if it passes the tests
* Commit and then push your branch
* Create a pull request
* Wait for approval

### Making a Release
* Make sure you are inside the solution directory/folder
	* `dotnet publish`
	* Copy and paste `Medication_List.txt` and `Appointment_List.txt` to the publish folder noted in the output of the command
	* `zip -r final-project.zip *` to create the zip file which holds the executables
* Create a new release in the Github with the appropriate number and notes

