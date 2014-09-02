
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

Back to green. 

> Why don't we test the repository?
> Difference between unit and integration test, etc.




