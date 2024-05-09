Sphinx syntax and subsequently building documentation can be fraught with frustration and burden.  It is for this reason that it was decided to experiment with an alternative approach, which is to take advantage of native [github markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) rendering support.

To that end, a script has been written to generate markdown reference documentation from a python package.  This python script is available at [docs/gen_docs](https://github.com/MetOffice/dagrunner/blob/main/docs/gen_docs).  For DAGrunner, writing to the current working directory (docs), this would be done as follows:

    gen_docs dagrunner .

This will generate files for your package with the following naming `<package>.<subpackage>.<module>.md`
Additionally an index file is generated `<package>_index.md`

## Guide to the reference documentation

From the `README.md`, we can access the reference documentation by following the link:

![image](https://github.com/MetOffice/dagrunner/assets/2071643/fd1bd6c5-0222-4e0c-b53f-3e691184dbd5)

Here is a preview of the index that the above link takes us to:

![image](https://github.com/MetOffice/dagrunner/assets/2071643/29127f69-4c2e-43c4-b91c-492b82f724b3)

Taking a look at one of the modules (`dagrunner.execute_graph`):

![image](https://github.com/MetOffice/dagrunner/assets/2071643/311fbdb6-6ecc-4207-a726-f9f706e0cdc4)

Syntax of the `dagrunner.execute_graph.plugin_executor` docstring (see [here](https://github.com/MetOffice/dagrunner/blob/113899d05669cd316854e83e9279cb00eb9eba08/dagrunner/execute_graph.py#L46-L65)):

![image](https://github.com/MetOffice/dagrunner/assets/2071643/0a116cea-fdfb-4f99-aab6-7f87e2bfa17f)

Note that any [github flavoured markdown syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) is supported and module/function/class/method docstrings are parsed and included in the resulting reference documentation files.