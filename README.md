# RG Foundations Website

Welcome to the RG Foundations website repository! This project contains the official website for RG Foundations, an alternative educational setting that provides individualized instruction and support for students with special needs.

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Technology Stack](#-technology-stack)
- [Prerequisites](#-prerequisites)
- [Getting Started](#-getting-started)
- [Available Commands](#-available-commands)
- [Project Structure](#-project-structure)
- [Development Workflow](#-development-workflow)
- [Best Practices](#-best-practices)
- [CI/CD Pipeline](#-cicd-pipeline)
- [Deployment](#-deployment)
- [Updating Dependencies](#-updating-dependencies)
- [Troubleshooting](#-troubleshooting)

## 🎯 Project Overview

This is a single-page Angular application that serves as the public-facing website for RG Foundations. The home page (`/`) provides information about:

- The school's philosophy and mission
- Academic programs and curriculum
- Team members and staff
- Tuition and fees
- Contact information and enrollment inquiries

A separate donation page at `/donate` presents The Friends of RG Foundations, Inc., the non-profit that supports children on the autism spectrum.

The website is built with Angular 22 using standalone components and UIKit for styling and responsive design.

## 🛠 Technology Stack

- **Framework**: Angular 22
- **Language**: TypeScript 6
- **Styling**: SCSS with UIKit framework
- **Icons**: Font Awesome
- **Backend/Hosting**: Firebase Hosting, with Firebase Performance Monitoring via `@angular/fire`
- **Build Tool**: Angular CLI 22 (`@angular/build`)
- **Testing**: Vitest (Angular unit-test builder, jsdom)
- **Linting**: ESLint (Angular ESLint)
- **Code Formatting**: Prettier, with a Husky pre-commit hook that formats staged files and runs lint

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: Version 24.15 or later (CLI 22 requires `^22.22.3 || ^24.15.0 || >=26`)
- **npm**: Version 11 (comes with Node.js 24)
- **Git**: For version control
- **Angular CLI**: Version 22 (installed via npm)

To check your installed versions:

```bash
node --version
npm --version
git --version
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd rgfoundations-web
```

### 2. Install Dependencies

```bash
npm ci
```

This installs the exact versions in `package-lock.json` and runs the `postinstall` script, which sets up the Husky Git hooks.

### 3. Start the Development Server

```bash
npm start
```

Open `http://localhost:4200/` in your browser. The app reloads automatically whenever you change source files.

## 📜 Available Commands

### Development

| Command            | Description                                               |
| ------------------ | --------------------------------------------------------- |
| `npm start`        | Starts the development server on `http://localhost:4200/` |
| `npm run ng serve` | Alternative way to start the dev server                   |
| `npm run lint`     | Runs ESLint to check for code quality issues              |

### Building

| Command              | Description                                          |
| -------------------- | ---------------------------------------------------- |
| `npm run build`      | Builds the project for development                   |
| `npm run build:prod` | Builds the project for production with optimizations |

Production builds include:

- AOT (Ahead-of-Time) compilation
- File minification and optimization
- Tree shaking to remove unused code
- Source map generation disabled
- Output hashing for cache busting

### Testing

| Command    | Description                       |
| ---------- | --------------------------------- |
| `npm test` | Runs unit tests once using Vitest |
| `ng test`  | Runs tests in watch mode          |

Tests run in Node with a jsdom DOM, so no browser is needed. Spec files live next to the code they test (`*.spec.ts`) and use Vitest globals (`describe`, `it`, `expect`).

### Code Quality

| Command                 | Description                                              |
| ----------------------- | -------------------------------------------------------- |
| `npm run pretty:staged` | Formats staged files with Prettier (runs on pre-commit)  |
| `npm run lint`          | Lints TypeScript and template files (runs on pre-commit) |

### Code Generation

The Angular CLI provides powerful code generation tools:

```bash
# Generate a new standalone component
ng generate component features/my-feature

# Generate a new service
ng generate service services/my-service

# Generate other artifacts
ng generate directive|pipe|guard|interface|enum <name>
```

## 📁 Project Structure

```
rgfoundations-web/
├── src/
│   ├── app/
│   │   ├── app.component.ts        # Root component (home page content)
│   │   ├── app.component.html      # Root template
│   │   ├── app.component.scss      # Root component styles
│   │   ├── app.component.spec.ts   # Root component tests
│   │   ├── app-routing.module.ts   # Route definitions (`/donate`)
│   │   └── features/
│   │       └── friends-of-rg/      # Donation page component
│   ├── assets/
│   │   ├── img/                    # Images and graphics
│   │   └── favicon/                # Favicon files
│   ├── environments/
│   │   ├── environment.ts          # Development environment config
│   │   └── environment.prod.ts     # Production environment config
│   ├── index.html                  # Main HTML entry point
│   ├── main.ts                     # Application bootstrap (bootstrapApplication)
│   ├── styles.scss                 # Global styles
│   ├── polyfills.ts                # Browser polyfills (zone.js)
│   └── test.ts                     # Test setup (zone.js/testing)
├── .github/workflows/node.js.yml   # CI/CD pipeline
├── angular.json                    # Angular CLI configuration
├── eslint.config.js                # ESLint configuration
├── firebase.json                   # Firebase hosting configuration
├── package.json                    # Dependencies and scripts
├── tsconfig.json                   # Base TypeScript configuration
├── tsconfig.app.json               # App build TypeScript configuration
├── tsconfig.spec.json              # Test TypeScript configuration
└── README.md                       # This file
```

## 💻 Development Workflow

### Making Changes

1. **Create a feature branch**:

   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** in the relevant component/service files

3. **Test locally**:

   ```bash
   npm start
   ```

4. **Run linting**:

   ```bash
   npm run lint
   ```

5. **Commit your changes**:

   ```bash
   git add .
   git commit -m "Description of changes"
   ```

   Note: The Husky pre-commit hook formats staged files with Prettier and runs `npm run lint`. Fix any lint errors before committing; don't bypass the hook.

6. **Push to remote**:
   ```bash
   git push origin feature/your-feature-name
   ```

### Working with Styles

- **Component-specific styles**: Add to `*.component.scss` files
- **Global styles**: Add to `src/styles.scss`
- **UIKit classes**: Use UIKit utility classes directly in templates
- **Responsive design**: Use SCSS media queries in component stylesheets

Example responsive pattern:

```scss
@media screen and (max-width: 768px) {
  .my-component {
    // Mobile styles
  }
}
```

### UIKit Breakpoints

The project uses UIKit's standard breakpoints:

- **Small (s)**: ≥ 640px
- **Medium (m)**: ≥ 960px
- **Large (l)**: ≥ 1200px
- **XLarge (xl)**: ≥ 1600px

## ✅ Best Practices

### Code Style

1. **Use TypeScript types**: Always define types for variables and function parameters
2. **Follow Angular style guide**: Use the official [Angular Style Guide](https://angular.dev/style-guide)
3. **Component structure**: Keep templates, styles, and logic in separate files
4. **Naming conventions**:
   - Components: `kebab-case` for files, `PascalCase` for classes
   - Services: `kebab-case.service.ts`
   - Use descriptive, meaningful names

### HTML/Templates

1. **Accessibility**: Always include `alt` attributes for images
2. **Semantic HTML**: Use appropriate HTML5 elements
3. **UIKit classes**: Leverage UIKit's responsive classes (`@s`, `@m`, `@l`)
4. **Keep templates clean**: Move complex logic to the component class

### SCSS/Styling

1. **Mobile-first**: Write base styles for mobile, then add media queries for larger screens
2. **Use CSS variables**: For colors and repeated values
3. **Scope styles**: Component styles are scoped by default, use this to your advantage
4. **Avoid `!important`**: Use specificity correctly instead

### Performance

1. **Lazy loading**: Consider splitting large modules
2. **Image optimization**: Compress images before adding to `assets/img/`
3. **Bundle size**: Monitor build output and avoid large dependencies
4. **Change detection**: Components use `OnPush` (the Angular 22 default, enforced by lint). Keep state that changes after the first render in signals so the view updates.

### Git

1. **Commit messages**: Write clear, descriptive commit messages
2. **Small commits**: Make focused commits that address one concern
3. **Pull before push**: Always pull latest changes before pushing
4. **Code review**: Have another developer review significant changes

## 🔄 CI/CD Pipeline

### Overview

This project uses **GitHub Actions** for continuous integration and continuous deployment. The pipeline automatically builds, tests, and deploys the application to ensure code quality and streamline releases.

### Pipeline Workflow

The CI/CD pipeline is defined in `.github/workflows/node.js.yml` and consists of two main jobs:

#### 1. Build and Test Job

**Triggers:**

- Push to `main` branch
- Pull requests targeting `main` branch

**Steps:**

1. Checkout code from repository
2. Set up Node.js 24.x environment
3. Install dependencies with `npm ci` (clean install)
4. Build the project
5. Run unit tests with Vitest

**Environment:**

- Runs on: `ubuntu-24.04`
- Node.js version: `24.x`

This job ensures that:

- All dependencies install correctly
- The code compiles without errors
- All unit tests pass
- No regressions are introduced

#### 2. Deploy to Production Job

**Triggers:**

- Only runs on `main` branch (after successful build/test)
- Requires the build job to complete successfully

**Steps:**

1. Checkout code from repository
2. Set up Node.js 24.x environment
3. Install dependencies with `npm ci`
4. Build production-optimized bundle (`npm run build:prod`)
5. Deploy to Firebase Hosting using official Firebase action

**Deployment Details:**

- Target: Firebase Hosting (live channel)
- Project ID: `rgfoundations`
- Automated deployment with zero downtime
- DNS automatically updated

### Required Secrets

The following GitHub secrets must be configured in the repository settings:

| Secret Name                              | Description                          | Usage                                  |
| ---------------------------------------- | ------------------------------------ | -------------------------------------- |
| `GITHUB_TOKEN`                           | Automatically provided by GitHub     | Repository access for actions          |
| `FIREBASE_SERVICE_ACCOUNT_RGFOUNDATIONS` | Firebase service account credentials | Authentication for Firebase deployment |

**To configure Firebase secret:**

1. Generate a service account key in Firebase Console
2. Add it to GitHub repository secrets at: `Settings > Secrets and variables > Actions`

### Branch Protection

The `main` branch should have the following protections enabled:

- ✅ Require pull request reviews before merging
- ✅ Require status checks to pass (CI build/test)
- ✅ Require branches to be up to date before merging
- ✅ Include administrators in restrictions

### CI/CD Best Practices

1. **Always create pull requests**: Never push directly to `main`
2. **Wait for CI to complete**: Ensure all checks pass before merging
3. **Review build logs**: Check for warnings or deprecation notices
4. **Monitor deployments**: Verify successful deployment in Firebase Console
5. **Test in preview**: Use Firebase preview channels for testing before production

### Local CI Simulation

You can simulate the CI pipeline locally before pushing:

```bash
# Clean install dependencies (like CI does)
npm ci

# Run build
npm run build

# Run tests
npm test

# Build production bundle
npm run build:prod
```

### Deployment Environments

| Environment           | Trigger              | URL                       | Purpose                 |
| --------------------- | -------------------- | ------------------------- | ----------------------- |
| **Local Development** | Manual (`npm start`) | `http://localhost:4200/`  | Development and testing |
| **CI Build**          | Push/PR to main      | N/A                       | Automated testing       |
| **Production**        | Merge to main        | Firebase Hosting live URL | Public website          |

### Pipeline Status

You can check the status of CI/CD pipelines:

1. **In GitHub**: Navigate to the "Actions" tab in the repository
2. **On Pull Requests**: Status checks appear at the bottom of each PR
3. **Badges**: Add a status badge to your README (optional):
   ```markdown
   ![CI](https://github.com/kartografer/rg-foundations-web/actions/workflows/node.js.yml/badge.svg)
   ```

### Troubleshooting CI/CD

**Build fails in CI but works locally:**

- Ensure you're using the correct Node.js version (24.15 or later)
- Run `npm ci` instead of `npm install` to match CI behavior
- Check for uncommitted changes to `package-lock.json`

**Tests pass locally but fail in CI:**

- Tests run in jsdom, not a real browser; avoid relying on layout, CSS or browser-only APIs
- Check for timing issues or race conditions in async tests
- Verify all test dependencies are in `package.json` (not globally installed)

**Deployment fails:**

- Verify Firebase service account secret is configured correctly
- Check Firebase project permissions
- Ensure production build completes successfully
- Review Firebase Console for quota or permission issues

## 🚀 Deployment

### Firebase Hosting

The site is configured for Firebase Hosting. To deploy:

1. **Build for production**:

   ```bash
   npm run build:prod
   ```

2. **Deploy to Firebase**:

   ```bash
   firebase deploy
   ```

Production deploys normally happen automatically from CI on merge to `main`. To test a build first, deploy it to a temporary preview channel:

```bash
npm run build:prod
firebase hosting:channel:deploy <channel-name>
```

Production builds inline Google Fonts CSS at build time, so `npm run build:prod` needs network access to `fonts.googleapis.com`.

## 🧰 Updating Dependencies

- Upgrade Angular-family packages together with `ng update`, for example `npx ng update @angular/core @angular/cli @angular/fire angular-eslint`. Angular packages pin each other's versions exactly, so single-package updates (including Dependabot PRs for one `@angular/*` package) usually fail `npm ci` with `ERESOLVE`.
- Never use `--force` or `--legacy-peer-deps`.
- `ng update` refuses to run with uncommitted changes, so commit after each step.
- Run `npm audit` after updating, and `npm audit fix` (without `--force`) for compatible fixes.

## 🔧 Troubleshooting

### Common Issues

**Issue**: `npm install` fails

- **Solution**: Delete `node_modules/`, then run `npm ci`. Keep `package-lock.json`; it holds the exact Angular versions that install together.
- Ensure you're using Node.js 24.15 or later and npm 11

**Issue**: Port 4200 already in use

- **Solution**: Kill the process using the port or specify a different port:
  ```bash
  ng serve --port 4201
  ```

**Issue**: Changes not reflecting in browser

- **Solution**: Hard refresh the browser (Ctrl+Shift+R or Cmd+Shift+R)
- Clear browser cache
- Restart the dev server

**Issue**: Build errors after updating dependencies

- **Solution**: Make sure all `@angular/*` packages share the same major version (`npm ls @angular/core @angular/compiler`). If they don't, update them together with `ng update` (see [Updating Dependencies](#-updating-dependencies)).

**Issue**: Husky hooks not running

- **Solution**: Run `npx husky install` manually after cloning

### Getting Help

- Check the [Angular Documentation](https://angular.dev)
- Review [UIKit Documentation](https://getuikit.com/docs/introduction)
- Use `ng help` for Angular CLI commands
- Check existing issues in the repository

## 📞 Support

For questions or issues related to this repository, please contact the development team or open an issue in the repository.

---

**Happy Coding! 🎉**
