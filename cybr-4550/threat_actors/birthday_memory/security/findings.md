# Findings Register — Birthday Memory Security Assessment

| ID | Title | Severity | CVSS Vector | Score | Affected Component | Status |
|----|-------|----------|-------------|-------|---------------------|--------|
| F-01 | Broken Access Control - Missing Authentication on All Endpoints | Critical | AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H | 9.8 | server/src/routes.js (all routes) | Confirmed Vulnerable |
| F-02 | Permissive CORS Configuration (Wildcard Origin) | High | AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N | 8.1 | server/src/index.js (cors() call) | Confirmed Vulnerable |
| F-03 | Vulnerable Dependency - proxy-addr IP Spoofing | Critical | N/A (third-party CVE, see NVD) | 9.1 | server (transitive via express) | Confirmed Vulnerable |
| F-04 | Vulnerable Dependency - body-parser DoS | High | N/A (third-party CVE, see NVD) | 7.5 | server (transitive via express) | Confirmed Vulnerable |
| F-05 | Vulnerable Dependency - qs DoS | Moderate | N/A (third-party CVE, see NVD) | 5.3 | server (transitive) | Confirmed Vulnerable |
| F-06 | Vulnerable Dependency - vite dev-server issues (6 CVEs) | High | N/A (third-party CVE, see NVD) | 7.0 | client (vite 8.3.x) | Confirmed Vulnerable |
| F-07 | Vulnerable Dependency - source-map-js event-loop DoS | High | N/A (third-party CVE, see NVD) | 7.5 | client (transitive via vite) | Confirmed Vulnerable |
| F-08 | Missing Security Headers (no Helmet) | Medium | AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N | 5.3 | server/src/index.js | Confirmed Vulnerable |
| F-09 | Hardcoded DB Credentials and Unencrypted DB Transport | Medium | AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N | 7.5 | docker-compose.yml / server/src/db.js | Confirmed Vulnerable |
| F-10 | SQL Injection via search parameter | N/A | N/A | N/A | server/src/routes.js (GET /) | Tested - Not Vulnerable |
| F-11 | Information Disclosure via 404/Error Handler | N/A | N/A | N/A | server/src/index.js | Tested - Not Vulnerable |
| F-12 | Server-Side Request Forgery | N/A | N/A | N/A | N/A | Not Applicable |

## Notes
- F-03 through F-07 are third-party CVEs identified via `npm audit`; their CVSS scores are as published by NVD/npm's advisory database, not independently constructed vectors.
- F-10/F-11/F-12 are negative results, included per the assignment's requirement that negative results be documented and graded.
- Full narrative writeups for each finding, including reproduction steps and business impact, are in `Birthday_Memory_Security_Assessment.pdf`.
