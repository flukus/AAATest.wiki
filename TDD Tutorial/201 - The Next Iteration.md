
In the last tutorial we went through a feature (viewing a product) by following TDD practices.
The red-green-refactor cadence will continue in the tutorial, but won't be bought up as much.
Although the code in this tutorial is still rather simple, creating unit tests for it is deceptively complicated.
This tutorial is about managing those complications and keeping our test suite simple.

Requirements
------------

Now that those pesky users can view a product, they want the ability to edit them as well.
Fortunately it's very similar to the view page,
so we can copy and paste from previous tutorial to get started:


    public class ProductController_Edit : TestFixture<ProductController> {

        public void ExceptionWhenId0() {
            Act(x => x.Edit(0));
            AssertException<ArgumentException>("id must be provided. Provided value was: '0'");
        }

        public void ExceptionWhenIdNegative() {
            Act(x => x.Edit(-8922));
            AssertException<ArgumentException>("id must be provided. Provided value was: '-8922'");
        }

        public void ProductLoadedFromRepository() {
            Arrange((IRepository x) => x.GetById<Product>(27))
                .Returns(new Product())
                .Verifiable();
            Act(x => x.Edit(27));
        }

        public void ExceptionWhenUnknownId() {
            Arrange((IRepository x) => x.GetById<Product>(99))
                .Returns<Product>(null);
            Act(x => x.Edit(99));
            AssertException("Unable to find product with id: '99'");
        }

        public void ResultFromReturnedObject() {
            Arrange((IRepository x) => x.GetById<Product>(It.IsAny<int>()))
                .Returns(new Product { Id = 76, Name = "Super Awesome Gizmo", ManagedBy = new User() });
            Act(x => x.Edit(76));
            Assert<ViewResult, ProductEditVM>(x => x.DataItem)
                .Equal(x => x.ProductName, "Super Awesome Gizmo")
                .Equal(x => x.ProductId, 76);
        }

    }

The only difference from our previous test fixture is that in the Act step we call an Edit() instead of View() and in the final test we expect a ProductEditVM,
which is very similar to the ProductViewVM. Our Edit method will look like this:

    public ActionResult Edit(int id) {
        if (id <= 0)
            throw new ArgumentException(string.Format("id must be provided. Provided value was: '{0}'", id));
        var product = Repository.GetById<Product>(id);
        if (product == null)
            throw new Exception(string.Format("Unable to find product with id: '{0}'", id));
        return new ViewResult() {
            DataItem = new ProductEditVM {
                ProductId = product.Id,
                ProductName = product.Name
            }
        };
    }

A Product also belongs to a category and users want the ability to edit them, which means we have to provide this information in the view model.
If the model there is no category then the set values should be null.
Let's add a couple more tests for this:


    public void CategoryInfoIsSet() {
        Arrange((IRepository x) => x.GetById<Product>(It.IsAny<int>()))
            .Returns(new Product { Category = new Category { Id = 3, Name = "foo" } });
        Act(x => x.Edit(34));
        Assert<ViewResult, ProductEditVM>(x => x.DataItem)
            .Equal(x => x.CategoryId, 3)
            .Equal(x => x.CategoryName, "foo");
    }

    public void CategoryNullIfUnknown() {
        Arrange((IRepository x) => x.GetById<Product>(It.IsAny<int>()))
            .Returns(new Product { Category = null });
        Act(x => x.Edit(34));
        Assert<ViewResult, ProductEditVM>(x => x.DataItem)
            .Null(x => x.CategoryId)
            .Null(x => x.CategoryName);
    }

The first test checks that category id and name are set on the view result. To do this we have to provide a Category object to the product that our mock ORM produces.
The second checks that we aren't setting any value (like an empty string) if the information is missing.
The second passes without us doing anything (always nice when that happens), to get the first to pass we need to modify the method:




    public ActionResult Edit(int id) {
        if (id <= 0)
            throw new ArgumentException(string.Format("id must be provided. Provided value was: '{0}'", id));
        var product = Repository.GetById<Product>(id);
        if (product == null)
            throw new Exception(string.Format("Unable to find product with id: '{0}'", id));

        return new ViewResult() {
            DataItem = new ProductEditVM {
                ProductId = product.Id,
                ProductName = product.Name,
                CategoryId = product.Category != null ? product.Category.Id as int? : null,
                CategoryName = product.Category != null ? product.Category.Name : null
            }
        };
    }


Fairly straight forward, if there is a category then set the properties, otherwise set them to null.
There is a rather big error here though. One which a human tester can't find. Even during debugging it may not seem obvious or behave as expected.
We will write a test for it in the next chapter.


