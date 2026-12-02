# CogHMS backend docs

The [frontend API reference](hms-api-reference.md) and [OpenAPI snapshot](hms-openapi.json) describe the current API. See [implementation progress](progress.md) for rollout and verification status.

## Build the backend

Open [FrontOfficeApplication.sln](../Backend/FrontOfficeApplication/FrontOfficeApplication.sln) in Visual Studio. From the workspace root, build and publish with the .NET SDK.

```powershell
dotnet build Backend/FrontOfficeApplication/FrontOfficeApplication.sln -c Debug
dotnet publish Backend/FrontOfficeApplication/FrontOfficeApplication.csproj -c Release -o artifacts/hms-iis
```

## HMS tenant SQL

For a fresh local tenant, create the database and run [HMSscript.sql](../DataBase/HMSscript.sql). Set its opening `USE` statement to the new database name. The baseline includes HMS upgrades 001–015.

For an existing tenant, connect to its HMS database and apply the numbered SQL upgrade files in ascending order. They are in the [database scripts folder](../DataBase). Keep the embedded upgrade section in the fresh-install baseline in sync with these scripts when changing the schema.
