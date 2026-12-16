# mergify_test

Throwaway repository for testing Mergify rules together with a local Jenkins
instance that uses the GitHub pull request builder plugin.

- `.mergify.yml` holds the rules under test.
- A pull request that adds a file named `FAIL` makes the Jenkins job fail.

First test pull request.
