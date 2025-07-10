# Welcome to the O-Replay Contribution Wiki

## Running and Deploying the Project

The project uses an [`.env`](/oreplay/oreplay-frontend/blob/main/.env) file that defines the `VITE_API_DOMAIN` constant.
Set this constant to your domain. For local development, you can use:

```
VITE_API_DOMAIN=http://localhost/
```

To start the project in **development mode**, run:

```bash
npm install
npm run dev
```

---

## Before You Commit

Please follow these steps before committing to this repository.

### Code Style Rules

We use a custom set of Prettier rules. You can **check** them with:

```bash
npm run format --check
```

To **automatically apply** the rules:

```bash
npm run format
```

### Linter Rules

To check for linting issues, run:

```bash
npm run lint
```

---

## Opening a Pull Request

### Continuous Integration Checks

We use CI to ensure that all tests pass. You can run them locally with:

```bash
npm run test
```

We also check that the project builds successfully. To verify this yourself:

```bash
npm run build
```

To preview the built project:

```bash
npm run preview
```

### Git History Guidelines

We require a **linear Git history** for all pull requests.
**Merge commits are not allowed** in this repository — please use rebase and fast-forward merge strategies.

