# Testing

## Test distribution

The more complex the tests are (higher on the pyramid below), the higher the cost of testing becomes. Lower level testing is cheaper and faster. The complexity and time that is required to run the tests are also major psychological reasons people often refuse to run them. Therefore, we are more likely to run tests if we have a fast suite, which tightens the feedback loop.

![](https://d2h1nbmw1jjnl.cloudfront.net/ckeditor/pictures/data/000/000/158/content/typical_pyramid-1024x938.jpg)

The pyramid above shows a model amount of tests in a project. In general, the lower the abstraction level, the more tests there should be to cover it. Of course in perfect situation, all kinds of tests shown above should be used in proper mix to assure the quality of software.

## Manual tests

Typically performed by professional testers that are very good at finding edge cases in which system can break down. Obviously, the most costly method of testing, requiring a lot of resources.

## End to end tests

The highest abstraction level of automated testing. On this level we have the entire system running live and being tested. This means that - especially in very complex systems - we often times have thousands of components cooperating to get user request done. This means that it's nearly impossible to cover every execution path - testing scope needs to be adjusted to needs.

## Integration tests

These tests are aimed on validation of multiple components talking to one another (at least two). This does not mean though that we have to communicate with external components to perform the tests - this communication can still be mocked if needed.

Because of multiple components being tested as one interlocking mechanism, the number of paths to be tested is much higher, which makes covering all of them more costly than unit testing.

## Unit tests

Very small and granulated tests that run fast and should yield the same results every time. Mocks,stubs and fakes are very often in use here to break dependencies. Cheap to write and cheap to execute.

### Basic unit test writing rules

1. Each test should run in isolation. That means that the way they are executed should never affect the result and tests should not interfere with each other. Running in parallel, different testing order - all that should not change the behavior.
2. Every test should consist of three parts:
    1. preparation,
    2. execution,
    3. assertion.
3. They should be very easy to read and maintain (in most cases - just a few lines of code).
4. They should never depend on external components (servers, files, etc.) - all operations should be ran in memory.