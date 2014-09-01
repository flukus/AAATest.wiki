This is both an intro to TDD and an intro to AAATest.

Starting with a simple project that resemebles an MVC web application. The complete source in the project.

First off, we'll make a a product controller and a product test

The ProductController is very straight forward and at the moment does not contain any real code:

    public class ProductController {
        public ActionResult View(int id) {
            throw new NotImplementedException();
        }
    }

Next we need to create a test fixture.
A test fixture is just a way of grouping tests together.
In our object oriented world, we create the test fixture by declaring a class that inherits from TestFixture&lt;T&gt;, where T is the type of class that wou will be testing.

    public class ProductController_View : TestFixture<ProductController> {
    }

A test fixture is defined  Notice that the name of the class id ProcutController_View.
This is because we will only test the View method and any other methods will go into a different test fixture.
The Single Responsability Principle applies to tests just as much as production code.

Of course, we need some tests in there as well but before we can do that, we need some requirements.

Functional Requirements:

1. The product will be loaded from the database.
2. The method will return a view result.
3. The DataItem of the result will be a type of ProductViewVM

Implied Requirements

As with most requirements, our functional requirements leave a great deal of undefined behaviour.
So with our knowledge of the system, let's flesh this out a bit:

1. If id is 0 throw an exception.
2. If id is negative throw an exception.
3. When loading the product from the database, our repository should be used.
4. If the Product is not found, throw an exception. 
5. The product returned from the database will be used as the source of the ProductViewVM.

There, that's something we can use to actually get started.
We'll start off simple and check that a ArgumentException is thrown if the method recieves 0 as the id.
To do this we create a public method in the ProductController_View fixture:

    public void ExceptionWhenId0() {
        Act(x => x.View(0));
        AssertException<ArgumentException>("id must be provided. Provided value was: '0'");
    }

AAATest is based off the "Arrange, Act, Assert Principal". This test happens to be so trivial that no arrange step is neccessary, so we'll leave that for later.

The Act method takes an Action and executes it with a new instance of the type under test, which is defined by the test fixture.
In this case the AAATest framework creates a new ProductController and passes it to the action that the test provides (x.View(0)).
The test also passes the parameters to the method, 0 for the id.

Finally, in the Assert phase, we check what the result of the Act phase was.
Here we want to ensure the An ArgumentException was thrown and that is has the specified string.

We should now run this and check that it fails. This is now as red-green-refactoring and is the basis of TDD.
First we make a test. Then we run it to make sure it failed. Then we refactor our production code (the ProductController) until it passes.
In this case however, we are going to ad our second test first, as they are so similar:


    public void ExceptionWhenIdNegative() {
        Act(x => x.View(-2893));
        AssertException<ArgumentException>("id must be provided. Provided value was: '-2893'");
    }

As you can see, it's essentially the same as the previous test, but uses a negative number instead of zero.
In real code you could make the id variable an unsigned int. I haven't done so here to demonstrate that it's perfectly ok to have many, similar looking tests.
It is called the "Single Assert Principle". Each test should only be verifying one thing, without this our tests become hard to maintain.

Now, onto the actual code. Let's make our tests pass! It's a simple matter of adding a guard clause at the start of the method:

        public ActionResult View(int id) {
            if (id <= 0)
                throw new ArgumentException(string.Format("id must be provided. Provided value was: '{0}'", id));
            throw new NotImplementedException();
        }

Now our tests pass (green) but our method is still not complete. In keeping with TDD we'll go back to red by writing some more tests.


Why test for invalid arguments?

If we don't perform this check then a null reference exception may occur later on, depending on how the code ends up.




On to requirement 3. In this fictional application, we are using a fictional ORM that is exposed via an IRepository interface.
All of our data access will be performed be the repository.

Because it is external to the object under test, we don't need to test it (at least not in this test fixture).
We just need an implimentation that will return the results we want. The easiest way to this in a unit test is via mocking.
AAATest is integrated with the excelent mocking library Moq.

So let's create a test that enures that the product is loaded from the repository:

    public void ProductLoadedFromRepository() {
            Arrange((IRepository x) => x.GetById<Product>(27))
                .Returns(new Product())
                .Verifiable();
            Act(x => x.View(27));
            Assert();
    }

First of all, we've added an Arrange statement. The Arrange steps are responsible for setting up the world around the unit test.
In this case, we are setting up our mock IRepository to return a product when we call GetById<Product>(27).

The returns statement decides which object to return when the mocked method is called. In this case, we return a new product and don't care about it's values (that's for another test).

The means that we won't to verify that the method is called. This verification is performed when we call Assert().

If we run this test now it will fail. The GetById method is not being called, the ProductController isn't even aware of the IRepository yet. So how do we make our test green?

The IOC Principal

So now our ProductController needs to work with the repository, ProductController depends on IRepository. To do this, we'll use a method know as Inversion of Control.
IOC essentially means that instead of a class creating it's dependencies, it instead declares what it's dependencies are and outside source provides them when the object is created.
The creator can be custom code but once a project get's beyond a trivial size an IOC framework is frequently used. We won't go into that here, but let's enable IOC for our ProductController:


    public class ProductController {

        private readonly IRepository Repository;

        public ProductController(IRepository repository){
            Repository = repository;
        }

        .......
    }

As you can see, we added an IRepository member variable and a constructor which sets this variable.
When AAATest creates the ProductController it will look at the constructor and automatically create a mock for it.
Now, to get our test to pass we just need to update the view method to use the repository:

    public ActionResult View(int id) {
        if (id <= 0)
            throw new ArgumentException(string.Format("id must be provided. Provided value was: '{0}'", id));
        var product = Repository.GetById<Product>(id);
    }

test valid product goes here

test valid result goes here


Why don't we test the repository?

Difference between unit and integration test, etc.



