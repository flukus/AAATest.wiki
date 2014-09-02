
Welcom to TDD

This tutorial serves as both an introduction to TDD and an introduction to AAATest.
Because it goes over many of the fundamentals of AAATest, it is the recommeneded starting point even for those already familiar with TDD.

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
Let's put our testing hat on and think of some of the errors that could occur and what we will do about them, as well as other assumptions we make based on our knowledge of the application:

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

AAATest is based off the "Arrange, Act, Assert Pattern". This test happens to be so trivial that no arrange step is neccessary, so we'll leave that for later.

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
        return null;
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

TODO: AAATest currently lacks support for verifying that a method is only called once.

First of all, we've added an Arrange statement. The Arrange steps are responsible for setting up the world around the unit test.
In this case, we are setting up our mock IRepository to return a product when we call GetById<Product>(27).

The returns statement decides which object to return when the mocked method is called. In this case, we return a new product and don't care about it's values (that's for another test).

The means that we won't to verify that the method is called. This verification is performed when we call Assert().

If we run this test now it will fail. The GetById method is not being called, the ProductController isn't even aware of the IRepository yet. So how do we make our test green?

The IOC Principle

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
        return null;
    }

Now we have a product, or so we think. Before moving on let's think about what happens if the returned product is null.
It's easier for us to track down an error when we fail early, with an explicit error condition. So we'll create a test to make sure that is the case:

    public void ExceptionWhenUnknownId() {
        Arrange((IRepository x) => x.GetById<Product>(99))
            .Returns<Product>(null);
        Act(x => x.View(99));
        AssertException("Unable to find product with id: '99'");
    }

Here we are arranging the IRepository to explicit return a null value, then testing that the appropriate exception is thrown.
This test is now failing so we update ProductController with this:


    public ActionResult View(int id) {
        if (id <= 0)
            throw new ArgumentException(string.Format("id must be provided. Provided value was: '{0}'", id));

        var product = Repository.GetById<Product>(id);
        if (product == null)
            throw new Exception(string.Format("Unable to find product with id: '{0}'", id));
        return null;
    }

Back to green. Finally it's time to test the results of the method, that a ViewResult is being created and populated appropriately. First of all, the test:


    public void ResultFromReturnedObject() {
        Arrange((IRepository x) => x.GetById<Product>(It.IsAny<int>()))
            .Returns(new Product { Id = 76, Name = "Super Awesome Gizmo" });
        Act(x => x.View(76));
        Assert<ViewResult, ProductViewVM>(x => x.DataItem)
            .Equal(x => x.ProductName, "Super Awesome Gizmo")
            .Equal(x => x.ProductId, 76);
    }

The first thing to notice is that we arrange IRepository to return a product with specific values.
I previous tests we didn't really care what those values we're, but now we want to ensure that the correct properties are being set on the view result.

Our assert statment is a lot more complex than previouse examples.
First it is checking that the type of object returned is a ViewResult.
Remember, the contract on View is that it returns an ActionResult. So it's worth ensuring that we return the correct type.
With our action, we also check that the type of DataItem is a ProductViewVM. Again, the only contract that ViewResult comes with is that DataItem is an object.
Finally, we check that the values of the DataItem (ProductName and ProductId) have been seen to what we expected.

Our Assert statment is another good example of the single assert principle.
The principle does not mean that only one check can be made at once, but that you should only check for one group of things.

Now we update ProductController again to return an actual value and our tests pass:


    public ActionResult View(int id) {
        if (id <= 0)
            throw new ArgumentException(string.Format("id must be provided. Provided value was: '{0}'", id));

        var product = Repository.GetById<Product>(id);
        if (product == null)
            throw new Exception(string.Format("Unable to find product with id: '{0}'", id));

        var vm = new ProductViewVM() {
            ProductId = product.Id,
            ProductName = product.Name
        };

        return new ViewResult(vm);
    }

So what did our TDD approach achieve? First of all, by put the tester hat on we thought about what could go wrong, the failure conditions.
Let's have a look at what ProductController might have looked without a TDD approach:


    public class ProductController {

        public ActionResult View(int id) {
            var repository = new Repository("ConnectionString");
            var product = Repository.GetById<Product>(id);
            var vm = new ProductViewVM() {
                ProductId = product.Id,
                ProductName = product.Name
            };
            return new ViewResult(vm);
        }
    }

First of all, our defensive programming statements aren't in there. If id is invalid then we don't find out until a NullReferenceException is thrown when creating the ProductViewVM.
If we are debugging an issue like this we have to trace back our application from where the exception was thrown to the actual error.
The time it takes to go from a fairly meaningless NullReferenceException to a stack trace makes the minute or so it takes to write the test seem quite trivial.
By throwing the ArgumentException early we are saving time for our future selves by telling them exactly what the issues is.

Defensive programming can be done without TDD of course, but they go together very well.
Defensive programming fails early and fails explicitly.
TDD gives us a lens to analyse what could fail.

The other issues lies int creating the repository. First of all, it requires a connection string, this will generally be pulled from the configuration.
It is also an IDisposable, but we forgot to dispose of it. This means that we potentially leave dangling connections around and likely won't find out until our application blows up in production.
By creating our dependency in-line it puts a lot of repsponsability into every action our application contains.

Most importantly, we have unwittingly made our application imposssible to unit test.
This code has a very strict dependency on the database being there and the correct products being in place, as well as the database and ORM configuration.
We might be tempted to think that ProductController is simple enough that it doesn't need unit tests, but what happens down the track when you add a little bit more logic that has proven error prone?

Do you create the unit test then and refactor ProductController to be testable? In our example this is relatively simple,
but six months from now when we've added dozens of features it would introduce a lot of risk and could potentiallt break several things.

The usually answere when it get's to this stage is to not add the tests, to continue on the revolving door of one bug fix breaking another use case.
This is a gross waste of time for everyone involved:

1. The users, who have to encounter and report the bug.
2. The support staff, who have to talk to the users, find out the issue, triage the bug.
3. The developer, who with very little information has to identify and fix the bug, then hope that nothing else broke in the process.
4. The testers, who have to ensure that it is checked and then perform regression tests to find out if anything else broke.

Even a single pass through this could take a week of man hours. Our unit tests took minutes to write and avoided all this from occuring frequently, if not completely.

Why don't we test the repository?

Difference between unit and integration test, etc.



