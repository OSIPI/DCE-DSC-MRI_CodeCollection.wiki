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

#### Viewing the test results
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

