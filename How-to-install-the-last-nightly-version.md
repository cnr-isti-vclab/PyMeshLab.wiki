Follow these steps if you want to download and install the last nightly build of PyMeshLab:

1. Go to the [Actions](https://github.com/cnr-isti-vclab/PyMeshLab/actions) tab in the PyMeshLab Repo page;
2. Click on your operative system (Linux, MacOS or Windows) in the left bar: ![1](img/1.png)
3. Click on the name of the first workflow in the table of the workflows: ![2](img/2.png)
4. In the bottom of the page, in the table of the artifacts, download the artifact named `pymeshlab_whl_<OS>_python<pyversion>`. **Be sure to select the artifact having the same python version installed in your machine**: ![3](img/3.png)
5. A zip archive will be downlaoded. Unzip the archive: it contains a single `whl` file; the name of this file depends on the version of pymeshlab, the version of python and the OS you're using. E.g., on Linux the name of the file could be `pymeshlab-0.2.1-cp38-cp38-manylinux1_x86_64.whl`;
6. Open a shell, move in the directory which contains the `whl` file, and run:
```
pip install pymeshlab*.whl
```
