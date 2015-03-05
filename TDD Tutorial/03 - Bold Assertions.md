Getting Results
---------------

Finally it's time to test the results of the method, that a ViewResult is being created and populated appropriately. First of all, the test:

````c#
public void ResultFromReturnedObject() {
    Arrange((IRepository x) => x.GetById<Product>(Any<int>()))
        .Returns(new Product { Id = 76, Name = "Super Awesome Gizmo" });
    Act(x => x.View(76));
    Assert<ViewResult, ProductViewVM>(x => x.DataItem)
        .Equal(x => x.ProductName, "Super Awesome Gizmo")
        .Equal(x => x.ProductId, 76);
}
````

The first thing to notice is that we arrange IRepository to return a product with specific values.
In previous tests we didn't really care what those values were, as long as we returned a product, it didn't matter.
Now we want to ensure that the correct values are being set on the view result, so the repository will need to supply those values.

In this test we don't care about the values passed to the repository.
We use Any<int>() as a wildcard. This behavior will by applied regardless of the value supplied.
We don't even verify that it was called, because we've already made a test for that.
We have test for it implicititly though, if it isn't called then ProductController won't know the correct values of the product. 

Our assert statement is a lot more complex than previous examples.
First it is checking that the type of object returned is a ViewResult and that DataItem is a ProductViewVM.
This is important because the only contract that the method signature provides is an ActionResult and object respectively.
Finally, we check that the values of the DataItem (ProductName and ProductId) have been seen to what we expected.

Our Assert statement is another good example of the single assert principle.
In this test, we only care about the result and leave all the other details elsewhere.

Finally we set the board back to green again:

````c#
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
````

Now we have a complete method and our tests are complete. The next section (Was it good for you too) will provide of a post-mortem on what we have done so far.