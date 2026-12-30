# Safe review and deployment workflow

1. Open the intended local repository and confirm its branch and commit.
2. Inspect changed files and diffs. Compare the intended deployment target where the build supports it.
3. Run the required application build and tests using saved commands or your terminal.
4. Select intended files/build outputs, and inspect local and remote path mapping.
5. Verify the deployment profile and destination. Use a test target and confirm destructive operations explicitly.
6. Execute the approved transfer and inspect results. Verify the deployed application and record the result.

Never include access tokens, credentials, signing keys or private customer details when sharing logs or issue reports.
