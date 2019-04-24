# Basic locking

Given the following manifest

```yaml
---
version: '0.1.0'
dependencies:
 - name: package_a
 - name: package_b
   version: '< 2'
```

and the following repository

```yaml
---
package_a:
 - version: '1.0.0'
   dependencies:
   - name: package_b
     version: '~> 1.0'
 - version: '1.0.1'
   dependencies:
   - name: package_b
     version: '~> 1.1'
 - version: '1.1.0'
   dependencies:
   - name: package_b
     version: '~> 1.1'
 - version: '1.1.1'
   dependencies:
   - name: package_b
     version: '~> 1.1'
 - version: '2.0.0'
   dependencies:
   - name: package_b
     version: '~> 2'
package_b:
 - version: '1.0.0'
   dependencies: []
 - version: '1.0.1'
   dependencies: []
 - version: '1.1.0'
   dependencies: []
 - version: '1.1.1'
   dependencies: []
 - version: '2.0.0'
   dependencies: []
```

running the solving algorithm takes the following steps:

## Step 1

- Get the dependencies for the root package from the manifest
  - `package_a`, any version
  - `package_b`, < 2

## Step 2

- Get all versions of `package_a` and `package_b`
- Get dependencies of `package_b:1.1.1` (since it is the latest version satisfying `< 2`)

## Step 3

- Get dependencies of `package_a:2.0.0`
  - `package_b`, ~> 2
  - This conflicts with the requirement on `package_b` from the manifest
- Get dependencies of `package_a:1.1.1` (the next version on the list)

## Step 4

- Get dependencies of `package_a:1.1.0, 1.0.1, 1.0.0` (unclear)

# With an existing lockfile

When a lockfile already exists, a common strategy is to try to make as few changes as possible in order to reduce the chances of breaking. This is done by making the version form the lockfile the preferred version, when applicable.

With the following lockfile

```yaml
---
package_a: '1.0.1'
package_b: '1.1.0'
```

and the same manifest and repository as the previous example, locking would not change any version, because the versions from the lockfile are compatible with the requirements expressed in the manifest.