h2. Dependency Injection / Inversion of Control

The javax.inject package Javadoc describes dependency injection (DI) / inversion of control (IoC) is "a means for obtaining objects in such a way as to maximize reusability, testability and maintainability compared to traditional approaches such as constructors, factories, and service locators (e.g., JNDI). This process, known as dependency injection, is beneficial to most nontrivial applications."

Since its inception, OTP has used Spring dependency injection to wire up its components and set component parameter values at startup. Spring is relatively complex and makes heavy use of XML for configuration. There is agreement among many OTP developers that we should move away from Spring to a more lightweight dependency framework. Annotation-based dependency injection is now standardized and there are several implementations to choose from. The Java Community Process (JCP) produces Java Specification Requests (JSRs) [1]. 

|_.Spec|_.Name/Description|_.Full reference implementation|
|JSR-299|CDI: Java EE Contexts and Injection|Weld|
|JSR-330|Dependency Injection for Java|Guice 3.0 (javax.inject package provides API)|
|JSR-311|JAX-RS 1 Annotation-driven REST|Jersey|
|JSR-339|JAX-RS 2 Annotation-driven REST|Jersey 2 (http://jcp.org/en/jsr/detail?id=339)|


JSR-330 is a part of the Java6 and Java EE6 standards. It describes a small set of annotations used for dependency injection [4]. It leaves the implementation up to outside frameworks, including Spring and Guice. JSR-299 builds upon JSR-330. Both are provided in application servers (Java EE environments) and the reference implementation packages are what is needed to use them outside such a context. Some comments on the 299/330 distinction: "...the programmatic configuration in Guice is...clearer than [JSR-299] beans.xml (where you are back to the 'class names are strings in a configuration file, not code' problem)." "CDI is very JEE oriented." "After a few projects I've found that I like the Guice configuration best instead of the opaque magic happening in Weld." [2]

Jersey has built-in injection capabilities. Because Jersey REST resource classes do not inherit from some common superclass, the only way to get request information into them is via injection. This is also important for REST resources and other objects that are request-scoped. But, "it would be much better if Jersey's own legacy dependency manager would be completely removed and for Jersey just to ride on top of any standard javax.inject and/or CDI implementation." [3] This will be the case in Jersey 2, which uses hk2 for DI. "HK2 is a JSR-330 compliant micro-kernel for service injection. It serves as the micro-kernel for GlassFish application server and the Jersey JAX-RS implementation." [5] Jersey uses both @Context (for injecting Jersey built-ins like UriInfo) and @InjectParam (for injecting everything else).

Similarly to StringReaders and StringReaderProviders for incoming query parameters, Jersey uses injector providers to inject [6]. These are implementations of InjectableProvider annotated with @Provider, which are picked up during Jersey package scanning. However, while Jersey can inject things into its REST resource classes (found by package scanning) it does not touch those injected dependencies themselves. If you want to wire together or otherwise configure those dependencies, you need an additional DI framework like Guice, Spring, etc. That framework then provides instances to Jersey via an IoCComponentProviderFactory. Examples of both methods can be found at [7]. "Jersey has an explicit feature called @Inject that explicitly defers to the set of registered IoCComponentProviderFactory" [8]. Jersey used to use the com.sun.jersey.spi.inject.Inject annotation in its REST resources, but this has been changed to @InjectParam, avoiding name conflics with javax.inject.Inject which is used everywhere else by JSR-330 implementations. Thus, Jersey's @InjectParam is used on REST resources, and JSR-330's java.inject.Inject within the services that are injected.

Jersey IoCComponentProviders must implement one of IoCManagedComponentProvider, IoCFullyManagedComponentProvider, IoCInstantiatedComponentProvider, or IoCProxiedComponentProvider (which are all subinterfaces of IoCComponentProvider) depending on whether Jersey or the DI framework is handling the lifecycle of the injected components, i.e. who is constructing and destroying them. See the Javadoc of these interfaces for the distinctions.

Guice 3.0 is integrated with JSR-330 (and is the reference implementation). "JSR-330 standardizes annotations like @Inject and the Provider interfaces for Java platforms. It doesn't currently specify how applications are configured, so it has no analog to Guice's modules." [9] For configuration, Guice can load values from Java properties files and associate them with @Named annotations, which are then used to inject into constructors and the like. [10] In Guice, you collect bindings from interfaces to concrete class names together in a Module. You include that module in an injector. [11]

In practice in OTP, outside Jersey REST resources we are only applying injection to fields (not constructors or method paramters) and all of our injected components are singletons. The range of functionality needed is quite small, and does not require a complex framework. See for example the OTPComponentProvider  added in OTP commit 091bac427125d019683e7f31657442a4f06e6385.

*Notes:* Spring's @Autowired annotation interferes with Jersey @InjectParam if they are on the same field.

***

References:

fn1. http://jcp.org/en/jsr/

fn2. http://stackoverflow.com/questions/2652126/google-guice-vs-jsr-299-cdi-weld

fn3. https://java.net/jira/browse/JERSEY-517

fn4. http://atinject.googlecode.com/svn/trunk/javadoc/javax/inject/package-summary.html (the 
annotations)

fn5. https://java.net/projects/hk2

fn6. http://codahale.com/what-makes-jersey-interesting-injection-providers/

fn7. http://jersey.576304.n2.nabble.com/Simplest-Dependency-Injection-with-Jersey-td3393338.html

fn8. https://java.net/projects/jersey/lists/users/archive/2009-07/message/272

fn9. https://code.google.com/p/google-guice/wiki/JSR330

fn10. http://stackoverflow.com/questions/3071891/guice-and-properties-files?rq=1

fn11. https://code.google.com/p/google-guice/wiki/GettingStarted

fn12. http://www.adam-bien.com/roller/abien/entry/what_is_the_relation_between