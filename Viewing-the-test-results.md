## Finding code and viewing the test results

### Finding code to use
Available code contributions are listed in the [code database](https://github.com/OSIPI/DCE-DSC-MRI_CodeCollection/blob/develop/doc/code_contributions_record.csv).
This includes information such as whether the code is for DSC- or DCE-MRI,
what type of functionality is implemented (e.g. pharmacokinetic models),
what sub-type of functionality is implemented (e.g. the Tofts model)
and other details.

For example, we can see that a number of contributions implement T1 measurement using
the variable flip angle technique. To find the source code for a specific contribution,
check the "subfolder" column.
We can see that one of these contributions is in the subfolder "ST_USydAus_T1",
indicating the author, institution and country.
We can  find the source code in the following folder of the repository:  
*src/original/ST_USydAUS/*

### Viewing tests and results
To check whether a specific piece of code has been tested, refer again to the [code database](https://github.com/OSIPI/DCE-DSC-MRI_CodeCollection/blob/develop/doc/code_contributions_record.csv).
Using the same example, we can see that testing of the above T1 measurement code,
from the University of Sydney, is "complete".

#### Finding the tests
All tests are located in the *test* folder of the repository and organised according to functionality.
For example, the test module for this example is *test/T1_mapping/test_t1_ST_SydneyAus.py*
By viewing the module, we can see what tests were performed,
and see the syntax and parameter units required by the code being tested.
Useful comments may have been added to the test file by OSIPI members,
e.g. "convert to milliseconds".
These should also include details regarding any test cases that are expected to fail.

There will normally be an additional python module in the folder (e.g. *t1_data.py*) to parse the test data,
which is stored in the *data* subfolder.

#### Viewing the test results with Github Actions
Each time the repository is updated, github automatically runs a continuous integration workflow.
This includes running pytest, therefore all scientific tests developed by OSIPI will be run.
To view the test results, click on the *Actions* tab, then selected the latest workflow run for the *develop* branch.
Now click on one of the builds (e.g. ubuntu-latest), then on "Test with pytest".
This will show the results for each test that was run.
For our example code contribution, we can see the following output:
```
test/T1_mapping/test_t1_ST_SydneyAus.py ................................ [ 74%]
........................................................................ [ 80%]
........................................................................ [ 86%]
........................................................................ [ 92%]
........................................................................ [ 98%]
................x.....                                                   [100%]
```
Each dot indicates one test case that passed. The *x* indicates an expected failure.

#### CI badge
If all of the tests are passing (or failing as expected), a green "ci: passing" badge will be visible on the front page of the respository.

#### Visual representation of the test results
To provide end users of the code collection with a visual representation of the test results, a website was created to display the results from the test. For this purpose, the results from output values for each test case and code contribution were exported to comma-separated values format. These are saved in *test/results/category*, e.g. */test/results/T1_mapping/TestResults_T1mapping_MJT_EdinburghUK_t1_VFA_lin.csv* is the csv file with reference and measured values for the linear T1 mapping contribution by MJT_EdinburghUK.

Notebooks have been created per category with Bland-Altman plots to show the difference between measured and reference values. In addition to that, the notebooks contain some background on the technique and the test data being used. The notebooks can be found in the folder *notebooks*. 
The notebooks import all relevant test results based on tags saved in a JSON file in the results folder (*test/results/results-meta.json*).  The JSON contains a list of entries. Each entry contains the `path`, `filename`, `category`, `method` and `author`. To incorporate future results, one can just update this JSON file. This is currently done manually.

From these notebooks a [website](http://osipi.org/DCE-DSC-MRI_TestResults/intro.html) is created to have an overview of all the results. The website is hosted on a different repository (https://github.com/OSIPI/DCE-DSC-MRI_TestResults). The notebooks are automatically pushed to this repository. The folder *notebooks* in the code repository also contains other useful markdown files and a table of contents (_toc.yml). This file describes the structure of the website. Nothing needs to be changed in the TestResults repository when new test results become available. This is all done within the code collection repository.