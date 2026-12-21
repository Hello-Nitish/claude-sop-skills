## will-change fixes a jump you have seen

Add `will-change` only after you see the first frame stutter, or the element shift by `1px`–`2px` as its animation starts or settles. That shift shows most in Safari on iOS. Name the property you animate: `scale` for `scale`, `transform` for `transform`. Limit it to transform properties, `opacity` and `filter`, and never use `all`. See [performance.md](../performance.md#use-will-change-sparingly).
