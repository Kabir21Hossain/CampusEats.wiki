<div align="center">

# 🧪 Testing & Continuous Integration Guide

![Jest](https://img.shields.io/badge/Jest-Test%20Runner-C21325?style=for-the-badge&logo=jest&logoColor=white)
![RTL](https://img.shields.io/badge/React%20Testing%20Library-UI%20Tests-E33332?style=for-the-badge&logo=testinglibrary&logoColor=white)
![Supertest](https://img.shields.io/badge/Supertest-API%20Tests-2E9E5B?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

</div>

---

This page documents the testing strategy and CI/CD pipeline for **Hungry_JU**.

> 🧰 **Tech Stack:** HTML, Tailwind CSS, JavaScript, React.js, Next.js, Node.js, Express.js, Database

---

## 📖 1. Overview

To keep Hungry_JU reliable as it grows, every piece of code (frontend components, backend routes, API endpoints) should be covered by automated tests, and those tests should run automatically on every push/PR via GitHub Actions. This catches bugs before they reach `main`.

---

## 🛠️ 2. Tools Used & Why

| Layer | Tool | Why This Tool |
|-------|------|---------------|
| Frontend (React/Next.js) | Jest + React Testing Library (RTL) | Jest is the test runner/assertion engine — fast, zero-config with Next.js, has built-in mocking. RTL tests components the way a real user interacts with them (clicking buttons, reading text on screen) instead of testing internal implementation details, which makes tests less brittle when you refactor code. |
| Backend (Node/Express logic) | Jest | Same runner used across the whole stack, so you don't need to learn/maintain two testing frameworks. Good for testing pure functions, controllers, and business logic in isolation. |
| API (Express routes) | Supertest | Lets you send fake HTTP requests (GET/POST/PUT/DELETE) directly to your Express app in-memory — no need to actually start a server on a port. Pairs naturally with Jest for assertions. |
| CI/CD | GitHub Actions | Free for public repos, lives inside your GitHub repo (no external service to configure), and automatically runs your test suite on every push or pull request. Blocks bad code from being merged. |

> 💡 **In short:** Jest = the engine that runs tests everywhere. RTL = simulates real user behavior on UI. Supertest = simulates real HTTP calls on your API. GitHub Actions = runs all of this automatically so no one has to remember to test manually.

---

## 📦 3. Installation

Run these in your project root (or separately in `/frontend` and `/backend` if the repo is split):

```bash
# Frontend (Next.js/React)
npm install --save-dev jest @testing-library/react @testing-library/jest-dom @testing-library/user-event jest-environment-jsdom

# Backend/API (Express)
npm install --save-dev jest supertest
```

Add a test script to `package.json`:

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
```

If using Next.js, create `jest.config.js` in the project root:

```js
const nextJest = require('next/jest')

const createJestConfig = nextJest({
  dir: './',
})

const customJestConfig = {
  testEnvironment: 'jest-environment-jsdom',
  setupFilesAfterEach: ['<rootDir>/jest.setup.js'],
  moduleDirectories: ['node_modules', '<rootDir>/'],
}

module.exports = createJestConfig(customJestConfig)
```

Create `jest.setup.js`:

```js
import '@testing-library/jest-dom'
```

---

## ⚛️ 4. How to Use — Frontend Example (Jest + RTL)

Suppose you have a `MenuCard.jsx` component that shows a food item and an "Add to Cart" button.

**`components/MenuCard.jsx`**

```jsx
export default function MenuCard({ name, price, onAdd }) {
  return (
    <div>
      <h3>{name}</h3>
      <p>${price}</p>
      <button onClick={onAdd}>Add to Cart</button>
    </div>
  )
}
```

**`components/MenuCard.test.jsx`**

```jsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import MenuCard from './MenuCard'

describe('MenuCard', () => {
  it('renders the food name and price', () => {
    render(<MenuCard name="Beef Burger" price={9} onAdd={() => {}} />)
    expect(screen.getByText('Beef Burger')).toBeInTheDocument()
    expect(screen.getByText('$9')).toBeInTheDocument()
  })

  it('calls onAdd when the button is clicked', async () => {
    const handleAdd = jest.fn()
    render(<MenuCard name="Beef Burger" price={9} onAdd={handleAdd} />)

    await userEvent.click(screen.getByText('Add to Cart'))

    expect(handleAdd).toHaveBeenCalledTimes(1)
  })
})
```

Run it with:

```bash
npm test
```

---

## 🖥️ 5. How to Use — Backend Logic Example (Jest)

**`utils/calculateTotal.js`**

```js
function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price * item.qty, 0)
}

module.exports = calculateTotal
```

**`utils/calculateTotal.test.js`**

```js
const calculateTotal = require('./calculateTotal')

describe('calculateTotal', () => {
  it('returns 0 for an empty cart', () => {
    expect(calculateTotal([])).toBe(0)
  })

  it('sums price * quantity correctly', () => {
    const items = [
      { price: 10, qty: 2 },
      { price: 5, qty: 1 },
    ]
    expect(calculateTotal(items)).toBe(25)
  })
})
```

---

## 🌐 6. How to Use — API Example (Supertest)

Suppose you have an Express app exposing `GET /api/menu`.

**`app.js`**

```js
const express = require('express')
const app = express()

app.get('/api/menu', (req, res) => {
  res.status(200).json([
    { id: 1, name: 'Beef Burger', price: 9 },
    { id: 2, name: 'Chicken Wrap', price: 7 },
  ])
})

module.exports = app
```

**`app.test.js`**

```js
const request = require('supertest')
const app = require('./app')

describe('GET /api/menu', () => {
  it('returns 200 and a list of menu items', async () => {
    const res = await request(app).get('/api/menu')

    expect(res.statusCode).toBe(200)
    expect(Array.isArray(res.body)).toBe(true)
    expect(res.body[0]).toHaveProperty('name')
  })
})
```

> **Note:** `app.js` must export the Express `app` (not call `app.listen()` inside it) so Supertest can hit it in-memory without needing a real port.

---

## 🚀 7. GitHub Actions CI Pipeline

### Pipeline flow

```
Push / Pull Request → GitHub Actions triggers →
Checkout code → Install dependencies →
Run test suite → Report Pass/Fail status on the PR
```

### Setup

Create the file: `.github/workflows/test.yml`

```yaml
name: Run Tests

on:
  push:
    branches: [ main, dev ]
  pull_request:
    branches: [ main, dev ]

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20.x]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test -- --coverage

      - name: Upload coverage report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
