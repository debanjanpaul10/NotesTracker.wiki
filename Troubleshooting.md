# Common Issues

- For SQL Server connection issue:

  - ```'System.InvalidOperationException' in System.Private.CoreLib.dll: 'An exception has been raised that is likely due to a transient failure. Consider enabling transient error resiliency by adding 'EnableRetryOnFailure' to the 'UseSqlServer' call.' Inner exceptions found, see $exception in variables window for more details. Innermost exception Microsoft.Data.SqlClient.SqlException : Database 'db-notes-tracker' on server 'sql-notes-tracker.database.windows.net' is not currently available. Please retry the connection later. If the problem persists, contact customer support, and provide them the session tracing ID of '{7EF8E21B-130F-4BBC-B2ED-68EED0B018D7}'```
    - This commonly happens when either DB is not started, or you do not have access to the db resource in Azure.
    - Add your IP address to the server firewall ip address exceptions and then connect to the DB. Restart your application.

- Get Authentication Tokens:
![image](https://github.com/user-attachments/assets/6ff41689-017e-43be-b954-0ba7ce2fc7a4)

- For App Configuration while local debugging:
  -![APP_CONFIG_EXCEPTION](https://github.com/user-attachments/assets/ba50e077-1b0a-428f-9691-64ab38a629d1)
  - Add the follow roles in App Configuration via Access Control (IAM) tab:
![image](https://github.com/user-attachments/assets/ead12327-8195-4bc8-9865-337560bbc519)
- This commonly happens when your local app does not have the required access for Azure App Config.
  - In case of environments, always setup a User Assigned Managed Identity Credential. Once done, get the Client Id and store in the application.
  - This piece of code will ensure the app will have MI when deployed to env and your credentials when working in local.
![image](https://github.com/user-attachments/assets/9efa1493-f980-4f0f-929b-5a6943e541a3)
  - After this give your user principal two roles:
    - Azure App Config Data Reader
    - Azure App Config Owner

_NOTE: If this still not works, try doing an `az login` in the command line_

# IMPORTANT THINGS:
- To add the deployment for db, add a new service principal by:
`az ad sp create-for-rbac --name NotesTrackerDBDeploy --role contributor --scopes /subscriptions/daac3f51-8e8a-45fb-a7e9-dccc009e131b/resourceGroups/rg-notes-tracker --sdk-auth`

