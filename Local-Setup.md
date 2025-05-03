# Pre-Requisites
- .NET SDK (latest)
- Node js and npm
- Angular CLI
- SQL Server Management Studio 18 or latest
- Visual Studio 2022+ IDE
- Visual Studio Code or any text editor of choice

# Installation process
- Install the above mentioned softwares.
- For the Dotnet backend:
    - Go to the `NotesTracker.API` folder. This will be the api solution root.
    - Open the terminal and run `dotnet build` to install the packages and build the solution.
    - Once the build is successful, run the project by `dotnet run`.
- Once done, for the UI:
    - Go to the `NotesTracker.Web` folder. This will be the web solution root.
    - In the file `src/app/helpers/config.constants.ts`, change the `ApiBaseUrl` to `https://localhost:41619` which is the local API url.
    - Open the terminal and perform an `npm install` task to install the node dependencies.
    - Once done, run the script `npm start` or `ng serve`. This will host the application on development server.
- Once the steps are done, visit the website on the localhost uri as mentioned in the terminal for the web root. The application must be up and running!

### For Electron Application
- Do the above mentioned steps first. Once done, open a new terminal and then go to `NotesTracker.Web > electron`.
- Run the command `npm start`.
- The Electron app will run.