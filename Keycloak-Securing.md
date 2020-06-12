## Admin Console
* Protect /auth/admin from the outside

## Enable Brut Force Detection
* Switch on BFD: Configure Realm Settings - Security Defenses - Brut Force Detection - Enabled:on
use with standard options, but switch on
* Shanoir-NG: shanoir-ng-realm.json contains the following lines to enable BFD by default

  "bruteForceProtected": true,
  "permanentLockout": false,
  "maxFailureWaitSeconds": 900,
  "minimumQuickLoginWaitSeconds": 60,
  "waitIncrementSeconds": 60,
  "quickLoginCheckMilliSeconds": 1000,
  "maxDeltaTimeSeconds": 43200,
  "failureFactor": 30

