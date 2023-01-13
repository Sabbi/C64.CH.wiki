## Prerequisites (Windows)

- Access to a MySql 8.0 or compatible server with full access to one (empty) database
- .NET 6 SDK (https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
- Visual Studio 2022 (https://visualstudio.microsoft.com/vs/, Community Edition is ok). Other IDEs (f.ex. VS Code) should be ok as well.
- To edit (and repack) (S)CSS/JS, install these Visual Studio Extensions
	- Web Compiler (by Mads Kristensen)
	- Bundler & Minifier (by Mads Kristensen)

## Installation (Windows / Visual Studio)

- Clone or fork the repository to a local folder
- Open C64.sln
- If you need to seed initial data:
	- Set "Seeder" as your startup project (In the solution explorer, right click on the project name, "Set as startup project")
	- Still inside the Seeder-Project, create a copy of appsettings.json and name it appsettings.Development.json
	- Open appsettings.Development.json and update it with your MySql's Server, Database, Uid and Pwd
	- Run the solution with Ctrl-F5 or F5 and follow the instructions
	- Check your MySql-Server, there should be > 35 tables created
- Unload Seeder, you won't need it anyore (Solution explorer, right click on the project name, "Unload project")
- If still loaded, also unload "OldDataImporter" - this project was only used to migrate from the old c64.ch-database
- Set "C64.FrontEnd" as your startup project (In the solution explorer, right click on the project name, "Set as startup project")
- Still inside the C64.FrontEnd-Project, create a copy of appsettings.json and name it appsettings.Development.json
- Open appsettings.Development.json and edit it:
	- update "DefaultConnection" your MySql's Server, Database, Uid and Pwd
	- update "EmailSettings" if you wish to  send Emails. Leaving "EmailEnabled" on false, outgoing mails will be disabled and only be logged instead
	- update "SitePassword" to your desired password or to an empty string ("") to disable it (recommended)
	- to enable more convenient logging, feel free to add some sinks to Serilog. Find more information here: https://serilog.net/
- Start the project with Ctrl-F5 (without debugging ) or F5 (with debugging). The site should open normally.
- You will notice that some stats are not updated (ratings, downloads..). This is done automatically in the background. Just reload the page after 1-2 minutes, and everything will be there.

## Notes:

- Linux is also supported by .NET 5 and the project can also be built on Linux. No docs for this at the moment, sorry.
- JS/CSS-Files are minified using Web Compiler and Bundler & Minifier. If you update those, please make sure the minified version is updated as well (Enable bundle on build or build manually)
- At least when started from VS, the project is normally run with envvar ASPNETCORE_ENVIRONMENT or DOTNET_ENVIRONMENT set to Development (hence the appsettings.Development.json). On the server, it's set to ASPNETCORE_ENVIRONMENT=Release

- Do not insert any private credentials into appsettings.json, as it might be added to your commit. If appsettings.json is updated, please put sample values, and use the real values in your appsettings.Development.json for testing. All appsettings.*.json-files are (.git)ignored.

## Subsequent updates to the database

Entity Framework Migrations are used, so *normally* you may update your database in Visual Studio directly. Just open the Package Manager Console, select "C64.Data" as the Default Project and type "update database". Besided countries and link-categories no data will be seeded. In the worst case, just drop the schema and recreate it using the Seeder.

## Not working, strange errors?

Contact me @ d@c64.ch