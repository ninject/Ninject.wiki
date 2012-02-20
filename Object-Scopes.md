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
	<th>Binding Method </th>
	<th>Meaning </th>
    </tr>
    <tr>
        <td>Transient </td>
	<td><code class="syntax brush-csharp">.InTransientScope()</code></td>
	<td>A new instance of the type will be created each time one is requested. (This is the default scope)</td>
    </tr>
    <tr>
        <td>Singleton</td>
	<td><code class="syntax brush-csharp">.InSingletonScope()</code></td>
	<td>Only a single instance of the type will be created, and the same instance will be returned for each subsequent request.</td>
    </tr>
    <tr>
        <td>Thread</td>
	<td><code class="syntax brush-csharp">.InThreadScope()</code></td>
	<td>One instance of the type will be created per thread.</td>
    </tr>
    <tr>
        <td>Request</td>
	<td><code class="syntax brush-csharp">.InRequestScope()</code></td>
	<td>One instance of the type will be created for each web request.  See the section “InRequestScope” below for more information before using this.</td>
    </tr>
</table>

If no scope is specified, by default, the <code class="syntax brush-csharp">StandardKernel</code> will use the _Transient_ scope. This default scoping also applies to [implicit self bindings of concrete types](https://github.com/ninject/ninject/wiki/Dependency-Injection-With-Ninject)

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

# InRequestScope

For http server applications hosted under IIS, you can use <code class="syntax brush-csharp">InRequestScope()</code> to have Ninject create a single instance for each http request handled by your application.  For <code class="syntax brush-csharp">InRequestScope()</code> bound instances, Ninject will use <code class="syntax brush-csharp">HttpContext.Current</code> as the scoping object.  Note that you do not have to use <code class="syntax brush-csharp">InRequestScope()</code> to use Ninject with your http server application - you can use <code class="syntax brush-csharp">InTransientScope()</code> and even <code class="syntax brush-csharp">InSingletonScope()</code> if those behaviors are desired.  The main reason for using <code class="syntax brush-csharp">InRequestScope()</code> is to make sure that a single instance of an object is shared by all objects created via the Ninject kernel for that http request (e.g. share an object that is expensive to create).   

**IMPORTANT**

The Ninject kernel maintains a weak reference to scoping objects and will automatically dispose of objects associated with the scoping object when the weak reference to it is no longer valid.  Since <code class="syntax brush-csharp">InRequestScope()</code> uses <code class="syntax brush-csharp">HttpContext.Current</code> as the scoping object, any associated objects created will not be destroyed until <code class="syntax brush-csharp">HttpContext.Current</code> is destroyed.  Since IIS/.NET manages the lifecycle of <code class="syntax brush-csharp">HttpContext</code> objects, disposal of your objects is tied to whenever IIS/.NET decides to destroy the HttpContext object and that may not be predictable.  To get more deterministic behavior, you can do any of the following:

1. Register the <code class="syntax brush-csharp">OnePerRequestModule</code> with IIS (see below for more detail)
1. Use the Ninject.Web.Mvc or Ninject.Web extensions which can register <code class="syntax brush-csharp">OnePerRequestModule</code> for you.
1. Create your kernel and destroy it for each request (this is not recommended)

## OnePerRequestModule
<code class="syntax brush-csharp">OnePerRequestModule</code> is an <code class="syntax brush-csharp">IHttpModule</code> provided by Ninject that will hook the end request callback and deactivate instances associated with <code class="syntax brush-csharp">HttpContext.Current</code> in the Ninject kernel for you.  You can register it using the following XML in your Web.Config:

<pre class="syntax brush-xml">
&lt;configuration&gt;
  &lt;system.web&gt;
    &lt;httpModules&gt;
      &lt;add name="OnePerRequestModule" type="Ninject.OnePerRequestModule"/&gt;
    &lt;/httpModules&gt;
  &lt;/system.web&gt;
&lt;/configuration&gt;
</pre>

## WCF Support

 Ninject 2.2 does not support <code class="syntax brush-csharp">InRequestScope</code> for WCF based services.  Ninject 3.0 does support WCF based services and will scope objects bound with <code class="syntax brush-csharp">InRequestScope</code>  to <code class="syntax brush-csharp">OperationContext.Current</code>.  An example of how to get Ninject integrated with WCF REST services can be found [here](https://github.com/chafey/Ninject-2.2-Wcf-Rest-Example).

Continue reading: [[Modules and the Kernel]]