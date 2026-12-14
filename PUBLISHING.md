# Publishing

Publishing to npm is automated via GitHub Actions. When you push a version tag, the [`npm-publish`](.github/workflows/npm-publish.yml) workflow runs tests, builds, and publishes to the npm registry with provenance.

```bash
# Bump the version (updates package.json and creates a git tag)
npm version patch   # or minor, or major

# Push the commit and tag to trigger the publish workflow
git push && git push --tags
```

After the tag is pushed, create a GitHub release for it. The tag alone publishes to npm, but the release is where users see what changed in each version:

```bash
gh release create vX.Y.Z --generate-notes   # the tag you just pushed
```

The publish workflow authenticates with npm [trusted publishing](https://docs.npmjs.com/trusted-publishers) (OIDC), so no npm token or repository secret is needed. The `@servicetrade/sdk` package on npm must list this repository and the `npm-publish.yml` workflow as a trusted publisher.
