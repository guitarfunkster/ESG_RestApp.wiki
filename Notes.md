ESG_RestApp

## Approach to the solution
As I am familiar with Microsoft and dot net programming I opted for using Visual studio 2022 using the dot net entity framework to assist with creating the Rest API.
This also has the advantage of creating a backend database for storing the data.
This is achieved by ‘scaffolding’ the model to create the database context and the associated database saving mechanism.
The database connection string is stored within the application configuration file (appsettings.json).

## Instructions
1. Download the 'ESG_RestApp' repository from git hub
2. Visual Studio 2022 -> Open the solution file for the Rest Api (ESG_RestApp.sln)
3. Tools-> NuGet Packet Manager -> Packet Manager Console
4. In the console -> Add-Migration “Initial-Migration”
5. In the console -> Update-Database
6. Run the Program

The html file created by the Swagger component will display the Rest API instructions for the site.

7. Open a second instance of Visual studio 2022
8. Open the solution file for the Console app (ESG_ConsoleApp.sln)
9. Run the app

Notes: The first time the customers will be added, subsequent attempts will not allow duplicate records.
