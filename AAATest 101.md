
Arrange
-------


No setup required:

````c#
public class CalculatorTests : TestFixture<Calculator> {
	public void TestMultiply() {
		Act(x => x.Multiply(3, 5));
		Assert().Equal(15);
	}
}
````

Class dependencies: 

````c#
public class ProductController {
    public ProductController(IRepository repository){
    }
}
````

Are automatically substituted:

````c#
public class Product_View_Tests : TestFixture<ProductController> {
	public void Test() {
		Act(x.Foo());
	}
}
````

You just provide the behavior:

````c#
public void Test() {
	Arrange((IRepository x) => x.GetById<Product>(27)).Return(new Product());
}
````

Arrange wildcards:

````c#
Arrange((IRepository x) => x.GetById<Product>(Any<int>())).Return(new Product());
````

Arrange common behaviors to suit the test:

````c#
Arrange(ProductRepoBehaviors.GetById).Return(null);
````

Arrange fluent behaviors:

````c#
Arrange((Builder x) => x.AddThing(3)).ReturnSelf();
````

Arrange complex interactions:

````c#
Arrange((Builder x) => x.AddThing(3)).Return<AnotherSubstitute>();
Arrange((AnotherSubstitute x) => x.GetFoo(3));
````

Arrange the object state:

````c#
Arrange(unitUnerTest => { unitUnderTest.CurrentTaxRate = 0.15; });
````

Act
---

Excercise the object:

````c#
Act(unitUnerTest => unitUnderTest.DoFoo());
````

Results are automatically handled:

````c#
Act(unitUnerTest => unitUnderTest.GetFoo());
````

Assert
------

Simple Assertions:

````c#
Assert().NotNull();
````

Type checking:

````c#
Assert<ViewResult>().NotNull();
````

Complex types with implicit null checks:

````c#
Assert<ViewResult, ProductViewVM>(x => x.DataItem);
````

Assert Exceptions:

````c#
AssertException<ArgumentException>("Id must be provided. Provided value was: '0'");
````

Chain Assertions:

````c#
Assert<ViewResult, ProductViewVM>(x => x.DataItem)
    .Equal(x => x.ProductName, "Super Awesome Gizmo")
    .Equal(x => x.ProductId, 76);
````
