# Verify a router build

Use the pinned Nix environment on Linux. Start with the module tests and a fresh advisory scan.

~~~sh
nix develop --command go version
nix develop --command go test -race ./...
nix develop --command govulncheck ./...
nix flake check --no-update-lock-file --print-build-logs
~~~

The December 2026 refresh pins Go 1.27.4 and github.com/klauspost/compress v1.20.5. Keep the Bifrost host and plugin on the same toolchain and common dependency versions. The upstream host uses its own module, so the flake patches its dependency before vendoring.

If a dependency changes, regenerate the router, plugin and host vendor hashes and run the plugin-loading integration check. A clean call graph scan covers the code paths the scanner identifies. Review package-only advisories separately. A past binary retains the dependencies used when it was built.
