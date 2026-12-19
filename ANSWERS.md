# SWE 311 – Exercise 1: License Compliance Audit & SPDX Integration

## 1. Introduction

This exercise focuses on identifying software licenses used by project dependencies, reviewing license compatibility, and integrating SPDX license identifiers into the project.

The project uses Node.js and npm to manage its dependencies.

## 2. Project Setup

The project was initialized using:

```bash
npm init -y
```

The following dependencies were installed:

```bash
npm install express lodash mysql2
```

These packages were included to demonstrate dependency management and license auditing in a Node.js project.

## 3. License Audit

The license audit was performed using:

```bash
npx license-checker --summary
```

The audit reported the following license distribution:

| License      | Number of packages |
| ------------ | -----------------: |
| MIT          |                 69 |
| ISC          |                  5 |
| Apache-2.0   |                  1 |
| BSD-3-Clause |                  1 |
| **Total**    |             **76** |

The results show that most of the installed packages use permissive open-source licenses.

## 4. License Compliance

The audit identified MIT, ISC, Apache-2.0, and BSD-3-Clause licenses among the installed dependencies.

These licenses generally permit reuse and redistribution subject to their respective conditions. However, license obligations such as preserving copyright notices, license texts, and required attributions must still be observed.

The project includes a `LICENSE` file containing the Apache License 2.0 text and a `NOTICE` file for project notices.

## 5. SPDX Integration

An SPDX license identifier was added to the beginning of `index.js`:

```javascript
// SPDX-License-Identifier: Apache-2.0
```

This identifies the license under which the project source file is released.

## 6. Project Files

The project contains the following important files:

- `index.js` – Main JavaScript file containing the project code.
- `package.json` – Project metadata and dependency information.
- `package-lock.json` – Records the installed dependency versions.
- `LICENSE` – Contains the Apache License 2.0 text.
- `NOTICE` – Contains additional project notices.
- `LICENSE_AUDIT.md` – Documents the license audit and its findings.
- `ANSWER.md` – Contains the exercise report.
- `.gitignore` – Excludes `node_modules` from Git tracking.

The `node_modules` directory contains installed dependencies and is excluded from version control.

## 7. Conclusion

The exercise demonstrated how to install Node.js dependencies, inspect their licenses using `license-checker`, document license audit results, and add an SPDX license identifier to a source file.

The project also includes license documentation and is maintained in a GitHub repository.

**GitHub Repository:** https://github.com/Dera-ux/Sweng-lab-311
