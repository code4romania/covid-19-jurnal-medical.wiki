# Running the backend code (Work in progress)
This is meant for people with no or little C# experience. It would be useful when writing frontend code to be able to start the backend service and check your work.

## Start with:
 - Install .Net Core SDK - https://dotnet.microsoft.com/download
 - Visual Studio Code - https://code.visualstudio.com/ (optional)
 - C# extension installed on VS Code - https://code.visualstudio.com/docs/languages/csharp (optional)

VS Code and the extension are only useful to read the code. For running the services, you only need the .Net Core SDK.

Read more here about how to get started with C# here - https://docs.microsoft.com/en-us/dotnet/core/tutorials/with-visual-studio-code

## Run services
To run an application use: `dotnet run` in the folder with the application code (eg. `backend/src/StamAcasa.Api`).

There are 2 applications: API - running on port `5007` and Identity Server on `5000`

Check https://github.com/code4romania/stam-acasa/wiki/Diagrams for context around the architecture of the app

