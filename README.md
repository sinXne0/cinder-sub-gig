# Cinder Sub-GHz pack

A single, deduplicated Flipper Zero Sub-GHz pack for the Cinder Payload Hub.

## Install in Cinder

**Payloads → Hub → Sub-GHz packs → Flipper Sub-GHz collection → Install**

The default catalog is:

```text
https://raw.githubusercontent.com/sinXne0/cinder-sub-gig/main/packs.json
```

Cinder downloads the prebuilt JSONL bundle, verifies its SHA-256 and installs
it as one bundle. No per-file decoding is needed on the device.

## Contents

- `packs.json` — catalog (SHA-256, size, count, format)
- `flipper-subghz.jsonl` — 10,790 fingerprint-unique signals (~23 MiB)
- `flipper-subghz.zip` — source ZIP of 11,252 unique `.sub` files (~9.7 MiB)
- `LICENSE-Flipper` — upstream license

Source: [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper) `Sub-GHz`
(commit `9cc7b0c8e8f7fefece879b944c1324cb5c0cdf7a`), GPL-3.0.

The ZIP and JSONL contain public signals; the JSONL is deduplicated by decoded
timing fingerprint (fixed-code/RAW content), so it is slightly smaller than the
file count.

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

For the prebuilt JSONL bundle, import the ZIP with Cinder's pack importer or
generate a compact bundle from the same source.

## Authorized use only

These are public sub-GHz captures. Only replay signals you own or are
authorized to test. Cinder does not add jamming, noise generation, brute force
or rolling-code attacks. Check local radio regulations before transmitting.
