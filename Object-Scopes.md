In many cases, the same instance of a type needs to be used throughout your application. The common way to achieve this goal is via the [Singleton pattern](http://en.wikipedia.org/wiki/Singleton_pattern). For example:

<pre class="syntax brush-csharp">
    sealed class Shogun 
    {
        public static readonly Shogun Instance = new Shogun();
        private Shogun() { }
        public void RuleWithIronFist() 
        {
            ...
        }
    }
</pre>

The problem with this is you basically have to lock down your type. Doing things this way will make your code end up rigid and inflexible. In particular, it'll be very difficult to unit test code that's implemented this way.

Ninject makes it easy to re-use instances that are already created, without having to implement anything via code. All you need to do is tell Ninject to Bind the class in a singleton scope.

<pre class="syntax brush-csharp">
kernel.Bind<Shogun>().ToSelf().InSingletonScope();
</pre>

Of course, this behavior will only work for instances requested from the kernel. (Resolving instances is explained in the next section.)

There are four built-in scopes available in Ninject:

<table>
    <tr>
        <th>Scope</th>
	<th>Triggered By</th>
	<th>Meaning</th>
	<th>Disposal</th>
    </tr>
    <tr>
        <td>Transient </td>
	<td><code class="syntax brush-csharp">.InTransientScope()</code>, [implicit self bindings of concrete types](https://github.com/ninject/ninject/wiki/Dependency-Injection-With-Ninject) or not using an <code class="syntax brush-csharp">.In<em>XXX</em>Scope()</code> method.</td>
	<td>A new instance of the type will be created each time one is requested. This is the default scope if none is specified.</td><td>Lifetime is not managed by the Kernel (the Scope object is null) and will never be Disposed.</td>
    </tr>
    <tr>
        <td>Singleton</td>
	<td><code class="syntax brush-csharp">.InSingletonScope()</code>. or <code class="syntax brush-csharp">.ToConstant()</code></td>
	<td>Only a single instance of the type will be created, and the same instance will be returned for each subsequent request.</td><td>Disposed when the Kernel is Disposed.</td>
    </tr>
    <tr>
        <td>Thread</td>
	<td><code class="syntax brush-csharp">.InThreadScope()</code></td>
	<td>One instance of the type will be created per thread.</td>
<td>Disposed when underlying Thread object is garbage collected. [See implications of the Cache and Collect system described here](https://github.com/ninject/ninject/wiki/Changes-in-Ninject-2)</td>
    </tr>
    <tr>
        <td>Request</td>
	<td><code class="syntax brush-csharp">.InRequestScope()</code></td>
	<td>One instance of the type will be created for each web request.  See the section “<a href="https://github.com/ninject/Ninject.Web.Common/wiki/InRequestScope">InRequestScope</a>” for more information before using this.</td>
        <td>Disposable instances are Disposed at end of request processing.</td>
    </tr>
<tr>
        <td>Named, Call, Parent</td>
	<td><code class="syntax brush-csharp">.InNamedScope()</code>, <code class="syntax brush-csharp">.InCallScope()</code>, <code class="syntax brush-csharp">.InParentScope()</code></td>
	<td>Supplied by an extension. See “<a href="https://github.com/ninject/ninject.extensions.namedscope/wiki">Ninject.Extensions.NamedScope extension</a>” for more information before using this.</td>
        <td>Disposed via [Cache and Collect](https://github.com/ninject/ninject/wiki/Changes-in-Ninject-2). Can (as can any other scoped object) be Disposed preemptively via Kernel.Release().</td>
    </tr>
<tr>
        <td>Custom</td>
	<td><code class="syntax brush-csharp">.InScope()</code></td>
	<td>See below.</td>
        <td>Disposed via [Cache and Collect](https://github.com/ninject/ninject/wiki/Changes-in-Ninject-2). Can be Disposed preemptively via Kernel.Release().</td>
    </tr>

</table>

## Custom scopes

You can also easily define your own scopes using the <code class="syntax brush-csharp">.InScope(Func&lt;object&gt; o)</code> method. Note that the releasing of instances is subject to the [implications of the Cache and Collect system described here](https://github.com/ninject/ninject/wiki/Changes-in-Ninject-2)

Here's a simple test demonstrating how a custom scope works:

<pre class="syntax brush-csharp">
public class ScopeObject { }

public static class ProcessingScope
{
  public static ScopeObject Current {get; set;}
}

using Xunit;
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
</pre>

Continue reading: [[Modules and the Kernel]]