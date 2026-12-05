
# LAB 3 – CODE COVERAGE & STATIC CODE REVIEW


# 1.0 INTRODUCTION

Software testing is an important activity in software development because it helps ensure that applications function correctly and meet their expected requirements. One technique used to evaluate the effectiveness of software testing is code coverage.

Code coverage measures how much of a program's source code is executed when a test suite runs. It helps developers identify untested sections of code and determine whether additional test cases are needed.

In Java development, automated code coverage tools can collect execution information and generate reports showing which statements, branches and other code structures have been tested.

This report discusses three automation tools used for Java code coverage: JaCoCo, OpenClover and IntelliJ IDEA Code Coverage. The discussion focuses on statement coverage, branch coverage and path coverage, including their functions, advantages and limitations.

# 2.0 TYPES OF CODE COVERAGE

There are several types of code coverage used to evaluate software testing effectiveness.

## 2.1 Statement Coverage

Statement coverage measures the percentage of executable statements that have been executed at least once during testing.

The purpose is to ensure that the test cases execute all important statements in the program.

**Formula:**

Statement Coverage = (Executed Statements / Total Executable Statements) x 100%

**Example:**

If a Java program contains 10 executable statements and the test cases execute 8 statements:

Statement Coverage = (8 / 10) x 100%

Statement Coverage = 80%

This indicates that 80% of the executable statements have been tested.

## 2.2 Branch Coverage

Branch coverage measures whether every possible outcome of a decision has been executed.

For example, an if statement normally has two outcomes:
- True
- False

Both outcomes should be tested to achieve complete branch coverage for that decision.

**Formula:**

Branch Coverage = (Executed Branches / Total Branches) x 100%

**Example:**

If a program contains 8 possible branch outcomes and the test cases execute 6 outcomes:

Branch Coverage = (6 / 8) x 100%

Branch Coverage = 75%

This means that 75% of the possible decision outcomes have been tested.

## 2.3 Path Coverage

Path coverage measures whether different execution paths through a program have been tested.

A path represents a sequence of statements and decision outcomes followed during program execution.

For example, a program with multiple if-else conditions may have several possible execution paths.

Path coverage helps identify combinations of conditions that have not been tested.

However, achieving 100% path coverage can be difficult because loops and multiple decisions may create a very large or potentially unlimited number of paths.

# 3.0 AUTOMATION TOOLS FOR JAVA CODE COVERAGE

This section discusses three automation tools that support code coverage measurement in Java applications.

## 3.1 JaCoCo (Java Code Coverage)

JaCoCo is a Java code coverage library used to measure how much of an application is executed during software testing.

It collects execution information while Java applications or test cases are running and generates reports that help developers identify untested code.

JaCoCo can be integrated with Java build tools such as Maven, Gradle and Ant.

### Main Features

1. Measures instruction coverage.
2. Provides line coverage.
3. Measures branch coverage.
4. Generates HTML, XML and CSV reports.
5. Identifies code that has not been executed.
6. Supports integration with automated testing and continuous integration workflows.

### Coverage Supported

**Statement-related coverage:**

JaCoCo measures instruction coverage, which counts executed Java bytecode instructions. It also provides line coverage when source line information is available. Instruction coverage should not be confused with an exact source-level statement count.

**Branch coverage:**

JaCoCo measures whether the possible outcomes of decision structures, such as if and switch statements, have been executed.

**Path coverage:**

JaCoCo does not provide exhaustive path coverage as a standard coverage counter. Developers need to design additional test cases to exercise important execution paths.

### Advantages

- Free and open-source.
- Easy integration with Maven and Gradle.
- Provides detailed coverage reports.
- Helps developers identify untested code.
- Suitable for automated Java testing.

### Limitations

- Does not provide exhaustive path coverage.
- Requires integration with the project build and testing process.
- Instruction coverage is different from source-level statement coverage.

Official Website:
https://www.jacoco.org/jacoco/

## 3.2 OpenClover

OpenClover is a code coverage and code metrics tool designed for Java, Groovy and AspectJ applications.

It works by instrumenting source code and collecting information about which parts of the application are executed during testing.

OpenClover provides reports that help developers understand how effectively their test cases cover the application.

### Main Features

1. Measures statement coverage.
2. Measures branch coverage.
3. Measures method coverage.
4. Provides detailed code coverage reports.
5. Supports integration with build systems.
6. Helps identify areas that require additional testing.

### Coverage Supported

**Statement coverage:**

OpenClover measures whether individual statements have been executed during testing.

**Branch coverage:**

It records whether decision outcomes, such as True and False conditions, have been exercised.

**Path coverage:**

Path coverage is not one of its documented basic coverage metrics. Its standard reports focus on statement, branch and method coverage rather than exhaustive path enumeration.

### Advantages

- Provides detailed coverage information.
- Supports Java and Groovy applications.
- Helps identify untested statements and branches.
- Provides useful reports for software developers.
- Supports integration with Java development workflows.

### Limitations

- Does not provide exhaustive path coverage as a standard metric.
- Requires source code instrumentation.
- Its setup and integration may require additional configuration.

