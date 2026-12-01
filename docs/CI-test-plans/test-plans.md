# EngiCare test plan

## Pull request checks

EngiCare CI runs on pull requests to `main` and on pushes to `main`. The backend and frontend jobs run independently.

| Job | Environment | Check |
| --- | --- | --- |
| Backend tests | Java 25, Maven wrapper | `bash ./mvnw --batch-mode verify` compiles, runs the committed tests, and packages Spring Boot. The MySQL skeleton uses a disposable MySQL 8.0.46 service. The newer H2 backend uses its in-memory database when H2 is present. |
| Frontend lint and build | Node 24, `FrontEnd/` | `npm ci` installs locked dependencies, `npm run lint` checks the source, and `npm run build` checks TypeScript and creates the bundle. |

The jobs use temporary test credentials. CI does not connect to the shared Supabase database.

## Manual integration checks

Run these checks when the backend and the React integration are both available in the version under review. Record the branch or commit and the database used.

| Check | Expected result |
| --- | --- |
| Register, register again with the same email, then log in | HTTP 201, 400, and 200 respectively. A valid login can access the JWT-protected profile. |
| Submit a report from React and reopen it | The report appears under My Reports with its reference and initial status. |
| Assign the report, add a comment, and resolve it | An admin can assign it. The assigned technician can update its status. The reporter sees the update and timeline. |
| Open a report or its photo from an unrelated account | Access is denied. |
| Restart against PostgreSQL after integration | Previously saved accounts and reports are still available. Confirm photos through the agreed persistent storage setup. |

## Frontend tests and coverage

The initial required frontend checks are lint and build. Add a browser smoke test for sign-in and report submission once the integrated frontend is on the branch under test.

There is no numeric coverage gate in this first workflow. The team should agree on a target after measuring a baseline. Prioritize authentication, report access, and status changes when expanding automated coverage.

## Evidence for issue #13

- Link the pull request and the GitHub Actions run for its final commit.
- Add a screenshot of both passing jobs under `docs/ci/` once the PR run is green.
- Record the test-plan review and merge in the issue. Label any manual evidence with its database and commit.
