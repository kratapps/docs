# 1.60

**Version ID:** 04tQy000000cG3lIAE

**API**

-   Logger no longer breaks your transaction when it fails internally.
    `Logger.level()` and `Log.log()` catch the exception, report it to the
    Logger admins and return a harmless no-op log, so chaining such as
    `.addPayloadJson(...).log('...')` keeps working. The only exception is a
    failure to construct a `Log` at all, which is reported and then rethrown.
    Uncatchable platform exceptions (for example limit exceptions) cannot be
    intercepted.
-   No changes to global signatures.

**Failure emails**

-   The email subject contains the exception type and the failing step.
-   The email body contains a context block with identifiers only: Logger
    version, org, user, profile and user type, request quiddity and id, trigger
    context, class type and a few limits. No record data, log payload or
    secrets.
-   Failure emails go only to the Logger admins of your org. Failure details
    stay inside your org.
-   Failure emails are bounded: one email per distinct failure per transaction
    (record ids and numbers in messages are ignored when comparing failures), at
    most 3 per transaction, and none when fewer than 2 email invocations remain
    for your transaction. There is no throttle across transactions, so a
    systemic failure can send emails in every transaction.
-   Internal errors reported by `Logger.logInternalError` follow the same rules.
