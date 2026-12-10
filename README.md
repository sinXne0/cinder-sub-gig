# Cinder Sub-GHz pack

A single, deduplicated Flipper Zero Sub-GHz pack for the Cinder Payload Hub.

## Install in Cinder

1. **Payloads → Hub → Sub-GHz packs**
2. Catalog URL:

```text
https://raw.githubusercontent.com/sinXne0/cinder-sub-gig/main/packs.json
```

3. Select **Flipper Sub-GHz collection** → **Install**

Cinder downloads the ZIP, verifies its SHA-256, imports every `.sub` file and
skips duplicates by timing fingerprint.

## Contents

- `packs.json` — signed-integrity catalog (SHA-256 + size + count)
- `flipper-subghz.zip` — 11,252 unique `.sub` files (~9.7 MiB)
- `LICENSE-Flipper` — upstream license

Source: [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper) `Sub-GHz`
(commit `9cc7b0c8e8f7fefece879b944c1324cb5c0cdf7a`), GPL-3.0. The ZIP preserves
that attribution and license.

## Rebuild

From a Cinder checkout:

```sh
git clone --depth 1 --filter=blob:none --sparse \
  https://github.com/UberGuidoZ/Flipper.git /tmp/flipper
cd /tmp/flipper && git sparse-checkout set Sub-GHz
python3 tools/make-subghz-pack.py /tmp/flipper/Sub-GHz \
  -o flipper-subghz.zip --name "Flipper Sub-GHz collection" \
  --version 2026.12 --catalog packs.json
```

The pack builder deduplicates by content and fills in SHA-256, size and count.

## Authorized use only

These are public sub-GHz captures. Only replay signals you own or are
authorized to test. Cinder does not add jamming, noise generation, brute force
or rolling-code attacks. Check local radio regulations before transmitting.
