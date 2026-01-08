# QA API Testing (Postman + Newman)

## Project Overview
This repository demonstrates API testing fundamentals using **Postman** for authoring tests and **Newman** for CLI execution. The goal is to show practical QA skills: validating responses, negative testing, and producing a repeatable test run that can be executed by a recruiter or hiring team.

## Target API
This project is designed to run against a public demo API. By default, it targets **JSONPlaceholder**:
- Base URL: `https://jsonplaceholder.typicode.com`

(You can swap the environment base URL to any REST API with similar resources.)

## What’s Included
- A Postman collection with:
  - Status code assertions
  - Response shape checks
  - Negative tests (invalid IDs / invalid methods)
- A Postman environment file (base URL variable)
- Newman run instructions
- A sample HTML report artifact

## How to Run

### 1) Import into Postman
Import:
- `postman-collection/api-tests.postman_collection.json`
- `environments/test-env.postman_environment.json`

Select the environment: **QA Demo - JSONPlaceholder**

### 2) Run in Postman
Run the collection and review:
- Passed assertions
- Failed assertions (if you intentionally break the baseUrl or endpoint)

### 3) Run with Newman (CLI)
Install Newman:
```bash
npm install -g newman
npm install -g newman-reporter-htmlextra
```

Run:
```bash
newman run postman-collection/api-tests.postman_collection.json \
  -e environments/test-env.postman_environment.json \
  -r cli,htmlextra \
  --reporter-htmlextra-export newman/report.html
```

Open `newman/report.html` in a browser.

## Test Design Notes (Why These Tests)
- Focus is on **contract checks** (status codes + response shape) and **failure modes**
- Coverage is intentionally small and high-signal (not “100 endpoints”)

## Limitations
- JSONPlaceholder is a public demo API; data is not guaranteed to be stable.
- This repo validates response shapes and typical REST behaviors; it does not cover auth flows.
