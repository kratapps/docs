# 1.64

**Version ID:** 04tQy000000dh0HIAQ

**Skip 1.61, 1.62 and 1.63.** Installing or upgrading to these versions fails
with "The post install script failed" and is rolled back. Orgs on 1.60 are not
affected. Upgrade from 1.60 directly to 1.64.

**Fixes**

-   Installing and upgrading works again. The post install script no longer
    fails.
-   Logging no longer fails with an uncatchable
    `System.UnexpectedException: Script-thrown exception` when the session comes
    from an OAuth app that issues JWT-based access tokens (for example JWT
    bearer login, or an app with named user JWT enabled).
-   The guest user flag on logs is derived from the user type instead of the
    session.
-   Session details on logs are read from the session record of the running
    user. `Session__c` keeps the same keys and adds
    `IsAssociatedWithJwtAccessToken`. `LoginDomain` and `LoginGeoId` are no
    longer included.
-   Creating and publishing logs no longer depends on the object, field or
    sharing access of the running user, or of the user the log event trigger
    runs as. The package license and the `Logger_Create_Logs` permission set (or
    "Enforce Create Logs Permission" turned off) are enough.
-   The logs cleaner, the delete of log tags and the log consumer setup run in
    system mode, so the result does not depend on the user running them.

**API**

-   No changes to global signatures. No new global classes or methods.
