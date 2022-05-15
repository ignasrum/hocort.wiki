# Contents
* [Adding support for an aligner/classifier](#adding-support-for-an-alignerclassifier)
* [Adding a pipeline](#adding-a-pipeline)
* [Create tests](#create-tests)
* [How to contribute](#how-to-contribute)
* [Docstrings](#docstrings)
* [Note on logging](#note-on-logging)
* [Note on versioning](#note-on-versioning)
* [Note on external dependencies](#note-on-external-dependencies)

# Adding support for an aligner/classifier
All aligner classes are in hocort/aligners.
To add support for a new aligner, create a file named after the aligner in hocort/aligners, e.g. bowtie2.py.
Look at the abstract base class (ABC) hocort/aligners/aligner.py for methods which have to be implemented.
Also look at the already implemented aligner classes to understand how to implement a new one.

There are three methods; "build_index", "align", and "index_interface".
The "build_index" method builds a command which is executed by hocort/execute.py.
The "align" method also builds a command which is executed by hocort/execute.py.
The "index_interface" method provides a command line interface for building an index for the relevant aligner.

The files for classifiers are in hocort/classifiers.
Everything is the same as for the aligners, except for the output and the "align" method being called "classify".
Instead of SAM or BAM output, the classifiers output FastQ.

# Adding a pipeline
The pipeline files are in hocort/pipelines.
Look at the "Pipeline" abstract base class at hocort/pipelines/pipeline.py.
It has two abstract methods which need to be overridden.
The "run" method executes the pipeline.
It builds commands using the aligner, classifier, and parser classes, and executes them using hocort/execute.py.
The "interface" method provides a command line interface for the pipeline.

# Create tests
Create tests for the newly implemented classes.
The tests should be placed in hocort/tests.
Any necessary test data is in hocort/tests/test_data.
The tests are implemented using pytest.

# How to contribute
First, fork the project.
Implement the changes, and run tests using pytest.
Submit a pull request if the tests pass.
Don't forget to describe what you have done.

# Docstrings
All the functions of HoCoRT have docstrings.
pdoc3 was used to generate the developer documentation from docstrings.
The documentation can be found in /docs.
To generate the documentation, run the script named gen_docs.sh.

# Note on logging
All parts of HoCoRT utilize the default Python package called logging to log information.
The logging module is initialized by hocort/logging.py in hocort/interface.py.
To obtain the logger in a certain file you created, run the following code:
```
import logging

logger = logging.getLogger(__file__)
```

# Note on versioning
The version of HoCoRT is specified in hocort/version.py.
This file has two variables defined; __version__ and __last_modified__.
These are imported and accessed in other parts of HoCoRT by running the following code:
```
import hocort.version as version

print(version.__version__)
print(version.__last_modified__)
```

# Note on external dependencies
The external dependencies are specified in hocort/dependencies.py.
The name and command used to test the dependency are specified in a dictionary.
hocort.dependencies is imported in hocort/interface.py, and the external dependency check are executed:
```
import sys
import hocort.dependencies as dep

if not dep.check_external_dependencies():
    sys.exit(1)
```