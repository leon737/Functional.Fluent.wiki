The one of the fundamental thing in functional way programming is the pattern matching. Unfortunately, the C# does not provide a native support of this concept. To fill this gap the **Functional.Fluent** library offers the implementation of this feature including type pattern matching and list pattern matching.

## Pattern matching of values

The most obvious way to imitate the matching is to use `ApplyIf` bunch of methods. Look at the example below:

    var s = "fox";
    var r = s.ToMaybe()
       .ApplyIf(x => x == "bird", x => x + " can fly")
       .ApplyIf(x => x == "fox", x => x + " can run");

This is the very first approach that works, but the library gives you the dedicated type for matching: `Matcher`.
The use is very straightforward:

    var m = new Matcher<int, string>
    {
        {x => x % 2 == 0, x => x.ToString() + " is even"},
        {x => true, x => x.ToString() + " is odd"}  
    };
    var r = m.Match(4);

If you want to match just against the exact values then review a simplified form:

    var m = new Matcher<int, string>
    {
        {5, x => x.ToString() + " is five"},
        {4, x => x.ToString() + " is four"},
        {3, x => x.ToString() + " is three"},
        {x => true, x => x.ToString() + " is something other"}  
    };
    var r = m.Match(4);

