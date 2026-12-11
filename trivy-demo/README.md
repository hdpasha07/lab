# Trivy Security Scan

A small HTML page checked by Trivy in GitHub Actions. The workflow runs on pushes and pull requests, then makes the JSON scan report available as the `Security-Report` artifact. The active workflow is in the repository-level `.github/workflows/trivy-demo.yml` so GitHub Actions can discover it; `.github/workflows/trivy.yml` in this folder preserves the standalone lab layout.

## View the report

Open the repository's **Actions** tab and select **Trivy Security Scan**. When the workflow completes, open its run summary and download the `Security-Report` artifact. The archive contains `trivy-report.json`.
