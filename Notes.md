ESG_RestApp

## Approach to the solution
As I am familiar with Microsoft and dot net programming I opted for using Visual studio 2022 using the dot net entity framework to assist with creating the Rest API.
This also has the advantage of creating a backend database for storing the data.
This is achieved by ‘scaffolding’ the model to create the database context and the associated database saving mechanism.
The database connection string is stored within the application configuration file (appsettings.json).

## Instructions
Download the 'ESG_RestApp' repository from git hub
Visual Studio 2022 -> Open the solution file for the Rest Api (ESG_RestApp.sln)
Tools-> NuGet Packet Manager -> Packet Manager Console
Add-Migration “Initial-Migration”
Update-Database
Run the Program

The html file created by the Swagger component will display the Rest API instructions for the site.

Open a second instance of Visual studio 2022
Open the solution file for the Console app (ESG_ConsoleApp.sln)
Run the app

Notes: The first time the customers will be added, subsequent attempts will not allow duplicate records.
