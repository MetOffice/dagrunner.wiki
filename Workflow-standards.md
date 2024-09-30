## Test coverage reporting

An approach using native github actions and with no dependence on external service (suitable for public/private repo.).

### UI

PR comment when coverage decreases:

<img src="https://github.com/user-attachments/assets/17b9d6d5-9320-4e2f-9d99-6802987487a4" width="40%">

View the full coverage report html by looking at the uploaded artifact:

<img src="https://github.com/user-attachments/assets/3744ea21-f0f3-4c62-8a6c-b3a90d40c749" width="40%">

View your pytest coverage report:

<img src="https://github.com/user-attachments/assets/0a8daffe-d1ec-4431-a86d-ab022eafce7f" width="40%">
<img src="https://github.com/user-attachments/assets/6875dc28-ecfb-4f9f-a5b3-77a6fdc2e847" width="40%">

### How is this done

1. run pytest coverage report, generating a html report as well as capturing the stdout summary (writing that to a file).

    ```
    pytest --cov=dagrunner --cov-report=term --cov-report=html | tee coverage_output.txt; test ${PIPESTATUS[0]} -eq 0
    ```
2. Get coverage report for master/main.
  - if master/main has changed:
    - Checkout master/main
    - Run pytest coverage report.
  - else:
    - Get cached coverage report.
3. Compare coverage reports.
  - if Coverage has decreases:
    - Submit a bot comment to the PR with details of this decrease.
    - Upload stdout summary file and html coverage report build as artifact.
  - else:
    - Do nothing.

Look at the dagrunner github action [here](https://github.com/MetOffice/dagrunner/blob/09404c3d4088646fff8e33310957b5a0a9d41d14/.github/workflows/tests.yml#L83-L149)

### ToDo

Pushing the coverage report to a special branch, avoiding the user from having to download the artifact.  This will mean that the coverage report is directly viewable through github (linked to it from the bot comment).

## pre-commit usage

https://github.com/MetOffice/dagrunner/blob/09404c3d4088646fff8e33310957b5a0a9d41d14/.pre-commit-config.yaml

In particular:
- ruff formatter (drop-in replace to black).
- ruff linter.
- copyright header checker (automatically adds them when missing).
  - https://github.com/MetOffice/dagrunner/blob/main/copyright_check
- Check `__init__.py` files present under all sub-packages.
  - https://github.com/metoppv/improver/blob/74ded1ce5c42bd9ce5f1ea2ca43e6b0e129be5e7/init_check

## documentation

Using githubs native markdown rendering capability.  Just needed a small script to extract docstrings to generate reference documentation.
https://github.com/MetOffice/dagrunner/wiki/DAGrunner-documentation

## Handling other repositories containing parallel development branches

Working practices around naming conventions in those other repositories and the action automatically checking out the relevant branch and prioritising your personal fork too.

Let's say `repoA` is dependent on `repoB`.  For this reason, an optional workflow is
supported via github actions to hook into an `repoB` development branch of the
same name as `repoA`.  This facilitates making changes between the two
repositories.

For this reason, it is suggested a dependent improver development branch has
the same name as the `repoA` development branch that depends on it.
To better explain this concept, see the following:

```mermaid
graph LR
    pbranch["get repoA PR branch name<br>($REPOA_BRANCH_NAME)"] --> ibranch{"repo=repoB<br>owner=user (fork)<br>branch=$REPOA_BRANCH_NAME<br><br>branch exists?"}
    ibranch --> |yes| checkouta["checkout repoB branch"]
    ibranch --> |no| query_pb_met{"repo=repoB<br>owner=MetOffice<br>branch=$REPOA_BRANCH_NAME<br><br>branch exists?"}
    query_pb_met --> |yes| checkoutb["checkout repoB branch"]
    query_pb_met --> |no| query_master_met{"repo=repoB<br>owner=MetOffice<br>branch=master<br><br>branch exists?"}
    query_master_met --> |yes| checkoutc["checkout repoB branch"]
    query_master_met --> |no| fail["failure<br>exit 1"]
```

Demonstrated this working successfully in [improver_suite](https://github.com/MetOffice/improver_suite) and [paraflow].(https://github.com/MetOffice/paraflow)

## Presenting differences between package builds

<img src="https://github.com/user-attachments/assets/5e5d0c4b-3072-459e-af33-40ec99ed6e49" width="40%">

<img src="https://github.com/user-attachments/assets/4335a58f-294d-48e7-a4be-5002972e5ed8" width="40%">

Even constructing a URL pointing to the action job output step was involved.