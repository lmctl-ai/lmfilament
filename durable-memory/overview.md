# Overview

lmfilament exposes Google Filament's scene and material API to LMScript through the `_lmcode_` host mechanism. Filament runs on its noop backend and produces no pixels; PNGs come from lmfilament's own CPU preview rasterizer. This checkout is the public documentation and examples repository for the private `lmctlhq/lmfilament` implementation.

- [README](../README.md) covers installation, usage, the gallery, builds, and downloads.
- [Examples](../examples/) contains runnable LMScript programs.
- [Docs](../docs/) contains gallery images and videos.
- [Host installer](../scripts/install-hosts.sh) installs released hosts referenced by the examples.
- [Public CI](../.github/workflows/public-ci.yml) defines the manual public-content checks.
