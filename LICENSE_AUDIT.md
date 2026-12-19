# SWE 311 – LAB EXERCISE 1.1

## LICENSE COMPLIANCE AUDIT & SPDX INTEGRATION

### 1. Objective

To audit project dependencies for licence compatibility and enforce machine-readable compliance using SPDX headers.

### 2. Project Setup

A Node.js project named `swe311-lab01` was created using:

```bash
npm init -y
```

The following dependencies were installed:

```bash
npm install express lodash mysql2
```

### 3. Dependency Licence Audit

The licence audit was performed using:

```bash
npx license-checker --summary
```

#### Results

| Licence      | Number of packages |
| ------------ | -----------------: |
| MIT          |                 69 |
| ISC          |                  5 |
| Apache-2.0   |                  1 |
| BSD-3-Clause |                  1 |
| **Total**    |             **76** |

### 4. Licence Compatibility Matrix

| Licence    | GPLv3                           | AGPLv3                     |
| ---------- | ------------------------------- | -------------------------- |
| MIT        | Compatible                      | Compatible                 |
| Apache-2.0 | Compatible with conditions      | Compatible with conditions |
| GPLv3      | Compatible                      | Compatible                 |
| AGPLv3     | Generally compatible with GPLv3 | Compatible                 |

### 5. Compatibility Analysis

MIT, ISC, Apache-2.0 and BSD-3-Clause are permissive licences that generally allow commercial use and redistribution subject to their respective conditions.

AGPL-3.0 is a strong copyleft licence. When distributing a covered combined work, the organisation must comply with its source-code availability and other licence requirements.

A proprietary closed-source distribution may therefore conflict with AGPL-3.0 obligations.

### 6. SPDX Integration

An SPDX identifier was added to the JavaScript source file:

```javascript
// SPDX-License-Identifier: Apache-2.0
```

The project also contains a LICENSE file and a NOTICE file.

### 7. Conclusion

The dependency licence audit was successfully performed. Four licence categories were identified, and an SPDX identifier was added to the source file.

The project now contains the basic licence documentation required for the laboratory exercise.

### 8. Git Repository

Repository URL: .https://github.com/Vessel-driod/swe311-lab01.git
