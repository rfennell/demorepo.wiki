[[_TOC_]]

---
This is more test that has been added to the end of the file
message: 'Append from Release - $(Release.ReleaseName)'Header
---
**Build Number**: 11906
**Build Trigger PR Number**: 1838

# Global list of WI (0)

# Global list of CS (1)
### Associated commits  (only shown if CS) 
* ** IDd5a0787034a7359b6ef5a5d670cdac89f8fb9a34**
  -  **Message:** Bump nanoid and mocha

Removes [nanoid](https://github.com/ai/nanoid). It&#x27;s no longer used after updating ancestor dependency [mocha](https://github.com/mochajs/mocha). These dependencies need to be updated together.


Removes &#x60;nanoid&#x60;

Updates &#x60;mocha&#x60; from 8.3.2 to 10.4.0
- [Release notes](https://github.com/mochajs/mocha/releases)
- [Changelog](https://github.com/mochajs/mocha/blob/master/CHANGELOG.md)
- [Commits](https://github.com/mochajs/mocha/compare/v8.3.2...v10.4.0)

---
updated-dependencies:
- dependency-name: nanoid
  dependency-type: indirect
  dependency-group: npm_and_yarn-security-group
- dependency-name: mocha
  dependency-type: direct:development
  dependency-group: npm_and_yarn-security-group
...

Signed-off-by: dependabot[bot] &lt;support@github.com&gt;
  -  **Commited by:** dependabot[bot]

---
Footer---
This is more test that has been added to the end of the file
message: 'Append from Release - $(Release.ReleaseName)'