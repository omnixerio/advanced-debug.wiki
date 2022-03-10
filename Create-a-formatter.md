*This is follow-up of the [Create an extension](Creating-an-extension) page.*

## Create an initializer class
We need a initializer class for this, in this class the formatters will be initialized.  
It will be a utility class, so only static fields / methods are going to be used.
```java

public class ExtFormatters {
    private static final IFormatterRegistry REGISTRY = IAdvancedDebug.get().getFormatterRegistry();

    public static void initClass() {

    }
}
```

The first line inside the class you will see the private `REGISTRY` constant, this is used so you don't have to write by every formatter the same thing.  
And then we have the `initClass()` method; this will be used to initialize the class, and all constant fields of the formatters inside the class.  
So, let's start making one. Assuming we have a class we want to format in a specific way for our Debug Page.  
In this case we have this example class:
```java
public record Foo(String bar, int baz) {}
```

In the `Formatter` class we have a constructor, which have 2 parameters, one class, one resource location.  
Making an instance is made like this:
```java
public static final Formatter<Foo> FOO = new Formatter<>(Foo.class, Main.res("foo"));
```
The Formatter class is abstract too, so we need to implement some things.  
It needs to implement the `format(...)` method. The method has the instance of the class in the constructor, and a string builder.  
```java
@Override
public void format(Foo foo, StringBuilder sb) {
    // Do formatting here
}
```
Now let's do the formatting itself;
```java
sb.append(ChatFormatting.LIGHT_PURPLE).append("foo: ");
sb.append(format(foo.bar()));
sb.append(ChatFormatting.WHITE).append(" ");
sb.append(format(foo.baz()));
```
We have some rules in the formatting to have consistent formatting used in all mods. The rules can be found [here](Formatting-rules).

Now we have the parts done, let's assemble it;
```java
public class ExtFormatters {
    private static final IFormatterRegistry REGISTRY = IAdvancedDebug.get().getFormatterRegistry();

    public static final Formatter<Foo> FOO = REGISTRY.register(new Formatter<>(Foo.class, Main.res("foo")) {
        @Override
        public void format(Foo foo, StringBuilder sb) {
            sb.append(ChatFormatting.LIGHT_PURPLE).append("foo: ");
            sb.append(format(foo.bar()));
            sb.append(ChatFormatting.WHITE).append(" ");
            sb.append(format(foo.baz()));
        }
    });

    public static void initClass() {

    }
}
```

The last thing we need to do is initializing the class itself in the extension.  
Just call the `ExtFormatters.initClass();` in the `initFormatters(...)` method.  
Like here:
```java
@AdvDebugExt(modId = Main.MOD_ID)
public class AdvancedDebugExtension implements IAdvDebugExt {
    @Override
    public void initPages(IInitPagesEvent evt) {
        // Register pages here
    }

    @Override
    public void initFormatters(IFormatterRegistry registry) {
        // Initialize formatters.
        ExtFormatters.initClass();
    }
}
```
  
In the FormatterRegistry object we have a method named `register` with 2 parameters, one string, and one formatter class.