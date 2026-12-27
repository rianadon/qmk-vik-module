This folder contains what's in [sadekbaroudi/qmk_firmware@develop_fingerpunch:keyboards/fingerpunch/src/vik](https://github.com/sadekbaroudi/qmk_firmware/tree/develop_fingerpunch/keyboards/fingerpunch/src/vik). This is my attempt at making Sadek Baroudi's VIK resources portable as a [QMK Community Module](https://docs.qmk.fm/features/community_modules).

To use this module in your firmware, first add it to your QMK userspace:

```bash
cd /path/to/your/external/userspace
git submodule add https://github.com/rianadon/qmk-vik-module modules/rianadon/vik
```

Then add a new entry in the `modules` list in your `keymap.json`. If `keymap.json` does not exist, create it with the following contents:

```json
{
    "modules": [
        "rianadon/vik",
    ]
}
```

For more resources on these VIK libraries:
- https://github.com/sadekbaroudi/qmk_firmware/blob/develop_fingerpunch/keyboards/fingerpunch/FP_LIBRARY_SUPPORT.md
- https://github.com/sadekbaroudi/qmk_firmware/blob/develop_fingerpunch/keyboards/fingerpunch/README.md
