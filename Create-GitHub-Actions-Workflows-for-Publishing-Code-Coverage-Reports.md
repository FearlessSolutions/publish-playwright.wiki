>[!important]
>All of the files in this section should be created in the `main` branch.

## Configure Code Coverage

>[!note]
>My project is using Vitest for our tests, but most testing frameworks use Istanbul for reporting code coverage. If you are not using Istanbul, you will need to adjust these instructions to work for your report.

In a branch from main, open your test configurations. Set the `reporter` to use at least the `html` and `json-summary` reporters. Specify the sub-directory for the `html` report because we need all of those files contained separately from the other reports. Also, specify the `thresholds` that you want for your coverage. You can set whatever you want for your project, these are just what we are using at the moment.

>[!note]
>The coverage thresholds set here should match your coverage values in the [`_config.yml`](https://github.com/FearlessSolutions/publish-playwright/wiki/Set-Up-Jekyll-Code#configure-the-jekyll-report-dashboard-theme) file on the `gh-pages` branch.

```ts
import { configDefaults, defineConfig } from "vitest/config";
import { join } from "path";

export default defineConfig({
  test: {
    globals: true,
    include: ["**/*.test.ts?(x)"],
    coverage: {
      provider: "istanbul",
      reportsDirectory: join(__dirname, "coverage"),
      reporter: [
        ["html", { subdir: "html-report" }], // required for this setup, must be nested within its own folder to avoid getting confused with the other reports
        ["json-summary"], // required for this setup
        ["text"], // OPTIONAL, you can use any additional reports that you like
      ],
      thresholds: {
        lines: 90,
        branches: 90,
        functions: 90,
        statements: 90,
      },
      reportOnFailure: true,
      exclude: [
        ...configDefaults.exclude,
        ".github/**",
        "node_modules/**",
        "playwright-reports/**",
        "test-results/**",
        "tests/**",
        ".gitignore",
        "package.json",
        "playwright.config.ts",
        "pnpm-lock.yaml",
        "README.md",
        "vitest.config.ts",
      ],
    },
  },
});
```

## Create a GitHub Actions Workflow for Code Coverage

Create `.github/workflows/code-coverage-report.yml` that will run the tests with the coverage flag, upload the artifacts for the `html` and `json-summary` reports, then call the publish workflow.

```yml
name: Playwright Tests

on:
  push:
    branches: # specify branches you want to trigger on or ignore
      - "*"
      - "!gh-pages"

# ensures that currently running Playwright workflows are canceled if branch is deleted
concurrency:
  group: Playwright-${{ github.event.ref }}
  cancel-in-progress: true

# this action needs the same permissions as the Push to GitHub Pages action because it is calling it
permissions:
  contents: write
  actions: read

jobs:
  # add any set up jobs needed to get e2e tests running in GitHub Actions
  e2e:
    runs-on: ubuntu-latest
    continue-on-error: true
    env:
      JSON_ARTIFACT_ID: json-playwright-report
      HTML_ARTIFACT_ID: html-playwright-report
    outputs:
      # these outputs access outputs from the steps and will be used in the publish job
      json_artifact_id: ${{ env.JSON_ARTIFACT_ID }}
      json_deploy_to: _data/${{ steps.variables.outputs.report_path }}
      html_artifact_id: ${{ env.HTML_ARTIFACT_ID }}
      html_deploy_to: ${{ steps.variables.outputs.report_path }}${{ steps.variables.outputs.report_name }}/
      commit_msg: ${{ steps.variables.outputs.commit_msg }}
      output_url: ${{ steps.variables.outputs.report_path }}${{ steps.variables.outputs.report_name }}/
      actualResult: ${{ steps.e2e-test.conclusion }}
    steps:
      - name: Set Report Path and Name
        id: variables
        # create variables for renaming the reports and for where they need to be deployed to
        # if the branch is main, the reports should be named main and they should be stored under playwright-reports/
        # if the branch is a feature branch, the reports should be named after the run id and the should be stored under playwright-reports/branchs/[branch_name] 
        # the commit messages should also be specific to the type of branch
        run: |
          if [[ ${{ github.ref_name }} == 'main' ]]; then
            echo "report_path=playwright-reports/" >> "$GITHUB_OUTPUT"
            echo "report_name=main" >> "$GITHUB_OUTPUT"
            echo "commit_msg=update Playwright report for main" >> "$GITHUB_OUTPUT"
          else
            echo "report_path=playwright-reports/branches/${{ github.ref_name }}/" >> "$GITHUB_OUTPUT"
            echo "report_name=${{ github.run_id }}" >> "$GITHUB_OUTPUT"
            echo "commit_msg=add Playwright report for branch ${{ github.ref_name }}, run-id ${{ github.run_id }}" >> "$GITHUB_OUTPUT"
          fi
      - name: Checkout
        uses: actions/checkout@v4
#### this is our set up for installing and running the tests, update this with your set up and test run ####
      - uses: pnpm/action-setup@v4
      - name: Install dependencies
        run: pnpm install
      - name: Install Playwright Browsers
        run: pnpm exec playwright install --with-deps
      - name: Run e2e Tests
        id: e2e-test
        env:
          PLAYWRIGHT_HTML_ATTACHMENTS_BASE_URL: "${{ steps.variables.outputs.report_path }}${{ steps.variables.outputs.report_name }}/data"
        run: pnpm exec playwright test
#### end set up and test run ####
      - name: Rename Reports
        if: ${{ !cancelled() }}
        # working-directory should point to the location of your Playwright reports
        working-directory: playwright-reports/
        # rename the reports to the report_name from above
        # change the names and locations to match your Playwright configurations
        run: |
          mv playwright-summary.json ${{ steps.variables.outputs.report_name }}.json
          mv html-report ${{ steps.variables.outputs.report_name }}
      - name: Upload JSON Report
        uses: actions/upload-artifact@v4
        id: upload-json
        if: ${{ !cancelled() }}
        with:
          name: ${{ env.JSON_ARTIFACT_ID }}
          # path should point to the location of your json Playwright report
          path: playwright-reports/${{ steps.variables.outputs.report_name }}.json
          retention-days: 30
      - name: Upload HTML Report
        uses: actions/upload-artifact@v4
        id: upload-html
        if: ${{ !cancelled() }}
        with:
          name: ${{ env.HTML_ARTIFACT_ID }}
          # path should point to the location of your html Playwright report
          path: playwright-reports/${{ steps.variables.outputs.report_name }}
          retention-days: 30

  publish:
    needs: [e2e]
    # call the push-to-gh-pages workflow to add the artifacts to gh-pages
    uses: ./.github/workflows/push-to-gh-pages.yml
    with:
      FILE_1_ARTIFACT_ID: ${{ needs.e2e.outputs.json_artifact_id }}
      FILE_1_DEPLOY_TO: ${{ needs.e2e.outputs.json_deploy_to }}
      FILE_2_ARTIFACT_ID: ${{ needs.e2e.outputs.html_artifact_id }}
      FILE_2_DEPLOY_TO: ${{ needs.e2e.outputs.html_deploy_to }}
      COMMIT_MSG: ${{ needs.e2e.outputs.commit_msg }}
      URL_PATH: ${{ needs.e2e.outputs.output_url }}
    secrets: inherit # allow called workflow to use GitHub secrets
```

## OPTIONAL Create a GitHub Actions Workflow for PR Code Coverage

Create `.github/workflows/pr-coverage-annotation.yml` that will run on PRs to `main`. For this setup, we are not reporting coverage for each branch. However, you can add the coverage report to the PR itself. This workflow also refers to the `main` coverage report to show whether the coverage is going up or down in the PR.

```yml
name: PR Coverage Annotation

on:
  pull_request:
    branches:
      - main

# ensures that currently running PR Coverage Annotation workflow is canceled if another one starts
concurrency:
  group: ${{ github.workflow }}-${{ github.head_ref }}
  cancel-in-progress: true

permissions:
  actions: read
  contents: write
  pull-requests: write

jobs:
  coverage-report:
    runs-on: ubuntu-latest
    outputs:
      actualResult: ${{ steps.test.conclusion }}
    steps:
      - uses: actions/checkout@v4
#### this is our set up for installing and running the tests, update this with your set up and test run ####
      - uses: pnpm/action-setup@v4
      - name: Install dependencies
        run: pnpm install
      - name: Run Tests
        id: test
        continue-on-error: true
        run: pnpm exec vitest --coverage
#### end set up and test run ####
      - name: Get run ID of Code Coverage Report workflow
        # gets the run id of the last time Code Coverage Report ran so that it can be used to download that artifact
        id: get-run-id
        continue-on-error: true
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          WF_NAME="Code Coverage Report"
          RUN_ID=`gh run list --workflow "${WF_NAME}" --json databaseId --jq .[0].databaseId`
          echo "Detected latest run id of ${RUN_ID} for workflow ${WF_NAME}"
          echo "run-id=${RUN_ID}" >> "$GITHUB_OUTPUT"
      - uses: actions/download-artifact@v4
        if: steps.get-run-id.conclusion == 'success'
        # if we were able to get the run id, download that json summary report using the run id
        id: get-main-coverage
        continue-on-error: true
        with:
          name: json-main-coverage-report
          path: main-coverage
          github-token: ${{ secrets.GITHUB_TOKEN }}
          run-id: ${{ steps.get-run-id.outputs.run-id }}
      - name: Report Coverage (compared with Main)
        if: ${{ steps.get-run-id.conclusion == 'success' && steps.get-main-coverage.conclusion == 'success' }}
        # if we were able to get the run id and download the main json summary report, then compare it to the current json summary report and add that to the PR
        uses: davelosert/vitest-coverage-report-action@v2
        with:
          json-summary-compare-path: main-coverage/coverage-summary.json
          file-coverage-mode: all
      - name: Report Coverage (only PR)
        if: ${{ failure() }}
        # if we were not able to get the run id or download the main json summary report, then just add the current json summary report to the PR
        uses: davelosert/vitest-coverage-report-action@v2
        with:
          file-coverage-mode: all
```

*** 

<h3 align="right">Next: [[Create GitHub Actions for Publishing Release Notes]]</h3>