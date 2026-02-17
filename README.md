# AI Software Engineer Assignment (TS)

This repository demonstrates setting up a small TypeScript project, reproducing a bug in the HttpClient, applying a minimal fix, and running tests locally and in Docker.

## Project Setup

1. **Initialize project**

```bash
npm init -y
```

2. **Install development dependencies**

```bash
npm install --save-dev vitest typescript @types/node
```

- vitest → test runner

- typescript → TS compiler

- @types/node → Node.js types

3. **Initialize TypeScript**

```bash
npx tsc --init
```

tsconfig.json settings:

```bash
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "Node",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}
```

4. **Add test script in package.json:**

```bash
"scripts": {
  "test": "vitest"
}
```

### Running Tests Locally

```bash
npm test
```

- Initially, one test fails (plain object token) → reproduces the bug

- After applying the fix in httpClient.ts, all tests pass

### Docker Setup

Dockerfile:

```bash
FROM node:20-alpine
WORKDIR /app
COPY package.json ./
RUN npm install
COPY . .
CMD ["npm", "test"]
```

Build and run:

```bash
docker build -t ai-assignment .
docker run --rm ai-assignment
```

- Tests run automatically in a clean CI-style container

## Notes

- Dependencies are pinned in package.json (no ^ or ~)

- package-lock.json is not committed

- Minimal fix applied to handle all invalid token cases

- Tests cover valid, missing, and plain object tokens
