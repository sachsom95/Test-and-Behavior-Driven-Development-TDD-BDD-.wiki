### Testing Example

Here we will try to run another example by implementing a Stack and applying test on this example

So stack will have 3 implementation 
- Push
- Pop
- Peek

For this we will write the test case we will import TestCase from unittest this allows us to leverage the functions of uniittest for better writting of tests

```py
 from unittest import TestCase
```

next we import the function to test we will import like this

```py
from stack import Stack
```


Now lets write the class that will run our tests. 

```py

from unittest import TestCase
from stack import Stack

class StackTestCase(TestCase):
    def setUp(self):
        self.stack = Stack()

    def tearDown(self):
        self.stack = None
```

the setup and teardown are called automatically before and after execution of test so a typical full example would look like this

```py

from unittest import TestCase
from stack import Stack

class StackTestCase(TestCase):
    def setUp(self):
        self.stack = Stack()

    def tearDown(self):
        self.stack = None

    def test_push(self):
        self.stack.push(9)
        self.assertEqual(self.stack.peek(),9)
    
    def test_pop(self):
        self.stack.push(9)
        self.assertEqual(self.stack.pop(),9)
        self.assertTrue(self.stack.is_empty())
```
Now if we go with pytest route it will look like this

```py
  import pytest
  from stack import Stack

  class TestStack:
      def setup_method(self):
          self.stack = Stack()

      def teardown_method(self):
          self.stack = None

      def test_push(self):
          self.stack.push(9)
          assert self.stack.peek() == 9

      def test_pop(self):
          self.stack.push(9)
          assert self.stack.pop() == 9
```


Simpler way with fixture 

```py

  import pytest
  from stack import Stack

  @pytest.fixture
  def stack():
      return Stack()

  def test_push(stack):
      stack.push(9)
      assert stack.peek() == 9

  def test_pop(stack):
      stack.push(9)
      assert stack.pop() == 9

```

### Note

Lets say we want to test if stack is empty in this case if we do

```py
    def test_is_empty(self):
        """Test if the stack is empty"""
        self.assertRaises(IndexError, self.stack.peek())
```

This will fail as `self.stack.peek() gets executed and it throws error before our code listens in this scenario we send reference of the function
```py
    def test_is_empty(self):
        """Test if the stack is empty"""
        self.assertRaises(IndexError, self.stack.peek)
```
or prime using a context manager like this 

```py
    def test_is_empty(self):
        """Test if the stack is empty"""
        with self.assertRaises(IndexError):
            self.stack.peek()
```
In this case we wait to listen for the Exception to be raised

