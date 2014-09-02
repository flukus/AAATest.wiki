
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