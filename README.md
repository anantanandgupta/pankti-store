# Pankti Store

Compiled deployment repository for **https://store.pankti.site**.

## Source

The application source, catalogue data and the local-only admin live in the
private repository:

```text
anantanandgupta/pankti-store-source
```

## Contents

This repository is for the compiled store site only. The publish step builds
the `store-web` application and copies:

```text
dist/store-web/browser
```

The admin application is never built into the store output and is never
published here.

## Publishing

Product data and images are maintained in the private source repository. After
changes, the store is published from the `store-web` workspace. Do not edit the
generated bundles in this repository by hand.

The published site is a runtime JSON application. Product changes do not require
a code rebuild, but they still require a publish to upload the updated JSON and
images.

## Status

This repository was created before the first store deployment. The first publish
will populate it with the compiled store application and add the `CNAME` record
for `store.pankti.site`.
