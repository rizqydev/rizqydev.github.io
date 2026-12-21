---
title: 'How to Install and Configure SonarQube for a React TypeScript + Vitest Project'
description: 'Step-by-step guide to setting up SonarQube code quality analysis in a React TypeScript project using Vitest for test coverage.'
pubDate: '2026-12-16'
heroImage: '/blog-placeholder-1.jpg'
categories: ['react', 'typescript', 'vitest', 'sonarqube', 'testing', 'quality']
language: en
---

# How to Install and Configure SonarQube for a React TypeScript + Vitest Project

Integrating **SonarQube** into a React, TypeScript, and Vitest project ensures static code analysis, bug detection, and test coverage tracking. 

Here is the straightforward setup guide.

---

## 1. Configure Vitest for LCOV Coverage Reports

SonarQube consumes code coverage in **LCOV** format. First, install the Vitest coverage provider (usually `v8` or `istanbul`):

```bash
npm install --save-dev @vitest/coverage-v8
```

Update your `vitest.config.ts` to enable coverage generation in lcov format:

```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'lcov'],
      reportsDirectory: './coverage',
    },
  },
});
```

Add a test coverage script to your `package.json`:

```json
"scripts": {
  "test:coverage": "vitest run --coverage"
}
```

---

## 2. Create `sonar-project.properties`

Create a `sonar-project.properties` file in the root of your project directory:

```properties
# Unique project key and name
sonar.projectKey=my-react-ts-app
sonar.projectName=My React TS App
sonar.projectVersion=1.0.0

# Source and test directories
sonar.sources=src
sonar.tests=src
sonar.test.inclusions=src/**/*.test.ts,src/**/*.test.tsx,src/**/*.spec.ts,src/**/*.spec.tsx

# Exclude build artifacts and dependencies
sonar.exclusions=**/node_modules/**,**/dist/**,**/coverage/**,vite.config.ts

# TypeScript / JavaScript test coverage report path
sonar.javascript.lcov.reportPaths=coverage/lcov.info

# Source encoding
sonar.sourceEncoding=UTF-8
```

---

## 3. Install SonarScanner CLI

You can run the scanner via Docker or install the standalone SonarScanner CLI.

### Option A: Using Docker (Recommended, No Installation Needed)
```bash
docker run --rm \
  --volume "${PWD}:/usr/src" \
  sonarsource/sonar-scanner-cli \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.token=your_sonarqube_token
```

### Option B: Using Global npm package or local devDependency
```bash
npm install --save-dev sonarqube-scanner
```
Or run directly via `npx sonar-scanner`.

---

## 4. Run Analysis

1. Start your local SonarQube server (e.g., via Docker):
   ```bash
   docker run -d --name sonarqube -p 9000:9000 sonarqube:lts
   ```
2. Generate your test coverage report:
   ```bash
   npm run test:coverage
   ```
3. Run the SonarQube scanner with your authentication token:
   ```bash
   sonar-scanner \
     -Dsonar.host.url=http://localhost:9000 \
     -Dsonar.token=sqp_your_generated_token_here
   ```

---
