# Major Release Checklist

This checklist covers manual tasks required for a major release.

## Prepare the Branch

* Create a new branch for the release.
* Run Nx migration scripts: [[Nx Migration Guide](https://nx.dev/docs/features/automate-updating-dependencies)](https://nx.dev/docs/features/automate-updating-dependencies).
* Update all packages to their latest versions using:

  ```sh
  npx npm-check-updates -u
  ```

## Build and Link the Library

* Build the library version:

  ```sh
  npm run build:lib:v2
  ```

* Copy the built library output from `dist/**` directly into the application’s `node_modules`:
  * `npm link` due to symlinks does not work in all cases, e.g., in tests

## Validate in an Angular Application

* Generate a test Angular application using the Angular CLI.
* Link the library:

  ```sh
  npm link angular8-yandex-maps
  ```
* Enable symlinks in `angular.json`:

  ```json
  "preserveSymlinks": true
  ```
* Configure the library according to its `README.md`.
* Run the app’s start, build, and test scripts.

### Repeat for v3 Version

Repeat the same process for the v3 version of the library.

## Update Compatibility and Dependencies

* Update the **Version Compatibility** section in all `README.md` files.
* Update `peerDependencies` in the `package.json` of each library to match new Angular support.

## Merge and Verify

* Merge the branch into `main` if everything works.
* Ensure documentation builds and runs correctly.

## Release

* Create a `.env` file containing the `GITHUB_TOKEN` (required for Nx releases).
* Run the release command:

  ```sh
  npm run release -- --specifier major
  ```
* Rebuild both libraries, validate versions, and publish to npm.
