# NotInitializable

A base guard for utility (static-only) classes and mixin classes that should never be instantiated.

Call from the private constructor to throw `AssertionError` at runtime if instantiation is attempted:

```java
public final class MyUtils {
    private MyUtils() {
        NotInitializable.staticClass(MyUtils.class);
    }
}
```

For mixin classes:

```java
@Mixin(SomeTarget.class)
public abstract class SomeTargetMixin {
    private SomeTargetMixin() {
        NotInitializable.mixinClass(SomeTargetMixin.class);
    }
}
```

Both variants throw `AssertionError` with the class name in the message.
