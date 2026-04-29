## How-to guides

This section contains the following how-to guides:

* [Use GitHub Codespaces](#use-github-codespaces)
* [Propose changes](#propose-changes)
* [Set up a local development environment](#set-up-a-local-development-environment)
* [Resolve check failures](#resolve-check-failures)
* [Build the documentation](#build-the-documentation)
* [Deploy changes](#deploy-changes)
* [Release a new version](#release-a-new-version)
* [Update requirements](#update-requirements)
* [Add an RDLS metadata example](#add-an-rdls-metadata-example)

### Use GitHub Codespaces

A codespace is a development environment that's hosted in the cloud. You can connect to a codespace from your browser or from Visual Studio Code.

The RDLS development environment contains everything you need to edit, test and build the RDLS schema, codelists and documentation. By using a hosted development environment, you avoid any problems that might arise from setting up a development environment on your local machine.

#### Create a new codespace

1. Open the [RDLS GitHub repository](https://github.com/GFDRR/rdl-standard)
2. Click the  green **<> Code** button and select **Codespaces**
3. Click **Create codespace on \<branch-name\>**

A web-based version of Visual Studio Code will open in a new browser tab. For an introduction to Visual Studio Code, see [Get started with Visual Studio Code](https://code.visualstudio.com/docs/getstarted/getting-started). Key actions you'll need to perform when working on RDLS include:

* Navigating the standard repository and opening files using the [**explorer view**](https://code.visualstudio.com/docs/getstarted/userinterface#_explorer-view)
* Making changes to files using the [**editor**](https://code.visualstudio.com/docs/editing/codebasics)
* Running tests and building documentation using the [**terminal**](https://code.visualstudio.com/docs/terminal/basics)
* Committing and pushing changes using the [**source control interface**](https://code.visualstudio.com/docs/sourcecontrol/overview#_source-control-interface) panel



### Propose changes

Before completing the steps below, you first need to [set up a local development environment](#set-up-a-local-development-environment) so that you can resolve build errors and test failures before pushing your changes to GitHub. Alternatively, if your change is simple, you can use the [GitHub web editor](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files) and skip the running the pre-commit script, running the tests and building the documentation locally.

1. Agree on a proposal in a [GitHub issue](https://github.com/GFDRR/rdl-standard/issues).
1. Create a branch from the `dev` branch.
1. Make your changes. Do not use normative keywords in non-normative content. For more information, see [normative and non-normative content in RDLS](https://docs.google.com/document/d/13g1SZO3ZSHbkymtc69lQOu9vB9vlZVZnodAcxC50l1M/edit#).
1. Run the tests (`pytest tests`) and [resolve any errors](#resolve-check-failures).
1. [Build the documentation](#build-the-documentation), [resolve any errors](#resolve-check-failures) and [preview your changes locally](#build-the-documentation).
1. Commit your changes to your branch and push it to GitHub. Your changes are available for anyone to preview at \[https://rdl-standard.readthedocs.io/en/{branch name}\](https://rdl-standard.readthedocs.io/en/{branch name}).
1. [Create a pull request](https://github.com/GFDRR/rdl-standard/compare):

- Set the base branch to `dev`.
- Reference the issue number in the description.

Once the pull request is merged, the updated documentation is available to preview at [https://rdl-standard.readthedocs.io/en/dev](https://rdl-standard.readthedocs.io/en/dev).

### Set up a local development environment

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

You can use your preferred method of managing Python virtual environments, e.g. `pyenv` or `python3-venv`:

##### pyenv

1. Install [pyenv](https://github.com/pyenv/pyenv). The [pyenv installer](https://github.com/pyenv/pyenv-installer) is recommended.
1. Create a virtual environment.

   ```bash
   pyenv virtualenv rdl-standard
   ```

1. Activate the virtual environment

   ```bash
   pyenv activate rdl-standard
   ```

1. Set the local application-specific virtual environment. Once set, navigating to the `rdl-standard` directory will automatically activate the environment.

   ```bash
   pyenv local rdl-standard
   ```

##### python3-venv

`venv` is included in the standard Python installation.

1. Create a virtual environment called .ve.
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

### Resolve check failures

#### mdformat

If this check fails, run the following command to fix markdown formatting:

```bash
mdformat docs
```

#### tests

If this check fails, review the output to identify which test failed:

##### test_json.py::test_empty

Review the warnings to identify the empty JSON files and remove the files.

##### test_json.py::test_indent

Run the following command to indent JSON files:

```bash
ocdskit indent -r .
```

##### test_json.py::test_invalid_json

Review the warnings to identify the invalid JSON files and correct the errors.

##### test_schema.py (all tests)

Review the warnings to identify and correct the errors. For more information on each test, see https://jscc.readthedocs.io/en/latest/api/testing/checks.html#module-jscc.testing.checks.

### Build the documentation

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

### Deploy changes

To deploy the `dev` branch to the live documentation site, [create a pull request](https://github.com/GFDRR/rdl-standard/compare) to merge the `dev` branch into the `main` branch. Once the pull request is merged, the changes are automatically deployed to the live site at [https://rdl-standard.readthedocs.io/en/](https://rdl-standard.readthedocs.io/en/).

### Release a new version

1. Update the MAJOR.MINOR `version` in `conf.py`.
1. Update the MAJOR.MINOR.PATCH version number in the following files:
  * `docs/conf.py`: update `release`
  * `docs/reference/schema/index.md`: update the canonical schema URL
  * `schema/rdls_schema.json`: update `id` and `properties/links/prefixItems/properties/href/const`
  * `schema/rdls_package_schema.json`: update `id` and `properties/networks/items/$ref`
1. Update the version number and date in `docs/about/changelog.md`

1. Create a tag. For example:

```bash
  git tag -a 0__2__0 -m '0.2.0 release'
```

2. Push the tag:

```bash
  git push --follow-tags
```

### Update requirements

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