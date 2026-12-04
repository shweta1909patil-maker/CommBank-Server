# CommBank Server (Goal Icon Enhancement)

Backend REST API for the CommBank Software Engineering simulation, built with **.NET 6.0** and connected to **MongoDB Atlas**. Forked from `fencer-so/CommBank-Server` and extended locally with support for goal icons and API verification.

## What I Added & Verified
* **Model Enhancement (`Models/Goal.cs`):** Added an optional `Icon` property (`public string? Icon { get; set; }`) to support goal icon metadata.
* **API & Database Verification:** Tested `PUT` goal updates and `GET` reads against the running API and MongoDB Atlas, confirming `204 No Content` on valid updates and persistence of the `Icon` field.
* **Debugging & Validation:** Checked payload shapes and request/response statuses (`400 Bad Request` on invalid payloads vs. `204 No Content` / `200 OK` on valid requests) to ensure reliable behavior.

## Tech Stack
* **Framework:** .NET 6.0 / ASP.NET Core Web API
* **Database:** MongoDB Atlas
* **Tools:** Visual Studio Code, Git Bash

## Running Locally
1. Configure local database/application settings without committing secrets (keep `Secrets.json` and local credentials out of version control).
2. Restore dependencies and run the server from the project directory (`dotnet run`).
3. Test endpoints (`GET` and `PUT` on goals) and confirm changes persist in MongoDB Atlas.
