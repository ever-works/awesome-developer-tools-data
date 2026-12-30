## Details

- Checks layers and local OCI image layouts by SHA-256 digest and size, and keeps them in a content-addressed store
- Unpacks verified layers into a root filesystem and writes an OCI runtime bundle
- Starts containers on Linux through runc or crun, which provide the isolation
- One native executable of about 0.8 MB, without a daemon, for Linux, macOS (Apple silicon) and Windows

The README says it is not yet a full container runtime: registry pull and push and image builds are missing, and containers can't run on macOS yet.

## Pricing

Free. Open source under the MIT license.

## Links

- GitHub: <https://github.com/z99wE/BloodVessel>
- npm: <https://www.npmjs.com/package/bloodvessel>
