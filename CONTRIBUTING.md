
Note that you can `<<` any standard container to `std::cout` or whatever through the magic of [cxx-prettyprint](https://github.com/louisdx/cxx-prettyprint).

Use `something_count` rather than `n_something` or `num_something`.
This corresponds to `something_vector`.

Abbreviations should be used sparingly, and they should be documented in the following list.

`_idx`
`_str`
`px_`

Should we do `_params`?

Make everything consistent. If you have `plain_yogurt`, then use `plain_yogurt_count`, not `plainyogurt_count`.


Clarity is first priority.

Make everything explicit. Use braces everywhere.

No code duplication.

No out arguments.

No uninitialized variables. That's why we use the ternary operator.

Working on the stack preserves memory locality.

Comments are for documenting intent.



Understand rules for RVO.
