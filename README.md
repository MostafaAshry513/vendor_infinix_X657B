# Vendor tree for Infinix Smart 5 (X657B)

Companion to [`device_infinix_X657B`](https://github.com/MostafaAshry513/device_infinix_X657B).

This vendor tree references the **stock `vendor.img` and `product.img`** as prebuilts — we don't unpack and redistribute individual proprietary blobs (those are copyrighted by MediaTek / Infinix). Users supply their own from their stock firmware.

## Setup

From your stock `INFINIX-SMART-5-X657B-*.zip`:

```bash
unzip your-stock-firmware.zip -d stock/
simg2img stock/super.img stock/super.raw.img
python3 /opt/lpunpack/lpunpack.py stock/super.raw.img stock/super-parts/
cp stock/super-parts/vendor.img   vendor/infinix/X657B/prebuilts/vendor.img
cp stock/super-parts/product.img  vendor/infinix/X657B/prebuilts/product.img
```

## What's here vs what's not

| Included | Not included |
|---|---|
| `X657B-vendor.mk` (build glue) | `prebuilts/vendor.img` (gitignored — too large + proprietary) |
| `README.md` | `prebuilts/product.img` (gitignored — too large + proprietary) |
| `LICENSE` | Individual blob `.so` / `.apk` files |

## License

Build glue under Apache 2.0 — see [LICENSE](LICENSE). Vendor blobs are MediaTek / Infinix property; their licensing is determined by Infinix.