```

**If your repo has separate `/frontend` and `/backend` folders**, use this version instead so each is installed and tested independently:

```yaml
name: Run Tests

on:
  push:
    branches: [ main, dev ]
  pull_request:
    branches: [ main, dev ]

jobs:
  frontend-tests:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./frontend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20.x
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json
      - run: npm install
      - run: npm test

  backend-tests:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20.x
          cache: 'npm'
          cache-dependency-path: backend/package-lock.json
      - run: npm install
      - run: npm test
```

### Enforce passing checks before merge

In your GitHub repo:

1. Go to **Settings → Branches → Branch protection rules**.
2. Add a rule for `main` (and `dev` if used).
3. Enable **"Require status checks to pass before merging"**.
4. Select the `test` (or `frontend-tests` / `backend-tests`) check(s).

Now no one can merge a PR into `main` unless the CI tests pass.

---

## ✅ 8. Best Practices

- **Run tests locally before pushing** — `npm test` — so CI failures are rare, not routine.
- **Keep frontend and backend tests separate** (different folders/configs) so they can run and fail independently.
- **Use `describe`/`it` blocks** to group related tests and keep output readable.
- **Mock external calls** (database, third-party APIs) in unit tests; save real integration tests for a separate suite.
- **Require passing checks before merge** — enforced via branch protection, not just convention.
- **Check code coverage periodically** with `npm test -- --coverage` to spot untested areas, but don't chase 100% blindly — prioritize critical logic (cart totals, auth, payments).

---

## 🏁 9. Conclusion

Hungry_JU's testing stack — **Jest** for running tests, **React Testing Library** for frontend component behavior, **Supertest** for API endpoints, and **GitHub Actions** for automation — gives the team a reliable, industry-standard workflow: every push is automatically tested, and broken code is caught before it reaches `main`.
