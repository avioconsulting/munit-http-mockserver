# AGENTS.md

This Mule extension runs MockServer expectations and verifies HTTP calls from MUnit flows.

## Build and verification

- Run `./mvnw verify` with Java 8 to mirror `Build-Maven` in `.github/workflows/build.yml`. CI enables the Mule EE Maven repository.
- `src/test/java/com/avioconsulting/mule/mockserver/MockServerTests.java` and `src/test/munit/mule-http-mockserver-demo-test-suite.xml` exercise the extension; tests need local listener ports and test HTTP/HTTPS configurations.
- Use the existing local test servers and synthetic payloads. Check `Build-Maven` on the PR.

## Consumer contract

- `src/main/java/com/avioconsulting/mule/mockserver/internal/MockServerOperations.java` defines the Mule operations; `src/main/java/com/avioconsulting/mule/mockserver/api/mock/` contains request, response, and verification inputs.
- Treat operation names, expectation IDs and matching behavior, count comparisons, and response attributes as user-facing. Ask before changing their behavior and update the README examples for intentional changes.

## AI issue triage and fixes

- Use `bug` for incorrect matching or extension behavior, `enhancement` for new support, and `question` for setup help. Use `need information` for missing evidence and `ai-triaged` after classification, where available.
- Ask for module, Mule, MUnit, and Java versions; the HTTP or HTTPS setup; minimal request, response, and expectation definitions; the verification comparison and count; and the redacted mismatch or port error.
- Replace auth headers, hostnames, client certificates, and production bodies with local or synthetic fixtures. Cover the specific matching or listener path in the regression check.
