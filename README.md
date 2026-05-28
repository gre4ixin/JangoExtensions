# Jango Extensions

Public catalog of extensions for [Jango](https://github.com/gre4ixin/Jango).

## Install from Jango
Open the Extensions panel inside Jango and paste this URL into the **Source** field:

```
https://raw.githubusercontent.com/gre4ixin/JangoExtensions/main/index.json
```

Refresh, pick an extension, accept the permission consent → installed.

## How this is generated
This repo is published by `scripts/publish-extensions.sh` in the Jango repo.
Manual edits to `index.json` or the `.jango` archives are clobbered on the next run.
