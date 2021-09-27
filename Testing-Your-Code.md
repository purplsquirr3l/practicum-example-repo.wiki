# Testing Plans

It goes without saying that testing is incredibly important for any project. Being certain that code runs as expected, that the analytic techniques are implemented correctly and as planned, and that the algorithms that were chosen were in fact the best or ideal options for the problem at hand are all only possible if testing has been done properly. As such, even though we don't always take the time to do it, creating testing plans is a good practice to follow. By creating a testing plan, one is ensuring that:
1. Testing will be conducted (hopefully in a rigorous fashion)
2. The testing will be appropriate for the given project
3. Both the team and the customer have agreed to the proposed plan

Testing plans contain different information depending on the project at hand, but at a minimum, they include:
* What you are testing
* How you are going to carry out the tests
* How you will define the outcomes.

The Atlas team put together a [high-level overview](https://medium.com/@TheAtlasTeam/how-to-write-a-software-testing-plan-document-c47497dc4a05) of software testing plans that might be useful to read for more information on testing plan contents. Their post also includes links to a few templates. Those templates aren't as useful, however, as the written descriptions that they provide on each component of the plan. Formatting is secondary.

# Unit Testing
One tool in your testing toolkit is the unit test. Unit testing is a level of software testing where individual units/components of software are tested. The purpose is to validate that each unit of the software performs as designed. In this instance, a unit is defined as the smallest testable part of any software, and it usually has one or a few inputs and usually a single output.

When creating unit tests, keep the following things in mind:
* A testing unit should focus on one tiny bit of functionality and prove it correct.
* Each test unit must be fully independent. Each test must be able to run alone, and also within the test suite, regardless of the order that they are called.
* Try hard to make tests that run fast. If one single test needs more than a few milliseconds to run, development will be slowed down or the tests will not be run as often as is desirable.
* Use long and descriptive names for testing functions.
* Unit testing increases confidence in changing/maintaining code. If good unit tests are written and if they are run every time any code is changed, you will be able to promptly catch any defects introduced due to the change.
* When something goes wrong or has to be changed, and if your code has a good set of tests, you or other maintainers will rely largely on the testing suite to fix the problem or modify a given behavior. Therefore the testing code will be read as much as or even more than the running code. A unit test whose purpose is unclear is not very helpful in this case.
* Another use of the testing code is as an introduction to new developers. When someone will have to work on the code base, running and reading the related testing code is often the best thing that they can do to start.

## Writing and running unit tests with unittest
Implementing and running unit tests is not difficult. Python has a few unit testing frameworks that are popular, but for this project, we are going to use the [unittest framework](https://docs.python.org/3/library/unittest.html) that comes packaged with base Python. Examples demonstrating how to use unittest can be found on its [documentation page](https://docs.python.org/3/library/unittest.html) as well as in some of the code in this [repository](https://github.com/purplsquirr3l/practicum-example-repo/tree/main/tests). Let's use the code from this repository as an example moving forward.

### Unit test examples from this repository
If we look at the code in [test_extract.py](https://github.com/purplsquirr3l/practicum-example-repo/blob/main/tests/test_extract.py), almost everything should look familiar. There are imports at the top, there is a class named `TestExtract`, there are seven methods inside of the `TestExtract` class that call functions in [extract.py](https://github.com/purplsquirr3l/practicum-example-repo/blob/main/textken/extract.py) and one method that cleans strings that we'll use in our tests, and finally, there are a couple of lines of code that are run whenever [test_extract.py](https://github.com/purplsquirr3l/practicum-example-repo/blob/main/tests/test_extract.py) is run as a main program. The one thing that may be new to you are the assert methods.

Assert methods check for and report failures. The most common assert method is probably `assertEqual` which checks to see whether both of the given inputs are equal<sup>1</sup>. If the inputs are equal, the test passes, but if they are not, an error is raised. For example, let's say that I defined a function `add` that takes in two numbers and returns their sum. If I wanted to use `assertEqual` to test that this function works appropriately, I would set the first input to the `assertEqual` function as a call to my `add` function, and I would set the second input to the `assertEqual` function to the expected sum. If the function works as expected, the test should pass, but if the test fails, that means that something went awry in my `add` function and I need to do more troubleshooting to fix the problem.
```
assertEqual(add(3, 4), 7)  # test should pass
assertEqual(add(3, 4), 5)  # test should fail
```

For examples of what it looks like when tests pass or fail, see the following images that I created by navigating to the [tests directory of this repository](https://github.com/purplsquirr3l/practicum-example-repo/tree/main/tests) on the command line and running the tests in both [test_generate.py](https://github.com/purplsquirr3l/practicum-example-repo/blob/main/tests/test_generate.py) and [test_extract.py](https://github.com/purplsquirr3l/practicum-example-repo/blob/main/tests/test_extract.py) by issuing the following command, which runs all tests in the directory: `python -m unittest`<sup>2</sup>. This first image shows what a successful test run looks like<sup>3</sup>:

![Successful unit tests](./images/successful_tests.png "Successful unit tests")

The three dots at the beginning of the second line represent the three tests in the directory that ran successfully. Then, you see one DeprecationWarning and two PendingDeprecationWarnings that were raised when the fourth test ran that are alerting me that I should consider updating my code to be compatible with future code releases. Finally, on line 11, you see seven additional dots representing the remaining successfully run tests. All 10 tests ran successfully and did so in 14.643 seconds. If, however, I wanted more detailed output, I would add `-v` to the command that we issued above to create a command that looks like this: `python -m unittest -v`:

![Verbose successful unit tests](./images/successful_tests_verbose.png "Verbose successful unit tests")

Now, instead of dots, the name of each test and the result of that test is printed. The `ok` at the end of the lines indicates that all of the assert methods in each of the methods were executed without failure. One thing that is made more clear by running the tests in verbose mode is that it's now easy to see which method caused the warnings that we saw earlier: it's the `test_get_excel_file` method. So, if I wanted, I could make updates to the code that is called in that test to try to get rid of those warnings. But what if we have a test that does not complete successfully? What does that look like? Well, it may look like the following:

![Unsuccessful unit tests](./images/unsuccessful_tests.png "Unsuccessful unit tests")

Here, I changed the expected values in the `test_get_docx_file` method to make the test fail. Thankfully, the output from our test shows exactly what went wrong. I can see that the code at line 24 in [test_extract.py](https://github.com/purplsquirr3l/practicum-example-repo/blob/3cf0ef69e35bdc45099e2ee1143026844b3ef35f/tests/test_extract.py#L24) was the cause of the error and that the last element of the list was not the value that was expected. So, now I can easily go back to that line of code and figure out what went awry. Did I type in the string incorrectly when I created the unit test, or is the implemented code that extracts the content from .docx files in [extract.py](https://github.com/purplsquirr3l/practicum-example-repo/blob/main/textken/extract.py) wrong? Either way, this failure has alerted me that something did not go according to plan and that I need to take another look at the code to make some alterations. This is a great thing to find out before I either push the code into production or continue to build upon this code expecting it to perform in a way that it clearly doesn't.

As all of this probably indicates that while testing is easy to implement, it is something that takes thought and planning. However, if done correctly, the quality and reliability of the resulting code is usually better than if proper testing had not been in place, and it hopefully prevents us from releasing code that does not perform as expected.

# Additional References
1. [Improve Your Python: Understanding Unit Testing](https://jeffknupp.com/blog/2013/12/09/improve-your-python-understanding-unit-testing/)
2. [Python 3 Testing: An Intro to unittest](https://www.blog.pythonlibrary.org/2016/07/07/python-3-testing-an-intro-to-unittest/)
3. [A simple introduction to Test Driven Development with Python](https://medium.freecodecamp.org/learning-to-test-with-python-997ace2d8abe)
4. [Unit Testing With Python Unittest – Example & Working](https://data-flair.training/blogs/python-unittest/)


# Footnotes
<sup>1</sup> There are several assert methods beyond just the `assertEqual` method. See the [documentation](https://docs.python.org/3/library/unittest.html#unittest.TestCase) for more examples.

<sup>2</sup> Tests can also be run directly from your IDE of choice, I just chose to run these from the command line for demonstrative purposes.

<sup>3</sup> The gray boxes in the images obscure parts of the file paths that I didn't want to show here.
