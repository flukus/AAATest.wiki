Finally it's time to test the results of the method, that a ViewResult is being created and populated appropriately. First of all, the test:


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