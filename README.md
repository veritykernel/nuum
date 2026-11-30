Historical professional rollout for the Hetzner VM (HVM) stack.

The current VCE Data Lake archive destination is VCE TrueNAS. The Hetzner,
Cloudflare, Caddy, and Storage Box bootstrap in `ops/` is not the selected VCE
storage route. Its presence here is not permission to run it or evidence of an
installed mount. A separate owner and host admission would be required for any
non-VCE use of those legacy scripts.
