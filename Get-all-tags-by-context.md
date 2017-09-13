If you supply a context for the added tag, you can then query to return tags by that context.
```
ActsAsTaggableOn::Tag.for_context(:skills)
ActsAsTaggableOn::Tag.for_context(:interests)
```