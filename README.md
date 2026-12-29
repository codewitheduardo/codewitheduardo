# Eduardo Monzón

**Software developer in Montevideo, Uruguay. Backend first, comfortable across the full stack.**

<p>
<a href="https://eduardomonzon.dev/en"><img src="assets/badges/portfolio.svg" alt="Portfolio"></a>
<a href="https://eduardomonzon.dev/cv/eduardo-monzon-cv-en.pdf"><img src="assets/badges/cv.svg" alt="Download CV"></a>
<a href="https://www.linkedin.com/in/xeriousuy/"><img src="assets/badges/linkedin.svg" alt="LinkedIn"></a>
<a href="mailto:xeriousuy@gmail.com"><img src="assets/badges/email.svg" alt="Email"></a>
</p>

I co-founded RouteEV, an electric car trip planner in production, where I look after the servers, releases and incidents. I'm also studying for an Information Technology Analyst degree at Universidad ORT Uruguay, where I lead a team of three on our capstone project.

**I'm looking for my first role on a development team, in backend or full stack.**

## Projects

### <img src="assets/logos/routeev.png" width="26" height="26" align="top" alt=""> [RouteEV](https://routeev.uy)

Will your electric car make the trip, and where should you charge? RouteEV works it out on Uruguay's real road network, with more than 300 charging stations.

