# VariablesAreNonnullByDefault

A JSR-305 package-level annotation that marks all local variables in the annotated package as `@Nonnull` by default.

Apply it in `package-info.java`:

```java
@VariablesAreNonnullByDefault
package dev.example.mymod;

import dev.satyrn.lepidoptera.annotations.VariablesAreNonnullByDefault;
```

This propagates non-null semantics to local variables without requiring individual `@Nonnull` annotations on each one. Static analysis tools and IDEs that understand `@TypeQualifierDefault` will treat all local variables in the package as non-null unless explicitly annotated with `@Nullable`.
