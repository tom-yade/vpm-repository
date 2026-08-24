# YadeCode VPM Listing

A [VPM](https://vcc.docs.vrchat.com/vpm/) package listing for Unity packages by
tom-yade. Add it to the VRChat Creator Companion (VCC) or ALCOM to install the
packages below and receive updates automatically.

Listing URL: <https://tom-yade.github.io/vpm-repository/index.json>

## Add to VCC

**Option 1 — one click**
Open the listing page and press **Add to VCC**:
<https://tom-yade.github.io/vpm-repository/>

**Option 2 — add the URL manually**
In VCC, go to *Settings > Packages > Add Repository* and enter:

```
https://tom-yade.github.io/vpm-repository/index.json
```

Once added, open your project's *Manage Project* view and add any of the packages
listed below.

## Packages

| Package | ID | Description |
| --- | --- | --- |
| [EditorOnly Switch](https://github.com/tom-yade/UnitySwitchEditor) | `jp.yadecode.editoronly-switch` | Adds a Hierarchy row toggle to switch a GameObject's tag between `EditorOnly` and `Untagged`, so you can see and manage EditorOnly objects at a glance. |

## How it works

- [`source.json`](source.json) lists the package repositories to include.
- The [Build Repo Listing](.github/workflows/build-listing.yml) workflow scans each
  repository's GitHub Releases for VPM packages, builds `index.json`, and publishes
  it to GitHub Pages.
- The workflow runs automatically when `source.json` changes on `main`, and can also
  be triggered manually from the Actions tab.

## Adding a new version

Each package is released from its own repository. To publish a new version:

1. Release the new version in the package repository (it must attach a VPM `.zip`
   whose root contains `package.json`, plus the `package.json` file itself).
2. Run the *Build Repo Listing* workflow here (or push any change to `source.json`)
   to regenerate `index.json`.

## Credits

Built from [vrchat-community/template-package-listing](https://github.com/vrchat-community/template-package-listing).
