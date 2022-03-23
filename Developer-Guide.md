# Contents
* [Adding support for an aligner/classifier](#adding-support-for-an-alignerclassifier)
* [Adding a pipeline](#adding-a-pipeline)
* [How to contribute](#how-to-contribute)
* [Create tests](#create-tests)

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