Official Website:
https://openclover.org/

Documentation:
https://openclover.org/documentation

## 3.3 IntelliJ IDEA Code Coverage

IntelliJ IDEA is an integrated development environment (IDE) developed by JetBrains.

It provides code coverage functionality that allows developers to execute Java test cases and examine which parts of their source code have been tested.

The coverage feature can be accessed through the Run with Coverage option.

It provides visual indicators directly inside the source code editor, making it easier to identify executed and unexecuted sections.

### Main Features

1. Provides line coverage information.
2. Supports branch coverage.
3. Displays coverage results inside the IDE.
4. Identifies executed and unexecuted code.
5. Supports coverage analysis during test execution.
6. Provides coverage summaries for classes and methods.

### Coverage Supported

**Statement-related coverage:**

IntelliJ IDEA provides line coverage information showing which source code lines have been executed.

**Branch coverage:**

It can identify whether decision outcomes have been exercised during testing, depending on the selected coverage runner and supported report data.

**Path coverage:**

IntelliJ IDEA does not provide exhaustive path coverage as a standard coverage measurement.

### Advantages

- Easy to use for Java developers.
- Coverage results are displayed directly in the editor.
- Helps identify untested lines and branches.
- Supports different coverage runners.
- Convenient integration with Java testing workflows.

### Limitations

- Requires an appropriate IDE setup.
- Some advanced features depend on the selected edition and coverage runner.
- Does not provide exhaustive path coverage.

Official Website:
https://www.jetbrains.com/idea/

Documentation:
https://www.jetbrains.com/help/idea/code-coverage.html

# 4.0 COMPARISON OF THE THREE AUTOMATION TOOLS

The following table compares the three Java automation tools based on their coverage capabilities.

| Criteria | JaCoCo | OpenClover | IntelliJ IDEA |
|---|---|---|---|
| Statement-related coverage | Instruction and line | Statement | Line |
| Branch coverage | Yes | Yes | Yes |
| Path coverage | Not exhaustive | Not a standard metric | Not a standard metric |
| HTML reports | Yes | Yes | Coverage interface and reports |
| Java support | Yes | Yes | Yes |
| IDE integration | Yes | Yes | Built-in |
| Automated testing integration | Yes | Yes | Yes |

**Note:** Line coverage and instruction coverage are related to statement execution but are not identical to exact source-level statement coverage. None of these tools should be presented as providing exhaustive path coverage through their standard coverage reports.

# 5.0 IMPORTANCE OF CODE COVERAGE TOOLS

Code coverage tools provide several benefits during software development and testing.

### 5.1 Identify Untested Code

Coverage reports help developers identify statements and decision outcomes that have not been executed during testing.

### 5.2 Improve Testing Effectiveness

Developers can use coverage results to design additional test cases and improve the quality of their test suites.

### 5.3 Reduce Software Defects

Testing additional code paths and decision outcomes may help discover defects before software is released.

### 5.4 Support Software Quality Assurance

Automated coverage reports provide measurable information that can be used during software quality reviews.

### 5.5 Save Time

Automated tools measure code execution and generate reports faster than manually tracing every statement and decision.

# 6.0 CHALLENGES OF PATH COVERAGE

Although statement and branch coverage are useful measurements, path coverage can be more difficult to achieve.

A program with several decision statements may contain many possible execution paths.

Loops can increase the number of possible paths because they may execute different numbers of times.

For example, a method containing three independent binary decisions can have up to eight theoretical combinations of decision outcomes.

However, some combinations may not be reachable depending on the program logic.

Therefore, developers usually prioritise important execution paths based on program requirements, risk and testing objectives.

Code coverage tools can help identify missing statements and branches, but testers still need to design appropriate test cases to examine important execution paths.

# 7.0 CONCLUSION

In conclusion, JaCoCo, OpenClover and IntelliJ IDEA are useful automation tools for measuring Java code coverage.

JaCoCo provides instruction, line and branch coverage measurements. OpenClover provides statement, branch and method coverage. IntelliJ IDEA provides visual line and branch coverage information through its coverage functionality.

All three tools help developers identify untested code and improve the effectiveness of software testing.

However, path coverage is more complex than statement and branch coverage because it requires testing different combinations of execution paths. The three tools discussed do not provide exhaustive path coverage as a standard coverage metric.

Overall, automated code coverage tools support software quality assurance by providing measurable testing information and helping developers identify areas that require further testing.

# 8.0 REFERENCES

1. JaCoCo. (n.d.). *JaCoCo Java Code Coverage Library*. https://www.jacoco.org/jacoco/

2. JaCoCo. (n.d.). *Coverage Counters*. https://www.jacoco.org/jacoco/trunk/doc/counters.html

3. OpenClover. (n.d.). *OpenClover Documentation*. https://openclover.org/documentation

4. OpenClover. (n.d.). *About Code Coverage*. https://openclover.org/doc/manual/latest/general--about-code-coverage.html

5. JetBrains. (n.d.). *Code Coverage*. IntelliJ IDEA Documentation. https://www.jetbrains.com/help/idea/code-coverage.html
