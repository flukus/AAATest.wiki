
When we left off we'd solved one issue but created several new ones.
Despite the simplicity of our tests they were still quite brittle,
one fairly small change broke a lot of tests and fixing them was quite a bit of work.

To make our tests more amenable to change we have to have some code reuse.
To keep it as adaptable we will opt for composition as the mechanism.
AAATest supports this out of the box by way of behaviors factories.

A behavior factory works just like our arrange step, but can be applied to many tests.
To create a behavior factory simply create a class that inherits from BehaviorFactory and add the setup method,
then behaviors can be created, just like in a test:

''''c#
class ProductRepository : BehaviorFactory {
	public override void Setup() {
		Arrange((IFoo x) => x.Bar()).Returns(new Bar());
	}
}
''''

To include the behaviors in a test you simply add a public property of the behavior factory type and AAATest will handle the rest:


''''c#
public class ProductController_View : TestFixture<ProductController> {
	public ProductRepository Products { get; set; }
	/* tests go here */
}
''''

Path of least resistence:

So what should be in a behavior factory?
Just enough to get the tests to run, a happy path that will let the test complete without (unintended) exceptions.
It can also have some fake data to work with, to make creating tests even simpler.
This is the complete behavior factorry for our product repository:



''''c#
class ProductRepository : BehaviorFactory {
	public Product Default;
	public IBehavior IncludeCategory;
	public IBehavior<Product> First;

	public override void Setup() {
		Default = new Product { Id = 23, Name = "hello", Category = new Category { Id = 4, Name = "Some Category" } };

		Arrange((IRepository r) => r.Query<Product>())
			.Returns<IQuery<Product>>();
		IncludeCategory = Arrange((IQuery<Product> x) => x.Include(Any<Expression<Func<Product, Category>>>()))
			.ReturnsSelf();
		IncludeCategory = Arrange((IQuery<Product> x) => x.Where(Any<Expression<Func<Product, bool>>>()))
			.ReturnsSelf();

		First = Arrange((IQuery<Product> q) => q.First()).Returns(Default);
	}
}
'''''

First, we have a public member called Defualt. This will save every test from creating a product to return.
Then we arrange a few methods so that any test against the View method will work without extra setup.
Let's change the test to use the behavior factory:

''''c#
public void AvoidsLazyLoadingCategory() {
	Act(x => x.View(31));
	Assert(Products.IncludeCategory);
}
''''

As you can see, the behavior factory has greatly simplified the test.
Simplified it to the point where it is well with the couple of seconds it takes to write.
Without the behavior factory we would have to put those arrange steps into every method.
Now we have to refactor our tests. We'll go through these one by one.

Befor:

''''c#
public void ProductLoadedFromRepository() {
	var byId = Arrange((IRepository x) => x.GetById<Product>(27))
			.Returns(new Product { Id = 27, Name = "27" });
	Act(x => x.View(27));
	Assert(byId);
}
''''

After:

public void ProductLoadedFromRepository() {
	Act(x => x.View(27));
	Assert(Products.First);
}

AAATest doesn't support expression matching yet, so we simply assert that IQuery<Product>.First() was called.
Next, before:

''''c#
public void ExceptionWhenUnknownId() {
	Arrange((IRepository x) => x.GetById<Product>(99))
		.Returns(null);
	Act(x => x.View(99));
	AssertException("Unable to find product with id: '99'");
}
''''

After:

''''c#
public void ExceptionWhenUnknownId() {
	Arrange(Products.First,  null as Product);
	Act(x => x.View(99));
	AssertException("Unable to find product with id: '99'");
}
''''

Here we use arrange with an existing behavior, but modify it to return null, then verify an exception is thrown.
Next before:

''''c#
public void ResultFromReturnedObject() {
	Arrange((IRepository x) => x.GetById<Product>(Any<int>()))
		.Returns(new Product { Id = 76, Name = "Super Awesome Gizmo" });
	Arrange((ISession x) => x.GetCurrentUser()).Returns(new UserProfile());
	Act(x => x.View(76));
	Assert<ViewResult, ProductViewVM>(x => x.DataItem)
		.Equal(x => x.ProductName, "Super Awesome Gizmo")
		.Equal(x => x.ProductId, 76);
}
''''

After:

''''c#
public void ResultFromReturnedObject() {
	Arrange(Products.First, x => { x.Id = 76; x.Name = "Super Awesome Gizmo"; });
	Act(x => x.View(76));
	Assert<ViewResult, ProductViewVM>(x => x.DataItem)
		.Equal(x => x.ProductName, "Super Awesome Gizmo")
		.Equal(x => x.ProductId, 76);
}

Here we use Arrange with an existing behavior and modify the return result.
Next before:

''''c#
public void CategoryInfoIsSet() {
	Arrange((IRepository x) => x.GetById<Product>(Any<int>()))
		.Returns(new Product { Category = new Category { Id = 3, Name = "foo" } });
	Act(x => x.View(34));
	Assert<ViewResult, ProductViewVM>(x => x.DataItem)
		.Equal(x => x.CategoryId, 3)
		.Equal(x => x.CategoryName, "foo");
}

public void CategoryNullIfUnknown() {
	Arrange((IRepository x) => x.GetById<Product>(Any<int>()))
		.Returns(new Product { Category = null });
	Act(x => x.View(34));
	Assert<ViewResult, ProductViewVM>(x => x.DataItem)
		.Null(x => x.CategoryId)
		.Null(x => x.CategoryName);
}

After:

public void CategoryInfoIsSet() {
	Arrange(Products.First, x => x.Category = new Category { Id = 3, Name = "foo" });
	Act(x => x.View(34));
	Assert<ViewResult, ProductViewVM>(x => x.DataItem)
		.Equal(x => x.CategoryId, 3)
		.Equal(x => x.CategoryName, "foo");
}

public void CategoryNullIfUnknown() {
	Arrange(Products.First, x => x.Category = null);
	Act(x => x.View(34));
	Assert<ViewResult, ProductViewVM>(x => x.DataItem)
		.Null(x => x.CategoryId)
		.Null(x => x.CategoryName);
}

Again, we don't need to change much, only the value returned by the First() behavior.


With behavior factories our tests have become trivial, composable pieces of code.
As new requirements come in we shouldn't have to change our tests, for the most part anyway.
Behavior factories are also reusable accross tests, when wee add an edit method to our controller for example, 
all of the same behaviors will apply and we can mix and match them as needed.

That's the end of the tutorial, the next section provides a retrospective on what we've accomplished.
