
So what did our TDD approach achieve?
Let's have a look at how ProductController might have looked without a TDD approach:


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

First of all, our defensive programming statements aren't in there.
Without our testing hat we didn't think of it.
If id is invalid then we don't find out until a NullReferenceException is thrown when creating the ProductViewVM.
If don't know what the real error was, we have to debug our application to find out.

The time it takes to go from a fairly meaningless NullReferenceException to a stack trace makes the minute or so it takes to write the test seem quite trivial.
By throwing the ArgumentException early we are saving time for our future selves by telling them exactly what the issues is.

Defensive programming can be done without TDD of course, but they go together very well.
Defensive programming fails early and fails explicitly.
TDD gives us a lens to analyse what could fail.

The other issues lies int creating the repository. First of all, it requires a connection string, this will generally be pulled from the configuration.
It is also an IDisposable, but we forgot to dispose of it. This means that we potentially leave dangling connections around and likely won't find out until our application blows up in production.
By creating our dependency in-line it puts a lot of responsability into every action our application contains.

TDD forces us to think of these things up front!

Most importantly, we have unwittingly made our application imposssible to unit test.
This code has a very strict dependency on the database being there and the correct products being in place, as well as the database and ORM configuration.
We might be tempted to think that ProductController is simple enough that it doesn't need unit tests,
but what happens down the track when you add a little bit more logic that has proven error prone?

Do you create the unit test then and refactor ProductController to be testable? In our example this is relatively simple,
but six months from now when we've added dozens of features it would introduce a lot of risk and potential bugs.

The usual answer when it gets to this stage is to not add the tests, to continue on the revolving door of one bug fix breaking another use case.
This is a gross waste of time for everyone involved:

1. The users, who have to encounter and report the bug.
2. The support staff, who have to talk to the users, find out the issue, triage the bug.
3. The developer, who with very little information, has to identify and fix the bug, then hope that nothing else broke in the process.
4. The testers, who have to ensure that it is checked and then perform regression tests to find out if anything else broke.

Even a single pass through this process could take a week of man hours. 

So what did our testing achieve?
--------------------------------

1. We applied defensive programming.
2. We codified several assumptions and requirements that were not part of the formal specification.
3. We produced more modular code.
4. We ensured that unit tests can be added and extended in future.
5. We saved our self a ton of time diagnosing and fixing bugs.
6. We saved everyone else time by producing higher quality work.

In context, the few minutes that it took to write these unit tests are well worth the effort.
