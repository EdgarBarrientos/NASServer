# NAS Server

A minimal ASP.NET Core 8 app that serves files from `wwwroot`.

## Run locally

```powershell
dotnet run
```

Open the local URL printed by the app. Put files you want to serve in `wwwroot`.

## Publish for Azure App Service

Build a self-contained deployment folder with:

```powershell
dotnet publish -c Release -o .\publish
```

Create an Azure App Service web app with the .NET 8 runtime, then deploy the
published output using your preferred App Service deployment method. The app
listens on the port provided by the hosting environment.
