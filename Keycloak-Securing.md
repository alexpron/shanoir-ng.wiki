## Admin Console
* Protect /auth/admin from the outside
* Shanoir-NG: in the **nginx.conf** the outside access to the admin console is blocked in line 75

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

## Specific Redirect URIs
Verify, that all used redirect URIs are as specific as possible within the authorization code flow.

## Enable SSL for all requests
* Realm settings - Login - Require SSL -> all requests
* Shanoir-NG: has this enabled by default "sslRequired": "all"

## Timeouts: Session and Token
* Keycloak gives you fine grain control of session, cookie, and token timeouts.
This is all done on the Tokens tab in the Realm Settings left menu item.
* Shanoir-NG: Access Token Lifespan is 5 minutes