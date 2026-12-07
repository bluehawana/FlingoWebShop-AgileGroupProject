# Flingor web shop: agile group project

A web shop for video games and accessories, built by a student team as an agile (Scrum) group project in 2022. Users can register, log in, browse products, manage a cart and place orders; admin pages show all users, active carts and orders. The team workflow below (in Swedish) describes how tasks, branches and pull requests were handled in Azure DevOps.

## Tech stack

- Blazor WebAssembly client hosted by an ASP.NET Core server (.NET 6)
- ASP.NET Core Web API controllers for auth, products, carts, orders and users
- Entity Framework Core with SQL Server; passwords stored as HMAC-SHA512 hashes with salt
- Shared class library for models and DTOs

## Running

1. Make sure SQL Server is available; the development connection string `FlingorDbConnectionString` in `FlingorWebShop/Server/appsettings.Development.json` points to a local `FlingorDb` database with Windows authentication.
2. Create the database with EF Core. No migrations are committed, so add one first: `dotnet ef migrations add Initial --project FlingorWebShop/Server`, then `dotnet ef database update --project FlingorWebShop/Server`.
3. Run the server project: `dotnet run --project FlingorWebShop/Server`.

The database is seeded with sample products and a demo admin account (see `WebsiteDbContext.cs`).

## Team workflow: hur vi ska utföra tasks

1. Välj en task, sätt dig som medlem på den och dra över den till "In Progress".
   - Om det är flera personer utöver huvudansvarig så skall de listas i beskrivning på tasken. Bara 1 person ska vara en member på en task.<br><br>
2. Skapa en ny branch för din Task.

   - Öppna tasken:
     - På högra sidan finns det en Development tab klicka på "create new branch" som står i den nedre texten.
       ![create a branch picture](https://i.imgur.com/3q848Ou.png)
     - Namnet på branchen ska vara "task + ID".
     - Se till att den nya branchen baseras på den sprinten vi jobbar på (sprint1 just nu).
     - Klicka "Create Branch". Det öppnas en sida till din branch.
     - Om du inte har hämtat hem repot tidigare, gå in i "Clone" och kopiera HTTPS-länken.
   - Öppna VS2022,

     - (Om du redan har det lokalt) Öppna projektet och gå in i "Git Changes". Gör en fetch, sedan byt till remote din task-branch. Annars:
       - Klicka "Clone repository".
       - Klistra in länken till repot i "Repository location".
       - Klicka på "Clone"-knappen.
       - Gå in i "Git changes" i VS2022, och ändra branch till remote task-branchen du ska arbeta på.<br><br>

3. Gör klart tasken så att Acceptance Criteria uppnås.

   - Om tasken inte är färdig, skriv i commit-meddelandet WIP + vad vi har gjort.
     - git add .
     - git commit -m "#ID WIP - created method for deleting items."
     - git push<br><br>

4. När man är klar med tasken:

- Från Git-Bash, navigera till det lokala repot för projektet på valfritt sätt. Tips är högerklicka i projektmappen och välj "Git Bash here" om det finns.

  - I Git-Bash, se till att du står på din task-branch, sen skriv dessa kommandon:
    - git add .
    - git commit -m "#ID Done - 'message'"
    - git push
  - Gå in till din branch i Azure DevOps Repot:
    - Klicka på "Create a pull request"-knappen.
    - Uppe till vänster, se till att det står "taskId into (sprintbranch)"
    - Klicka på Create. Du bör komma in på Pull Requesten.
    - Uppe till höger, klicka på "Complete".
    - Checka i "Delete taskId after merging", och "Complete associated work items after merging" om du är klar med tasken.<br><br>

  Du bör vara färdig.

Om du får en konflikt kan du testa att hämta all data från sprintbranchen först och då göra en merge genom GitBash/valfri editor. 
  - I GitBash, om du står på din taskbranch:
    - git pull origin sprintbranch
  - Det bör stå att du har konflikt och i vilken fil. Öppna den filen genom:
    - code {filsökväg} (kopiera filsökvägen på den fil som har konflikt i GitBash)
  - Efter du har löst konflicten i VSCode eller valfri editor:
    - git add .
    - git commit -m "fixed merge-conflict when pulling from the sprintbranch".
    - git push.
  - Gå in i den pull requesten som du troligtvis skapade tidigare och gör klart den, det borde inte vara några konflikter nu.

Om du inte vet vad som ska vara kvar/ska tas bort ur konflikten, hitta vem du har konflikt med och diskutera hur ni löser det / hur det skall se ut. Om du inte hittar/får tag på den personen, kom ihåg att lyfta konflikten på daily-SCRUM.
