Assertions are native to python example

```py
answer = sum(2,3)
assert(answer == 5)
```

the test frameworks will have have better assertion methods From the class `TestCase` as its inherited from `unittest.TestCase` these are essentially syntactic sugar over the regular asset functions.

# Common Assertions for PyUnit
- assert: base assert where you get to write your own assertion
- assertEqual(a,b):  Makes it more readable than have to type `asset(a==b)`
- assertTrue(a) : Checks if assertion value is a true for a
- assertAlmostEqual(a,b): This is useful for floats as operations will floats will not be exact equals
- assertRaises(ERROR, a, args) : here we want to check if the required errors are raised on a function. We need to pass the assertion class what function it call and arguments.

There are lot more assertions we can use.

### Example 
Here is code for area of a triangle 

```py
def area_of_a_triangle(base: float, height: float) -> float:
    """Calculates the area of a triangle"""

    # Check if we have the correct parameter types
    if type(base) not in [int, float]:
        raise TypeError("Base must be a number")
    if type(height) not in [int, float]:
        raise TypeError("Height must be a number")

    # Check if we have the correct parameter values
    if base < 0:
        raise ValueError("Base must be a positive number")
    if height < 0:
        raise ValueError("Height must be a positive number")

    return (base /2) * height
```


Now lets look at the test case for this 

```py

from unittest import TestCase
from triangle import area_of_a_triangle

class TestAreaOfTriangle(TestCase):

    def test_float_values(self):
        """ Test areas when values are floats """
        self.assertAlmostEqual(area_of_a_triangle(3.4556, 8.3567), 14.43870626)
        self.assertEqual(area_of_a_triangle(2.3, 5.7), 6.555)

    def test_integer_values(self):
        """ Test areas when values are integers """
        self.assertEqual(area_of_a_triangle(2, 5), 5.0)
        self.assertEqual(area_of_a_triangle(4, 6), 12.0)

    def test_zero_base(self):
        """ Test areas when base is zero """
        self.assertEqual(area_of_a_triangle(0, 5), 0.0)

    def test_zero_height(self):
        """ Test areas when height is zero """
        self.assertEqual(area_of_a_triangle(2, 0), 0.0)

    def test_zero_values(self):
        """ Test areas when base and height are zero """
        self.assertEqual(area_of_a_triangle(0, 0), 0.0)

    def test_negative_base(self):
        """ Test that ValueError is raised when base is negative """
        self.assertRaises(ValueError, area_of_a_triangle, -2, 5)

    def test_negative_height(self):
        """ Test that ValueError is raised when height is negative """
        self.assertRaises(ValueError, area_of_a_triangle, 2, -5)

    def test_negative_values(self):
        """ Test that ValueError is raised when both are negative """
        self.assertRaises(ValueError, area_of_a_triangle, -2, -5)

    def test_with_boolean(self):
        """ Test that TypeError is raised with boolean types """
        self.assertRaises(TypeError, area_of_a_triangle, True, 5)   # test booleans
        self.assertRaises(TypeError, area_of_a_triangle, 2, True)

    def test_with_string(self):
        """ Test that TypeError is raised with string types """
        self.assertRaises(TypeError, area_of_a_triangle, "base", 5) # test strings
        self.assertRaises(TypeError, area_of_a_triangle, 2, "height")

    def test_with_nulls(self):
        """ Test that TypeError is raised with null types """
        self.assertRaises(TypeError, area_of_a_triangle, None, 5) # test strings
        self.assertRaises(TypeError, area_of_a_triangle, 2, None)



```

Now here is an assignment to complete for this section

# TDD Assignment: Triangle Calculator

## Learning Objectives
- Practice Test-Driven Development (TDD) workflow
- Write tests before implementation
- Use nose/pytest for running tests
- Understand test coverage
- Practice the Red-Green-Refactor cycle

## Prerequisites
- Review `triangle.py` and `test_triangle.py` 
- Install testing tools: `pip install nose2 pytest pytest-cov coverage`

## Assignment Overview
You'll extend the triangle module with new functions following TDD principles. For each exercise:
1. **RED**: Write failing tests first
2. **GREEN**: Implement minimal code to pass tests
3. **REFACTOR**: Improve code while keeping tests green

---

## Exercise 1: Perimeter Calculator (Beginner)

### Task
Add a function `perimeter_of_triangle(side1, side2, side3)` that calculates the perimeter.

