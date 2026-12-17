# Shortlyx

**Keep the short link. Change where it goes.**

Shortlyx is a link management app in development. It’s designed for people who need to update a destination after sharing a short URL and see how many redirects each version received.

> **Project status** · The Spring Boot backend compiles and starts locally. Link management, analytics and the React dashboard are planned.

## One poster, three destination versions

Imagine a concert organizer has already printed 500 posters with the short link `/r/encore`. The ticket provider changes a week before the show. The organizer needs to send fans to the new ticket page without reprinting a single poster.

In Shortlyx, the organizer will be able to edit the destination and later restore an earlier one. Each change creates a new version, even when it points back to a familiar URL.

Here’s the expected result of four test requests to the same short link.

| Action | Version | Destination | Recorded redirects |
| --- | --- | --- | ---: |
| Publish the link | v1 | Ticket page A | 2 |
| Switch providers | v2 | Ticket page B | 1 |
| Restore the original page | v3 | Ticket page A | 1 |
| **Total** | | | **4** |

Keeping v1 and v3 separate lets the organizer compare traffic before and after the switch. A recorded redirect counts a request that Shortlyx logs and redirects. It tells us neither how many distinct people visited nor how many tickets they bought.

## MVP roadmap

- [x] Compile and start the Spring Boot backend locally.
- [ ] Add MySQL migrations and model links, destination versions and redirect events.
- [ ] Support signup and login with Spring Security and JWT.
- [ ] Let signed-in users create and list their own links.
- [ ] Serve public redirects at `/r/{code}` and record the version used for each request.
- [ ] Let owners edit destinations, view history and restore previous versions.
- [ ] Show recorded redirects per version in a React dashboard.
- [ ] Verify with MySQL integration tests that a second account cannot read private analytics or change another owner’s links.
- [ ] Package the app with Docker and run backend tests and the client build in GitHub Actions.

## Planned architecture

The Spring Boot API and the public redirect route will share one MySQL database. For each request, the server will resolve the active version once and use that same version for both the redirect target and the event record. This keeps the two consistent even if the owner edits the link during a visit.

| Component | Technology |
| --- | --- |
| Backend | Java, Spring Boot, Maven |
| Authentication | Spring Security, JWT |
| Persistence | Spring Data JPA, MySQL, Flyway |
| Dashboard | React, TypeScript, Tailwind CSS |
| Delivery | Docker, GitHub Actions |

## Run the backend locally

Install a JDK matching the Java version declared in `pom.xml`. Open PowerShell in the directory containing `pom.xml` and `mvnw.cmd`, then run the Maven Wrapper.

```powershell
.\mvnw.cmd clean compile
.\mvnw.cmd spring-boot:run
```

Look for `BUILD SUCCESS` after compilation and a `Started …Application` message in the startup log. Press `Ctrl+C` to stop the server.

## Author

David Waldstein
