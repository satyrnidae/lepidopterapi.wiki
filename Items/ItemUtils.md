# ItemUtils

Static utility methods for item stack manipulation.

## `copyEnchantments`

Copies all enchantments from one stack onto another. No-op if the source has no enchantments.

```java
ItemUtils.copyEnchantments(sourceStack, targetStack);
```

Uses the `DataComponents.ENCHANTMENTS` data component (1.21.1+). Does not merge - existing enchantments on `target` are replaced if `source` has any.
