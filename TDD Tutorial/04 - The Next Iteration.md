
In the last tutorial we completed a feature (viewing a product) by following TDD practices.
Now our imaginary client has come back to us with some new requirements that natural add some complexity and our tests will have to adapt.

Each product belongs to a category and the client wants this displayed on the view page.
That seems simple enough we just add a couple more tests:

''''c#
public void CategoryInfoIsSet() {
	Arrange((IRepository x) => x.GetById<Product>(Any<int>()))
		.Returns(new Product { Category = new Category { Id = 3, Name = "foo" } });
	Act(x => x.Edit(34));
	Assert<ViewResult, ProductEditVM>(x => x.DataItem)
		.Equal(x => x.CategoryId, 3)
		.Equal(x => x.CategoryName, "foo");
}

public void CategoryNullIfUnknown() {
	Arrange((IRepository x) => x.GetById<Product>(Any<int>()))
		.Returns(new Product { Category = null });
	Act(x => x.Edit(34));
	Assert<ViewResult, ProductEditVM>(x => x.DataItem)
		.Null(x => x.CategoryId)
		.Null(x => x.CategoryName);
}

''''

The first test checks that category id and name are set on the view result. To do this we have to provide a Category object to the, just like our ORM would.
The second checks that we aren't setting any value (like an empty string) if the information is missing.
The second passes without us doing anything (always nice when that happens), to get the first to pass we need to modify the method:

''''c#
public ActionResult View(int id) {
    if (id <= 0)
        throw new ArgumentException(string.Format("id must be provided. Provided value was: '{0}'", id));

    var product = Repository.GetById<Product>(id);
    if (product == null)
        throw new Exception(string.Format("Unable to find product with id: '{0}'", id));

    var vm = new ProductViewVM() {
        ProductId = product.Id,
        ProductName = product.Name
        CategoryId = product.Category != null ? product.Category.Id as int? : null,
        CategoryName = product.Category != null ? product.Category.Name : null
    };

    return new ViewResult(vm);
}
''''

Fairly straight forward, if there is a category then set the properties, otherwise set them to null.
There is a rather big error here though. One which a human tester can't find. Even during debugging it may not seem obvious or behave as expected.
Our ORM will lazily load the category.

This means it will execute two queries, the first to get the product and a second to load the category (while we are creating our ProductViewVM).
Fortunately our fictional ORM, like any decent real one, offers an easy way around this.
In this case we will write the code first:

'''c#
public ActionResult Edit2(int id) {
	if (id <= 0)
		throw new ArgumentException(string.Format("id must be provided. Provided value was: '{0}'", id));
	//var product = Repository.GetById<Product>(id);
	var product = Repository.Query<Product>()
			.Where(x => x.Id == id)
			.Include(x => x.Category)
			.First();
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
''''

The  only difference is in the querying which nowo uses the fluent interface to build the querry instead.
Notably, it also adds the include statement, which instructs our ORM to load the category at the same time.
The test for this is quite complicated:

''''c#
public void AvoidsLazyLoadingCategory() {
	Arrange((IRepository x) => x.Query<Product>())
		.Returns<IQuery<Product>>();
	var incCat = Arrange((IQuery<Product> x) => x.Include<Category>(Any<Expression<Func<Product, Category>>>()))
			.ReturnsSelf();
	Arrange((IQuery<Product> x) => x.Where(Any<Expression<Func<Product, bool>>>()))
		.ReturnsSelf();
	Arrange((IQuery<Product> x) => x.First())
		.Returns(new Product { Category = new Category { } });
	Act(x => x.Edit(31));
	Assert(incCat);
}

The first arrange statement is on the IRepository, which simply returns an IQuery<Product>.
In the returns we use just the type which will return a fake object that we can add behaviors to.

The next arrange is the one we care about, we are expecting a call that looks like query.Include(x=> x.Category).
Because this is a fluentm builder style interface it returns itself with the ReturnSelf method on the behavior.

The third arrange is the where condition which is another expression and finally the call to First(), which returns the actual result.

If we run this now the test will pass but we've broken many of the others.
We could add the same arrange statements to the other tests to get them to pass, but that is long and boring and error prone.
Every time our query got more complicated we would have to update a dozen or more tests.


Thankfully AAATest comes with a much better way, which we'll get to in the next chapter.


