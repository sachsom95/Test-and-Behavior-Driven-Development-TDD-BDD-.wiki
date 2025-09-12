### Fixtures

Text Fixtures helps us to establish an initial state, we can also ensure that each test can be run in isolation what that means is that we can have same state for every run of tests. An example of a fixture would be loading of database with known data. Let's say we are testing a user management system and in that we have a function to delete a user in that case we will need the data to be loaded in before user can be deleted. We also then have another function that may fetch same user and in that case we want to make sure the data is brought back to the initial state.

Basically anything we need to setup proper environment to execute a test can be established using fixtures

We will compare the PuUnit and PyTest fictures but for now lets look at PyUnit ones

- def setUpModule()
  This runs once before any tests

- def tearDownModule()
  Runs once after all tests

Note that the above are for normal python modules(files) 

Then there is the class variants

```py


class MyTestCase(TestCase):
    @classmethod
    def setUpClass(cls): #runs once before test case
        pass

    @classmethod
    def tearDownClass(cls): #runs once after all tests
        pass
```

Then there is `setUp` and `tearDown` these run between each test

```py
class MyTestCase(TestCase):
    @classmethod
    def setUpClass(cls): #runs once before test case
        pass

    @classmethod
    def tearDownClass(cls): #runs once after all tests
        pass

    def setUp(self):   #runs before each test
        pass

    def tearDown(self): #runs after each test   
        pass
```
### Example

```py
class TestAccountModel(TestCase):
    @classmethod
    def setUpClass(cls):
        app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///:memory:"
        Account.init_db(app) # connect to db

    @classmethod
    def tearDownClass(cls):
        dn.session.close()

    def setUp(self):
        db.drop_all()
        db.create_all()

    def tearDown(self):
        db.session.remove()
        db.drop_all()
```

Here we can see a classmethod that is run once which is setting up the db connection this is an expensive operation so we do not want this to happen for every test. Then we have setup methid that recreates the db for every test so that we have same data all the time along with teardown methods.

### Fixture Structures
Sometimes we want to load data for testing in this scenario its good to have a folder called fixture which can contain all our data. Example

```py
ACCOUNT_DATA = {}

@classmethod
def setUpClass(cls):
    global ACCOUNT_DATA
    with open("tests/fixtures/accounts.json") as f:
        ACCOUNT_DATA = json.load(f)

def test_account_creation(self):
    account = Account(**ACCOUNT_DATA[0])
    db.session.add(account)
    db.session.commit()
    self.assertIsNotNone(account.id)
```

Here we load up the data from file then we use that data for all our test.
