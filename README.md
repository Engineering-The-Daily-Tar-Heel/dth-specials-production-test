# DTH Special Editions

A starter application for developing interactive journalism and
digital special editions at The Daily Tar Heel.

This project uses React, TypeScript, and Vite. Hosting, deployment,
and cloud infrastructure are managed by the DTH Engineering Desk.

## Getting Started

### Prerequisites

Install the following tools:

- Git
- Node.js 22 (latest available patch release)
- npm
- A code editor such as VS Code
- A GitHub account

You do not need an AWS account or AWS credentials.

### 1. Accept your repository invitation

The Engineering Lead will assign you to a special edition and
send you a GitHub repository invitation.

Accept the invitation before attempting to contribute.

### 2. Clone your assigned repository

```bash
git clone <your-project-repository-url>
cd <your-project-repository>
```

Use the repository assigned to your special edition, not the
original starter template.

### 3. Install dependencies

```bash
npm ci
```

### 4. Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

http://localhost:5173

Changes to your source files will automatically appear in the
development environment.

## Project Structure

```text
.
├── src/                   # React components, styles, and logic
├── public/                # Static assets
├── .github/workflows/     # Automated validation and deployment
├── index.html
├── package.json
├── package-lock.json
└── vite.config.ts
```

Developers should primarily work within `src/` and `public/`.

Do not modify deployment workflows or publishing configuration
without consulting the Engineering Lead.

## Development Workflow

The main branch is protected because changes merged into it
are automatically published to the live website.

### 1. Update your local repository

```bash
git switch main
git pull
```

### 2. Create a feature branch

```bash
git switch -c feature/story-layout
```

Use a descriptive branch name that reflects your changes.

### 3. Develop and validate your changes

Run the application locally:

```bash
npm run dev
```

Before committing, check your code:

```bash
npm run lint
npm run build
```

The build command also performs TypeScript type checking.

### 4. Commit and push

```bash
git add .
git commit -m "Add interactive story layout"
git push -u origin feature/story-layout
```

### 5. Open a pull request

Visit your project repository on GitHub and open a pull request
from your feature branch into `main`.

Your pull request should describe:

- What changed
- Why the change was made
- How it was tested
- Screenshots, if the visual appearance changed

Request a review from another authorized engineer.

## Continuous Integration

Every pull request targeting `main` triggers automated validation
through GitHub Actions.

The validation process:

1. Installs project dependencies.
2. Runs lint checks.
3. Performs TypeScript type checking.
4. Builds the production application.

All required checks must pass before a pull request can be merged.

At least one approving review is also required, and outstanding
review conversations must be resolved.

If validation fails, inspect the workflow logs in the GitHub
Actions tab, fix the issue, and push another commit.

## Publishing

After an approved pull request is merged into `main`,
GitHub Actions automatically:

1. Builds the production application.
2. Authenticates securely with AWS.
3. Uploads the website files.
4. Makes the updated website available through CloudFront.

You do not need to upload files manually.

Updates may take approximately one minute or longer to appear
because of caching.

The Engineering Lead will provide your project's publishing URL.

## Editorial and Security Guidelines

- Never publish confidential, unfinished, or embargoed journalism
  without editorial approval.
- Remember that merging into `main` triggers public deployment.
- If your repository is public, feature branches and source files
  are publicly visible too.
- Never commit passwords, access tokens, credentials, or sensitive
  personal information.
- Do not place unpublished sensitive content in public assets.
- Do not attempt to bypass branch protection or deployment controls.
- Use project-relative asset imports or Vite's base URL when
  referencing public assets. Projects are hosted under individual
  URL paths rather than at the domain root.

## Available Commands

| Command | Description |
| --- | --- |
| `npm ci` | Install locked project dependencies |
| `npm run dev` | Start the local development server |
| `npm run lint` | Check code quality |
| `npm run build` | Type-check and build the application |
| `npm run preview` | Preview a production build locally |

## Troubleshooting

### Dependencies are missing

Run:

```bash
npm ci
```

### My pull request cannot merge

Check whether:

- The required CI checks passed.
- Another developer approved the pull request.
- Your branch is up to date with `main`.
- Review conversations have been resolved.

### My website hasn't updated

Check the deployment workflow in the GitHub Actions tab.

If deployment succeeded, allow time for cached content to expire.

### Deployment failed

Inspect the workflow logs.

If the problem involves AWS authentication, permissions,
deployment configuration, or hosting, contact the Engineering
Lead or Platform Engineering team.

## Support

Contact the DTH Engineering Lead through the Engineering
Desk's designated communication channel for:

- Repository access
- Deployment failures
- Infrastructure issues
- Publication coordination
- Questions about the platform

When reporting an issue, include the repository name, relevant
pull request or workflow link, and any error messages.

---

Maintained by The Daily Tar Heel Engineering Desk.