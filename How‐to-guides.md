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
1. [Commit your changes](#commit-changes) to your branch and push it to GitHub. Your changes are available for anyone to preview at \[https://docs.riskdatalibrary.org/en/{branch name}\](https://docs.riskdatalibrary.org/en/{branch name}).
1. [Create a pull request](https://github.com/GFDRR/rdl-standard/compare), set the base branch to the current staging (`X.Y-dev`) branch, reference the issue number in the description.
1. [Resolve GitHub check failures](#resolve-check-failures).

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

For guidance on resolving build errors, see [resolve build errors](#resolve-build-errors).

## Resolve build errors

If Sphinx, which builds the documentation encounters an error, it provides a detailed log in the terminal. Follow these steps to diagnose an issue:

1.  **Locate the Error:** Look for lines starting with `WARNING:` or `ERROR:`.
2.  **Check the Path:** Sphinx reports the file and line number (e.g., `docs/how-to.md:42`).
3.  **Read the Message:** Identify if it is a missing file, a syntax error, or a broken reference.

### Common MyST/Sphinx Errors

| Error Message | Cause | Resolution |
| :--- | :--- | :--- |
| `myst anchor '...' not found` | You linked to a heading that was renamed or deleted. | Update the link to match the new heading text (converted to a slug). |
| `unknown document: '...'` | A relative path to another `.md` file is incorrect. | Verify the relative path from the current file to the target (e.g., `../about/file`). |
| `Document isn't included in any toctree` | A Markdown file exists but isn't linked in any `index.md`. | Add the filename to the `toctree` directive in the parent `index.md` file. |
| `Unknown directive type` | A block starting with ` {target} ` is misspelled. | Ensure directives like `note` or `tip` use the correct `{}` syntax. |
| `Non-consecutive header level` | You skipped a header level (e.g., `##` to `####`). | Ensure headers follow a logical hierarchy (`#`, `##`, `###`). |
| `Duplicate target name` | Two internal link anchors share the same name. | Ensure all custom cross-reference targets are unique project-wide. |

### Handling Heading & Relative References

Since RDLS uses auto-generated anchors, follow these rules to avoid build failures:

* **Slugs are Sensitive:** If you change a heading from `## Hazard` to `## Hazard metadata`, any link to `#hazard` will break. You must find and update those references.
* **Check Relative Levels:** When linking between folders, remember that relative paths are relative to the *source file*. 
    * Linking from `docs/guides/test.md` to `docs/about/intro.md` requires `../about/intro.md`.
* **Avoid Special Characters in Headings:** Symbols like `?` or `:` in a heading can make the auto-generated slug unpredictable. Stick to alphanumeric characters and hyphens.

### Generic Troubleshooting Tips

* **Clear the Cache:** If errors persist after a fix, run `make clean` in the `docs` directory to wipe the previous build and [build the documentation](#build-the-documentation) again.
* **Check Blank Lines:** MyST-parser requires blank lines to separate elements like lists, code blocks, and directives.
* **Indent Correctly:** Content inside a directive (like a `{note}`) must be indented consistently.

> [!TIP]
> If you are getting "broken link" errors for external websites (URLs), these are handled by a separate check. See the [Link check](#link-check) section.

## Run tests

[Python tests](https://github.com/GFDRR/rdl-standard/wiki/Reference#python-tests) perform a variety of checks on the schema, codelists and other files.

Use the following command to run the tests:

```bash
pytest tests
```

For information on how to resolve test failures, see [resolve test failures](#resolve-test-failures).

## Resolve test failures

This section describes how to resolve common failures reported when running `pytest tests`:

### test_json.py::test_empty

Review the warnings summary to identify the empty JSON files and remove the files.

For example, a empty JSON file at `schema/test.json` would be reported as follows, including the command you need to run to remove it:

```
================================================================ warnings summary =================================================================
tests/test_json.py::test_empty
  ERROR: schema/test.json is empty, run: rm schema/test.json
```

### test_json.py::test_indent

Review the warnings summary to identify the misindented files and run following command to indent the file:

```bash
ocdskit indent path/to/file.json
```

For example, a misindented schema would be reported as follows:

```
================================================================ warnings summary =================================================================
tests/test_json.py::test_indent
  ERROR: schema/rdls_schema.json is not indented as expected
```

To indent the file, run:

```bash
ocdskit indent schema/rdls_schema.json
```

If there are multiple misindented files, run the following command to recursively indent all JSON files in the repository:

```bash
ocdskit indent -r .
```

### test_json.py::test_invalid_json

Review the warnings summary to identify the invalid JSON files, and correct the errors.

For example, a JSON file with the following content would be invalid because the `,` is missing after the first key-value pair:

```json
{
    "key_1": "value_1"
    "key_2": "value_2"
}
```

The failure would be reported as follows:

```
================================================================ warnings summary =================================================================
tests/test_json.py::test_invalid_json
  ERROR: schema/test.json is not valid JSON: Expecting ',' delimiter: line 3 column 5 (char 19)
```

To resolve the issue, you would open `schema/test.json` and use the reported line and column numbers to identify the location of the error in the file.

### test_schema.py

`test_schema.py` performs a variety of structural and quality checks on the RDLS schema to ensure it is valid, consistent, and follows certain design patterns. These tests utilize the [JSCC testing library](https://jscc.readthedocs.io/en/latest/index.html) to enforce standards like proper metadata presence and correct property definitions.

### Understanding the Error Output

When a schema test fails, the terminal output will provide a **JSON Pointer** and a specific error message. Use these to identify the cause of the issue:

* **The Pointer:** A path like `schema/rdls_schema.json/properties/event/required/0` tells you exactly where in the schema the error was found.
* **The Message:** Describes the logic violation, such as a missing description, an invalid type, or a missing property.

### Common Resolution Steps

Most failures in this suite can be resolved by following these general principles:

* **Check for Missing Metadata:** RDLS requires most fields to have a `title` and `description`. Ensure these are present and not empty for any new properties. If the test fails on a part of the schema that is not expected to have metadata, add the JSON Pointer to `validate_metadata_presence_allow_missing` in `tests/test_schema.py`.
* **Verify Property Definitions:** If a property is listed as `required`, it must be defined in the `properties` section of that object, or inherited via `allOf`.
* **Enforce Strict Types:** The RDLS schema generally does not allow `null` types (e.g., `["string", "null"]`). Use a single specific type and make the field optional by omitting it from the `required` list instead.
* **Synchronize Codelists and Enums:** The `validate_codelist_enum` check ensures that the schema's `enum` values match the corresponding CSV codelist. 
    * If `openCodelist` is set to `false`, an `enum` must be defined and match the CSV.
    * If `openCodelist` is `true`, an `enum` should not be present.
* **Object Identifiers:** Ensure that objects inside arrays have an `id` field, to support stable data merging.

> [!TIP]
> For more information on the underlying logic of each check, refer to the [JSCC documentation](https://jscc.readthedocs.io/en/latest/api/testing/checks.html).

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

## Resolve GitHub check failures

Several checks are performed on commits and pull requests via GitHub Actions and Read the Docs. To see why a check failed, click **More actions (⋯)** followed by **View details** and review the errors reported in the logs.

![Pull request checks](pr_checks.png)

The remainder of this section explains how to resolve issues with each check.

### Read the Docs build (docs/readthedocs.org:rdl-standard)

This check reports the status of the Read the Docs build of the standard documentation website. For information on resolving common build errors, see [resolve build errors](#resolve-build-errors).

### Python tests (Run all tests)

This check reports the results of running `pytest tests`. For information on resolving common test failures, see [resolve test failures](#resolve-test-failures).

### Markdown Linting

This check reports the results of running mdformat to check the formatting of Markdown files. To fix an incorrectly formatted file, run:

```bash
mdformat path/to/incorrectly/formatted/file`
```

### Link check

This check reports the results of checking for broken external links in the documentation. Failures are reported in the following format:

```
file:line_number: Error type: Link (Further details)
```

For example, a broken link on line 37 of `docs/about/roadmap.md` would be reported as follows:

```
/home/runner/work/rdl-standard/rdl-standard/docs/about/roadmap.md:37: WARNING: broken link: https://datacatalog.worldbank.org/search/collections/rdl (404 Client Error: Not Found for url: https://datacatalog.worldbank.org/search/collections/rdl)
```

To resolve the error, open the file, locate the broken link and fix it.

> [!IMPORTANT]
> This check might erroneously report working links as being broken due to web servers blocking automated requests. To exclude a link from the check, add a regex to `linkcheck_ignore` in `docs/conf.py`.

## Deploy changes

To deploy a staging (`X.Y-dev`) branch to the live documentation site, [create a pull request](https://github.com/GFDRR/rdl-standard/compare) to merge the staging branch into the live (`X.Y`) branch. Once the pull request is merged, the changes are automatically deployed to the live site at [https://docs.riskdatalibrary.org/en/](https://docs.riskdatalibrary.org/en/).

## Release a new version

1. Update the currency codelist:
   ```bash
   ./manage.py update-currency
   ```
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