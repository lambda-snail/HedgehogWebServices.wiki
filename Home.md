# Welcome to the HedgehogWebServices wiki!

# Code Documentation

Here you can find the documentation for the three projects in the solution:

* [Hedgehog.Core](https://github.com/lambda-snail/HedgehogWebServices/blob/stable/Documentation/Core/index.md)

* [Hedgehog.Infrastructure](https://github.com/lambda-snail/HedgehogWebServices/blob/stable/Documentation/Infrastructure/index.md)

* [Hedgehog.UI](https://github.com/lambda-snail/HedgehogWebServices/blob/stable/Documentation/UI/index.md)

Some elements in the code are undocumented, and this is intentional. Documentation is only provided in cases where the name of an element does not describe its function, **or** in cases where there are side effects (e.g., shopping cart being cleared, or data fetched from the database). I believe that code should be its own comment whenever possible, thus a method like `GetOrderTotal()` or `GetWebStoreFromUserId()` does not really need any comments, unless it does something unintuituve.

However, I am of course open to changing my comment practices on a per project basis :)