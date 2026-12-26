# Eduardo Monzón

**Software developer in Montevideo, Uruguay. Backend first, comfortable across the full stack.**

[Portfolio](https://eduardomonzon.dev/en) &nbsp;|&nbsp; [CV](https://eduardomonzon.dev/cv/eduardo-monzon-cv-en.pdf) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/xeriousuy/) &nbsp;|&nbsp; [Email](mailto:xeriousuy@gmail.com)

I co-founded RouteEV, an electric car trip planner in production, where I look after the servers, releases and incidents. I'm also studying for an Information Technology Analyst degree at Universidad ORT Uruguay, where I lead a team of three on our capstone project.

**I'm looking for my first role on a development team, in backend or full stack.**

## Projects

### [RouteEV](https://routeev.uy)

Will your electric car make the trip, and where should you charge? RouteEV works it out on Uruguay's real road network, with more than 300 charging stations.

[![RouteEV planning a trip from Montevideo to Rivera](assets/routeev.webp)](https://routeev.uy)

I moved the backend from Railway to Oracle Cloud, integrated the Valhalla routing engine, and built accounts, charger reviews and much of the web app. Some of that work in production:

- **Random 502 errors.** The API closed idle connections after 5 seconds while the proxy kept reusing them for up to 2 minutes. I set the timeouts so the side that reuses a connection always lets go first.
- **Slow trip planning.** One distance lookup took 4 to 7 seconds. I replaced it with a precomputed table and compared 20 trips against the old method to confirm the plans held up.
- **Automatic releases.** Each version now ships once tests pass, and rolls back if it does not respond.

`Python` `FastAPI` `PostgreSQL` `Valhalla` `React` `TypeScript` `Docker` `Oracle Cloud`

[Read the case study](https://eduardomonzon.dev/en/projects/routeev) &nbsp;|&nbsp; [Web app code](https://github.com/routeev/routeev-frontend)

### [TuneOne](https://tuneone.net)

Guided guitar practice with verified chords. A worker recognizes the chords in a video, and an editor corrects them before they are published. It is our degree capstone project, still in progress.

I plan the work, review it and merge it. I also handled the Azure deployment and moved the system from RabbitMQ to Azure Storage queues, so the worker costs nothing while idle.

`C#` `ASP.NET Core` `Entity Framework Core` `SQL Server` `Python` `Ionic React` `Azure`

### [Cook Book](https://frontend-obl-fs-mar26.vercel.app)

A recipe platform where chefs publish and readers explore, comment and get ideas from an AI generator. I built all of it, from the database to the screen.

`Node.js` `Express` `MongoDB` `React` `Redux Toolkit` `Tailwind CSS`

[API code](https://github.com/codewitheduardo/API-Obl_FS_mar26) &nbsp;|&nbsp; [Web app code](https://github.com/codewitheduardo/SPA-Obl_FS_mar26)

### [MalaPATA](https://github.com/codewitheduardo/DA-2026Marzo-Grupo5-329407-306071)

A horse racing betting system built in a pair. Races and dividends update live through Server-Sent Events, and the logic uses the State, Observer, Command, Facade and Strategy patterns.

`Java 21` `Spring Boot`

## Tech I work with

| Area | Technologies |
| --- | --- |
| **Backend** | C#, ASP.NET Core, Entity Framework Core, Node.js, Express, Python, FastAPI, Java, Spring Boot |
| **Frontend** | React, TypeScript, JavaScript, Redux Toolkit, Ionic, Tailwind CSS |
| **Databases** | SQL Server, PostgreSQL, MongoDB |
| **Cloud and tools** | Docker, GitHub Actions, Azure, Oracle Cloud, Vercel, SonarQube, Jira |
| **Testing** | xUnit, Testcontainers, pytest, Vitest |

I use Claude Code as a development tool: I define the requirements, then review and test what it produces.

## Get in touch

Have an opening, or want to ask how I solved something? Write to me at [xeriousuy@gmail.com](mailto:xeriousuy@gmail.com).

*¿Preferís leerlo en español? Está todo en [eduardomonzon.dev](https://eduardomonzon.dev/es).*
