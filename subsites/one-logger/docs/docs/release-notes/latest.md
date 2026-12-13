# 1.61

**Version ID:** 04tQy000000ckJZIAY

**Fixes**

-   Logging no longer fails with an uncatchable
    `System.UnexpectedException: Script-thrown exception` when the session comes
    from an OAuth app that issues JWT-based access tokens (for example JWT
    bearer login, or an app with named user JWT enabled). The guest user flag on
    logs is now derived from the user type instead of the session.

**API**

-   No changes to global signatures. No new global classes or methods.

**Internal**

-   Queries now use SOQL Lib. The old selector classes were removed, and the
    `Logger_Admin` permission set no longer grants access to them.
-   Apex classes were moved to API version 68.0.
-   More unit tests.
