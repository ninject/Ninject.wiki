In many cases, the same instance of a type needs to be used throughout your application. The common way to achieve this goal is via the "Singleton pattern":http://en.wikipedia.org/wiki/Singleton_pattern. For example:

bc. sealed class Shogun {
  public static readonly Shogun Instance = new Shogun();
  private Shogun() { }
  public void RuleWithIronFist() {
    ...
  }
}

The problem with this is you basically have to lock down your type. Doing things this way will make your code end up rigid and inflexible. In particular, it'll be very difficult to unit test code that's implemented this way.

Ninject makes it easy to re-use instances that are already created, without having to implement anything via code. All you need to do is tell Ninject to Bind the class in a singleton scope.

bc. Bind<Shogun>().ToSelf().InSingletonScope();

Of course, this behavior will only work for instances requested from the kernel. (Resolving instances is explained in the next section.)

There are four built-in scopes available in Ninject:

|_. Scope |_. Binding Method |_. Meaning |
| Transient | @.InTransientScope()@ | A new instance of the type will be created each time one is requested. (This is the default scope) |
| Singleton | @.InSingletonScope()@ | Only a single instance of the type will be created, and the same instance will be returned for each subsequent request. |
| Thread | @.InThreadScope()@ | One instance of the type will be created per thread. |
| Request | @.InRequestScope()@ | One instance of the type will be created per web request, and will be destroyed when the request ends. __Note that this does not apply to WCF as of Ninject v2.2 unless you've explicitly wired up your WCF hosting to work under your @HttpRequest@ context__|

If no scope is specified, by default, the @StandardKernel@ will use the _Transient_ scope. This default scoping also applies to "implicit self bindings of concrete types":https://github.com/ninject/ninject/wiki/Dependency-Injection-With-Ninject

You can also easily define your own scopes using the @.InScope(Func<object> o)@ method. Note that the releasing of instances is subject to the "implications of the Cache and Collect system described here":https://github.com/ninject/ninject/wiki/Changes-in-Ninject-2

Here's a simple test demonstrating how a custom scope works:

bc. public class ScopeObject { }

bc. public static class ProcessingScope
{
  public static ScopeObject Current {get; set;}
}

bc.. using Xunit;

public class NinjectCustomScopeExample
{
  public class TestService { }

  [Fact]
  public static void Test()
  {
    var kernel = new StandardKernel();
    kernel.Bind<TestType>().ToSelf().InScope( x => ProcessingScope.Current );
    
    var scopeA = new ScopeObject();
    var scopeB = new ScopeObject();
   
    ProcessingScope.Current = scopeA;
    var testA1 = kernel.Get<TestService>();
    var testA2 = kernel.Get<TestService>();
    
    Assert.Same( testA2, testA1 );
   
    ProcessingScope.Current = scopeB;
    var testB = kernel.Get<TestService>();
    
    Assert.NotSame( testB, testA1 );
   
    ProcessingScope.Current = scopeA;
    var testA3 = kernel.Get<TestService>();
    
    Assert.Same( testA3, testA1 );
  }
}

p. Continue reading: [[Modules and the Kernel]]