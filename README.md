# PetAndOwner-Register

A register for viewing people and their pets!

## How to Run the Application

#### Prerequisites
Make sure you have the following installed:

- PostgreSQL
- .NET SDK
- Node.js

#### Setup Instructions

1. Clone the repository.
2. Open `appsettings.json` and configure the connection string to connect to your PostgreSQL database.
3. Cd into solution folder and run
4. ```bash
   dotnet restore
   ```
5. Open a terminal and navigate to the API project.
6. Run the following command to create/update the database using the Code First approach:

   ```bash
   dotnet ef database update --project ../PetAndOwner.Infrastructure/PetAndOwner.Infrastructure.csproj
   ```

7. Navigate to the presentation project:

   ```bash
   cd ../PetAndOwner.Presentation
   ```

8. Install the dependencies:

   ```bash
   npm install
   ```

9. Navigate to the API project:

   ```bash
   cd ../PetAndOwner.Api
   ```

10. Start the API using:

   ```bash
   dotnet run
   ```

   Alternatively, you can start the API directly from your IDE.

11. Navigate back to the presentation project and start the frontend:

   ```bash
   cd ../PetAndOwner.Presentation
   npm start
   ```

   Alternatively, you can start the presentation project directly from your IDE.

