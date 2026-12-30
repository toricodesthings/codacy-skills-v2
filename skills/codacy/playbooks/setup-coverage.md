# Setup Codacy Coverage

Detect a repository's test framework and CI pipeline, add coverage report generation in a Codacy-supported format, and wire CI upload to Codacy.

References:
- [`../references/coverage-formats.md`](../references/coverage-formats.md) (supported formats by language)
- [`../references/coverage-upload.md`](../references/coverage-upload.md) (partial uploads, multi-module, multi-language, advanced flags)
- [`../references/glossary.md`](../references/glossary.md)

## Contents

- [Workflow](#workflow)
- [Coverage generation by stack](#coverage-generation-by-stack)
- [Codacy upload & CI snippets](#codacy-upload--ci-snippets)
- [Troubleshooting](#troubleshooting)

## Workflow

1. **Detect testing setup:** Identify languages, test frameworks (Jest, Vitest, Mocha/c8, pytest/coverage.py, JUnit/JaCoCo, `go test`, RSpec/SimpleCov, Coverlet, sbt-jacoco, PHPUnit, XCTest), existing coverage config, and existing reports (`lcov.info`, `cobertura.xml`, `jacoco*.xml`).
2. **Detect CI/CD pipeline:** Check `.github/workflows/*.yml`, `.gitlab-ci.yml`, `.circleci/config.yml`, `.travis.yml`, `bitbucket-pipelines.yml`, `Jenkinsfile`, `azure-pipelines.yml`. Inspect test steps, coverage generation, upload steps, and secrets.
3. **Report gap analysis & confirm plan:**
   - No tests → inform the user tests are needed first.
   - Tests exist, no coverage → add generation (below) + upload.
   - Coverage generated, no upload → add upload step.
   - Both exist but broken → jump to [Troubleshooting](#troubleshooting).
4. **Add coverage generation** (minimal config for the detected stack).
5. **Add Codacy upload step** after tests in CI. Remind the user to configure the CI secret (`CODACY_PROJECT_TOKEN` from Repository Settings > Coverage > Repository API Token; or account token `CODACY_API_TOKEN` + `CODACY_ORGANIZATION_PROVIDER` + `CODACY_USERNAME` + `CODACY_PROJECT_NAME`).
6. **Verify:** Validate CI YAML syntax and give the user the checklist: add secret, push, verify CI passes, verify upload logs, confirm coverage appears on Codacy.

Key requirements for PR coverage:
- Run and upload coverage on **every branch/push**, not only `main` or PRs (Codacy needs both PR head and common ancestor commit).
- Report file paths must be **relative to the repo root**.
- Multi-language repos need separate `-l <Language>` flags or partial uploads.

## Coverage generation by stack

| Stack | Minimal setup / command | Report |
| --- | --- | --- |
| JS/TS (Vitest) | Install `@vitest/coverage-v8`, set `test.coverage.reporter: ['lcov']`, run `vitest run --coverage` | `coverage/lcov.info` |
| JS/TS (Jest) | `collectCoverage: true`, `coverageReporters: ["lcov"]` | `coverage/lcov.info` |
| Python (pytest) | `pip install pytest-cov && pytest --cov --cov-report=xml:cobertura.xml` | `cobertura.xml` |
| Java/Kotlin (Maven) | `org.jacoco:jacoco-maven-plugin` (`prepare-agent` + `report`) | `target/site/jacoco/jacoco.xml` |
| Java/Kotlin (Gradle) | `plugins { id 'jacoco' }`, `jacocoTestReport { dependsOn test; reports { xml.required = true } }` | `build/reports/jacoco/test/jacocoTestReport.xml` |
| Android (Gradle) | `debug { testCoverageEnabled true }`, `./gradlew createDebugCoverageReport` | `app/build/reports/coverage/debug/report.xml` |
| Go | `go test -coverprofile=coverage.out ./...` | `coverage.out` (use `--force-coverage-parser go`) |
| Ruby (SimpleCov) | `simplecov` + `simplecov-cobertura` (`SimpleCov::Formatter::CoberturaFormatter`) | `coverage/coverage.xml` |
| C#/.NET (Coverlet) | `dotnet test --collect:"XPlat Code Coverage" -- DataCollectionRunSettings.DataCollectors.DataCollector.Configuration.Format=cobertura` | `**/coverage.cobertura.xml` |
| Scala | `sbt-jacoco` plugin, run `sbt jacoco` | JaCoCo XML |
| PHP | `phpunit --coverage-clover clover.xml` | `clover.xml` |

## Codacy upload & CI snippets

Standard command:
```bash
bash <(curl -Ls https://coverage.codacy.com/get.sh) report -r <report-file>
# Alpine (no bash):
wget -qO - https://coverage.codacy.com/get.sh | sh -s -- report -r <report-file>
# Multiple reports or partial uploads:
bash <(curl -Ls https://coverage.codacy.com/get.sh) report -r report1.xml -r report2.xml
bash <(curl -Ls https://coverage.codacy.com/get.sh) report --partial -r report1.xml
bash <(curl -Ls https://coverage.codacy.com/get.sh) final
```

- **GitHub Actions:**
  ```yaml
  - name: Upload coverage to Codacy
    uses: codacy/codacy-coverage-reporter-action@v1
    with:
      project-token: ${{ secrets.CODACY_PROJECT_TOKEN }}
      coverage-reports: <report-file>
  ```
- **GitLab CI:** Run the standard `curl` script with `variables: { CODACY_PROJECT_TOKEN: $CODACY_PROJECT_TOKEN }`.
- **CircleCI:** Use orb `codacy: codacy/coverage-reporter@13` with job `codacy/upload_coverage` requiring `test`.
- **Bitbucket / Travis:** Run the standard `curl` script in the test `script` / `after_success` step.

## Troubleshooting

| Status / symptom | Cause | Fix |
| --- | --- | --- |
| Commit Not Found | Webhook delayed or wrong SHA | Wait 5–10 min; verify commit SHA matches remote |
| Pending | Absolute paths in report | Configure relative paths from repo root (`src/index.ts`, not `/home/ci/...`) |
| Final Report Not Sent | Used `--partial` without `final` | Add `...get.sh) final` after all partial uploads |
| Branch Not Enabled | Branch not tracked on Codacy | Enable branch in Codacy repository settings |
| No coverage on PRs | Missing base commit coverage | Run coverage upload on all branches, not only PRs |