### Requirements
1. **Write tests first** in `test_triangle.py`:
   - Test with integer values (3, 4, 5) → expects 12
   - Test with float values (2.5, 3.5, 4.0) → expects 10.0
   - Test with zero values → should raise ValueError
   - Test with negative values → should raise ValueError
   - Test invalid triangle (1, 2, 10) → should raise ValueError (sum of two sides must be > third side)

2. **Run tests** to see them fail:
   ```bash
   nosetests test_triangle.py::TestPerimeterOfTriangle -v
   # or
   pytest test_triangle.py::TestPerimeterOfTriangle -v
   ```

3. **Implement** the function in `triangle.py` to pass all tests

4. **Check coverage**:
   ```bash
   nosetests --with-coverage --cover-package=triangle
   # or
   pytest --cov=triangle --cov-report=term-missing
   ```

---

## Exercise 2: Triangle Type Classifier (Intermediate)

### Task
Add a function `classify_triangle(side1, side2, side3)` that returns the type of triangle.

### Requirements
1. **Write tests first**:
   - Equilateral (5, 5, 5) → returns "equilateral"
   - Isosceles (5, 5, 7) → returns "isosceles"
   - Scalene (3, 4, 5) → returns "scalene"
   - Right triangle (3, 4, 5) → returns "right"
   - Invalid triangle → raises ValueError
   - Non-numeric input → raises TypeError

2. **Run tests** to verify they fail

3. **Implement** the function using TDD approach:
   - Start with simplest case (equilateral)
   - Add one case at a time
   - Run tests after each addition

---

## Exercise 3: Heron's Formula (Advanced)

### Task
Add `area_using_herons_formula(side1, side2, side3)` to calculate area using Heron's formula.

### Formula
```
s = (side1 + side2 + side3) / 2
area = sqrt(s * (s - side1) * (s - side2) * (s - side3))
```

### Requirements
1. **Write comprehensive tests**:
   - Known triangle (3, 4, 5) → area should be 6.0
   - Equilateral (2, 2, 2) → area ≈ 1.732
   - Test floating point precision using assertAlmostEqual
   - Invalid triangle → raises ValueError
   - Edge cases (very small values, very large values)

2. **Implement** with proper error handling

3. **Refactor** to reuse validation logic

---

## Exercise 4: Test Doubles and Mocking (Advanced)

### Task
Create a `TriangleCalculator` class that uses external validation.

### Requirements
1. **Create a validator class**:
   ```python
   class TriangleValidator:
       def is_valid_triangle(self, a, b, c):
           # Implementation here
           pass
   ```

2. **Write tests using mocks**:
   - Mock the validator to test calculator independently
   - Test that validator is called with correct arguments
   - Test behavior when validator returns False

3. **Use unittest.mock**:
   ```python
   from unittest.mock import Mock, patch
   ```

---

## Exercise 5: Parametrized Testing (Bonus)

### Task
Refactor your tests to use parametrized testing.

### For pytest:
```python
import pytest

@pytest.mark.parametrize("base,height,expected", [
    (2, 5, 5.0),
    (4, 6, 12.0),
    (3.5, 2.5, 4.375),
])
def test_area_parametrized(base, height, expected):
    assert area_of_a_triangle(base, height) == expected
```

### For nose2:
Use `parameterized` library or data-driven approach.

---

## Submission Checklist

### Required Files
- [ ] Updated `triangle.py` with new functions
- [ ] Updated `test_triangle.py` with all test cases
- [ ] Coverage report showing >90% coverage

### Commands to Run
```bash
# Run all tests
nosetests -v
pytest -v

# Check coverage
nosetests --with-coverage --cover-package=triangle
pytest --cov=triangle --cov-report=term-missing

# Generate HTML coverage report
coverage html
# Open htmlcov/index.html in browser
```

### Self-Assessment Questions
1. Did you write tests before implementation for each function?
2. Did all tests fail initially (RED phase)?
3. Did you write minimal code to pass tests (GREEN phase)?
4. Did you refactor without breaking tests?
5. Is your code coverage above 90%?

---

## Tips for Success

1. **Small Steps**: Write one test at a time
2. **Run Often**: Run tests after every small change
3. **Keep It Simple**: Implement the minimum code needed
4. **Refactor Safely**: Only refactor when tests are green
5. **Test Edge Cases**: Don't forget boundary conditions

## Common Pitfalls to Avoid
- Writing implementation before tests
- Writing too many tests at once
- Ignoring failing tests
- Not checking coverage
- Forgetting edge cases

## Extra Credit
- Add property-based testing using `hypothesis`
- Create a CI pipeline configuration (`.github/workflows/test.yml`)
- Add mutation testing using `mutmut`
- Create a test fixture for common test data

