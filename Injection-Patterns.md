Ninject supports three patterns for injection, which are listed here. Each form of injection has its own benefits and detriments, and you may find each to be useful in different circumstances. The way in which the styles work and the trade-offs involved in deciding which is best in a given situation is similar to the decision making process in the context of other dependency injection containers.

h2. Constructor Injection

The primary form of DI pattern is constructor injection. When activating an instance of a type Ninject will choose one of the type's constructors by applying the following rules in order:-

# If a constructor has an @[Inject]@ attribute, it is used (but if you apply the attribute to more than one, Ninject will throw a @NotSupportedException@ at runtime if it ever encounters such a situation).
# If no constructors have an @[Inject]@ attribute, Ninject will select the one with the most parameters that Ninject understands how to resolve.
# If no constructors are defined, Ninject will select the default parameterless constructor (assuming there is one).

bc. class Samurai {
  readonly IWeapon _weapon;
  [Inject]
  public Samurai(IWeapon weapon) {
    _weapon = weapon;
  }
  public void Attack(string target) {
    _weapon.Hit(target);
  }
}

When in doubt, use constructor injection, because it lets you inject multiple dependencies at once, (Convention is to use the @readonly@ modifier on the backing fields as it's more correct and makes mutable state fields standout from dependency fields)

It is important to note that the @[Inject]@ attribute can be left off completely. This means that the majority of your code doesn't need to be aware of Ninject and won't need to reference the Ninject namespace/libraries. This is also extremely useful if you don't have access to the source code of a class but you still want to inject dependencies into it. (Also one can tell Ninject to look for any custom marker attribute of your choice i.e., something other than [Inject] by having the @Kernel@ be passed a @NinjectSettings@ with a different @InjectAttribute@. There's also the capability to customize the ConstructorSelectonStrategy internally)

The most important strength of Constructor Injection when compared to the other approaches identified here is it's simplicity, which means:
# it's clear at a glance what the class depends on
# your code isn't constantly having to reference or talk about a specific DI container (i.e., you're not using attributes that tie you to a container)
# if you're writing tests, or using the types in contexts where it's getting instantiated outside of the context of your DI container, the compiler will be there making it clear what the class relies on (whereas it's easy to miss a @[Inject]@ annotation in a base class

h2. Field Injection

Field Injection is a bad practice, and got  cut for minimization as part of the rewrite between v1 and v2. There is no field injection in NInject v2.

h2. Property Injection

Here's an example of our same @Samurai@ class using Property Injection. For a property to be injected it must be annotated with @[Inject]@. Unlike constructor injection, you can have multiple properties decorated with an @[Inject]@ attribute.

*Be careful!* The order of property injection is not deterministic, meaning there is no way to tell in which order Ninject will inject their values in. (However, you can also request notification when all injections are complete by implementing either the the @IInitializable@ or the @IStartable@ interface, discussed later.)

bc. class Samurai {
  [Inject]
  public IWeapon Weapon { get; set; }
  public void Attack(string target) {
     Weapon.Hit(target);
  }
}

As noted in the Constructor Injection section, an often-cited negative of property injection is that it makes it much harder to identify the dependencies of a type at a glance when compared with Constructor Injection.

Another trade-off when contrasting with Constructor Injection is that adding a dependency to a constructor can have knock-on effects in terms of requiring you to create lots of constructors that just pass lots of parameters through to @:base(....)@. While dropping down to Property Injection to save lots of typing may seem like a no-brainer, this is often a code smell which can be better remedied by e.g.,
* favoring "Composition over Inheritance":http://stackoverflow.com/questions/49002/prefer-composition-over-inheritance
* consolidating sets of parameters that travel in herds into a type that encapsulates a higher level concept that covers why you always seem to need that set of inputs together
* addressing the "Constructor over-injection smell":http://jeffreypalermo.com/blog/constructor-over-injection-anti-pattern/ by "refactoring to Facade Services":http://blog.ploeh.dk/2010/02/02/RefactoringToAggregateServices.aspx

Note that some other containers use Property Injection to manage optional dependencies - allowing one to have properties be auto-initialized or not depending on the configuration of your container. This mechanism induces even more fragility and lack of predictability and is not implemented in Ninject. In the extreme cases where one wishes to brute-force such an apoproach, introducing a customization into the container similar to how the triggering of @IInitializable@ or the @IStartable@ is managed may be a viable approach but is definitely nor in the realm of established common practice.

h2. Initialization Method Injection

Finally, there's initialization method injection. As with constructor injection, you can have multiple values be injected simultaneously via this mechanism. You can have multiple methods decorated with the @[Inject]@ attribute. Each will be called, but as with property injection, there is no guarantee on which order they will be invoked.

bc. class Samurai {
  private IWeapon _weapon;
  [Inject]
  public void Arm(IWeapon weapon) {
    _weapon = weapon;
  }
  public void Attack(string target) {
    _weapon.Hit(target);
  }
}

Initialization Method Injection suffers from similar negatives to those of Property Injection when compared to Constructor Injection - reliance on the mechanism can often easily sweep code smells that one shouldn't be ignoring under the carpet. It offers nothing new in terms of making your code easy to understand, compose and debug.

Note that Initialization Method should not be confused with Method Injection as discussed in "Mark Seemann's":http://blog.ploeh.dk "Dependency Injection in .NET book":http://www.amazon.com/dp/1935182501 which is a completely different pattern which Ninject does not address directly.

Continue reading: [[Multi Injection]]