# LocalApp

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 22.2.2.

## Reddit API configuration

Create a Reddit API app that supports the client-credentials OAuth flow. Copy `.env.example` to `.env` and set its `REDDIT_CLIENT_ID` and `REDDIT_CLIENT_SECRET`. Keep `.env` private; it is excluded from Git, and the credentials are used only by the local API server.

In PowerShell, copy the example file with:

```powershell
Copy-Item .env.example .env
```

Reddit posts load through the local server and refresh every five minutes. Reddit may not expose a public view count for every post, so the page only shows views when the API includes that value.

## Contact form email delivery

The contact form sends messages through Infomaniak SMTP (`mail.infomaniak.com`, port 465 with SSL) to `mail@timschweizer.ch`. Set `SMTP_USER=mail@timschweizer.ch` and `SMTP_APP_PASSWORD` to the password for that Infomaniak mailbox in `.env`. Keep `.env` private and never commit it. Restart `npm start` after changing `.env`.

The form reports success only after Infomaniak accepts the message. Replies go to the sender's email address.

## GitHub repositories

The portfolio loads the six most recently updated public repositories for `GITHUB_USERNAME` from the unauthenticated GitHub REST API. Set `GITHUB_USERNAME` in `.env` to use another account. Repository data refreshes every five minutes; no GitHub token is required.

## Development server

Run `npm run dev` to start both the Angular app and its local Reddit/GitHub API server. Open `http://localhost:4200/`. The Angular app reloads when its source files change.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

For static hosting, run:

```bash
npm run build:static
```

The static build is only the frontend. To keep the contact form, Reddit posts, and GitHub repositories working, deploy the complete application to a Node.js host. Infomaniak Starter Hosting does not run this Node.js API.

For a Node.js host, use Node.js 22.12 or newer, install dependencies with `npm ci`, build with `npm run build:static`, and start with `npm start`. The Node server serves both `dist/local-app/browser` and the `/api` endpoints on the port supplied by the host. Configure `SMTP_USER`, `SMTP_APP_PASSWORD`, and any Reddit credentials as environment variables in the hosting control panel. Do not put `.env` inside the public web directory.

For frontend-only static hosting, deploy the contents of `dist/local-app/browser`; API-backed features require a separately deployed API reachable under `/api`.

## Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
