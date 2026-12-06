# Project 404

A project that shouldn't have existed by the laws of the internet and yet it does; we present you Project 404, just like the Schrödinger's cat!

Error 404: Bugs not found!

## Getting source code

```bash
repo init -u https://github.com/P-404/android_manifest -b cnb
repo sync -c --force-sync --optimized-fetch --no-tags --no-clone-bundle --prune -j$(nproc --all)
```

CLO projects are synced shallow. To pick commits into one, unshallow it first:

```bash
git -C <path> fetch --unshallow
```

## Device trees

```make
# Inherit from Project 404 vendor config
$(call inherit-product, vendor/404/config/common_full_phone.mk)
```

Products are named `p404_<device>`:

```bash
. build/envsetup.sh
brunch <device>
```

## Follow us

* [Telegram Group](https://t.me/project_404)
* [Telegram Channel](https://t.me/project404channel)
* [Twitter](https://twitter.com/Project404x)
