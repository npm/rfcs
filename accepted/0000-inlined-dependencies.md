---
title: "Document `inlinedDependencies` in `package.json`"
number: null
status: proposed
created: null
accepted_at: null
implemented_at: null
withdrawn_at: null
implementation: null
---

# Document `inlinedDependencies` in `package.json`

## Summary

Document an optional `inlinedDependencies` field in `package.json` for publishers to identify dependencies whose code is incorporated into their published package. The field maps dependency names to the exact versions that supplied the code.

## Motivation

In the e18e Framework Performance Tracker, we compare dependency counts across meta-frameworks. Our initial counts missed packages whose code a framework had compiled into its output or copied into its published files. To count those packages today, we write custom code for each framework. A shared manifest field would let us read the same information from every framework that publishes it. [e18e Framework Performance Tracker](https://github.com/e18e/framework-performance)

Consumers face the same gap when a security advisory is published. Their lockfile may omit a dependency whose code ships inside another package. Knowing the exact version that supplied that code lets them check the advisory’s affected range and decide whether to investigate.

The e18e ecosystem discussion proposed a shared field and considered both a list of names and a map of names to versions. This RFC adopts the map already used by Nuxt. [e18e ecosystem issue #237](https://github.com/e18e/ecosystem-issues/issues/237)

## Detailed Explanation

Each key is a package name. When one version contributes code to the published package, the value must be that exact version as a string. When two or more distinct versions contribute code, the value must be an array containing each exact version once.

```json
{
  "inlinedDependencies": {
    "untyped": "2.0.0",
    "uuid": ["3.4.0", "9.0.0"]
  }
}
```

The two `uuid` versions can come from different imports. For example, a project can import `uuid@9.0.0` directly and pull in `uuid@3.4.0` through `request`. When the build inlines both, the manifest records both under one key. This lets the tracker count `uuid` once and advisory tools check each version independently. [esbuild example](https://github.com/evanw/esbuild/issues/3088)

## Rationale and Alternatives

A names-only array would let tools count distinct inlined dependencies, but consumers would have to reconstruct which version shipped. A version range such as `^2.0.0` could cover both affected and fixed releases. Recording the exact version lets consumers compare it directly with an advisory’s affected range.

## Implementation

Add the field definition and example to the npm CLI’s `package.json` documentation. Publishers or their build tools supply the metadata in the manifest they publish. The field describes code already present in the package and requires no changes to dependency resolution or installation.

## Prior Art

Nuxt 4.7.1 uses `inlinedDependencies` in its published `package.json` to record `"untyped": "2.0.0"`. Consumers can read the manifest to identify the exact version of `untyped` that Nuxt inlined. [Nuxt 4.7.1 package manifest](https://unpkg.com/nuxt@4.7.1/package.json)

