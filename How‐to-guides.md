This section contains how-to guides covering the processes for developing and maintaining RDLS.

> [!TIP]
> For a practical lesson in editing the standard, check out the [contribution workflow tutorial](https://github.com/GFDRR/rdl-standard/wiki/Tutorials#contribution-workflow-tutorial-edit-build-and-test).

## Set up your development environment

The RDLS development environment contains everything you need to edit, test and build the RDLS schema, codelists and documentation.

The recommended approach to setting up your development environment is to [use GitHub Codespaces](#use-github-codespaces), a pre-configured and hosted development environment. By using a hosted development environment, you avoid any problems that might arise from setting up a development environment on your local machine. However, if you are familiar with managing Python virtual environments and dependencies, you can [set up a development environment on your local machine](#set-up-a-local-development-environment).

### Use GitHub Codespaces

A codespace is a development environment that's hosted in the cloud. You can connect to a codespace from your browser or from Visual Studio Code.

> [!NOTE]
> All GitHub personal accounts include a quota of free compute time and storage for GitHub Codespaces, after which usage is billable. It is expected that using the RDLS development environment is unlikely to exceed the free quota. However, it is good practice to [stop a codespace](https://docs.github.com/en/codespaces/developing-in-a-codespace/stopping-and-starting-a-codespace#stopping-a-codespace) when it is not in use and [delete a codespace](https://docs.github.com/en/codespaces/developing-in-a-codespace/deleting-a-codespace) when it is no longer needed. For more information on quotas and costs, see [GitHub Codespaces billing](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces).

Follow the steps below to set up the RDLS development environment in a codespace.

1. Open the [RDLS GitHub repository](https://github.com/GFDRR/rdl-standard)
2. Click the  green **<> Code** button and select **Codespaces**
3. Click **Create codespace on \<branch-name\>**

A web-based version of Visual Studio Code will open in a new browser tab. For an introduction to Visual Studio Code, see [Get started with Visual Studio Code](https://code.visualstudio.com/docs/getstarted/getting-started). Key actions you'll need to perform when working on RDLS include:

* Navigating the standard repository and opening files using the [**explorer view**](https://code.visualstudio.com/docs/getstarted/userinterface#_explorer-view)
* Making changes to files using the [**editor**](https://code.visualstudio.com/docs/editing/codebasics)
* Running tests and building documentation using the [**terminal**](https://code.visualstudio.com/docs/terminal/basics)
* Committing and pushing changes using the [**source control interface**](https://code.visualstudio.com/docs/sourcecontrol/overview#_source-control-interface) panel

### Set up a local development environment

The recommended approach is to [use GitHub Codespaces](#use-github-codespaces) for your development environment. However, if you prefer to set up a development environment on your local machine, follow the steps below:

#### Clone the repository

```bash
git clone git@github.com:GFDRR/rdl-standard.git
cd rdl-standard
```

Subsequent instructions assume that your current working directory is `rdl-standard`, unless otherwise stated.

#### Update submodules

```bash
git submodule update --init --recursive --remote 
```

#### Create and activate a Python virtual environment

The following instructions assume you have [Python 3.12](https://www.python.org/downloads/) or newer installed on your machine.

You can use your preferred method of managing Python virtual environments, e.g. to use `venv`, which is included in the standard Python installation:

1. Create a virtual environment called `.ve`.
    a. Linux/MacOS users

      ```bash
      python3 -m venv .ve
      ```

    a. Windows users

      ```bash
      py -m venv .ve
      ```

1. Activate the virtual environment. You must run this command for each new terminal session.
    a. Linux/MacOS users

      ```bash
      source .ve/bin/activate
      ```

    b. Windows users

      ```bash
      .\.ve\Scripts\activate
      ```

#### Install requirements

```bash
pip install --upgrade pip setuptools
pip install -r requirements.txt
```

#### Install pre-commit hooks

For more information, see [pre-commit hooks](https://github.com/GFDRR/rdl-standard/wiki/Reference#pre-commit-hooks).

```bash
pre-commit install
pre-commit install-hooks
```

## Propose changes

Before completing the steps below, you first need to [set up your development environment](#set-up-a-local-development-environment) so that you can check for build errors and test failures before pushing your changes to GitHub. Alternatively, if your change is simple, you can use the [GitHub web editor](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files) and skip the steps marked \[Local\]:

1. Agree on a proposal in a [GitHub issue](https://github.com/GFDRR/rdl-standard/issues).
1. Create a branch from the current staging (`X.Y-dev`) branch, e.g. `1.0-dev`.
1. Make your changes. Do not use normative keywords in non-normative content. For more information, see [normative and non-normative content in RDLS](https://docs.google.com/document/d/13g1SZO3ZSHbkymtc69lQOu9vB9vlZVZnodAcxC50l1M/edit#).
1. [Local] [Build the documentation](#build-the-documentation), [resolve any errors](#resolve-build-errors) and preview your changes.
1. [Local] [Run the tests](#run-tests) and [resolve any failures](#resolve-test-failures).
1. [Commit your changes]](#commit-changes) to your branch and push it to GitHub. Your changes are available for anyone to preview at \[https://docs.riskdatalibrary.org/en/{branch name}\](https://docs.riskdatalibrary.org/en/{branch name}).
1. [Create a pull request](https://github.com/GFDRR/rdl-standard/compare), set the base branch to the current staging (`X.Y-dev`) branch, reference the issue number in the description.

## Build the documentation

Sphinx, which builds the documentation, doesn’t watch directories for changes. To regenerate the documentation, start an HTML server, and refresh the browser whenever changes are made, run:

```bash
cd docs
make autobuild
```

Alternatively, build the documentation and view it using a local web server:

```bash
cd docs
make html
python -m http.server --directory _readthedocs/html
```

## Resolve build errors

TO-DO

## Run tests

[Python tests](https://github.com/GFDRR/rdl-standard/wiki/Reference#python-tests) perform a variety of checks on the schema, codelists and other files.

Use the following command to run the tests:

```bash
pytest tests
```

## Resolve test failures

### mdformat

If this check fails, run the following command to fix markdown formatting:

```bash
mdformat docs
```

### tests

If this check fails, review the output to identify which test failed:

#### test_json.py::test_empty

Review the warnings to identify the empty JSON files and remove the files.

##### test_json.py::test_indent

Run the following command to indent JSON files:

```bash
ocdskit indent -r .
```

#### test_json.py::test_invalid_json

Review the warnings to identify the invalid JSON files and correct the errors.

##### test_schema.py (all tests)

Review the warnings to identify and correct the errors. For more information on each test, see https://jscc.readthedocs.io/en/latest/api/testing/checks.html#module-jscc.testing.checks.

## Commit changes

1. [Stage your changes using VS Code](https://code.visualstudio.com/docs/sourcecontrol/staging-commits#_staging-changes), or via the terminal:
    ```bash
    git add path/to/changed/file
    ```
1. [Commit your changes using VS Code](https://code.visualstudio.com/docs/sourcecontrol/staging-commits#_commit-your-changes), or via the terminal:
    ```bash
    git commit -m "Explanation of changes"
    ```
If you committed a change to a Markdown file, a [pre-commit hook](https://github.com/GFDRR/rdl-standard/wiki/Reference#pre-commit-hooks) runs to check that the file is correctly formatted. If there are formatting errors:

* **The commit will be blocked:** The hook will report a failure and prevent the commit from completing.
* **Files are automatically fixed:** The hook will automatically fix the formatting errors in your Markdown files.
* **Next steps:**
  * **In VS Code**: You will see an error notification. Review the changes in your "Source Control" tab (they will appear as unstaged changes), stage the fixes, and click **Commit** again.
  * **In the terminal:** Run `git add path/to/changed/file` to stage the automatic formatting fixes, then run your `git commit` command again.

> [!NOTE]
> The pre-commit hook does not run on files in `docs/reference/schema` because the format of the :externallinks: option of the jsonschema directives used on the schema reference pages is incompatible with the Markdown formatter.

## Deploy changes

To deploy a staging (`X.Y-dev`) branch to the live documentation site, [create a pull request](https://github.com/GFDRR/rdl-standard/compare) to merge the staging branch into the live (`X.Y`) branch. Once the pull request is merged, the changes are automatically deployed to the live site at [https://docs.riskdatalibrary.org/en/](https://docs.riskdatalibrary.org/en/).

## Release a new version

1. Update the MAJOR.MINOR `version` in `conf.py`.
1. Update the MAJOR.MINOR.PATCH version number in the following files:
  * `docs/conf.py`: update `release`
  * `docs/reference/schema/index.md`: update the canonical schema URL
  * `schema/rdls_schema.json`: update `id` and `properties/links/prefixItems/properties/href/const`

1. Update the version number and date in `docs/about/changelog.md`

1. Create a tag. For example:

```bash
  git tag -a 0__2__0 -m '0.2.0 release'
```

2. Push the tag:

```bash
  git push --follow-tags
```

## Update requirements

1. Install `pip-tools`.
   ```bash
   pip install pip-tools
   ```
1. Edit `requirements.in`.
1. Update `requirements.txt`.
   ```bash
   pip-compile
   ```
1. Install requirements.
   ```bash
   pip-sync requirements.txt
   ```
1. Commit your changes.