[![RouteEV planning a trip from Montevideo to Rivera](assets/routeev.webp)](https://routeev.uy)

I moved the backend from Railway to Oracle Cloud, integrated the Valhalla routing engine, and built accounts, charger reviews and much of the web app. Some of that work in production:

- **Random 502 errors.** The API closed idle connections after 5 seconds while the proxy kept reusing them for up to 2 minutes. I set the timeouts so the side that reuses a connection always lets go first.
- **Slow trip planning.** One distance lookup took 4 to 7 seconds. I replaced it with a precomputed table and compared 20 trips against the old method to confirm the plans held up.
- **Automatic releases.** Each version now ships once tests pass, and rolls back if it does not respond.

<p>
<img src="assets/badges/python.svg" alt="Python">
<img src="assets/badges/fastapi.svg" alt="FastAPI">
<img src="assets/badges/postgresql.svg" alt="PostgreSQL">
<img src="assets/badges/react.svg" alt="React">
<img src="assets/badges/typescript.svg" alt="TypeScript">
<img src="assets/badges/docker.svg" alt="Docker">
<img src="assets/badges/oracle-cloud.svg" alt="Oracle Cloud">
</p>

[Read the case study](https://eduardomonzon.dev/en/projects/routeev) &nbsp;|&nbsp; [Web app code](https://github.com/routeev/routeev-frontend)

### <img src="assets/logos/tuneone.svg" width="26" height="26" align="top" alt=""> [TuneOne](https://tuneone.net)

Guided guitar practice with verified chords. A worker recognizes the chords in a video, and an editor corrects them before they are published. It is our degree capstone project, still in progress.

I plan the work, review it and merge it. I also handled the Azure deployment and moved the system from RabbitMQ to Azure Storage queues, so the worker costs nothing while idle.

<p>
<img src="assets/badges/csharp.svg" alt="C#">
<img src="assets/badges/aspnet-core.svg" alt="ASP.NET Core">
<img src="assets/badges/sql-server.svg" alt="SQL Server">
<img src="assets/badges/python.svg" alt="Python">
<img src="assets/badges/ionic.svg" alt="Ionic">
<img src="assets/badges/react.svg" alt="React">
<img src="assets/badges/azure.svg" alt="Azure">
</p>

### <img src="assets/logos/lamesada.svg" width="26" height="26" align="top" alt=""> [La Mesada](https://lamesada.vercel.app)

Pick what you have at home and it tells you which recipes you can cook and what is missing. Chefs publish, readers comment, and an AI generator suggests ideas. I built all of it, from the database to the screen, as a university project formerly called Cook Book.

<p>
<img src="assets/badges/nodejs.svg" alt="Node.js">
<img src="assets/badges/express.svg" alt="Express">
<img src="assets/badges/mongodb.svg" alt="MongoDB">
<img src="assets/badges/react.svg" alt="React">
<img src="assets/badges/redux.svg" alt="Redux Toolkit">
<img src="assets/badges/tailwind.svg" alt="Tailwind CSS">
</p>

[API code](https://github.com/codewitheduardo/API-Obl_FS_mar26) &nbsp;|&nbsp; [Web app code](https://github.com/codewitheduardo/SPA-Obl_FS_mar26)

### <img src="assets/logos/malapata.png" width="26" height="26" align="top" alt=""> [MalaPATA](https://github.com/codewitheduardo/DA-2026Marzo-Grupo5-329407-306071)

A horse racing betting system built in a pair. Races and dividends update live through Server-Sent Events, and the logic uses the State, Observer, Command, Facade and Strategy patterns.

<p>
<img src="assets/badges/java.svg" alt="Java">
<img src="assets/badges/spring-boot.svg" alt="Spring Boot">
</p>

## Tech I work with

**Backend**

<p>
<img src="assets/badges/csharp.svg" alt="C#">
<img src="assets/badges/aspnet-core.svg" alt="ASP.NET Core">
<img src="assets/badges/ef-core.svg" alt="Entity Framework Core">
<img src="assets/badges/nodejs.svg" alt="Node.js">
<img src="assets/badges/express.svg" alt="Express">
<img src="assets/badges/python.svg" alt="Python">
<img src="assets/badges/fastapi.svg" alt="FastAPI">
<img src="assets/badges/java.svg" alt="Java">
<img src="assets/badges/spring-boot.svg" alt="Spring Boot">
</p>

**Frontend**

<p>
<img src="assets/badges/react.svg" alt="React">
<img src="assets/badges/typescript.svg" alt="TypeScript">
<img src="assets/badges/javascript.svg" alt="JavaScript">
<img src="assets/badges/redux.svg" alt="Redux Toolkit">
<img src="assets/badges/ionic.svg" alt="Ionic">
<img src="assets/badges/tailwind.svg" alt="Tailwind CSS">
</p>

**Databases**

<p>
<img src="assets/badges/sql-server.svg" alt="SQL Server">
<img src="assets/badges/postgresql.svg" alt="PostgreSQL">
<img src="assets/badges/mongodb.svg" alt="MongoDB">
</p>

**Cloud and tools**

<p>
<img src="assets/badges/docker.svg" alt="Docker">
<img src="assets/badges/github-actions.svg" alt="GitHub Actions">
<img src="assets/badges/azure.svg" alt="Azure">
<img src="assets/badges/aws.svg" alt="AWS">
<img src="assets/badges/oracle-cloud.svg" alt="Oracle Cloud">
<img src="assets/badges/vercel.svg" alt="Vercel">
<img src="assets/badges/git.svg" alt="Git">
<img src="assets/badges/jira.svg" alt="Jira">
<img src="assets/badges/sonarqube.svg" alt="SonarQube">
<img src="assets/badges/postman.svg" alt="Postman">
</p>

**Testing**

<p>
<img src="assets/badges/pytest.svg" alt="pytest">
<img src="assets/badges/vitest.svg" alt="Vitest">
<img src="assets/badges/xunit.svg" alt="xUnit">
<img src="assets/badges/testcontainers.svg" alt="Testcontainers">
</p>

I use Claude Code as a development tool: I define the requirements, then review and test what it produces.

## Get in touch

Have an opening, or want to ask how I solved something? Write to me at [xeriousuy@gmail.com](mailto:xeriousuy@gmail.com).

*¿Preferís leerlo en español? Está todo en [eduardomonzon.dev](https://eduardomonzon.dev/es).*
