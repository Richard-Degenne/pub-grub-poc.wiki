The priority strategy is an answer to the following problem.

> When updating a package, we should ignore the locked version of this package, but we should not ignore the locked versions of other packages.
>
> However, if the locked version of a dependency of the package we are updating conflicts, then we should ignore this locked version and update the dependency as well.

This strategy is implemented by altering the order in which PubGrub solves for packages.

# Default implementation

The default implementation, which can be found [here][default], selects the least deep package in the dependency tree. This interferes with the update strategy in cases where a dependency of a package we are updating appears higher in the dependency tree.

[default]: https://github.com/jhawthorn/pub_grub/blob/master/lib/pub_grub/version_solver.rb#L107-L114

For instance, let `root` depend on `a` and `b`, and `a` depend on `b`.

When updating `a` then the algorithm might solve for `b` first, and the locked version of `b` being preferred, it might prevent `a` from updating completely.

# Custom implementation

Unfortunately, the default implementation does not allow for source to decide what package to try next. This is why PubGrubPoc defines its own [`Solver` class][solver], which redefines `#next_package_to_try`.

[solver]: https://github.com/Richard-Degenne/pub-grub-poc/blob/master/lib/pubgrub_poc/solver.rb

This implementation asks `source` for the priority of unsatisfied packages first. Should `source` identify multiple packages as having highest priority, it falls back to the default implementation.

`Source`, in turn, asks its `lockfile` for the priority of packages, if it exists. `Lockfile` applies the following strategy:

- Solve for overrides first. That way, packages currently updating will not be blocked by their dependencies.
- Solve for locked packages next, provided the locked version is still compliant with the constraints. That way, we ensure minimal differences between the current lockfile and the solution.

If the lockfile has no information, it lets the solver fall back to the default strategy.
