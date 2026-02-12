# Sentinel Incident Journal

## [CRITICAL] Secret Exposure Remediation - 2023-10-27

### Summary
RSA private keys and credential material were discovered in the repository (source code and test fixtures). This posed a high risk of token forgery and service account compromise.

### Vulnerability Pattern
- Inclusion of real RSA private keys in test files (`jwt/jwt_test.go`).
- Hardcoded credentials in test data fixtures (`google/testdata/gcloud/credentials`).
- Lack of ephemeral key generation in tests.

### Remediation Actions
- Removed hardcoded RSA keys from `jwt/jwt_test.go` and implemented dynamic generation via `rsa.GenerateKey`.
- Sanitized `google/testdata/gcloud/credentials` by replacing sensitive fields and PEM blocks with placeholders.
- Updated `jwt/example_test.go` and `google/example_test.go` to use non-sensitive placeholders.
- Added security guidelines to `CONTRIBUTING.md`.
- Created `.gitignore` to prevent future secret leaks.

### Recommendations
- **Rotate all exposed credentials immediately.**
- **Rewrite Git history** using `git filter-repo` or BFG to remove the leaked secrets from previous commits (specifically commit `721c86a`).
- Implement automated secret scanning in the CI/CD pipeline.
