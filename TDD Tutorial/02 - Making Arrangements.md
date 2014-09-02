
Our third requirement is to load the product via the repository as our assumption is that the repository is how all database interaction is handled.
In this fictional application, we are using a fictional ORM that is exposed via an IRepository interface.

Because it is external to the object under test, we don't need to test it (at least not in this test fixture).
We just need an implementation that will return the results we want. The easiest way to this in a unit test is via mocking.
AAATest is integrated with the excellent mocking library Moq.

A mock is a fake version of an object, this object can be a real concrete class but is more typically created by a mocking library.
The advantage of this approach is that we can manipulate the object dynamically,
which makes it easy to respond in the way that we require for our tests.

So let's create a test that ensures that the product is loaded from the repository:

    public void ProductLoadedFromRepository() {
            Arrange((IRepository x) => x.GetById<Product>(27))
                .Returns(new Product())
                .Verifiable();
            Act(x => x.View(27));
            Assert();
    }

TODO: AAATest currently lacks support for verifying that a method is only called once.

First of all, we've added an Arrange statement. The Arrange steps are responsible for setting up the world around the unit test.
In this case, we are setting up our mock IRepository to return a product when we call GetById<Product>(27) on the mocked object.

The returns statement decides which object to return when the mocked method is called. In this case, we return a new product and don't care about it's values (that's for another test).

The Verifiable statement means that the test should fail if this method is not called.
If ProductController used another mean of loading the product the the Verifiable statement would cause this to fail, even if all other results are the same.
This verification is performed when we call Assert().

If we run this test now it will fail. The GetById method is not being called, the ProductController isn't even aware of the IRepository yet. So how do we make our test green?


Dependency Injection
--------------------

So now our ProductController needs to work with the repository or to frame the statement in a more helpful way, ProductController depends on IRepository.
AAATest is based around the decency injection pattern and providing auto-magic support for it was one of the reasons for it's creation.
Dependency injection essentially means that instead of a class creating it's dependencies,
it instead declares what it's dependencies are and an outside source provides them when the object is created.
The outside source can be custom code but once a project get's beyond a trivial size an IOC framework is typically used. We won't go into that here, but let's enable IOC for our ProductController:


    public class ProductController {

        private readonly IRepository Repository;

        public ProductController(IRepository repository){
            Repository = repository;
        }

        .......
    }

As you can see, we added an IRepository member variable and a constructor which sets this variable.
When AAATest creates the ProductController it will see that an IRepository is needed to construct create one.
A mock for IRepository will automatically be created.
To get our test to pass we just need to update the view method to use the repository and we are back to green:

    public ActionResult View(int id) {
        if (id <= 0)
            throw new ArgumentException(string.Format("id must be provided. Provided value was: '{0}'", id));
        var product = Repository.GetById<Product>(id);
        return null;
    }


One More Test
-------------

Now we have a product, or so we think. Before moving on let's think about what happens if the returned product is null.
It's easier for us to track down an error when we fail early, with an explicit error condition. So we'll create a test to make sure that is the case:

    public void ExceptionWhenUnknownId() {
        Arrange((IRepository x) => x.GetById<Product>(99))
            .Returns<Product>(null);
        Act(x => x.View(99));
        AssertException("Unable to find product with id: '99'");
    }

Here we are arranging the IRepository to explicit return a null value, then testing that the appropriate exception is thrown.
To get back to green we just have to update ProductController to check if the product returned is null:

    public ActionResult View(int id) {
        if (id <= 0)
            throw new ArgumentException(string.Format("id must be provided. Provided value was: '{0}'", id));

        var product = Repository.GetById<Product>(id);
        if (product == null)
            throw new Exception(string.Format("Unable to find product with id: '{0}'", id));
        return null;
    }


> Why don't we test the repository?

> A unit test, by definition, will only test a single unit.
In practice the generally means one method of one class.
To do this, we have to assume that the implementation of IRepository works as expected.

>This concept makes our tests less fragile and more maintainable.
A change to the internals of one component will not break the tests of a component that depends upon it.

> Testing multiple components together is generally called an integration test.
Integration testing and unit testing are complimentary to one another,
one tests tiny parts in isolation, the other tests the whole system.

>AAATest however, is designed to be great for unit testing at the expense (if necessary) of integration testing, so this is the last we'll mention integration tests in this tutorial.

In the next section (Getting Results) we'll see how to ensure the unit returns a correct result.




