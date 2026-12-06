# Tourist Destination Directory & Visitor Feedback

A Windows Forms app (C# / .NET) where visitors can browse tourist destinations and leave feedback with a star rating and an optional photo. Everything is saved in a Microsoft SQL Server database.

## What the app does

- **Home** – welcome page with live numbers (destinations, visitor reviews, average rating) and the **Top 3 Rated Destinations**.
- **Destination** – a card for every destination. Click a card to see its description, hours, best hours, entry status and the feedback left by visitors.
- **Feedback** – choose a destination, write your name (or stay *Anonymous*), click the stars to rate, write a comment, add a photo, and submit.
- **Double-click** a review to open a window with all its details and the full photo.
- The ratings, the Top 3 and the details all come from the database, so they update when new feedback is added.

## What you need

| Requirement | Notes |
|---|---|
| Windows 10 / 11 | Windows Forms only runs on Windows |
| [.NET 10 SDK](https://dotnet.microsoft.com/download) | the project targets `net10.0-windows` |
| Microsoft SQL Server | Express or Developer edition is fine (free) |
| SSMS **or** `sqlcmd` | to run the database script |
| Visual Studio, JetBrains Rider, or just the `dotnet` command | to build and run |

## Setup – follow these steps in order

### 1. Get the project
```
git clone <the-repository-url>
```

### 2. Create the database  (do this BEFORE running the app)

The script is in **`Database/create_database.sql`**. It creates the database `TouristDirectoryDB`, the three tables (`Destinations`, `Hotels`, `Feedback`) and the 6 destinations. It is safe to run more than once.

**Option A – SQL Server Management Studio (SSMS)**
1. Connect to your server (for example `localhost`).
2. `File > Open > File...` and choose `Database/create_database.sql`.
3. Click **Execute** (or press `F5`).
4. At the bottom you should see a list of 6 destinations.

**Option B – command line**
```
cd Database
sqlcmd -S localhost -E -C -f 65001 -i create_database.sql
```
(`-E` = use your Windows login, `-C` = trust the server certificate, `-f 65001` = keep the special characters.)

### 3. Check the connection string

Open **`Db.cs`**. At the top you will find:

```csharp
"Server=localhost;Database=TouristDirectoryDB;Integrated Security=True;TrustServerCertificate=True;"
```

It connects with your Windows login, so there is **no password in the code**. Change `Server=` only if your SQL Server has a different name:

| Your SQL Server | Use |
|---|---|
| Normal install (default) | `Server=localhost` |
| SQL Server Express | `Server=.\SQLEXPRESS` |
| LocalDB | `Server=(localdb)\MSSQLLocalDB` |

### 4. Build and run

**Visual Studio / Rider:** open `TOURIST DESTINATION DIRECTORY & VISITOR FEEDBACK.slnx` and press **Run** (F5).

**Command line:**
```
cd "TOURIST DESTINATION DIRECTORY & VISITOR FEEDBACK"
dotnet run
```
The first run downloads the `Microsoft.Data.SqlClient` package automatically.

## Where the pictures are kept

| Pictures | Folder | In the database |
|---|---|---|
| Destination photos | `Images/Destinations/` (part of the project, copied next to the `.exe` on every build) | `Destinations.ImagePath` |
| Photos uploaded by visitors | `Images/Feedback/` next to the `.exe` (created automatically, under `bin/`) | `Feedback.PhotoPath` |

Only the **path** is saved in the database, never the picture itself. Uploaded photos get a random file name, so two people uploading `photo.jpg` don't overwrite each other.

> Visitor photos live inside `bin/`, which is not uploaded to GitHub. If someone clones the project, they start with no visitor photos.

## Project structure

```
Database/create_database.sql   creates the database, tables and the 6 destinations
Images/Destinations/           the destination pictures
Db.cs                          all the database code (connection, queries)
Form1.cs                       the main form: Home and Destination tabs
Form1.Database.cs              fills Form1 with data from the database (cards, details, Top 3, reviews)
Form1.Layout.cs                makes the main form grow when the window is maximized
FeedbackForm.cs                the form where visitors leave feedback
FeedbackDetailForm.cs          the window that opens when you double-click a review
Program.cs                     starts the app (Form1 is the first form)
```

## Troubleshooting

| Problem | What to do |
|---|---|
| *"Cannot connect to the database"* when the app starts | Is SQL Server running? (Windows key > **Services** > *SQL Server (MSSQLSERVER)* should be **Running**.) Did you run `create_database.sql`? Is `Server=` in `Db.cs` right for your PC? |
| Everything says **New** and has empty stars | That is normal until someone submits feedback. |
| The destination pictures are missing | Rebuild the project. The `Images/Destinations` folder is copied next to the `.exe` during the build. |
| *"The process cannot access the file"* when building | The app is still open. Close it, then build again. |
| `.slnx` file won't open | Use a recent Visual Studio 2022 / Rider, or just use `dotnet run` as shown above. |

## Team

*(Add your names here.)*
