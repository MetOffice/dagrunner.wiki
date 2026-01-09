Sphinx syntax (reST) and subsequently building documentation with it can be fraught with frustration and burden.  It is for this reason that it was decided to experiment with an alternative approach, which is to take advantage of native [github markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) rendering support.

## Reference documentation

A script has been written to scrape and generate markdown reference documentation from our python files.  This python script is available at [docs/gen_docs](https://github.com/MetOffice/dagrunner/blob/main/docs/gen_docs).  This is a WIP and will likely improve over time.  It may also become pulled out into its own repository if deemed useful elsewhere.  For DAGrunner, writing to the current working directory (docs), this would be done as follows:

    gen_docs dagrunner .

This will generate files for your package with the following naming `<package>.<subpackage>.<module>.md`

Additionally an index file is generated `<package>_index.md`

For DAGrunner, see [here](https://github.com/MetOffice/dagrunner/tree/main/docs)

![image](https://github.com/MetOffice/dagrunner/assets/2071643/32714e11-25d7-4301-a5e3-c5c0c4065f79)

## Building the documentation

Whilst the above demonstrates manually building the documentation.  This is unlikely to be necessary.

When making a pull request to DAGrunner, each push will trigger a github action to build the documentation and push the built documentation to your branch.
This way, the built documentation itself can be reviewed critically as part of the changes included in your pull request.

## Guide to the reference documentation

From the `README.md`, we can access the reference documentation by following the link:

![image](https://github.com/MetOffice/dagrunner/assets/2071643/bab42858-3a62-44b6-aea1-a528bda0562f)

----

Here is a preview of the index that the above link takes us to, giving us an overview of package:

![image](https://github.com/MetOffice/dagrunner/assets/2071643/acc9da22-d558-41fe-b9ba-5c9e2f1f4d31)

----

Taking a look at one of the modules (`dagrunner.execute_graph`):

![image](https://github.com/MetOffice/dagrunner/assets/2071643/7feda9d3-0786-4831-b1ab-51aef340eda6)

----

Syntax of the `dagrunner.execute_graph.plugin_executor` docstring (see [here](https://github.com/MetOffice/dagrunner/blob/113899d05669cd316854e83e9279cb00eb9eba08/dagrunner/execute_graph.py#L46-L65)):

![image](https://github.com/MetOffice/dagrunner/assets/2071643/f218526a-4fff-4e44-857e-7c6f4c685641)

Note that any [github flavoured markdown syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) is supported and module/function/class/method docstrings are parsed and included in the resulting reference documentation files.


---


Documentation is handled much like any other Python library’s docs. While many projects embed reStructuredText that Sphinx converts into .rst files, we instead embed Markdown directly in the source and generate .md files without using Sphinx. This leverages native Markdown rendering in places like GitHub and most IDEs.

A custom script located at docs/gen_docs creates the Markdown reference docs from the Python files. To build the docs, run:

gen_docs dagrunner .
The command produces a Markdown file for each module using the pattern
<package>.<subpackage>.<module>.md.

It also creates an index file named <package>_index.md, which provides an overview and links to all modules, classes, and functions.

For the DAGrunner project, see the generated docs [here](https://github.com/MetOffice/dagrunner/tree/main/docs).

In practice, you rarely need to run this manually. When you open a pull request for DAGrunner, a GitHub Action automatically runs the script, builds the documentation, and pushes the resulting Markdown files to your branch. This lets reviewers examine the updated docs alongside the code changes.