##Basic constructor injection
Say we have a couple of classes where one is dependant on another
```
using NotNet.Core;
public interface ITest{}
public class Test1 : ITest{}
public class Test2
{
	public Test2(ITest test){}
}
```

```
public static void Main(string[] args)
{
	Container.Default.Register<ITest,Test1>();
	Container.Default.Register<Test2>();
	
	// Create an instance of Test2. The constructor argument will 
	// be resolved and injected
	var t2 = Container.Default.Resolve<Test2>();
	
}
```
It's possible to pass "non-resolvable" objects to the constructor as well.
`Container.Default.Resolve<ISomeInterface>(arg);`

**Restriction:** The "non-resolvable" object(s) must be the last arguments in the constructor. Resolvable objects are injected first.

##Notes

* The container itself is resolvable as IContainer (it's not possible to roll your own container yet)

##More

Have a look in the test-project for more examples