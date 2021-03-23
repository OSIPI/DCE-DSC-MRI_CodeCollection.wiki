#WIP

# General approach
Code contributions should be tested using the Pytest unit testing package. Code outputs are compared with supplied reference values for multiple sets of inputs. The tests implemented for T1 measurements should be used as a template: LINK

# Test data
We recommend testing each functionality using a minimum of 3 test data sets:
* in-vivo data 1
* in-vivo data 2 (corresponding to different anatomy and/or pathology)
* DRO data

Each data set should include:
* all of the required inputs, e.g. flip angles, TR, signal
* entries corresponding to 1 or more test conditions, e.g. data from multiple voxels or ROIs (it is not necessary to process a complete image)
* reference values for the outputs
* labels for each test condition

Example of test data: link

# Reference data
Reference values may not be the "true" values. The software is being tested, not the technique. The objective is to compare the output of the code with values obtained using independent software, across multiple conditions and applications. Data, and software used to generate/process the data should ideally be citeable.

For in-vivo test data, reference values should be provided. For in-vivo data, this may be in-house software used to process a clinical dataset. For a DRO, this will be the software used to synthesise the data from the specified reference values.

# Implementation
## Create new branch
## Parsing the test data for pytest
## Documenting the test data
## Writing the tests
## Submit pull request
