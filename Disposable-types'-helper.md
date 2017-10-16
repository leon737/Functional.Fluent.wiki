How often do you write the code similar that one?

	int result;
	using (var resource = OpenResource(...)) 
	{
		result = resource.GetResult();	
	}

You explicitly declare a variable just because it value should be used out of `using` scope. One way to escape of this is to use explicit function.

	var result = GetResultFromResource(...);
	
	...

	int GetResultFromResource(...)
	{
		using (var resource = OpenResource(...))
		{
			return resource.GetResult();
		}
	}

It drastically expands code size but does not bring any additional business value. Things get even worse if these *usings* should be nested. 

The better option is to use the special `Disposable` static type.  See previous scenario being rewritten in new style.

	var result = Disposable.Using(() => OpenResource(...), r => r.GetResult));

`Using` receives two parameters. First is lambda that creates disposable object and second is lambda that takes the disposable object as an argument, makes all necessary computations and returns the result that is the result of entire call.

It is also possible to pass expressions as arguments.

	var result = Disposable.UsingExpression(() => createResourceExpression, r => r.GetResultExpression());

The expression are evaluated at runtime, so that call can be used in any complex expressions with the insurance that all computation are lazy.

The `Disposable` give the guarantee that disposable object will be disposed even if exception will be thrown in lambda or expression passed as second argument.