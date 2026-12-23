This project is a C++ addon built with [NAN](https://github.com/nodejs/nan) and [node-gyp](https://github.com/nodejs/node-gyp). At install time, a precompiled artifact is downloaded via [install-artifact-from-github](https://www.npmjs.com/package/install-artifact-from-github). If you have problems or want to bypass the download, see its [wiki](https://github.com/uhop/install-artifact-from-github/wiki).

Precompiled artifacts are a convenience &mdash; they are not guaranteed for every configuration. Be prepared to compile locally. Make sure all [node-gyp dependencies](https://github.com/nodejs/node-gyp#installation) are installed.

# npm 12: approving the install script

Starting with npm 12 (July 2026), npm runs dependency install scripts only for packages listed in the `allowScripts` field of the consuming project's `package.json` &mdash; without that entry, npm skips both the precompiled download and the node-gyp fallback. `npm install re2` still succeeds, with a warning, but loading `re2` fails with `Cannot find module './build/Release/re2.node'`. To fix an installed copy, run `npm approve-scripts re2`, then `npm rebuild re2`. npm 11.16 and later 11.x versions run the scripts and print a warning. See [How to install](https://github.com/uhop/node-re2#how-to-install) in the README for the approval flows and [NPM 12 and install scripts](https://github.com/uhop/install-artifact-from-github/wiki/NPM-12-and-install-scripts) for the full story.

# Opting out from using pre-compiled versions

To skip the precompiled download and build locally, set `DEVELOPMENT_SKIP_GETTING_ASSET` to any non-empty value:

```bash
DEVELOPMENT_SKIP_GETTING_ASSET=yes npm install
```

# Supported pre-compiled versions

Builds are provided for Node versions with active security support. See https://endoflife.date/nodejs for the current list.

Details:

* Build matrix: [build.yml](https://github.com/uhop/node-re2/blob/master/.github/workflows/build.yml).
* Build environments: [actions](https://github.com/uhop/node-re2/tree/master/.github/actions) (different distros may be used for broader compatibility).
* Artifacts: [releases](https://github.com/uhop/node-re2/releases).

# Private mirrors

Copy existing artifacts from a release or build them yourself. See [making local mirrors](https://github.com/uhop/install-artifact-from-github/wiki/Making-local-mirror) for details.

The following `re2`-specific environment variables are used:

| Command-line arg | Value |
|:-----------------|:------|
| `--host-var` | `RE2_DOWNLOAD_MIRROR` |
| `--skip-path-var` | `RE2_DOWNLOAD_SKIP_PATH` |
| `--skip-ver-var` | `RE2_DOWNLOAD_SKIP_VER` |

Example:

```bash
RE2_DOWNLOAD_MIRROR=https://local.mirror/vendors/re2 RE2_DOWNLOAD_SKIP_PATH=1 npm i
```
