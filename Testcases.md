* Every unit tests are android instrumented tests under **/src/androidTest/**
* Tests with static final attributes can be modified to suit the implementation.


## Functionality tests with junit5:
>* Java classes with functionality under **/src/main/java/** have a test class that has its name as the respective name of the class to be tested with “Test” as ending.
>* Parameterized Tests for Javascript Interface classes under **/src/main/java/js_interfaces/interfaces/** use csv files under **/src/androidTest/resources/** as input for the parameters to simulate the input from UI with different cases. Parameter displayCase is only used as a way to show the case name at the test result.

## UI automated tests:
>* UI is tested using Espresso Web and the tests can be found under the ui folder.
>* Each test class represents the html page which to be tested.
>* Tests under AppHTMLTest class are executed under a given order to save resources and avoid repeating a certain process.
>* Constants used to run the tests are defined under [**Constaints.java**](https://github.com/bp-group-60/Hybrider-Passwortmanager/blob/dev/app/src/androidTest/java/tu/bp21/passwortmanager/ui/UITestConstaints.java)

## Problem with tests
Tests might be failed on old phones due to phone’s performance. Try to increase the static final int delay attribute to solve the problem. 