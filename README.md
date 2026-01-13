# Socket GitHub Actions Scanning Demo

Demo repository for testing Socket's GitHub Actions ecosystem scanning.

## How to Use

1. Fork or clone this repo to your org
2. Create a PR that modifies the workflow to install a typosquat package
3. Socket will scan the workflow and flag the malicious package

## Test Case

Create a PR that changes the workflow to include:
```yaml
- run: npm install lodahs@0.0.1-security
```

Socket should detect `lodahs` as a typosquat of `lodash`.
