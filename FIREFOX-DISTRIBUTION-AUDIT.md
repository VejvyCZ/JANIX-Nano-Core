# Firefox ESR distribution audit

FIREFOX_DISTRIBUTION_CHECK=PASS

- Installed component: Alpine Linux `firefox-esr` 102.10.0-r0 for x86.
- Exact Alpine aports commit: `d2fcca727e7d38948413654464b5077d06a15280`.
- The JANIX image retains the Alpine-packaged browser; no JANIX binary or branding modification was found.
- The exact Alpine recipe identifies an official branded build (`BUILD_OFFICIAL=1`, `MOZILLA_OFFICIAL=1`, and `--enable-official-branding`) and the corresponding source archive includes that recipe, Alpine patches, and the exact Mozilla source.
- Firefox and the Firefox logo are Mozilla trademarks. Their inclusion does not imply Mozilla sponsorship of JANIX. Redistribution must preserve the packaged browser and its notices; JANIX branding must not be presented as Mozilla branding.

This result is limited to redistribution of the unchanged Alpine package in this release. Modified or separately rebranded browser builds require a new trademark review.
