# ET-574 Project II – Math Function Library
## Group 3

### 1. Project Description

This project is a Python Math Function Library developed for ET-574. It contains mathematical functions created by group members. Each function includes input validation, documentation, and unit tests to verify that it works correctly.

The project uses Python's `unittest` framework for testing.

### 2. Group Members

| Member | Responsibility |
|---|---|
| Humaun Ahmed | Function implementation, unit testing, issue tracking, and project integration |
| Kerby Josheph | Function implementation, unit testing, issue tracking, and project integration |
| Kenn [Last Name] | Group member; function selection and contribution pending |

### 3. Mathematical Functions

The following four functions have been implemented:

| Function | Assigned Member | Description |
|---|---|---|
| `factorial(n)` | Humaun Ahmed | Calculates the factorial of a non-negative integer. |
| `volume_of_sphere(r)` | Humaun Ahmed | Calculates the volume of a sphere. |
| `sqrt(x)` | Kerby | Calculates the square root of a non-negative number. |
| `area_of_circle(r)` | Kerby | Calculates the area of a circle. |

### 4. Function Documentation and Input Validation

Each function includes a docstring describing:
- Function name
- Purpose
- Parameters
- Return value

Input validation is included to handle invalid data types and negative inputs where applicable.

### 5. Unit Testing

The project uses Python's built-in `unittest` framework.

The `test_math.py` file contains 12 unit test cases covering the four implemented functions.

| Function | Number of Tests |
|---|---:|
| `factorial(n)` | 3 |
| `volume_of_sphere(r)` | 3 |
| `sqrt(x)` | 3 |
| `area_of_circle(r)` | 3 |
| **Total** | **12** |

The tests cover:
- Typical inputs
- Edge cases, including zero
- Invalid inputs, including negative values

Group members also complete unit tests for their own functions and cross-test functions assigned to other members.

### 6. Running the Unit Tests

To run all unit tests, open the terminal in the project directory and enter:

```bash
python -m unittest test_math.py
```

To display individual test results, enter:

```bash
python -m unittest test_math.py -v
```

A successful test run displays:

```text
Ran 12 tests

OK
```

### 7. Project Files

| File | Description |
|---|---|
| `my_math.py` | Contains the mathematical functions. |
| `test_math.py` | Contains unit tests for the mathematical functions. |
| `issue_tracking.csv` | Tracks project tasks, assignments, statuses, and commit IDs. |
| `README.md` | Contains project information, function descriptions, and testing instructions. |

### 8. Version Control and Collaboration

GitHub is used for project collaboration and version control.

The group uses:
- GitHub repository for storing project files.
- GitHub commits to track changes.
- Issue tracking to organize and assign tasks.
- Unit testing to verify function correctness.

Each member is responsible for contributing to the project and understanding the overall code.

### 9. Project Status

The four functions listed above have been implemented and integrated into `my_math.py`.

All 12 current unit tests have passed successfully.

Kenn's function selections and contributions remain pending confirmation.Kenn did not response anything. Any additional functions or testing work will be documented when completed.