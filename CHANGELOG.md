# 1.1.x -> 2.0.0

- Dependencies updated to latest (semver, underscore, react-native-device-info 15, react-native-siren, TypeScript 6, ESLint 10 flat config, Jest 30, bob 0.44).
- Android: AGP 8, `compileSdk`/`targetSdk` 35, `minSdk` 24, `namespace` set, `jcenter()` removed.
- Android: replaced discontinued `com.google.android.play:core` with `com.google.android.play:app-update` (override with `playAppUpdateVersion` in `ext`). Required for apps targeting SDK 34+.
- Fix: error message prefix in `throwError` was always built with the scope.
- Added CI, weekly Dependabot and an npm publish workflow.

# 0.\*.\* -> 1.0.*

BREAKING CHANGES:

### Changed how we import constants

Change:

- `WpbInAppUpdates.UPDATE_TYPE` to `IAUUpdateKind`

- `WpbInAppUpdates.UPDATE_STATUS` to `IAUAvailabilityStatus ` (and `IAUInstallStatus`) depending on what the status relates to (read on).


The following:

```
PENDING = 1,
DOWNLOADING = 2,
INSTALLING = 3,
INSTALLED = 4,
FAILED = 5,
CANCELED = 6,
DOWNLOADED = 11,
```

are all installation statuses, therefore they all belong to `IAUInstallStatus` from now on.

While the statuses below:

```
UNKNOWN = 0,
UNAVAILABLE = 1,
AVAILABLE = 2,
DEVELOPER_TRIGGERED = 3,
```

describe the update availability, and therefore belong to: `IAUAvailabilityStatus`

- Also the way to import those from now in is this:

`import { IAUUpdateKind, IAUInstallStatus, IAUAvailabilityStatus } from 'wpb-react-native-in-app-updates';`