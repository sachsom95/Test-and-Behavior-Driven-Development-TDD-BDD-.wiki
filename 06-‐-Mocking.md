Mocking is critical for ensuring that we test only our code and no other external systems. Its basically a process of creating objects that mimic real world objects.
For example i want to test making a request to imdb server. But it does not make sense for us to ping actual server for every test or what happens if the server goes down. Mock allows us to isolate the system. Mocking allows us to have full control of the external system so that we can simulate failures, happy path and all such scenarios. 

Any time we want to isolate a test from remote call or external systems we can use mocks.

There are 2 types of mocks

- Patches
  This is where you hijack a function call and change the functions behaviour, this is very powerful as we can simulate all types of scenarios like failures

- Mock
  Mocks an entire object not just a function. This is best used to return a value.

### Patching 
















