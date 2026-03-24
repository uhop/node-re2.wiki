`node-gyp` compiles for the current platform. Copying the result to a different environment can cause ABI mismatches or other problems &mdash; for example, different CPU instruction sets between build and production machines.

The most common case is [Docker](https://www.docker.com/): an image built on a developer's Mac may run on a Linux VM in AWS with a different CPU.

Make sure your build and execution environments match. Ideally, run `npm ci` inside the target environment (e.g., during Docker image execution, not during image build).

Relevant links:

* [#91](https://github.com/uhop/node-re2/issues/91) &mdash; example of this problem.
* [install-artifact-from-github](https://github.com/uhop/install-artifact-from-github/wiki) &mdash; controlling precompiled artifact downloads.
