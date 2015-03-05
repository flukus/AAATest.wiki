
Dependency Injection
--------------------

Our third requirement is to load the product via the repository as our assumption is that the repository is how all database interaction is handled.
In this fictional application, we are using a fictional ORM that is exposed via an IRepository interface.
This means that ProductController has a *dependency* on IRepository.
Dependency injection is the way to do this while keeping the code testable.

Dependency injection essentially means that instead of a class creating it's dependencies,
it instead declares what it's dependencies are (typically with a constructor) and an outside source provides them when the object is created.
The outside source can be custom code but once a project get's beyond a trivial size an IOC framework is typically used.
We won't go into that here, but let's enable dependency injection on our ProductController:


````c#
public class ProductController {

    private readonly IRepository Repository;

    public ProductController(IRepository repository){
        Repository = repository;
    }

    /* more code goes here */
}
````

If you run the previous tests now you will notice that it still works fine.
AAATest is smart enough to check the constructors for ProductController and will provide a fake version of them.


Arrange
-------

If you debug the tests you would see that repository is a real object, although it will fail if you tried to call any methods on it.
The object itself does not have any behvaiors attached to it. We have to do this during the arrange step.

So let's create a test that ensures that the product is loaded from the repository:

````c#
public void ProductLoadedFromRepository() {
        var getById = Arrange((IRepository x) => x.GetById<Product>(27))
            .Returns(new Product());
        Act(x => x.View(27));
        Assert(getById);
}
````

A few new things are introduced here. Firstly, we call Arrange with an expression,
This specifies a behavior we want to add to the IRepository.
We then add a return value to the behavior, returning a new Product.

When GetById is called on IRepository it will try to find matching behaviors.
In this case it will look for a bahavior expeccting Product to by the generic type and id to be 27.
If no matching behavior is found it will throw an exception and the test will fail.

We also store getById in a veriable to use in the Assert statement.
If the behavior has not been called then the assertion will fail.
This is because more than one behavior can be added to the same method, as we'll see in later chapters.
We want to verify that the correct behavior was called with the correct parameters.

Let's get back to green:

````c#
public ActionResult View(int id) {
    if (id <= 0)
        throw new ArgumentException(string.Format("id must be provided. Provided value was: '{0}'", id));
    var product = Repository.GetById<Product>(id);
    return null;
}
````


One More Test
-------------

Now we have a product, or so we think. Before moving on let's think about what happens if the returned product is null.
It's easier for us to track down an error when we fail early, with an explicit error condition. So we'll create a test to make sure that is the case:

````c#
public void ExceptionWhenUnknownId() {
    Arrange((IRepository x) => x.GetById<Product>(99))
        .Returns<Product>(null);
    Act(x => x.View(99));
    AssertException("Unable to find product with id: '99'");
}
````

Here we are arranging the IRepository to explicit return a null value, then testing that the appropriate exception is thrown.
To get back to green we just have to update ProductController to check if the product returned is null:

````c#
public ActionResult View(int id) {
    if (id <= 0)
        throw new ArgumentException(string.Format("id must be provided. Provided value was: '{0}'", id));

    var product = Repository.GetById<Product>(id);
    if (product == null)
        throw new Exception(string.Format("Unable to find product with id: '{0}'", id));
    return null;
}
````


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




