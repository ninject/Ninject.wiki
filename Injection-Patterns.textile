Ninject supports three styles of injection out of the box, which are listed here. Each form of injection has its own benefits and detriments, and you may find each to be useful in different circumstances. The way in which the styles work and the trade-offs involved in deciding which is best in a given situation is similar to the decision making process involved when using other dependency injection containers. These considerations are can be subtle in nature. While this article discusses some aspects of the tradeoffs, this section should definitely not be considered the last work on DI-based architecture.

h2. Constructor Injection

The primary DI pattern is *Constructor Injection*. When activating an instance of a type Ninject will choose one of the type's constructors to use by applying the following rules in order:-
# If a constructor has an @[Inject]@ attribute, it is used (but if you apply the attribute to more than one, Ninject will throw a @NotSupportedException@ at runtime upon detection).
# If no constructors have an @[Inject]@ attribute, Ninject will select the one with the most parameters that Ninject understands how to resolve.
# If no constructors are defined, Ninject will select the default parameterless constructor (assuming there is one).

bc. class Samurai {
  readonly IWeapon _weapon;
  [Inject]
  public Samurai(IWeapon weapon) {
    if(weapon == null)
      throw new ArgumentNullException("weapon");
    _weapon = weapon;
  }
  public void Attack(string target) {
    _weapon.Hit(target);
  }
}

The implementation style above offers the following benefits:
# the full set of dependencies are visible at a glance in a single place
# there is no confusion as to when they become available
# all validation can be completed in a single DRY place
# you can Lean on the Compiler by using @readonly@ to confirm that there is no mutation of the backing fields
# your code isn't constantly having to reference or talk about a specific DI container (i.e., you're not using attributes that tie you to a container)
# if you're writing tests, or using the types in contexts where it's getting instantiated outside of the context of your DI container, the compiler will be there making it clear what the class relies on (whereas it's easy to miss a @[Inject]@ annotation in a base class

It is important to note that the @[Inject]@ attribute can be left off completely. This means that the majority of your code doesn't need to be aware of Ninject and won't need to reference the Ninject namespace/libraries. This is also critical if you don't have access to the source code of a class but you still want to inject dependencies into it. (Also one can tell Ninject to look for any custom marker attribute of your choice i.e., something other than [Inject] by having the @Kernel@ be passed a @NinjectSettings@ with a different @InjectAttribute@. There's also the capability to customize the @ConstructorSelectonStrategy@ internally)

h2. Property Setter Injection

Here's an example of the same @Samurai@ class using Property Setter Injection. For a property to be injected it must be annotated with @[Inject]@. Unlike constructor injection, you can have multiple properties decorated with an @[Inject]@ attribute.

bc. class Samurai {
  [Inject]
  public IWeapon Weapon { private get; set; }
  public void Attack(string target) {
     Weapon.Hit(target);
  }
}

While it may seem on the surface to be a much neater way of implementing dependency injection than Constructor Injection, there are a number of weaknesses in this approach:
# you can no longer see at a glance what the type depends on
# you cannot use @readonly@ to Lean on the Compiler to guarantee things are correctly initialized (and centralize your validation in a single place)
# Analyzing the different places from which Weapon may be @set@ is a whole lot more complex than tracing back from a single constructor
# The order of property injection is not deterministic, meaning there is no way to tell in which order Ninject will inject their values in. (However, you can also request notification when all injections are complete by implementing either the the @IInitializable@ or the @IStartable@ interface, discussed later.)

Property Injection as discussed here should thus not be confused with the *Property Injection Pattern* as described in "Mark Seemann's":http://blog.ploeh.dk "Dependency Injection in .NET book":http://www.amazon.com/dp/1935182501 which refers to the management of optional dependencies which is implemented in some other containers - allowing one to have properties be auto-initialized or not depending on the configuration of your container. This mechanism induces even more fragility and lack of predictability and is not implemented in Ninject. Should one wish to brute-force such an approach, introducing a customization into the container similar to how the triggering of @IInitializable@ or the @IStartable@ is managed may be a viable approach but is definitely nor in the realm of established common practice.

h2. Setter Method Injection

Similar to the manner in which one can have dependencies fed in via (auto- or manually implemented) property setters, one can have one or more methods decorated with the @[Inject]@ attribute. Each will be called during the composition of the object graph, there is no guarantee on which order they will be invoked.

bc. class Samurai {
  IWeapon _weapon;
  [Inject]
  public void Arm(IWeapon weapon) {
    _weapon = weapon;
  }
  public void Attack(string target) {
    _weapon.Hit(target);
  }
}

_Setter Method Injection_ is really just a special case of _Property Setter Injection_ without the implicit @set_PropertyName@ method name under the hood that's actually being run under the covers and hence also suffers from all the negatives of Property Setter Injection.

_Setter Method Injection_ should not be confused with *Method Injection* as discussed in "Mark Seemann's":http://blog.ploeh.dk "Dependency Injection in .NET book":http://www.amazon.com/dp/1935182501 which is a completely different pattern which Ninject does not address directly.

h2. Injecting Fields

Field Injection is a bad practice, and got  cut for minimization as part of the rewrite between v1 and v2. There is no field injection in NInject v2.

h2. Dealing with Constructor Over-Injection

A key trade-off when contrasting _Property Setter Injection_ with _Constructor Injection_ is that adding a dependency to a constructor can have knock-on effects in terms of requiring you to create lots of constructors that just pass lots of parameters through to @:base(....)@. While dropping down to Property Injection to save lots of typing may seem like a no-brainer, this is often a code smell which can be better remedied by e.g.,
* favoring "Composition over Inheritance":http://stackoverflow.com/questions/49002/prefer-composition-over-inheritance
* consolidating sets of parameters that travel in herds into a type that encapsulates a higher level concept that covers why you always seem to need that set of inputs together
* addressing the "Constructor over-injection smell":http://jeffreypalermo.com/blog/constructor-over-injection-anti-pattern/ by "refactoring to Facade Services":http://blog.ploeh.dk/2010/02/02/RefactoringToAggregateServices.aspx

Continue reading: [[Multi Injection]]