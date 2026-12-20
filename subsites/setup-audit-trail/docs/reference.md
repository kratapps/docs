---
hide:
    - navigation
---

# Salesforce Setup Audit Trail Reference

List of available actions and their examples from the Setup Audit Trail.

While this list will never be exhaustive, it includes the most common actions.

Every action is in format:  
`- Action (Section_Example) - Display_Example`

Actions available in [JSON format](reference.json).

<!-- reference -->

## User Management

### User Activation and Auth

-   activateduser (Manage Users) - Activated user Anakin Skywalker (UserID:
    [0054KTFtUJGytb6])
-   changedpassword (Manage Users) - Set new password for user Darth Vader
-   changedsupportuseroffon (Manage Users) - For user Anakin Skywalker, changed
    Service Cloud user from off to on
-   changedsupportuseronoff (Manage Users) - For user Anakin Skywalker, changed
    Service Cloud user from on to off
-   createdcustomersuccessuser (Customer Portal) - Created new Customer User
    Anakin Skywalker
-   createdpartneruser (Partner Relationship Management) - Created new Partner
    User Anakin Skywalker
-   createduser (Manage Users) - Created new user Anakin Skywalker
-   CSPUserDisabled (Customer Portal) - User anakin@skywalker.com disabled as a
    Customer Portal user
-   deactivateduser (Manage Users) - Deactivated user Anakin Skywalker (UserID:
    [0054KTFtUJGytb6])
-   deleteTwoFactorWebAuthN - Security Key credential 0moDp9cF4s0w7dR with
    nickname "Padme" removed for anakin@skywalker.com
-   frozeuser (Manage Users) - Froze user account for Darth Vader
-   insertTwoFactorInfo2 (Manage Users) - Time-Based Token added for
    anakin@skywalker.com
-   insertTwoFactorWebAuthN - Security Key credential 0moQrrgULawnQkZ with
    nickname "Security Key #1" added for anakin@skywalker.com
-   lightninglogincancel (Manage Users) - Canceled Lightning Login for
    anakin@skywalker.com
-   lightningloginenroll (Manage Users) - Enrolled anakin@skywalker.com in
    Lightning Login
-   overridegrantaccessenabledoff (Manage Users) - Changed Administrators Can
    Log in as Any User from off to on
-   PRMUserDisabled (Partner Relationship Management) - User
    anakin@skywalker.com disabled as a Partner user
-   sessiongen (Manage Users) - Generated session id for Anakin Skywalker
-   suloginaccessused (Manage Users) - Logged in using Login-As access for
    Anakin Skywalker
-   suLogout (Manage Users) - Logged out using Login-As access for Anakin
    Skywalker
-   suNetworkAdminLogin (Manage Users) - Logged in using Login-As access for
    Anakin Skywalker
-   suNetworkAdminLogout (Manage Users) - Logged out using Login-As access for
    Anakin Skywalker
-   suOrgAdminLogin (Manage Users) - Logged in using Login-As access for Anakin
    Skywalker
-   suOrgAdminLogout (Manage Users) - Logged out using Login-As access for
    Anakin Skywalker
-   suPRMAdminLogin (Manage Users) - Logged in using Login-As access for Anakin
    Skywalker
-   suPRMAdminLogout (Manage Users) - Logged out using Login-As access for
    Anakin Skywalker
-   twoFactorWebAuthN_editNickname - Changed Security Key nickname from
    "Security Key #1" to "Security Key" for anakin@skywalker.com
-   unfrozeuser (Manage Users) - Unfroze user account for Darth Vader
-   unlockeduser (Manage Users) - Unlocked user anakin@skywalker.com (UserID:
    [0054KTFtUJGytb6])

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('activateduser','changedpassword','changedsupportuseroffon','changedsupportuseronoff','createdcustomersuccessuser','createdpartneruser','createduser','CSPUserDisabled','deactivateduser','deleteTwoFactorWebAuthN','frozeuser','insertTwoFactorInfo2','insertTwoFactorWebAuthN','lightninglogincancel','lightningloginenroll','overridegrantaccessenabledoff','PRMUserDisabled','sessiongen','suloginaccessused','suLogout','suNetworkAdminLogin','suNetworkAdminLogout','suOrgAdminLogin','suOrgAdminLogout','suPRMAdminLogin','suPRMAdminLogout','twoFactorWebAuthN_editNickname','unfrozeuser','unlockeduser')
ORDER BY CreatedDate DESC LIMIT 1000
```

### User Detail

-   changedApproverRequestEmails (Manage Users) - The email approval preference
    for user Anakin Skywalker (UserID: [0054KTFtUJGytb6]) changed from 'Only if
    I am an approver' to 'If I am an approver or delegated approver'
-   changedcommunitynickname (Manage Users) - Changed nickname for user Anakin
    Skywalker (UserID: [0054KTFtUJGytb6]) from Ani to Emperor
-   changedDelegateApprover (Manage Users) - The delegate approver for user
    Anakin Skywalker (UserID: [0054KTFtUJGytb6]) changed from Obi-Wan Kenobi to
    Sheev Palpatine
-   changedemail (Manage Users) - Changed email for user Anakin Skywalker
    (UserID: [0054KTFtUJGytb6]) from anakin@skywalker.com to darth@vader.com
-   changedfederationid (Manage Users) - Changed federation id for user Anakin
    Skywalker (UserID: [005DjLeWKCJ4CrL]) from null to fed1
-   changedinteractionuseroffon (Manage Users) - For user Anakin Skywalker,
    changed Flow user from off to on
-   changedinteractionuseronoff (Manage Users) - For user Anakin Skywalker,
    changed Flow user from on to off
-   changedjigsawprospectinguseronoff (Manage Users) - For user Anakin
    Skywalker, changed Data.com user from on to off
-   changedknowledgeuseroffon (Manage Users) - For user Anakin Skywalker,
    changed Knowledge user from off to on
-   changedknowledgeuseronoff (Manage Users) - For user Anakin Skywalker,
    changed Knowledge user from on to off
-   changedliveagentuseroffon - For user Anakin Skywalker, changed Chat user
    from off to on
-   changedManager (Manage Users) - The manager for user Anakin Skywalker
    (UserID: [0054KTFtUJGytb6]) changed from Obi-Wan Kenobi to Sheev Palpatine
-   changedmarketinguseroffon (Manage Users) - For user Anakin Skywalker,
    changed marketing user from off to on
-   changedmarketinguseronoff (Manage Users) - For user Anakin Skywalker,
    changed marketing user from on to off
-   changedofflineuseroffon (Manage Users) - For user Anakin Skywalker, changed
    offline user from off to on
-   changedofflineuseronoff (Manage Users) - For user Anakin Skywalker, changed
    offline user from on to off
-   changedroleforuser (Manage Users) - Changed role for user Anakin Skywalker
    from Jedi to Sith
-   changedroleforuserfromnone (Manage Users) - Changed role for user Anakin
    Skywalker from <None Specified> to Sith
-   changedroleforusertonone (Manage Users) - Changed role for user Darth Vader
    from Sith Lord to <None Specified>
-   changedsenderemail - Changed email for user Lando Calrissian (UserID:
    [005RCMBg0Zsm0xM]) from lando@cloud-city.com to null
-   changedSenderEmailVerifiedStatusVerified - For user lando@cloud-city.com,
    the Sender Verified Email status changed to verified
-   changedsfcontentuseroffon (Manage Users) - For user Anakin Skywalker,
    changed Salesforce CRM Content user from off to on
-   changedsfcontentuseronoff (Manage Users) - For user Anakin Skywalker,
    changed Salesforce CRM Content user from on to off
-   changedUserAdminVerifiedStatusUnverified (Manage Users) - For user
    anakin@skywalker.com, the Admin Trusted Mobile Number status changed to
    unverified
-   changedUserAdminVerifiedStatusVerified (Manage Users) - For user
    anakin@skywalker.com, the Admin Trusted Mobile Number status changed to
    verified
-   changedUserEmailVerifiedStatusUnverified (Manage Users) - For user
    anakin@skywalker.com, the User Verified Email status changed to unverified
-   changedUserEmailVerifiedStatusVerified (Manage Users) - For user
    anakin@skywalker.com, the User Verified Email status changed to verified
-   changedusername (Manage Users) - Changed username for 0054KTFtUJGytb6 from
    anakin@skywalker.com to darth@vader.com
-   changedUserPhoneNumber (Manage Users) - For user anakin@skywalker.com, the
    mobile phone number was changed from +65 91000001 to +65 91000002
-   changedUserPhoneVerifiedStatusUnverified (Manage Users) - For user
    anakin@skywalker.com, the User Verified Mobile Number status changed to
    unverified
-   changedUserPhoneVerifiedStatusVerified (Manage Users) - For user
    anakin@skywalker.com, the User Verified Mobile Number status changed to
    verified
-   deleteAuthenticatorPairing (Manage Users) - Salesforce Authenticator pairing
    "Salesforce Authenticator Pairing" removed for anakin@skywalker.com
-   deleteTwoFactorInfo2 (Manage Users) - Time-Based Token removed for
    anakin@skywalker.com
-   deleteTwoFactorTempCode (Manage Users) - Temporary verification code
    "Salesforce generated code" removed for darth@vader.com
-   disableSIQUserEAC (Inbox mobile and legacy desktop apps) - Disabled Einstein
    Activity Capture for user: Leia Organa
-   disableSIQUserNonEAC (Inbox mobile and legacy desktop apps) - Disabled
    Einstein Activity Capture activity sharing for user: Anakin Skywalker
-   enableSIQUserEAC (Inbox mobile and legacy desktop apps) - Enabled Einstein
    Activity Capture for user: Darth Vader
-   flowMetricsManageFlowOnlyOff - Disabled “Users require the Manage Flow
    permission to view all Automation Home charts”
-   insertAuthenticatorPairing (Manage Users) - Salesforce Authenticator pairing
    "Salesforce Authenticator Pairing" added for anakin@skywalker.com
-   insertTwoFactorTempCode (Manage Users) - Temporary verification code
    "Salesforce generated code" added for anakin@skywalker.com
-   registeredUserPhoneNumber (Manage Users) - For user anakin@skywalker.com,
    the phone number +91 9100000001 was registered
-   resetpassword (Manage Users) - Reset password for user Darth Vader
-   siqPurgeAllEmailAddressJobCreated (Inbox mobile and legacy desktop apps) -
    Logged request to delete all email and events that include darth@vader.com
-   siqPurgeUserEmailsJobCreated (Inbox mobile and legacy desktop apps) - Logged
    request to delete all email and events that include Darth Vader
-   siqUserAcceptedInboxTOS (Inbox mobile and legacy desktop apps) - User Anakin
    Skywalker accepted Inbox Terms of Service
-   siqUserAcceptedTOS (Inbox mobile and legacy desktop apps) - User Obi-Wan
    Kenobi accepted Einstein Activity Capture Terms of Service
-   unregisterdUserPhoneNumber (Manage Users) - For user anakin@skywalker.com,
    the phone number +91 (91000) 00001 was disconnected
-   userAllowForecastingOff (Customize Forecasts) - Changed allow forecasting
    from on to off for user Anakin Skywalker
-   userAllowForecastingOn (Customize Forecasts) - Changed allow forecasting
    from off to on for user Anakin Skywalker
-   useremailchangesent (Manage Users) - Email change attempted for user Anakin
    Skywalker (UserID: [0054KTFtUJGytb6]) from anakin@skywalker.com to
    darth@vader.com
-   zoomUserDeleted - User Anakin Skywalker disconnected Zoom video account
-   zoomUserTosAccepted - User Anakin Skywalker accepted Zoom Terms of Service
-   zoomUserTosReset - Zoom Terms of Service has been reset for user: Anakin
    Skywalker

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('changedApproverRequestEmails','changedcommunitynickname','changedDelegateApprover','changedemail','changedfederationid','changedinteractionuseroffon','changedinteractionuseronoff','changedjigsawprospectinguseronoff','changedknowledgeuseroffon','changedknowledgeuseronoff','changedliveagentuseroffon','changedManager','changedmarketinguseroffon','changedmarketinguseronoff','changedofflineuseroffon','changedofflineuseronoff','changedroleforuser','changedroleforuserfromnone','changedroleforusertonone','changedsenderemail','changedSenderEmailVerifiedStatusVerified','changedsfcontentuseroffon','changedsfcontentuseronoff','changedUserAdminVerifiedStatusUnverified','changedUserAdminVerifiedStatusVerified','changedUserEmailVerifiedStatusUnverified','changedUserEmailVerifiedStatusVerified','changedusername','changedUserPhoneNumber','changedUserPhoneVerifiedStatusUnverified','changedUserPhoneVerifiedStatusVerified','deleteAuthenticatorPairing','deleteTwoFactorInfo2','deleteTwoFactorTempCode','disableSIQUserEAC','disableSIQUserNonEAC','enableSIQUserEAC','flowMetricsManageFlowOnlyOff','insertAuthenticatorPairing','insertTwoFactorTempCode','registeredUserPhoneNumber','resetpassword','siqPurgeAllEmailAddressJobCreated','siqPurgeUserEmailsJobCreated','siqUserAcceptedInboxTOS','siqUserAcceptedTOS','unregisterdUserPhoneNumber','userAllowForecastingOff','userAllowForecastingOn','useremailchangesent','zoomUserDeleted','zoomUserTosAccepted','zoomUserTosReset')
ORDER BY CreatedDate DESC LIMIT 1000
```

### User Login Access

-   loginasgrantedtopartnerbt - anakin@skywalker.com has granted user login
    access through 11/1/2030 to package publisher salesforce.com
    (00D000000000031)
-   loginasgrantedtosfdc - anakin@skywalker.com has granted salesforce.com login
    access through 11/1/2030
-   loginasmodifiedtopartnerbt - anakin@skywalker.com has changed user login
    access through 11/1/2030 to package publisher salesforce.com
    (00D000000000031)
-   loginasmodifiedtosfdc - anakin@skywalker.com has changed salesforce.com
    login access through 11/1/2035
-   loginasrevokedtopartnerbt - anakin@skywalker.com has revoked user login
    access to package publisher Salesforce CPQ & Billing (00DUcvqncSq5a2E)
-   loginasrevokedtosfdc - anakin@skywalker.com has revoked salesforce.com login
    access
-   supportaccessadmins - darth@vader.com has set support access for only admins
    to package publisher GalacticEmpire Support (00DtS9HaXF6hVzw)

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('loginasgrantedtopartnerbt','loginasgrantedtosfdc','loginasmodifiedtopartnerbt','loginasmodifiedtosfdc','loginasrevokedtopartnerbt','loginasrevokedtosfdc','supportaccessadmins')
ORDER BY CreatedDate DESC LIMIT 1000
```

### User Management Settings

-   enhancedProfileMgmtOffOn (User Management Settings) - Changed Enhanced
    Profile List Views from off to on
-   enhancedProfileMgmtOnOff (User Management Settings) - Changed Enhanced
    Profile List Views from on to off
-   newProfileUIOffOn (User Management Settings) - Changed Enable Enhanced
    Profile User Interface from off to on
-   newProfileUIOnOff (User Management Settings) - Changed Enable Enhanced
    Profile User Interface from on to off
-   obfuscateUserOffOn - Organization setup action: obfuscateUserOffOn has
    changed.
-   obfuscateUserOnOff - Organization setup action: obfuscateUserOnOff has
    changed.
-   permsetsInFieldCreationOffOn (User Management Settings) - Changed
    Field-Level Security for Permission Sets during Field Creation from off to
    on
-   permsetsInFieldCreationOnOff (User Management Settings) - Changed
    Field-Level Security for Permission Sets during Field Creation from on to
    off
-   profileFilteringEnabledOffOn - Organization setup action:
    profileFilteringEnabledOffOn has changed.
-   profileFilteringEnabledOnOff - Organization setup action:
    profileFilteringEnabledOnOff has changed.
-   pSAExpirationUIEnabledOffOn - Organization setup action:
    pSAExpirationUIEnabledOffOn has changed.
-   pSAExpirationUIEnabledOnOff - Organization setup action:
    pSAExpirationUIEnabledOnOff has changed.
-   restrictedProfileCloningOffOn - Organization setup action:
    restrictedProfileCloningOffOn has changed.
-   restrictedProfileCloningOnOff - Organization setup action:
    restrictedProfileCloningOnOff has changed.
-   userAccessPoliciesEnabledOffOn (User Management Settings) - Changed User
    Access Policies from off to on
-   userAccessPoliciesEnabledOnOff (User Management Settings) - Changed User
    Access Policies from on to off
-   userSelfDeactivateOffOn (User Management Settings) - Changed Allow External
    Users to Self Deactivate from off to on
-   userSelfDeactivateOnOff (User Management Settings) - Changed Allow External
    Users to Self Deactivate from on to off

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('enhancedProfileMgmtOffOn','enhancedProfileMgmtOnOff','newProfileUIOffOn','newProfileUIOnOff','obfuscateUserOffOn','obfuscateUserOnOff','permsetsInFieldCreationOffOn','permsetsInFieldCreationOnOff','profileFilteringEnabledOffOn','profileFilteringEnabledOnOff','pSAExpirationUIEnabledOffOn','pSAExpirationUIEnabledOnOff','restrictedProfileCloningOffOn','restrictedProfileCloningOnOff','userAccessPoliciesEnabledOffOn','userAccessPoliciesEnabledOnOff','userSelfDeactivateOffOn','userSelfDeactivateOnOff')
ORDER BY CreatedDate DESC LIMIT 1000
```

### User Permissions

-   addeduserpackagelicense (Custom App Licenses) - Added 1 User Package
    Licenses for Package License with ID: 050qywXBVZ8tn4n
-   changedDatacloudImportLimit - For user Anakin Skywalker, changed Data.com
    Monthly Addition Limit from 100 to 300
-   changedprofileforuser (Manage Users) - Changed profile for user Anakin
    Skywalker from Jedi to Sith
-   changedprofileforusercusttostd (Manage Users) - Changed profile for user
    Darth Vader from Sith to Standard User
-   changedprofileforuserstdtocust (Manage Users) - Changed profile for user
    Anakin Skywalker from Standard User to Jedi
-   changedprofileforuserstdtostd (Manage Users) - Changed profile for user
    Anakin Skywalker from Jedi to Sith
-   disabledForIntegrations (Custom App Licenses) - Removed User Package License
    for Platform Integration User with ID 005ryw7bfAdxHqZ and Package License
    with ID: 050ubQSrEms6LMK
-   enabledForIntegrations (Custom App Licenses) - Added User Package License
    for Platform Integration User with ID 005ryw7bfAdxHqZ and Package License
    with ID: 050ubQSrEms6LMK
-   granteduserpackagelicense (Custom App Licenses) - Granted 1 User Package
    Licenses for User with ID: 0054KTFtUJGytb6
-   PermSetAssign (Manage Users) - Permission set Sith Lord: assigned to user
    Darth Vader (UserID: [0054KTFtUJGytb6])
-   PermSetAssign_HasExpiration - Permission set SithLord with expiration:
    assigned to user Darth Vader (UserID: [0054KTFtUJGytb6]), expiring on Sat
    May 20 06:59:59 GMT 2023
-   PermSetAssignmentExpirationChange - Permission set SithLord assigned to user
    Darth Vader (UserID: [0054KTFtUJGytb6]): expiration was changed from Sat Apr
    01 06:59:59 GMT 2023 to Sat May 20 06:59:59 GMT 2023
-   PermSetGroupAssign (Manage Users) - Permission set group Sith: assigned to
    user Darth Vader (UserID: [0054KTFtUJGytb6])
-   PermSetGroupUnassign (Manage Users) - Permission set group Jedi: unassigned
    from user Anakin Skywalker (UserID: [0054KTFtUJGytb6])
-   PermSetLicenseAssign (Manage Users) - Permission set license Galactic
    Senate: assigned to user Anakin Skywalker (UserID: [0054KTFtUJGytb6])
-   PermSetLicenseUnassign (Manage Users) - Permission set license Galactic
    Senate removed from user Anakin Skywalker (UserID: [0054KTFtUJGytb6])
-   PermSetUnassign (Manage Users) - Permission set Padawan: unassigned from
    user Anakin Skywalker (UserID: [0054KTFtUJGytb6])
-   PermSetUnassign_HasExpiration - Permission set SithLord with expiration:
    unassigned from user Darth Vader (UserID: [0054KTFtUJGytb6])
-   removeduserpackagelicense (Custom App Licenses) - Removed 1 User Package
    License for Package License with ID: 050qywXBVZ8tn4n
-   revokeduserpackagelicense (Custom App Licenses) - Revoked User Package
    License assignment

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('addeduserpackagelicense','changedDatacloudImportLimit','changedprofileforuser','changedprofileforusercusttostd','changedprofileforuserstdtocust','changedprofileforuserstdtostd','disabledForIntegrations','enabledForIntegrations','granteduserpackagelicense','PermSetAssign','PermSetAssign_HasExpiration','PermSetAssignmentExpirationChange','PermSetGroupAssign','PermSetGroupUnassign','PermSetLicenseAssign','PermSetLicenseUnassign','PermSetUnassign','PermSetUnassign_HasExpiration','removeduserpackagelicense','revokeduserpackagelicense')
ORDER BY CreatedDate DESC LIMIT 1000
```

## Permission Management

### Custom Permissions

-   CustomPermissionCreate (Custom Permissions) - Created custom permission
    DeathStarAccess
-   CustomPermissionDelete (Custom Permissions) - Deleted custom permission
    DeathStarAccess
-   CustomPermissionDescriptionChange (Custom Permissions) - Changed custom
    permission DeathStarAccess: description was changed
-   CustomPermissionDeveloperNameChange (Custom Permissions) - Changed custom
    permission DeathStarAccess: developer name was changed from SenateAccess to
    DeathStarAccess
-   CustomPermissionLabelChange (Custom Permissions) - Changed custom permission
    DeathStarAccess: master label was changed from Senate Access to Death Star
    Access

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('CustomPermissionCreate','CustomPermissionDelete','CustomPermissionDescriptionChange','CustomPermissionDeveloperNameChange','CustomPermissionLabelChange')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Permission Set Groups

-   MutingPermissionSetCreate (Muting Permission Set) - Created muting
    permission set Muting_Blaster_Muted
-   MutingPermissionSetDelete (Muting Permission Set) - Deleted muting
    permission set null
-   MutingPermissionSetEnableUserPerm (Muting Permission Set) - Changed muting
    permission set Muting Blaster Muted: PublishPackaging permission was changed
    from un-muted to muted
-   MutingPermissionSetEntityPermChanged (Muting Permission Set) - Changed
    muting permission set Muting Blaster Muted: Death Star Visit object
    permissions were changed from No Access to View All Records, Modify All
    Records
-   PermissionSetGroupCalculationComplete (Permission Set Group) - Permission
    set group calculation completed : Jedi
-   PermissionSetGroupCalculationError
-   PermissionSetGroupCalculationStarted (Permission Set Group) - Permission set
    group calculation started : Jedi
-   PermissionSetGroupComponentAdd (Permission Set Group) - Changed permission
    set group Sith_Lord: group member Death Star was added
-   PermissionSetGroupComponentRemoved (Permission Set Group) - Changed
    permission set group Galactic Empire: group member Death Star was removed
-   PermissionSetGroupCreate (Permission Set Group) - Created permission set
    group GalacticEmpire
-   PermissionSetGroupDelete (Permission Set Group) - Deleted permission set
    group GalacticEmpire
-   PermissionSetGroupDescriptionChange (Permission Set Group) - Changed
    permission set group Sith_Lord: description was changed
-   PermissionSetGroupDeveloperNameChange (Permission Set Group) - Changed
    permission set group Sith_Lord_PSG: developer name was changed from
    Sith_Lord to Sith_Lord_PSG
-   PermissionSetGroupHasActivationRequiredChange (Permission Set Group) -
    Changed permission set group Team_Imperial_PSG: Session Activation Required
    has changed from enabled to disabled
-   PermissionSetGroupLabelChange (Permission Set Group) - Changed permission
    set group Sith_Lord_PSG: master label was changed from Sith Lord to Sith
    Lord PSG
-   PermSetGroupEntityPermChanged (Permission Set Group) - Changed permission
    set group Sith Lord: Death Star object permissions were changed from No
    Access to Read, Create, Edit, Delete, View All Records, Modify All Records
-   PermSetGroupFlsChanged (Permission Set Group) - Changed permission set group
    Sith Lord: field-level security for Death Star: Capacity was changed from No
    Access to Read Only
-   PermSetGroupStandardChange - Permission set group CodeBuilderGroup: was
    automatically updated to reflect changes to the standard permission set
    CodeBuilderUserPsl
-   PermSetGroupUserPermDisabled (Permission Set Group) - Changed permission set
    group Sith_Lord: CanApproveUninstalledApps permission was changed from
    enabled to disabled
-   PermSetGroupUserPermEnabled (Permission Set Group) - Changed permission set
    group Sith Lord: AutomaticActivityCapture permission was changed from
    disabled to enabled

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('MutingPermissionSetCreate','MutingPermissionSetDelete','MutingPermissionSetEnableUserPerm','MutingPermissionSetEntityPermChanged','PermissionSetGroupCalculationComplete','PermissionSetGroupCalculationError','PermissionSetGroupCalculationStarted','PermissionSetGroupComponentAdd','PermissionSetGroupComponentRemoved','PermissionSetGroupCreate','PermissionSetGroupDelete','PermissionSetGroupDescriptionChange','PermissionSetGroupDeveloperNameChange','PermissionSetGroupHasActivationRequiredChange','PermissionSetGroupLabelChange','PermSetGroupEntityPermChanged','PermSetGroupFlsChanged','PermSetGroupStandardChange','PermSetGroupUserPermDisabled','PermSetGroupUserPermEnabled')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Permission Sets

-   PermSetC2CLicenselessMigration - Permission set Customer 360 Data Platform
    Integration was converted to integration permission set sfdc_a360
-   PermSetCloneNoLicense (Manage Users) - Created permission set Death Star 2:
    using permission set Death Star with no license
-   PermSetCreate (Manage Users) - Created permission set Sith Lord: with User
    License Salesforce
-   PermSetCreateNoLicense (Manage Users) - Created permission set Sith Lord:
    with no license
-   PermSetDataspaceScopeAdded (Manage Users) - Changed permission set Data
    Cloud User: Data Space default was added
-   PermSetDataspaceScopeRemoved (Manage Users) - Changed permission set
    AgentforceServiceAgentUserPsg: Data Space default was removed
-   PermSetDelete (Manage Users) - Deleted permission set Sith Lord
-   PermSetDescriptionChange (Manage Users) - Changed permission set Sith Lord:
    description was changed
-   PermSetDeveloperNameChange (Manage Users) - Changed permission set Sith
    Lord: API name was changed from Jedi to Sith_Lord
-   PermSetDisableUserPerm (Manage Users) - Changed permission set Death Star:
    Convert Leads permission was changed from enabled to disabled
-   PermSetEnableUserPerm (Manage Users) - Changed permission set Sith Lord:
    Edit Tasks permission was changed from disabled to enabled
-   PermSetEntityPermChanged (Manage Users) - Changed permission set Sith Lord:
    Death Star object permissions were changed from No Access to Read, Create,
    Edit, Delete, View All, Modify All
-   PermSetFlsChanged (Manage Users) - Changed permission set Sith Lord:
    field-level security for Opportunity: Amount was changed from No Access to
    Edit
-   PermSetHasActivationRequiredChange (Manage Users) - Changed Permission Set
    Sith Lord: Session Activation Required has changed from enabled to disabled
-   PermSetLabelChange (Manage Users) - Changed permission set Stormtrooper:
    Master Label was changed from Clone trooper to Stormtrooper
-   permsetLicenseUserPermRevoked - Removed the AutomaticActivityCapture user
    permission as allowed by Permission Set License 0PLWHJ536a2fyLr
-   PermSetRecordTypeAdded (Manage Users) - Changed permission set Stormtrooper:
    Blaster Rifle record type was added to Weapon object
-   PermSetRecordTypeRemoved (Manage Users) - Changed permission set
    Stormtrooper: Lightsaber record type was removed from Weapon object
-   PermSetTabSettingsChangedNew (Manage Users) - Changed permission set Sith
    Lord: Battleships tab was changed from None to Visible
-   SetupEntityAccessAudit_PermissionSet_ApexClass_Disabled (Manage Users) -
    Changed permission set Sith Lord: DeathStarController Apex class access was
    disabled
-   SetupEntityAccessAudit_PermissionSet_ApexClass_Enabled (Manage Users) -
    Changed permission set Sith Lord: DeathStarController Apex class access was
    enabled
-   SetupEntityAccessAudit_PermissionSet_ApexPage_Disabled
-   SetupEntityAccessAudit_PermissionSet_ApexPage_Enabled
-   SetupEntityAccessAudit_PermissionSet_BotDefinition_Enabled (Manage Users) -
    Changed permission set Sith Lord: Protocol Droid Agent access was enabled
-   SetupEntityAccessAudit_PermissionSet_ConnectedApplication_Disabled (Manage
    Users) - Changed permission set DeathStar Service User Permissions:
    DeathStar connected app is disabled
-   SetupEntityAccessAudit_PermissionSet_ConnectedApplication_Enabled (Manage
    Users) - Changed permission set Sith Lord: DeathStar connected app is
    enabled
-   SetupEntityAccessAudit_PermissionSet_CustomEntityDefinition_Disabled
-   SetupEntityAccessAudit_PermissionSet_CustomEntityDefinition_Enabled (Manage
    Users) - Changed permission set Sith Lord: Lightsaber Category Custom
    Metadata Type was enabled
-   SetupEntityAccessAudit_PermissionSet_CustomPermission_Disabled (Manage
    Users) - Changed permission set Sith Lord: Death Star Access Custom
    Permission was disabled
-   SetupEntityAccessAudit_PermissionSet_CustomPermission_Enabled (Manage
    Users) - Changed permission set Sith Lord: Death_Star_Access Custom
    Permission was enabled
-   SetupEntityAccessAudit_PermissionSet_ExternalCredentialParameter_Disabled
    (Manage Users) - Changed permission set Sith Lord: Death_Star_Comms -
    Death_Star_Comms_Principal External Credential principal access was disabled
-   SetupEntityAccessAudit_PermissionSet_ExternalCredentialParameter_Enabled
    (Manage Users) - Changed permission set Sith Lord: Death_Star_Comms -
    Death_Star_Comms_Principal External Credential principal access was enabled
-   SetupEntityAccessAudit_PermissionSet_FlowDefinition_Disabled (Manage
    Users) - Changed permission set Sith Lord: Send Death Star Welcome Package
    Flow was disabled
-   SetupEntityAccessAudit_PermissionSet_FlowDefinition_Enabled (Manage Users) -
    Changed permission set Sith Lord: Send Death Star Welcome Package Flow
    access was enabled
-   SetupEntityAccessAudit_PermissionSet_TabSet_Disabled
-   SetupEntityAccessAudit_PermissionSet_TabSet_Enabled (Manage Users) - Changed
    permission set DeathStarControls: Death Star Panel app is enabled

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('PermSetC2CLicenselessMigration','PermSetCloneNoLicense','PermSetCreate','PermSetCreateNoLicense','PermSetDataspaceScopeAdded','PermSetDataspaceScopeRemoved','PermSetDelete','PermSetDescriptionChange','PermSetDeveloperNameChange','PermSetDisableUserPerm','PermSetEnableUserPerm','PermSetEntityPermChanged','PermSetFlsChanged','PermSetHasActivationRequiredChange','PermSetLabelChange','permsetLicenseUserPermRevoked','PermSetRecordTypeAdded','PermSetRecordTypeRemoved','PermSetTabSettingsChangedNew','SetupEntityAccessAudit_PermissionSet_ApexClass_Disabled','SetupEntityAccessAudit_PermissionSet_ApexClass_Enabled','SetupEntityAccessAudit_PermissionSet_ApexPage_Disabled','SetupEntityAccessAudit_PermissionSet_ApexPage_Enabled','SetupEntityAccessAudit_PermissionSet_BotDefinition_Enabled','SetupEntityAccessAudit_PermissionSet_ConnectedApplication_Disabled','SetupEntityAccessAudit_PermissionSet_ConnectedApplication_Enabled','SetupEntityAccessAudit_PermissionSet_CustomEntityDefinition_Disabled','SetupEntityAccessAudit_PermissionSet_CustomEntityDefinition_Enabled','SetupEntityAccessAudit_PermissionSet_CustomPermission_Disabled','SetupEntityAccessAudit_PermissionSet_CustomPermission_Enabled','SetupEntityAccessAudit_PermissionSet_ExternalCredentialParameter_Disabled','SetupEntityAccessAudit_PermissionSet_ExternalCredentialParameter_Enabled','SetupEntityAccessAudit_PermissionSet_FlowDefinition_Disabled','SetupEntityAccessAudit_PermissionSet_FlowDefinition_Enabled','SetupEntityAccessAudit_PermissionSet_TabSet_Disabled','SetupEntityAccessAudit_PermissionSet_TabSet_Enabled')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Profiles

-   deletedLoginIpRange_withProfile - Deleted Login Ip Range to Minimum Access -
    API Only Integrations from 198.51.100.1 to 198.51.100.31
-   deletedprofile (Manage Users) - Deleted profile Clone Trooper
-   deleteLoginFlow (Login Flows) - Deleted UI login flow for Stormtrooper
-   insertLightningLoginFlow (Login Flows) - Enabled UI Lightning Login flow for
    Stormtrooper profile with flow Stormtrooper login flow
-   loginIpRange (Manage Users) - Added Login Ip Range to Sith Lord from
    198.51.100.45 to 198.51.100.123
-   minimumPasswordLifetimeDisableForProfile (Password Policies) - Changed
    profile Sith Lord: Disabled requiring minimum password lifetime
-   minimumPasswordLifetimeEnableForProfile (Password Policies) - Changed
    profile Sith Lord: Enabled requiring minimum password lifetime
-   passwordexpiryForProfile (Password Policies) - Changed profile Sith Lord:
    Changed password expiry policy from 90 days to Never expires
-   passwordhistoryForProfile (Password Policies) - Changed profile Sith Lord:
    Changed password history policy from 10 passwords remembered to 1 password
    remembered
-   passwordmaxinvalidForProfile (Password Policies) - Changed profile Sith
    Lord: Changed password maximum invalid attempts policy from 5 to 10
-   PermissionSelfHealing - Changed Profile Sith: Enabled Lead<update>
    permission because Convert Leads has already been enabled.
-   profileClonedCustom (Manage Users) - Created profile Minimum Access -
    Galactic Empire: Cloned from profile Minimum Access - Republic
-   profileClonedStandard (Manage Users) - Created profile Minimum Access -
    Salesforce Clone: Cloned from profile Minimum Access - Salesforce
-   profileCustAppCustom (Manage Users) - Changed profile Sith: Death Star
    application is now Not Visible
-   profileCustAppStandard (Manage Users) - Changed profile Sith: Digital
    Experiences application is now Visible
-   profileDefaultCustAppCustom (Manage Users) - Changed profile Sith:
    DeathStar2 is now the default application
-   profileDefaultRecordTypeChangedCustom (Manage Users) - Changed profile
    Stormtrooper: default record type for Contact changed from Manager Contact
    to --Master--
-   profileDefaultRecordTypeChangedStandard (Manage Users) - Changed profile
    Stormtrooper: default record type for Weapon changed from --Master-- to
    Blaster Rifle
-   profileDescriptionChanged (Manage Users) - Changed profile Sith: Description
    was changed
-   profileEntityPermRemoved - Removed the Create on Account object permission
    from Profile 00efXZCrn1vK0cb
-   profileFlsChangedCustom (Manage Users) - Changed profile Sith: field-level
    security for Death Star: Capacity was changed from No Access to Read Only
-   profileFlsChangedStandard (Manage Users) - Changed profile Sith: field-level
    security for Opportunity: Type was changed from Read Only to Read/Write
-   profileModifyAllDataEnabledCustom (Manage Users) - Changed profile Sith
    Lord: Read, Create, Edit, Delete, View All, and Modify All has been enabled
    for all objects
-   profileOlpChangedCustom (Manage Users) - Changed profile Sith: Account
    object permissions were changed from Read, Edit to Read, Create, Edit
-   profilePageLayoutChangedCustom (Manage Users) - Changed profile
    Stormtrooper: Weapon page layout for Blaster Rifle record type was changed
    from Weapon Layout to Blaster Rifle
-   profilePageLayoutChangedStandard (Manage Users) - Changed profile
    Stormtrooper: Weapon page layout for Blaster Rifle record type was changed
    from Weapon Layout to Blaster Rifle
-   profilePermChangedCustom (Manage Users) - Changed profile Sith: general user
    permission Convert Leads was changed from disabled to enabled
-   profileRecordTypeAddedCustom (Manage Users) - Changed profile Sith: Blaster
    Rifle record type was added to Weapon object
-   profileRecordTypeAddedStandard (Manage Users) - Changed profile
    Stormtrooper: Blaster Rifle record type was added to Weapon object
-   profileRecordTypeRemovedCustom (Manage Users) - Changed profile
    Stormtrooper: Blaster Rifle record type was removed from Weapon object
-   profileRecordTypeRemovedStandard (Manage Users) - Changed profile Sith Lord:
    --Master-- record type was removed from Jedi object
-   profileTabsetChangedCustom (Manage Users) - Changed profile Sith: Death Star
    tab was changed from Tab Hidden to Default On
-   profileTabsetChangedStandard (Manage Users) - Changed profile Sith Lord:
    Battleships tab was changed from Tab Hidden to Default On
-   SetupEntityAccessAudit_Profile_ApexClass_DisabledCustom (Manage Users) -
    Changed profile Sith: StarshipController Apex class access was disabled
-   SetupEntityAccessAudit_Profile_ApexClass_DisabledStandard (Manage Users) -
    Changed profile Sith: StarshipController Apex class access was disabled
-   SetupEntityAccessAudit_Profile_ApexClass_EnabledCustom (Manage Users) -
    Changed profile Sith: StarshipController Apex class access was enabled
-   SetupEntityAccessAudit_Profile_ApexClass_EnabledStandard (Manage Users) -
    Changed profile Sith Lord: DeathStarController Apex class access was enabled
-   SetupEntityAccessAudit_Profile_ApexPage_DisabledCustom (Manage Users) -
    Changed profile Sith: DeathStarDashboard Visualforce page access was
    disabled
-   SetupEntityAccessAudit_Profile_ApexPage_EnabledCustom (Manage Users) -
    Changed profile Sith: DeathStarDashboard Visualforce page access was enabled
-   SetupEntityAccessAudit_Profile_ApexPage_EnabledStandard (Manage Users) -
    Changed profile Sith Lord: DeathStarDashboard Visualforce page access was
    enabled
-   SetupEntityAccessAudit_Profile_ConnectedApplication_DisabledCustom (Manage
    Users) - Changed profile Sith Lord: DeathStar connected app is disabled
-   SetupEntityAccessAudit_Profile_ConnectedApplication_DisabledStandard (Manage
    Users) - Changed profile Sith: DeathStar connected app is disabled
-   SetupEntityAccessAudit_Profile_ConnectedApplication_EnabledCustom (Manage
    Users) - Changed profile Sith: Death Star connected app is enabled
-   SetupEntityAccessAudit_Profile_ConnectedApplication_EnabledStandard (Manage
    Users) - Changed profile Sith Lord: Death Star connected app is enabled
-   SetupEntityAccessAudit_Profile_CustomEntityDefinition_DisabledCustom (Manage
    Users) - Changed profile Stormtrooper: Control Room Access Custom Metadata
    Type was disabled
-   SetupEntityAccessAudit_Profile_CustomEntityDefinition_DisabledStandard
    (Manage Users) - Changed profile Minimum Access - API Only Integrations:
    Control Panel Custom Metadata Type was disabled
-   SetupEntityAccessAudit_Profile_CustomEntityDefinition_EnabledCustom
-   SetupEntityAccessAudit_Profile_CustomEntityDefinition_EnabledStandard
    (Manage Users) - Changed profile Sith: Manage Battleships Custom Metadata
    Type was enabled
-   SetupEntityAccessAudit_Profile_CustomPermission_DisabledCustom (Manage
    Users) - Changed profile Sith: DeathStarAccess Custom Permission was
    disabled
-   SetupEntityAccessAudit_Profile_CustomPermission_DisabledStandard (Manage
    Users) - Changed profile Sith: DeathStarAccess Custom Permission was
    disabled
-   SetupEntityAccessAudit_Profile_CustomPermission_EnabledCustom (Manage
    Users) - Changed profile Sith: DeathStarAccess Custom Permission was enabled
-   SetupEntityAccessAudit_Profile_CustomPermission_EnabledStandard (Manage
    Users) - Changed profile Sith: DeathStarAccess Custom Permission was enabled
-   updateLoginFlowProfile (Login Flows) - Reassigned UI login flow for Clone
    Trooper to Stormtrooper
-   userLicenseEntityPermRevoked - Removed the Create on Account object
    permission as allowed by User License 100kzA0BRmG2Krr
-   userLicenseUserPermRevoked - Removed the DeathStarUser user permission as
    allowed by User License 100jT8KA7VvyM39

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('deletedLoginIpRange_withProfile','deletedprofile','deleteLoginFlow','insertLightningLoginFlow','loginIpRange','minimumPasswordLifetimeDisableForProfile','minimumPasswordLifetimeEnableForProfile','passwordexpiryForProfile','passwordhistoryForProfile','passwordmaxinvalidForProfile','PermissionSelfHealing','profileClonedCustom','profileClonedStandard','profileCustAppCustom','profileCustAppStandard','profileDefaultCustAppCustom','profileDefaultRecordTypeChangedCustom','profileDefaultRecordTypeChangedStandard','profileDescriptionChanged','profileEntityPermRemoved','profileFlsChangedCustom','profileFlsChangedStandard','profileModifyAllDataEnabledCustom','profileOlpChangedCustom','profilePageLayoutChangedCustom','profilePageLayoutChangedStandard','profilePermChangedCustom','profileRecordTypeAddedCustom','profileRecordTypeAddedStandard','profileRecordTypeRemovedCustom','profileRecordTypeRemovedStandard','profileTabsetChangedCustom','profileTabsetChangedStandard','SetupEntityAccessAudit_Profile_ApexClass_DisabledCustom','SetupEntityAccessAudit_Profile_ApexClass_DisabledStandard','SetupEntityAccessAudit_Profile_ApexClass_EnabledCustom','SetupEntityAccessAudit_Profile_ApexClass_EnabledStandard','SetupEntityAccessAudit_Profile_ApexPage_DisabledCustom','SetupEntityAccessAudit_Profile_ApexPage_EnabledCustom','SetupEntityAccessAudit_Profile_ApexPage_EnabledStandard','SetupEntityAccessAudit_Profile_ConnectedApplication_DisabledCustom','SetupEntityAccessAudit_Profile_ConnectedApplication_DisabledStandard','SetupEntityAccessAudit_Profile_ConnectedApplication_EnabledCustom','SetupEntityAccessAudit_Profile_ConnectedApplication_EnabledStandard','SetupEntityAccessAudit_Profile_CustomEntityDefinition_DisabledCustom','SetupEntityAccessAudit_Profile_CustomEntityDefinition_DisabledStandard','SetupEntityAccessAudit_Profile_CustomEntityDefinition_EnabledCustom','SetupEntityAccessAudit_Profile_CustomEntityDefinition_EnabledStandard','SetupEntityAccessAudit_Profile_CustomPermission_DisabledCustom','SetupEntityAccessAudit_Profile_CustomPermission_DisabledStandard','SetupEntityAccessAudit_Profile_CustomPermission_EnabledCustom','SetupEntityAccessAudit_Profile_CustomPermission_EnabledStandard','updateLoginFlowProfile','userLicenseEntityPermRevoked','userLicenseUserPermRevoked')
ORDER BY CreatedDate DESC LIMIT 1000
```

## Automation

### Apex

-   changedApexClass (Apex Class) - Changed DeathStarController Apex Class code
-   changedApexComponent (Component) - Changed Component deathStarControlPanel
-   changedApexPage (Page) - Changed Page DeathStarDashboard
-   changedApexTrigger (Apex Trigger) - Changed Battleship Trigger code:
    BattleshipTrigger
-   createdApexClass (Apex Class) - Created DeathStarController Apex Class code
-   createdApexComponent (Component) - Created Component deathStarControlPanel
-   createdApexPage (Page) - Created Page DeathStarDashboard
-   createdApexTrigger (Apex Trigger) - Created Battleship Trigger code:
    BattleshipTrigger
-   deletedApexClass (Apex Class) - Deleted DeathStarController Apex Class code
-   deletedApexComponent (Component) - Deleted Component deathStarControlPanel
-   deletedApexPage (Page) - Deleted Page DeathStarDashboard
-   deletedApexTrigger (Apex Trigger) - Deleted Battleship Trigger code:
    BattleshipTrigger
-   value_DEFAULT_QUEUEABLE_DELAY - Changed default queueable delay from "" to
    30

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('changedApexClass','changedApexComponent','changedApexPage','changedApexTrigger','createdApexClass','createdApexComponent','createdApexPage','createdApexTrigger','deletedApexClass','deletedApexComponent','deletedApexPage','deletedApexTrigger','value_DEFAULT_QUEUEABLE_DELAY')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Approval Process

-   activatedprocessdefinition (Approval Process) - Activated Approval Process:
    Visit Approval v2 for Object: Death Star Visit
-   addedprocessactionitem (Approval Process) - Added Action: Request Approved
    for Approval Process: Visit Approval for Object: Death Star Visit
-   changedprocessdefinition (Approval Process) - Changed Approval Process:
    Visit Approval v2 for Object: 01IjzNtR4K5RH1f
-   changedprocessnode (Approval Process) - Changed Process Step: Trooper
    Approval for Approval Process: Visit Approval v2 for Object: Death Star
    Visit
-   createdprocessdefinition (Approval Process) - Created Approval Process:
    Visit Approval v2 for Object: Death Star Visit
-   createdprocessnode (Approval Process) - Created Process Step: Trooper
    Approval for Approval Process: Visit Approval v2 for Object: Death Star
    Visit
-   deactivatedprocessdefinition (Approval Process) - Deactivated Approval
    Process: OVisit Approval v2 for Object: Death Star Visit
-   deletedprocessdefinition (Approval Process) - Deleted Approval Process:
    Visit Approval v2 for Object: Death Star Visit
-   deletedprocessnode (Approval Process) - Deleted Process Step: Trooper
    Approval for Approval Process: Visit Approval v2 for Object: Death Star
    Visit
-   removedprocessactionitem (Approval Process) - Removed Action: Approval for
    Approval Process: Visit Approval v2 for Object: Death Star Visit

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('activatedprocessdefinition','addedprocessactionitem','changedprocessdefinition','changedprocessnode','createdprocessdefinition','createdprocessnode','deactivatedprocessdefinition','deletedprocessdefinition','deletedprocessnode','removedprocessactionitem')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Flows

-   activatedinteractiondefinition (Flows) - Activated flow version #11 "Send
    Death Star Welcome Package" for flow with Unique Name
    "Send_Death_Star_Welcome_Package"
-   activatedinteractiondefinitionWithSystemMode (Flows) - Activated "System
    Mode without Sharing" for flow with Name "Send Death Star Welcome Package"
    and Unique Name "Send_Death_Star_Welcome_Package"
-   activatedinteractiondefversion (Flows) - Activated flow with Name "Send
    Death Star Welcome Package" and Unique Name
    "Send_Death_Star_Welcome_Package"
-   activatedinteractiondefversionWithSystemMode (Flows) - Activated "System
    Mode without Sharing" for version #2 of flow with Unique Name
    "Send_Death_Star_Welcome_Package"
-   createdinteractiondefinition (Flows) - Created flow with Name "Send Death
    Star Welcome Package" and Unique Name "Send_Death_Star_Welcome_Package"
-   createdinteractiondefversion (Flows) - Created flow version #3 "Send Death
    Star Welcome Package" for flow with Unique Name
    "Send_Death_Star_Welcome_Package"
-   deactivatedinteractiondefinition (Flows) - Deactivated flow with Name "Send
    Death Star Welcome Package" and Unique Name
    "Send_Death_Star_Welcome_Package"
-   deactivatedinteractiondefversion (Flows) - Deactivated flow version #3 "Send
    Death Star Welcome Package" for flow with Unique Name
    "Send_Death_Star_Welcome_Package"
-   deactivatedinteractiondefversionWithSystemMode (Flows) - Deactivated "Send
    Death Star Welcome Package" for version #7 of flow with Unique Name
    "Send_Death_Star_Welcome_Package"
-   debugFlowAsAnotherUser (Flows) - Started debug run of flow
    "DeathStarControl" version 10 as user "darth@vader.com"
-   deletedinteractiondefinition (Flows) - Deleted flow with Name "Send Death
    Star Welcome Package" and Unique Name "Send_Death_Star_Welcome_Package"
-   deletedinteractiondefversion (Flows) - Deleted flow version #-1 "Send Death
    Star Welcome Package" for flow with Unique Name
    "Send_Death_Star_Welcome_Package"
-   renamedinteractiondefinition (Flows) - Renamed flow from "Send Death Star 2
    Welcome Package" to "Sned Death Star Welcome Package" for flow with Unique
    Name "Send_Death_Star_2_Welcome_Package"

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('activatedinteractiondefinition','activatedinteractiondefinitionWithSystemMode','activatedinteractiondefversion','activatedinteractiondefversionWithSystemMode','createdinteractiondefinition','createdinteractiondefversion','deactivatedinteractiondefinition','deactivatedinteractiondefversion','deactivatedinteractiondefversionWithSystemMode','debugFlowAsAnotherUser','deletedinteractiondefinition','deletedinteractiondefversion','renamedinteractiondefinition')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Integrations

-   ExternalServicesCreate (Integrations) - Created External Service
    Registration ImperialAutoApprovals
-   ExternalServicesDelete (Integrations) - Deleted External Service
    Registration DeathStarAuthToken2
-   ExternalServicesSchemaChange (Integrations) - Changed External Service
    Registration ImperialAutoApprovals: schema was changed

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('ExternalServicesCreate','ExternalServicesDelete','ExternalServicesSchemaChange')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Validation Rules

-   changedValidationActive (Validation Rules) - Changed active flag for Death
    Star Visit validation "Death_Star_Access" from 0 to 1
-   changedValidationFormula (Validation Rules) - Changed formula for
    DeathStarVisit validation "Death_Star_Access" from
    "NOT(ISPICKVAL(Visitor**r.Affiliation**c, "Galactic_Empire"))" to
    "NOT($Permission.DeathStarAccess)"
-   changedValidationLocation (Validation Rules) - Changed error location for
    Death Star Visits validation "Death_Star_Access" from "Visitor" to "Top of
    Page"
-   changedValidationMessage (Validation Rules) - Changed error message for
    Death Star Visit validation "Death_Star_Access" from "No Access" to "Access
    Denied"
-   changedValidationName (Validation Rules) - Changed name for Death Star Visit
    validation from "DeathStarEntry" to "DeathStarVisit"
-   newValidation (Validation Rules) - New DeathStarVisit validation rule
    "Death_Star_Access"
-   removedValidation (Validation Rules) - Removed DeathStarVisit validation
    "Death_Star_Access"

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('changedValidationActive','changedValidationFormula','changedValidationLocation','changedValidationMessage','changedValidationName','newValidation','removedValidation')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Workflow Rule

-   activatedworkflowrule (Workflow Rule) - Activated workflow rule Opportunity
-   changedworkflowrule (Workflow Rule) - Changed workflow rule Opportunity
-   createdemailalert (Workflow Rule) - Created Email Alert Unauthorized Access
    for Object: Death Star
-   createdfieldupdate (Workflow Rule) - Created Field Update Affiliation for
    Object: Character
-   createdflowtrigger (Workflow Rule) - Created Flow Trigger
    Opportunity_Flow301xeTLWvPtPzpD for Object: Opportunity
-   createdworkflowrule (Workflow Rule) - Created workflow rule
    Opportunity_Process301B0LuKv0JWLdq for Object: Opportunity
-   deactivatedworkflowrule (Workflow Rule) - Deactivated workflow rule
    Opportunity_Process301B0LuKv0JWLdq for Object: Opportunity
-   deletedemailalert (Workflow Rule) - Deleted Email Alert Trade Federation
    Update Email for Object: Case
-   deletedfieldupdate (Workflow Rule) - Deleted Field Update Hyperspace-Update
    Sync Holonet for Object: User
-   deletedflowtrigger (Workflow Rule) - Deleted Flow Trigger
    Opportunity_Flow301xeTLWvPtPzpD for Object: Opportunity
-   deletedoutboundmessage (Workflow Rule) - Deleted Outbound Message
    Unauthorized_Access for Object: Death Star
-   deletedworkflowrule (Workflow Rule) - Deleted workflow rule
    Opportunity_Process301B0LuKv0JWLdq for Object: Opportunity

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('activatedworkflowrule','changedworkflowrule','createdemailalert','createdfieldupdate','createdflowtrigger','createdworkflowrule','deactivatedworkflowrule','deletedemailalert','deletedfieldupdate','deletedflowtrigger','deletedoutboundmessage','deletedworkflowrule')
ORDER BY CreatedDate DESC LIMIT 1000
```

## Organization Management

### Adoption Assistance

-   suggestedForYouOffOn (Adoption Assistance) - Changed Suggested for You from
    off to on

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('suggestedForYouOffOn')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Auth. Providers

-   addAuthProviderExecutionUser (Auth. Providers) - Added Auth. Provider
    Execution User Emperor
-   addAuthProviderPortal (Auth. Providers) - Added Auth. Provider Portal
    Partner Portal
-   addAuthProviderRegistrationHandlerCreate - Autocreated Auth. Provider
    Registration Handler
-   changeAuthProviderConsumerKey (Auth. Providers) - Changed Auth. Provider
    Consumer Key
-   changeAuthProviderConsumerSecret (Auth. Providers) - Changed Auth. Provider
    Consumer Secret
-   deleteAuthProvider (Auth. Providers) - Deleted Auth. Provider Holonet Ads
    Data Cloud
-   insertAuthProvider (Auth. Providers) - Created Auth. Provider Holonet Ads
    Data Cloud
-   removeAuthProviderPortal (Auth. Providers) - Removed Auth. Provider Portal

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('addAuthProviderExecutionUser','addAuthProviderPortal','addAuthProviderRegistrationHandlerCreate','changeAuthProviderConsumerKey','changeAuthProviderConsumerSecret','deleteAuthProvider','insertAuthProvider','removeAuthProviderPortal')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Black Tab Framework

-   BlackTabFrameworkActionChange - A Salesforce employee changed
    'ScaleCenterPilot' from 'false' to 'true' when using ManageOrgPermForBT
-   BlackTabFrameworkActionRun - A Salesforce employee ran
    EventLogFileOptInReleaseTask in Update mode

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('BlackTabFrameworkActionChange','BlackTabFrameworkActionRun')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Certificate and Key Management

-   changeCertificateDeveloperName (Certificate and Key Management) - Changed
    Certificate Unique Name from Death_Star_Comms_Cert to Death_Star_Comms_Cert3
-   changeCertificateFriendlyName (Certificate and Key Management) - Changed
    Certificate Name from Death Star Comms Cert to Death Star Comms Cert3
-   deleteCertificate (Certificate and Key Management) - Deleted Certificate
    Imperial Shuttle
-   inboundCertificate_create (Certificate and Key Management) - Created Mutual
    Authentication Certificate Holonet Relay
-   inboundCertificate_delete (Certificate and Key Management) - Deleted Mutual
    Authentication Certificate Holonet Relay2
-   insertCertificate (Certificate and Key Management) - Created Certificate
    DeathStarCert
-   uploadCertificateChain (Certificate and Key Management) - Uploaded
    Certificate Chain for DeathStar IDP

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('changeCertificateDeveloperName','changeCertificateFriendlyName','deleteCertificate','inboundCertificate_create','inboundCertificate_delete','insertCertificate','uploadCertificateChain')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Chatter Settings

-   ApprovalsInChatterEnabledPrefOn (Chatter Settings) - Organization setup
    action: ApprovalsInChatterEnabledPrefOn has changed.
-   value_CHATTER_EMAIL_SENDER_ADDRESS (Chatter Settings) - Changed verified
    sender from address on Chatter Email Settings page from "" to
    no-reply@galactic-empire.com
-   value_CHATTER_EMAIL_SENDER_NAME (Chatter Settings) - Changed sender from
    name on Chatter Email Settings page from "" to Salesforce Chatter
-   value_CHATTER_NEW_SENDER_ADDRESS (Chatter Settings) - Changed unverified
    sender from address on Chatter Email Settings page from "" to
    no-reply@galactic-empire.com

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('ApprovalsInChatterEnabledPrefOn','value_CHATTER_EMAIL_SENDER_ADDRESS','value_CHATTER_EMAIL_SENDER_NAME','value_CHATTER_NEW_SENDER_ADDRESS')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Connected Apps

-   addOauthClientCredentialUser (OAuth Client Credentials User) - Assigned
    OAuth client credentials user darth@vader.com (UserID: [005PpASpnVgY1Z7]) to
    app Death Star Connector (AppID: [0H4wQ8P1z0nDmVf])
-   adminApprovedAppsOnlyOffOn (Connected Apps) - Enabled For admin-approved
    users, limit API access to only allowlisted connected apps
-   adminApprovedAppsOnlyOnOff (Connected Apps) - Disabled For admin-approved
    users, limit API access to only allowlisted connected apps
-   blockConnectedApplication (Connected Apps) - Blocked Connected App Death
    Star
-   blockOAuthUsrAgtFlowOffOn (OAuth and OpenID Connect Settings) - Changed
    Allow OAuth User-Agent Flow from enabled to disabled
-   changeApplicationCallbackUrl (Application) - Changed Connected App Callback
    URL from https://death-star.cloud to
    https://death-star.cloud/oauth2/callback
-   changeApplicationCertificate (Remote Access) - Changed Connected App
    Certificate from EMAILADDRESS=anakin@skywalker.com, O=DeathStar, L=Tatooine,
    ST=CA, C=GE to EMAILADDRESS=darth@vader.com, O=DeathStar, L=Tatooine, ST=CA,
    C=GE
-   changeApplicationClientCredentialEnabled (Application) - Changed Enable
    Client Credentials Flow from false to true
-   changeApplicationCodeCredentialEnabled (Application) - Changed connected app
    Enable Authorization Code and Credentials Flow setting from false to true
-   changeApplicationCodeCredentialPostOnly (Application) - Changed connected
    app Require user credentials in the POST body for Authorization Code and
    Credentials Flow setting from false to true
-   changeApplicationContactEmail (Application) - Changed Connected App Contact
    Email from anakin@skywalker.com to darth@vader.com
-   changeApplicationContactPhone (Application) - Changed Connected App Contact
    Phone from none to 5550100123
-   changeApplicationDescription (Application) - Changed Connected App
    Description
-   changeApplicationMobileSessionTimeout (Application) - Changed Connected App
    Mobile Session Timeout from null to null
-   changeApplicationNamedUserJwtEnabled (Application) - Changed connected app
    Issue JSON Web Token(JWT)-based access tokens for named users setting from
    false to true
-   changeApplicationOptionalConsumerSecret (Application) - Changed connected
    app Require Secret for Web Server Flow OAuth setting from false to true
-   changeApplicationPinLength (Application) - Changed Connected App PIN Length
    from null to null
-   changeApplicationPkceRequired (Application) - Changed the Death Star
    connected app setting Require Proof Key for Code Exchange (PKCE) Extension
    for Supported Authorization Flows from false to true
-   changeApplicationRefreshTokenRotationEnabled (Application) - Changed the
    Death_Star connected app setting Enable Refresh Token Rotation from false to
    true
-   changeApplicationSecretRequiredForRefreshToken (Application) - Changed the
    connected app's Require Secret for Refresh Token Flow setting from true to
    false
-   changeApplicationSecretRequiredForTokenExchange (Application) - Changed the
    Death_Star connected app setting Require Secret for Token Exchange from
    false to true
-   changeApplicationTokenExchangeEnabled (Application) - Changed the Death_Star
    connected app setting Enable Token Exchange Flow from false to true
-   changeConnectedApplicationMobileTimeout (Application) - Changed connected
    app Chatter Mobile for BlackBerry Mobile Timeout from null to 10 minutes
-   changeIpRelaxationPolicy (Application) - Changed connected app DeathStar IP
    relaxation setting from Enforce IP restrictions to Relax IP restrictions
-   changeOauthDefaultScope (Application) - Changed connected app DeathStar
    scopes from null to full, refresh_token
-   changeUserRuntimeAccessPolicy (Application) - Changed connected app Death
    Star Permitted Users setting from All users may self-authorize to Admin
    approved users are pre-authorized
-   deleteApplication (Application) - Deleted Connected App Death Star
-   deleteApplicationCertificate (Remote Access) - Deleted Connected App
    Certificate EMAILADDRESS=anakin@skywalker.com, CN=GE, OU=GalacticEmpire,
    O=DeathStar, L=Tatooine, ST=CA, C=GE
-   deleteConnectedApplication (Connected Apps) - Uninstalled Connected App
    DeathStar
-   deleteCustomAttribute (Application) - Deleted custom attribute
    DEATH_STAR_SERVICE_NOTE with value of "" for connected app
-   dynamicInitialTokenGeneration (Application) - Generated a new initial access
    token for connected app Death Star
-   ecAppChildEntityCreated (External Client Application) - Associated a new
    External Client App OAuth Policies called Death_Star_Events_oauthPlcy with
    the External Client App Death_Star_Events
-   ecAppChildEntityDeleted (External Client Application) - Disassociated the
    Death_Star_Events_oauth_defaultPolicy External Client App OAuth Policies
    file from the External Client App Death_Star_Events
-   ecAppChildEntityFieldCleared (External Client Application) - Updated the
    External Client App OAuth Policies Droid_Agent_oauthPlcy for Droid_Agent:
    Cleared Refresh Token Validity Period, which was 8760 and is now empty
-   ecAppChildEntityUpdated (External Client Application) - Updated the External
    Client App OAuth Policies DeathStarProspectorCanvas_oauthPlcy for
    DeathStarProspectorCanvas: Changed Named User JWT-Based Access Token Timeout
    from empty to UserSession
-   ecAppDeleteValidationCert (External Client Application) - Deleted the
    certificate C=SW, O=Galactic Empire, CN=DeathStarPartnerCentral for the
    external client app called Death Star Partner Central (dev)
-   ecAppEntityCreated (External Client Application) - Created an External
    Client App Policies: Death_Star_Events_plcy
-   ecAppEntityDeleted (External Client Application) - Deleted External Client
    App Policies: Death_Star_Events_defaultPolicy
-   ecAppEntityUpdated (External Client Application) - Updated the External
    Client App Global Oauth Settings Death_Star_Events: Changed ID Token
    Validity from empty to 0
-   ecAppFieldCleared (External Client Application) - Updated the External
    Client App Policies DeathStarProspectorCanvas_plcy: Cleared Start URL, which
    was https://prospector.death-star.cloud/ and is now empty
-   ecAppGenerateConsumerKey (External Client Application) - Generated the
    consumer key for the External Client App called Death_Star_Events with a
    consumer ID of 888913yEjYsQcnp.
-   ecAppGenerateConsumerSecret (External Client Application) - Generated the
    consumer secret for the External Client App called Death_Star_Events with a
    consumer ID of 888913yEjYsQcnp.
-   ecAppInsertValidationCert (External Client Application) - Inserted a
    certificate CN=DeathStarUAT, OU=Engineering, O=Galactic Empire, L=Coruscant,
    ST=CW, C=SW for the external client app called Death Star Prospector Canvas
-   ecappOauthConsumerSecretGet (External Client Application) - A request was
    made to get the consumer secret for the external client app called External
    Client App Death_Star_Connector. The consumer secret was returned to the
    user
-   ecAppPolicyUpdated (External Client Application) - Updated the External
    Client App Global Oauth Settings Death Star Prospector Canvas: Changed
    NamedUserJwtEnabled from false to true
-   ecAppUpdateValidationCert (External Client Application) - Changed the
    certificate from CN=DeathStarTest to CN=DeathStarUAT, OU=Engineering,
    O=Galactic Empire, L=Coruscant, ST=CW, C=SW for the external client app
    called Death Star Prospector Canvas
-   enabledTokenExchangeFlowManageBit (Application) - Enabled token exchange
    flow manage bit for connected app Death Star
-   enableOauth (Application) - Enabled connected Death Star OAuth 2.0
    authorization settings
-   generateOauthStagedCredential (Oauth Staged Credential) - Generated
    temporary credentials for connected app Death Star
-   insertApplication (Application) - Created Connected App Death Star
-   insertApplicationCertificate (Remote Access) - Created Connected App
    Certificate EMAILADDRESS=anakin@skywalker.com, O=Republic, L=Coruscant,
    ST=CW, C=SW
-   insertConnectedApplication (Connected Apps) - Installed Connected App Death
    Star to Salesforce
-   insertConnectedAppSessionPolicy (Connected App Session Policy) - Created
    connected app session policy for app 0H4PseFvaRDkr4T with Session Timeout
    null
-   unblockConnectedApplication (Connected Apps) - Unblocked Connected App Death
    Star to Salesforce
-   visualforceApiAccessAllowedOffOn (Connected Apps) - Enabled Allow
    Visualforce pages to access APIs
-   visualforceApiAccessAllowedOnOff (Connected Apps) - Disabled Allow
    Visualforce pages to access APIs

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('addOauthClientCredentialUser','adminApprovedAppsOnlyOffOn','adminApprovedAppsOnlyOnOff','blockConnectedApplication','blockOAuthUsrAgtFlowOffOn','changeApplicationCallbackUrl','changeApplicationCertificate','changeApplicationClientCredentialEnabled','changeApplicationCodeCredentialEnabled','changeApplicationCodeCredentialPostOnly','changeApplicationContactEmail','changeApplicationContactPhone','changeApplicationDescription','changeApplicationMobileSessionTimeout','changeApplicationNamedUserJwtEnabled','changeApplicationOptionalConsumerSecret','changeApplicationPinLength','changeApplicationPkceRequired','changeApplicationRefreshTokenRotationEnabled','changeApplicationSecretRequiredForRefreshToken','changeApplicationSecretRequiredForTokenExchange','changeApplicationTokenExchangeEnabled','changeConnectedApplicationMobileTimeout','changeIpRelaxationPolicy','changeOauthDefaultScope','changeUserRuntimeAccessPolicy','deleteApplication','deleteApplicationCertificate','deleteConnectedApplication','deleteCustomAttribute','dynamicInitialTokenGeneration','ecAppChildEntityCreated','ecAppChildEntityDeleted','ecAppChildEntityFieldCleared','ecAppChildEntityUpdated','ecAppDeleteValidationCert','ecAppEntityCreated','ecAppEntityDeleted','ecAppEntityUpdated','ecAppFieldCleared','ecAppGenerateConsumerKey','ecAppGenerateConsumerSecret','ecAppInsertValidationCert','ecappOauthConsumerSecretGet','ecAppPolicyUpdated','ecAppUpdateValidationCert','enabledTokenExchangeFlowManageBit','enableOauth','generateOauthStagedCredential','insertApplication','insertApplicationCertificate','insertConnectedApplication','insertConnectedAppSessionPolicy','unblockConnectedApplication','visualforceApiAccessAllowedOffOn','visualforceApiAccessAllowedOnOff')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Custom Apps

-   changedFormFactors (Custom Apps) - Changed Form Factors from Large to Small,
    Large
-   changedTabSetDevName (Custom Apps) - Changed deveoper name of custom app
    from Death_Star to Death_Star_II
-   changedTabSetName (Custom Apps) - Changed label of custom app from Death
    Star to Death Star II
-   installedpackagingapp (Custom Apps) - Installed AppExchange package: Holonet
    Logger
-   nonSecurityReviewedManagedPackageInstalled - The managed package "Salesforce
    CPQ" version "Winter '24" has not been security reviewed and was installed
    by user "005ZYdUcuv2hq8BRLH@00dzvGkCTR5tW5yryL".
-   package2VersionUpgradeDeprecate (Second Generation Package Version) -
    Deprecated package member component "ExternalString" "usageWarningTooltip"
-   purged_uninstall_export (Custom Apps) - Purged uninstall export for package
    Death Star (Version Name 6.11 (February 28, 2022))
-   uninstalledpackagingapp (Custom Apps) - Uninstalled AppExchange package:
    Salesforce CPQ
-   upgradedpackagingapp (Custom Apps) - Upgraded AppExchange package:
    Salesforce CPQ

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('changedFormFactors','changedTabSetDevName','changedTabSetName','installedpackagingapp','nonSecurityReviewedManagedPackageInstalled','package2VersionUpgradeDeprecate','purged_uninstall_export','uninstalledpackagingapp','upgradedpackagingapp')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Deployment Connections

-   deployConnectionAuthorized (Deployment Connections) - Authorized inbound
    changes from: UAT (Full Sandbox)
-   deployConnectionDeauthorized (Deployment Connections) - Deauthorized inbound
    changes from: UAT (Developer Pro Sandbox)

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('deployConnectionAuthorized','deployConnectionDeauthorized')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Einstein GPT

-   einsteinGPTCopilotEnabledOffOn - Organization setup action:
    einsteinGPTCopilotEnabledOffOn has changed.
-   einsteinGPTCopilotEnabledOnOff - Organization setup action:
    einsteinGPTCopilotEnabledOnOff has changed.
-   einsteinGPTPlatformEnabledOffOn - Organization setup action:
    einsteinGPTPlatformEnabledOffOn has changed.
-   einsteinGPTSalesEmailsPrefOffOn - Organization setup action:
    einsteinGPTSalesEmailsPrefOffOn has changed.

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('einsteinGPTCopilotEnabledOffOn','einsteinGPTCopilotEnabledOnOff','einsteinGPTPlatformEnabledOffOn','einsteinGPTSalesEmailsPrefOffOn')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Email Administration

-   createAuthorizedEmailDomain (Email Administration) - Added authorized email
    domain, death-star.com
-   dkimRotationPreparationSuccessful (Email Administration) - Generated new
    public and private keys for DKIM key 09PmKH1n5RpXZpP in preparation for key
    rotation in 5 days.
-   dkimRotationSuccessful (Email Administration) - Rotated public and private
    keys for DKIM key 09PmKH1n5RpXZpP
-   emailConsentManagementOff - Changed Enforce email privacy settings from on
    to off
-   emailConsentManagementOn - Changed Enforce email privacy settings from off
    to on
-   emailsenderidcomplianceoff (Email Administration) - Changed SenderId
    compliance from on to off
-   emailspfcomplianceoff (Email Administration) - Changed SPF compliance from
    on to off
-   emailspfcomplianceon (Email Administration) - Changed SPF compliance from
    off to on
-   handlebouncedemailsoff - Changed Activate bounce management from on to off
-   handlebouncedemailson - Changed Activate bounce management from off to on
-   oweaCreated (Email Administration) - Added darth@vader.com with Purpose User
    Selection in Organization-Wide Addresses
-   oweaVerified (Email Administration) - Verified the organization-wide email
    address darth@vader.com
-   resendBouncedEmailsoff (Email Administration) - Changed Return bounced
    emails to sender from on to off
-   resendBouncedEmailson (Email Administration) - Changed Return bounced emails
    to sender from off to on
-   restricttlstodomainsoff (Email Administration) - Changed Restrict TLS to
    these domains from on to off
-   restricttlstodomainson (Email Administration) - Changed Restrict TLS to
    these domains from off to on
-   sendEmailAccessControl (Email Administration) - Changed Access to Send Email
    level from System email only to No access
-   setupObjectChanged (Email Administration) - Changed Email Domain Key
    09PucDFPX0ZNd95. Field Is Key1 Active value changed from 1 to 0.
-   setupObjectChangedSkipValue (Email Administration) - Changed Email Domain
    Key 09PucDFPX0ZNd95. Field Public Key value changed.
-   setupObjectCreated (Email Administration) - Created Email Domain Filter
    0T6gyfwT7JaEKgU.
-   setupObjectDeleted (Email Administration) - Deleted Email Domain Filter
    0T6ULfC0zDAZDmr.
-   substituteEmailDomainOn - Enabled Use a substitute email address for
    unverified domains
-   value_RESTRICT_TLS_TO_DOMAINS (Email Administration) - Restrict TLS to these
    domains changed from "" to skywalker.com
-   value_TLS_SETTING (Email Administration) - TLS Setting changed from 4 to 1
-   verifyemaildomainownershipbydkimoff - Organization setup action:
    verifyemaildomainownershipbydkimoff has changed.
-   verifyemaildomainownershipbydkimon - Organization setup action:
    verifyemaildomainownershipbydkimon has changed.

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('createAuthorizedEmailDomain','dkimRotationPreparationSuccessful','dkimRotationSuccessful','emailConsentManagementOff','emailConsentManagementOn','emailsenderidcomplianceoff','emailspfcomplianceoff','emailspfcomplianceon','handlebouncedemailsoff','handlebouncedemailson','oweaCreated','oweaVerified','resendBouncedEmailsoff','resendBouncedEmailson','restricttlstodomainsoff','restricttlstodomainson','sendEmailAccessControl','setupObjectChanged','setupObjectChangedSkipValue','setupObjectCreated','setupObjectDeleted','substituteEmailDomainOn','value_RESTRICT_TLS_TO_DOMAINS','value_TLS_SETTING','verifyemaildomainownershipbydkimoff','verifyemaildomainownershipbydkimon')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Identity Provider

-   disableIdp (Identity Provider) - Disabled Identity Provider
-   enableIdp (Identity Provider) - Enabled the Identity Provider with
    Certificate galacticempire
-   updateIdp (Identity Provider) - Changed the Identity Provider Certificate
    from Galactic Empire IDP to galacticempire

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('disableIdp','enableIdp','updateIdp')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Named Credentials

-   externalCredentialDelete (External Credentials) - Deleted external
    credential: AddSenateApi
-   externalCredentialFieldChange (External Credentials) - Label changed for
    external credential DeathStar_API_v2 from Death Star API to Death Star API
    v2
-   externalCredentialInsert (External Credentials) - Created a new external
    credential: DeathStarExternal
-   externalCredentialParameterDelete (External Credentials) - Deleted the
    parameter: x-api-key for DeathStar
-   externalCredentialParameterFieldsChange (External Credentials) - Updated the
    parameter: Authorization from (Parameter Type: Authentication Header,
    Parameter Value: {!'Basic ' &
    BASE64ENCODE(BLOB($Credential.Death_Star_API.Username & ':' & $Credential.Death_Star_API.Password))}, Sequence Number: 2) to (Parameter Type: Authentication Header, Parameter Value: {!'Basic ' & BASE64ENCODE(BLOB($Credential.DeathStarAPI.Username
    & ':' & $Credential.DeathStarAPI.Password))}, Sequence Number: 2) for
    DeathStarAPI
-   externalCredentialParameterInsert (External Credentials) - Created a new
    parameter: x-api-key (Parameter Type: Authentication Header, Parameter
    Value: {!$Credential.DeathStar.x-api-key}, Sequence Number: 1) for DeathStar
-   namedCredentialDelete (Named Credentials) - Deleted named credential:
    ApproveSenateApi
-   namedCredentialEncryptedFieldChange (Named Credentials) - Password changed
    for named credential DeathStar
-   namedCredentialFieldChange (Named Credentials) - URL changed for named
    credential DeathStar from https://death-star.com to https://death-star.cloud
-   namedCredentialInsert (Named Credentials) - Created a new named credential:
    DeathStarWebhook
-   namedCredentialParameterDelete (Named Credentials) - Deleted the parameter:
    Authorization for DeathStar
-   namedCredentialParameterFieldsChange (Named Credentials) - Updated the
    parameter: Url from (Parameter Type: Url, Parameter Value:
    https://death-star.cloud) to (Parameter Type: Url, Parameter Value:
    https://death-star.cloud/api) for DeathStar
-   namedCredentialParameterInsert (Named Credentials) - Created a new
    parameter: ExternalCredential (Parameter Type: Authentication, External
    Credential: DeathStarExternal) for DeathStar

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('externalCredentialDelete','externalCredentialFieldChange','externalCredentialInsert','externalCredentialParameterDelete','externalCredentialParameterFieldsChange','externalCredentialParameterInsert','namedCredentialDelete','namedCredentialEncryptedFieldChange','namedCredentialFieldChange','namedCredentialInsert','namedCredentialParameterDelete','namedCredentialParameterFieldsChange','namedCredentialParameterInsert')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Network

-   AuthConfig_UsernamePasswordActivated_Experience - Displayed
    username-password login form on the Experience Cloud site Galactic Empire
-   AuthConfig_UsernamePasswordActivated_MyDomain - Displayed username-password
    login form on the My Domain login page
-   AuthConfig_UsernamePasswordDeactivated_Experience - Hid username-password
    login form from the Experience Cloud site Galactic Empire
-   AuthConfig_UsernamePasswordDeactivated_MyDomain - Hid username-password
    login form from the My Domain login page
-   AuthConfigProviderCreate_Experience - Displayed SFDC (UAT) IDP SAML login
    option on the Experience Cloud site Galactic Empire
-   AuthConfigProviderCreate_MyDomain - Displayed Migrated SAML Config V2 login
    option on the My Domain login page
-   AuthConfigProviderDelete_Experience - Hid SFDC (UAT) IDP SAML login option
    from the Experience Cloud site Galactic Empire
-   changedStaticResource (Static Resource) - Changed Static Resource
    deathStarResource
-   changeServiceProviderAcsUrl (Service Provider) - ACS URL changed from
    https://republic.com/acs to https://galactic-empire.com/acs for Service
    Provider: GalacticEmpire
-   changeServiceProviderIssuer (Service Provider) - Issuer changed from
    https://republic.my.salesforce.com to
    https://galactic-empire.my.salesforce.com for Service Provider:
    GalacticEmpire
-   changeServiceProviderSamlEntityUrl (Service Provider) - Entity URL changed
    from https://republic.com to https://galactic-empire.com for Service
    Provider: GalacticEmpire
-   changeServiceProviderStartUrl (Service Provider) - Start URL changed from
    https://republic.com/api/v1/saml to https://galactic-empire.com/api/v1/saml
    for Service Provider: GalacticEmpire
-   communitiesDefaultCdnPrefOffOn - Organization setup action:
    communitiesDefaultCdnPrefOffOn has changed.
-   communitiesDefaultCdnPrefOnOff - Organization setup action:
    communitiesDefaultCdnPrefOnOff has changed.
-   createdStaticResource (Static Resource) - Created Static Resource
    deathStarResource
-   customDomainRedirectPolicy (My Domain) - Changed the My Domain Login policy
    from Redirect with a warning to the same page within the domain to Don’t
    redirect (recommended)
-   deletedStaticResource (Static Resource) - Deleted Static Resource
    deathStarResource
-   disableAPILoginRequiresOrgDomain (My Domain) - Disabled SOAP API logins from
    https://test.salesforce.com
-   disableRequireLoginFromOrgDomain (My Domain) - Disabled user logins from
    https://test.salesforce.com
-   domainChosen (My Domain) - Deployed a My Domain change with My Domain login
    URL galactic-empire.my.salesforce.com without enhanced domains
-   enableAPILoginRequiresOrgDomain (My Domain) - Enabled SOAP API logins from
    https://test.salesforce.com
-   enableRequireLoginFromOrgDomain (My Domain) - Enabled user logins from
    https://test.salesforce.com
-   enhancedDomainChosen (My Domain) - Deployed a My Domain change with My
    Domain login URL galactic-empire.my.salesforce.com with enhanced domains
-   icorInstApiTrafficBlockedOffOn - Enabled Block API traffic that uses any
    instanced URL
-   insertServiceProvider (Service Provider) - Created Service Provider
    GalacticEmpire Connected App
-   logHostnameRedirectionsOffOn - Enabled Log redirections for My Domain
    hostnames
-   logHostnameRedirectionsOnOff - Disabled Log redirections for My Domain
    hostnames
-   maintainForceDotComCnamesOffOn - Enabled redirections from previous
    .force.com site URLs to current My Domain site URLs
-   maintainForceDotComCnamesOnOff - Disabled redirections from previous
    .force.com site URLs to current My Domain site URLs
-   mobileSdkBrowserOnAndroidOffOn - Enabled use of the native browser for user
    authentication on Android
-   mobileSdkBrowserOnAndroidOnOff - Disabled use of the native browser for user
    authentication on Android
-   mobileSdkNativeBrowserOffOn - Enabled use of the native browser for user
    authentication on iOS
-   mobileSdkNativeBrowserOnOff - Disabled use of the native browser for user
    authentication on iOS
-   remoteproxy (Security Controls) - Remote Proxy insert CPI:
    https://death-star.com
-   removeServiceProviderStartUrl (Service Provider) - Removed Start URL from
    Service Provider: GalacticEmpire
-   saveDomainProvisioned (My Domain) - Saved a change to My Domain details that
    started the provisioning process for galactic-empire.my.salesforce.com
    without enhanced domains. This change takes effect after the new My Domain
    is deployed.
-   saveEnhancedDomainProvisioned (My Domain) - Saved a change to My Domain
    details that started the provisioning process for
    galactic-empire.my.salesforce.com with enhanced domains. This change takes
    effect after the new My Domain is deployed.
-   shareBrowserSessionAndroidOffOn - Organization setup action:
    shareBrowserSessionAndroidOffOn has changed.
-   shareBrowserSessionAndroidOnOff - Organization setup action:
    shareBrowserSessionAndroidOnOff has changed.
-   shareBrowserSessionIOSOffOn - Organization setup action:
    shareBrowserSessionIOSOffOn has changed.
-   shareBrowserSessionIOSOnOff - Organization setup action:
    shareBrowserSessionIOSOnOff has changed.
-   warnForceDotComRedirectionOffOn - Enabled warnings for previous .force.com
    site hostname redirections
-   warnForceDotComRedirectionOnOff - Disabled warnings for previous .force.com
    site hostname redirections

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('AuthConfig_UsernamePasswordActivated_Experience','AuthConfig_UsernamePasswordActivated_MyDomain','AuthConfig_UsernamePasswordDeactivated_Experience','AuthConfig_UsernamePasswordDeactivated_MyDomain','AuthConfigProviderCreate_Experience','AuthConfigProviderCreate_MyDomain','AuthConfigProviderDelete_Experience','changedStaticResource','changeServiceProviderAcsUrl','changeServiceProviderIssuer','changeServiceProviderSamlEntityUrl','changeServiceProviderStartUrl','communitiesDefaultCdnPrefOffOn','communitiesDefaultCdnPrefOnOff','createdStaticResource','customDomainRedirectPolicy','deletedStaticResource','disableAPILoginRequiresOrgDomain','disableRequireLoginFromOrgDomain','domainChosen','enableAPILoginRequiresOrgDomain','enableRequireLoginFromOrgDomain','enhancedDomainChosen','icorInstApiTrafficBlockedOffOn','insertServiceProvider','logHostnameRedirectionsOffOn','logHostnameRedirectionsOnOff','maintainForceDotComCnamesOffOn','maintainForceDotComCnamesOnOff','mobileSdkBrowserOnAndroidOffOn','mobileSdkBrowserOnAndroidOnOff','mobileSdkNativeBrowserOffOn','mobileSdkNativeBrowserOnOff','remoteproxy','removeServiceProviderStartUrl','saveDomainProvisioned','saveEnhancedDomainProvisioned','shareBrowserSessionAndroidOffOn','shareBrowserSessionAndroidOnOff','shareBrowserSessionIOSOffOn','shareBrowserSessionIOSOnOff','warnForceDotComRedirectionOffOn','warnForceDotComRedirectionOnOff')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Org Config

-   changedconvrates (Currency) - Changed conversion rates
-   changedOrganizationAddress (Company Information) - Changed Organization
    Address from Coruscant null null to Death Star null null
-   changeServiceProviderSubjectType
-   createAllowedEmailDomain (Manage Users) - Allowed email domain
    death-star.com added.
-   createdgroup (Groups) - Created Public Group Rebels
-   createdrole (Manage Users) - Created new role Sith Lord
-   deleteAllowedEmailDomain (Manage Users) - Allowed email domain
    death-star.com deleted.
-   deletedgroup (Groups) - Deleted Public Group Rebellion Members
-   deletedrole (Manage Users) - Deleted role Sith Lord
-   eventManagerEventDestinationEnableStore (Event Manager) - Automated Process
    enabled storing on Security Defense Action Event.
-   eventRelayConfigCreated (Event Bus Relay) - Event Relay
    DeathStarReplicationRelay (7k2kV8E7m8eBUSL) created having RUN state for
    /data/DataCloudEntities topic
-   groupMemberAdded (Groups) - Added Han Solo (User, 0056zx8FGDsw5AA) to Public
    Group Rebel Alliance Supply Group
-   groupMemberRemoved (Groups) - Removed Han Solo (User, 0056zx8FGDsw5AA) from
    Public Group Outer Rim (ORIM)
-   groupMembership (Groups) - Changed membership of Group Death Star Visitors
-   holiday_insert (Holidays) - Created holiday May the 4th Be With You
-   inserteddatedexchrate (Currency) - Inserted dated exchange rate for currency
    AUD, CAD, EUR, GBP for start date 1/1/2030
-   oauthCorsPolicyEnabledOffOn - Changed Enable CORS for OAuth endpoints from
    off to on
-   oauthCorsPolicyEnabledOnOff - Changed Enable CORS for OAuth endpoints from
    on to off
-   relationshipGraphPrefOffOn - Enabled Sales Cloud Buyer Relationship Map.
-   role (Manage Users) - Changed role Sith Lord
-   SandboxCleanUp (Salesforce Voice) - Salesforce Voice Sandbox Cleanup
-   ScvScrutiny (Salesforce Voice) - Salesforce Voice AWS Account is adjusted
    due to Org status
-   SearchKpPermafrostIndexDeleted (Search KP Permafrost) - Search KP permafrost
    index deleted for KP: a2k
-   SlackSeamlessAuthActivateConnection - Slack connection activated for team
    ID: E0AgCmSbEBj
-   SlackSeamlessAuthApproveConnection - Slack connection request approved for
    team ID: E0AgCmSbEBj
-   tm_forecastUserChangedFor (Manage Territories) - Forecast manager changed to
    Anakin Skywalker for Imperial Space
-   updatedBusinessProcess - Updated business process "Rebel Alliance
    Recruitment"
-   updatedBusinessProcessValues - Updated business process "Rebel Alliance
    Recruitment" picklist values: added Recruit Assessment, Onboarding, removed
    Recruit Approval
-   updateddatedexchrate (Currency) - Updated dated exchange rate for currency
    EUR for start date 11/10/2021 from 0.864155 to 0.864155
-   updatedgroup (Groups) - Updated Public Group Rebellion Members: Changed Name
    from Senate Members to Rebellion Members, DeveloperName from Senate_Members
    to Rebellion_Members

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('changedconvrates','changedOrganizationAddress','changeServiceProviderSubjectType','createAllowedEmailDomain','createdgroup','createdrole','deleteAllowedEmailDomain','deletedgroup','deletedrole','eventManagerEventDestinationEnableStore','eventRelayConfigCreated','groupMemberAdded','groupMemberRemoved','groupMembership','holiday_insert','inserteddatedexchrate','oauthCorsPolicyEnabledOffOn','oauthCorsPolicyEnabledOnOff','relationshipGraphPrefOffOn','role','SandboxCleanUp','ScvScrutiny','SearchKpPermafrostIndexDeleted','SlackSeamlessAuthActivateConnection','SlackSeamlessAuthApproveConnection','tm_forecastUserChangedFor','updatedBusinessProcess','updatedBusinessProcessValues','updateddatedexchrate','updatedgroup')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Org Limits

-   RateLimitingNotification (API Usage Notification) - API Usage Notification
    insert for TotalRequests Recipient: 005fZLhHaBMvgR9 Threshold / Interval: 50
    / 24
-   value_EC_MAX_FLOW_CONNS - Organization setup action: value_EC_MAX_FLOW_CONNS
    has changed from 2 to ""
-   value_MAX_COURTESY_FULL_SANDBOXES - Organization setup action:
    value_MAX_COURTESY_FULL_SANDBOXES has changed from 1 to ""
-   value_MAX_STREAMING_TOPICS_PROV - Max number of streaming topics
-   value_MX_ALLOWED_FLOWS_WITH_EXT_CONN - Organization setup action:
    value_MX_ALLOWED_FLOWS_WITH_EXT_CONN has changed from 2 to ""
-   value_OMNI_STUDIO_CALLS_LIMIT - Organization setup action:
    value_OMNI_STUDIO_CALLS_LIMIT has changed from 1000000 to 1000000
-   value_PROV_SCRATCH_ACTIVE_LIMIT - Changed Provisioned Active Scratch Org
    Limit from 100 to 100
-   value_PROV_SCRATCH_DAILY_LIMIT - Changed Provisioned Daily Scratch Org Limit
    from 200 to 200
-   value_PROV_SNAPSHOT_ACTIVE_LIMIT - Changed Provisioned Snapshot Active Limit
    from 0 to 100
-   value_PROV_SNAPSHOT_DAILY_LIMIT - Changed Provisioned Snapshot Daily Request
    Limit from 0 to 100
-   value_RULES_ENGINE_CALLS_LIMIT - Organization setup action:
    value_RULES_ENGINE_CALLS_LIMIT has changed from 50000 to 50000

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('RateLimitingNotification','value_EC_MAX_FLOW_CONNS','value_MAX_COURTESY_FULL_SANDBOXES','value_MAX_STREAMING_TOPICS_PROV','value_MX_ALLOWED_FLOWS_WITH_EXT_CONN','value_OMNI_STUDIO_CALLS_LIMIT','value_PROV_SCRATCH_ACTIVE_LIMIT','value_PROV_SCRATCH_DAILY_LIMIT','value_PROV_SNAPSHOT_ACTIVE_LIMIT','value_PROV_SNAPSHOT_DAILY_LIMIT','value_RULES_ENGINE_CALLS_LIMIT')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Org Preferences

-   aCATAcceptedOffOn - Organization setup action: aCATAcceptedOffOn has
    changed.
-   aCAutoSendEmailOffOn - Organization setup action: aCAutoSendEmailOffOn has
    changed.
-   accountInspectorPrefOffOn - Organization setup action:
    accountInspectorPrefOffOn has changed.
-   accountInspectorSetupOffOn - Organization setup action:
    accountInspectorSetupOffOn has changed.
-   aCTargetAssigneeChangePrefOffOn - Organization setup action:
    aCTargetAssigneeChangePrefOffOn has changed.
-   adminBlockedSoapLoginOffOn - Organization setup action:
    adminBlockedSoapLoginOffOn has changed.
-   advancedCMTSecurityOffOn - Organization setup action:
    advancedCMTSecurityOffOn has changed.
-   advancedCMTSecurityOnOff - Organization setup action:
    advancedCMTSecurityOnOff has changed.
-   agentforceFlowAutomationOffOn - Organization setup action:
    agentforceFlowAutomationOffOn has changed.
-   agentforceSTDMEnabledOffOn - Organization setup action:
    agentforceSTDMEnabledOffOn has changed.
-   agentforceSTDMEnabledOnOff - Organization setup action:
    agentforceSTDMEnabledOnOff has changed.
-   agentHealthMonitoringGAOffOn - Organization setup action:
    agentHealthMonitoringGAOffOn has changed.
-   agentPlatformEnabledOffOn - Organization setup action:
    agentPlatformEnabledOffOn has changed.
-   agntfrcInteractionExplorerOffOn - Organization setup action:
    agntfrcInteractionExplorerOffOn has changed.
-   agntfrcInteractionExplorerOnOff - Organization setup action:
    agntfrcInteractionExplorerOnOff has changed.
-   aIFeedbackWithDCEnabledOffOn - Organization setup action:
    aIFeedbackWithDCEnabledOffOn has changed.
-   aIFeedbackWithDCEnabledOnOff - Organization setup action:
    aIFeedbackWithDCEnabledOnOff has changed.
-   aITrustPIIMaskingEnabledOffOn - Organization setup action:
    aITrustPIIMaskingEnabledOffOn has changed.
-   alarmResumeSameRunContextOffOn - Organization setup action:
    alarmResumeSameRunContextOffOn has changed.
-   aLMDevopsCorePrefOffOn - Organization setup action: aLMDevopsCorePrefOffOn
    has changed.
-   autonomousExperienceOffOn
-   businessHoursOffOn - Organization setup action: businessHoursOffOn has
    changed.
-   bYOLMigrationStatusPrefOffOn - Organization setup action:
    bYOLMigrationStatusPrefOffOn has changed.
-   callSummarizationOffOn - Organization setup action: callSummarizationOffOn
    has changed.
-   cDPEnabledPrefOffOn - Organization setup action: cDPEnabledPrefOffOn has
    changed.
-   changedCFUniqueOffCustom (Custom Metadata Types) - Organization setup
    action: changedCFUniqueOffCustom has changed from Blaster to Stormtroopers
-   changedCFUniqueOnCustom (Custom Metadata Types) - Organization setup action:
    changedCFUniqueOnCustom has changed from Blaster to Stormtroopers
-   changedOrgWideEmailAddress - Organization setup action:
    changedOrgWideEmailAddress has changed.
-   chatbotEnabledOffOn - Organization setup action: chatbotEnabledOffOn has
    changed.
-   cMSWorkspacesV1CreatePrefOffOn - Organization setup action:
    cMSWorkspacesV1CreatePrefOffOn has changed.
-   cMSWorkspacesV1CreatePrefOnOff - Organization setup action:
    cMSWorkspacesV1CreatePrefOnOff has changed.
-   codeBuilderOffOn - Organization setup action: codeBuilderOffOn has changed.
-   codeBuilderOnOff - Organization setup action: codeBuilderOnOff has changed.
-   confettiEffectOffOn - Organization setup action: confettiEffectOffOn has
    changed.
-   configDuringSaleCheckEnabledOffOn - Organization setup action:
    configDuringSaleCheckEnabledOffOn has changed.
-   contactInspectorPrefOffOn - Organization setup action:
    contactInspectorPrefOffOn has changed.
-   contactLeadInspectorSetupOffOn - Organization setup action:
    contactLeadInspectorSetupOffOn has changed.
-   contactUpdateProfileFLSOffOn - Organization setup action:
    contactUpdateProfileFLSOffOn has changed.
-   contextualEverywhereEnabledOffOn - Organization setup action:
    contextualEverywhereEnabledOffOn has changed.
-   conversationPilotPrefOffOn - Organization setup action:
    conversationPilotPrefOffOn has changed.
-   conversationPilotPrefOnOff - Organization setup action:
    conversationPilotPrefOnOff has changed.
-   conversationZoomPrefOffOn - Organization setup action:
    conversationZoomPrefOffOn has changed.
-   conversationZoomPrefOnOff - Organization setup action:
    conversationZoomPrefOnOff has changed.
-   copilotAnalyticsEnabledOnOff - Organization setup action:
    copilotAnalyticsEnabledOnOff has changed.
-   createIpWhiteList (Security Controls) - Added Ip AllowList from 203.0.113.10
    to 203.0.113.10
-   crossOrgRedirectsEnabledOffOn - Organization setup action:
    crossOrgRedirectsEnabledOffOn has changed.
-   crossOrgRedirectsEnabledOnOff - Organization setup action:
    crossOrgRedirectsEnabledOnOff has changed.
-   crtSetupLightningUiPrefOffOn - Organization setup action:
    crtSetupLightningUiPrefOffOn has changed.
-   dataCloudReportingPrefOffOn - Organization setup action:
    dataCloudReportingPrefOffOn has changed.
-   dataSpacesPlatformSecurityOffOn - Organization setup action:
    dataSpacesPlatformSecurityOffOn has changed.
-   dealAgentAutoApproveTasksOffOn - Organization setup action:
    dealAgentAutoApproveTasksOffOn has changed.
-   dealAgentAutoApproveTasksOnOff - Organization setup action:
    dealAgentAutoApproveTasksOnOff has changed.
-   dealAgentEnabledOffOn - Organization setup action: dealAgentEnabledOffOn has
    changed.
-   debugFlowAsAnotherUserEnabledOff (Process Automation Settings) - Changed Let
    admins debug flows as other users from on to off
-   debugFlowAsAnotherUserEnabledOn (Process Automation Settings) - Changed Let
    admins debug flows as other users from off to on
-   debugFlowAsAnotherUserOffOn - Organization setup action:
    debugFlowAsAnotherUserOffOn has changed.
-   debugFlowAsAnotherUserOnOff - Organization setup action:
    debugFlowAsAnotherUserOnOff has changed.
-   deferRenderingWorkspacePageOffOn - Organization setup action:
    deferRenderingWorkspacePageOffOn has changed.
-   DELETECallCenter (Call Centers) - Organization setup action:
    DELETECallCenter has changed.
-   deleteIpWhiteList (Security Controls) - Deleted Ip AllowList from
    203.0.113.10 to 203.0.113.10
-   deployEdgeDuringRolloutOffOn - Organization setup action:
    deployEdgeDuringRolloutOffOn has changed.
-   depriveSoqlAccessGuestUserOffOn - Organization setup action:
    depriveSoqlAccessGuestUserOffOn has changed.
-   depriveSoqlAccessOffOn - Organization setup action: depriveSoqlAccessOffOn
    has changed.
-   diarizationPrefOffOn - Organization setup action: diarizationPrefOffOn has
    changed.
-   diarizationPrefOnOff - Organization setup action: diarizationPrefOnOff has
    changed.
-   diarizationUserDisabled - Organization setup action: [Anakin Skywalker] has
    changed.
-   diarizationUserEnabled - Organization setup action: [Leia Organa] has
    changed.
-   disableParallelApexTestingOffOn - Organization setup action:
    disableParallelApexTestingOffOn has changed.
-   disableSocialProfilesTWOffOn - Organization setup action:
    disableSocialProfilesTWOffOn has changed.
-   disableSocialProfilesYTOffOn - Organization setup action:
    disableSocialProfilesYTOffOn has changed.
-   disableSocialProfilesYTOnOff - Organization setup action:
    disableSocialProfilesYTOnOff has changed.
-   dxGlobalTermsAcceptedOffOn - Organization setup action:
    dxGlobalTermsAcceptedOffOn has changed.
-   e360DedicatedUMSOptInOffOn - Organization setup action:
    e360DedicatedUMSOptInOffOn has changed.
-   eACForOpptyScoreOptInOffOn - Organization setup action:
    eACForOpptyScoreOptInOffOn has changed.
-   eCIManualUploadOffOn - Organization setup action: eCIManualUploadOffOn has
    changed.
-   eCIManualUploadOnOff - Organization setup action: eCIManualUploadOnOff has
    changed.
-   eCIOutOfTheBoxFlowsOffOn - Organization setup action:
    eCIOutOfTheBoxFlowsOffOn has changed.
-   eDCEinsteinFeatureEnabledOffOn - Organization setup action:
    eDCEinsteinFeatureEnabledOffOn has changed.
-   einsteinRAGMonitoringOffOn - Organization setup action:
    einsteinRAGMonitoringOffOn has changed.
-   empEnblPgmOffOn - Organization setup action: empEnblPgmOffOn has changed.
-   Enabled Apply CSP directives for less common browsers in Session Settings. -
    Organization setup action: Enabled Apply CSP directives for less common
    browsers in Session Settings. has changed.
-   enablementEnabledOffOn - Organization setup action: enablementEnabledOffOn
    has changed.
-   enablementPartnerPrgmEmailsOffOn - Organization setup action:
    enablementPartnerPrgmEmailsOffOn has changed.
-   enableOverrideGrantAccessOnOff - Organization setup action:
    enableOverrideGrantAccessOnOff has changed.
-   enableSIQUserInbox (Inbox mobile and legacy desktop apps) - Enabled Inbox
    for user: Platform Integration User
-   enhancedUserFieldMaskingOffOn - Organization setup action:
    enhancedUserFieldMaskingOffOn has changed.
-   enhancedUserFieldMaskingOnOff - Organization setup action:
    enhancedUserFieldMaskingOnOff has changed.
-   eventLogGenerationEnabledOffOn - Organization setup action:
    eventLogGenerationEnabledOffOn has changed.
-   expBundleMetadataPrefOffOn - Organization setup action:
    expBundleMetadataPrefOffOn has changed.
-   extensionHostUnrestrictedOffOn - Organization setup action:
    extensionHostUnrestrictedOffOn has changed.
-   externalRedirectionChange - Changed Allow redirections to untrusted URLs in
    Salesforce Classic from Always to With user’s permission
-   fastVendorTranscriptOffOn - Organization setup action:
    fastVendorTranscriptOffOn has changed.
-   fastVendorTranscriptOnOff - Organization setup action:
    fastVendorTranscriptOnOff has changed.
-   fedIdCaseInsensitivityEnabled - Made Federation ID case-insensitive
-   Fields that display in the Forecasts page opportunity pane (Forecasts) -
    Organization setup action: Fields that display in the Forecasts page
    opportunity pane has changed.
-   flowBlockAxsToSessionIdOffOn - Organization setup action:
    flowBlockAxsToSessionIdOffOn has changed.
-   flowNullPreviousValueFixOffOn - Organization setup action:
    flowNullPreviousValueFixOffOn has changed.
-   flowsLightningAppOffOn - Organization setup action: flowsLightningAppOffOn
    has changed.
-   flowUseApexExceptionEmailOffOn - Organization setup action:
    flowUseApexExceptionEmailOffOn has changed.
-   gaplessTestAutoNumOffOn - Organization setup action: gaplessTestAutoNumOffOn
    has changed.
-   gCSCFMigrationMigratedOffOn - Organization setup action:
    gCSCFMigrationMigratedOffOn has changed.
-   genECIOffOn - Organization setup action: genECIOffOn has changed.
-   graphQLApiOrgPrefForGuestUsersOffOn - Organization setup action:
    graphQLApiOrgPrefForGuestUsersOffOn has changed.
-   guidanceCenterAllUsersOffOn - Organization setup action:
    guidanceCenterAllUsersOffOn has changed.
-   highVelocitySalesPrefOffOn - Organization setup action:
    highVelocitySalesPrefOffOn has changed.
-   highVelocitySalesSetupPrefOffOn - Organization setup action:
    highVelocitySalesSetupPrefOffOn has changed.
-   inboxUseGraphApiOffOn - Organization setup action: inboxUseGraphApiOffOn has
    changed.
-   inPersonMeetingsOffOn - Organization setup action: inPersonMeetingsOffOn has
    changed.
-   inPersonMeetingsOnOff - Organization setup action: inPersonMeetingsOnOff has
    changed.
-   INSERTCallCenter (Call Centers) - Organization setup action:
    INSERTCallCenter has changed.
-   insightsInTimelineOnOff - Organization setup action: insightsInTimelineOnOff
    has changed.
-   inviteCsnUserEnabledOnOff - Organization setup action:
    inviteCsnUserEnabledOnOff has changed.
-   jSPublicLoggingLibAllowUIOffOn - Organization setup action:
    jSPublicLoggingLibAllowUIOffOn has changed.
-   jSPublicLoggingLibAllowUIOnOff - Organization setup action:
    jSPublicLoggingLibAllowUIOnOff has changed.
-   leadInspectorPrefOffOn - Organization setup action: leadInspectorPrefOffOn
    has changed.
-   lockerServiceCSPOn - Organization setup action: lockerServiceCSPOn has
    changed.
-   lockerServiceNextControlOn - Organization setup action:
    lockerServiceNextControlOn has changed.
-   lockerServiceNextOff - Organization setup action: lockerServiceNextOff has
    changed.
-   lockerServiceNextOffOn - Organization setup action: lockerServiceNextOffOn
    has changed.
-   lockerServiceNextOn - Organization setup action: lockerServiceNextOn has
    changed.
-   lockerServiceNextOnOff - Organization setup action: lockerServiceNextOnOff
    has changed.
-   lWCFileUploadPrefOffOn - Organization setup action: lWCFileUploadPrefOffOn
    has changed.
-   mailAppEnabledOffOn - Organization setup action: mailAppEnabledOffOn has
    changed.
-   mailAppProductivityEnabledOffOn - Organization setup action:
    mailAppProductivityEnabledOffOn has changed.
-   manyWhoPreferenceOffOn - Changed Shared Activities from off to on.
-   ManyWhoReadyOffOn - Changed Shared Activities Data Upgraded from off to on.
-   mFADirectUILoginOptInOffOn - Organization setup action:
    mFADirectUILoginOptInOffOn has changed.
-   mFADirectUILoginOptInOnOff - Organization setup action:
    mFADirectUILoginOptInOnOff has changed.
-   multiColumnSortLvOffOn - Organization setup action: multiColumnSortLvOffOn
    has changed.
-   multiColumnSortRlOffOn - Organization setup action: multiColumnSortRlOffOn
    has changed.
-   multiLocationFeatureOrgPrefOffOn - Organization setup action:
    multiLocationFeatureOrgPrefOffOn has changed.
-   multipleCadencesPrefOffOn - Organization setup action:
    multipleCadencesPrefOffOn has changed.
-   multipleSAMLConfigsOffOn - Organization setup action:
    multipleSAMLConfigsOffOn has changed.
-   negativeOIQuantityEnabledOffOn - Organization setup action:
    negativeOIQuantityEnabledOffOn has changed.
-   OnlyLLPermUserAllowedChanged - Organization setup action:
    OnlyLLPermUserAllowedChanged has changed from false to true
-   opportunityScorePrefOffOn - Organization setup action:
    opportunityScorePrefOffOn has changed.
-   optimizerAppEnabledOffOn - Enabled the Salesforce Optimizer Lightning App
-   optOutEmailForInactiveWebToCaseOffOn - Organization setup action:
    optOutEmailForInactiveWebToCaseOffOn has changed.
-   orchestrationInSandboxOffOn - Organization setup action:
    orchestrationInSandboxOffOn has changed.
-   orgWideMergeLeadsOnOff (Customize Leads) - Organization setup action:
    orgWideMergeLeadsOnOff has changed.
-   pipelineInspectionPrefOffOn - Organization setup action:
    pipelineInspectionPrefOffOn has changed.
-   pipelineInspectionPrefOnOff - Organization setup action:
    pipelineInspectionPrefOnOff has changed.
-   pipelineInspectionSetupPrefOffOn - Organization setup action:
    pipelineInspectionSetupPrefOffOn has changed.
-   pipelineInspectorSglRollupOffOn - Organization setup action:
    pipelineInspectorSglRollupOffOn has changed.
-   platformWebIdeOffOn - Organization setup action: platformWebIdeOffOn has
    changed.
-   requireLoginFromOrgDomainOnOff - Organization setup action:
    requireLoginFromOrgDomainOnOff has changed.
-   restrictEmailDomainsEnabledOffOn - Organization setup action:
    restrictEmailDomainsEnabledOffOn has changed.
-   restrictEmailDomainsEnabledOnOff - Organization setup action:
    restrictEmailDomainsEnabledOnOff has changed.
-   restrictPasswordAuthEnabled (Delegated Authentication Configuration) -
    Enabled Restrict Password Auth
-   restrictPasswordAuthOffOn - Organization setup action:
    restrictPasswordAuthOffOn has changed.
-   retainloginhintson - Organization setup action: retainloginhintson has
    changed.
-   rqrEmailChangeConfirmPrefOffOn - Organization setup action:
    rqrEmailChangeConfirmPrefOffOn has changed.
-   rqrEmailChangeConfirmPrefOnOff - Organization setup action:
    rqrEmailChangeConfirmPrefOnOff has changed.
-   rRHInExpAuraSitesPrefOffOn - Organization setup action:
    rRHInExpAuraSitesPrefOffOn has changed.
-   s1encryptedstoragepref2off - Organization setup action:
    s1encryptedstoragepref2off has changed.
-   s1encryptedstoragepref2on - Organization setup action:
    s1encryptedstoragepref2on has changed.
-   s1EncryptedStoragePref2OnOff - Organization setup action:
    s1EncryptedStoragePref2OnOff has changed.
-   salesforceEventsOnlyPrefOffOn - Turned on to view only Salesforce events
    (synced and manually added) on AT, dashboard, or AM.
-   salesforceInboxReadReceiptsOffOn - Organization setup action:
    salesforceInboxReadReceiptsOffOn has changed.
-   salesforceInboxReadReceiptsOnOff - Organization setup action:
    salesforceInboxReadReceiptsOnOff has changed.
-   salesforceIqOrgBlocklistCreated (Inbox mobile and legacy desktop apps) -
    Added rebel-alliance.com to org blocklist
-   salesforceIqOrgBlocklistDeleted (Inbox mobile and legacy desktop apps) -
    Removed darth@vader.com from org blocklist
-   selectNoOpptyOnLeadConvertOffOn (Customize Leads) - Organization setup
    action: selectNoOpptyOnLeadConvertOffOn has changed.
-   selectNoOpptyOnLeadConvertOnOff (Customize Leads) - Organization setup
    action: selectNoOpptyOnLeadConvertOnOff has changed.
-   sellerHomePrefOffOn - Organization setup action: sellerHomePrefOffOn has
    changed.
-   sellerHomeSetupOffOn - Organization setup action: sellerHomeSetupOffOn has
    changed.
-   selNoOpptyOnLeadConvertOffOn - Organization setup action:
    selNoOpptyOnLeadConvertOffOn has changed.
-   selNoOpptyOnLeadConvertOnOff - Organization setup action:
    selNoOpptyOnLeadConvertOnOff has changed.
-   sendCspForUncommonClientsOffOn - Organization setup action:
    sendCspForUncommonClientsOffOn has changed.
-   sentOsPrefOffOn - Organization setup action: sentOsPrefOffOn has changed.
-   showDeveloperConsoleWithWebIdeOffOn - Organization setup action:
    showDeveloperConsoleWithWebIdeOffOn has changed.
-   showDeveloperConsoleWithWebIdeOnOff - Organization setup action:
    showDeveloperConsoleWithWebIdeOnOff has changed.
-   showGeneratedEmailCheckboxOffOn - Organization setup action:
    showGeneratedEmailCheckboxOffOn has changed.
-   showSalesblazerInGuidanceCenterOffOn - Organization setup action:
    showSalesblazerInGuidanceCenterOffOn has changed.
-   siqOrgProvisionedOffOn (Inbox mobile and legacy desktop apps) - Enabled
    sales productivity features that require data to be stored using a public
    cloud provider
-   siqUserBlocklistCreated (Inbox mobile and legacy desktop apps) - Added
    anakin@skywalker.com to user blocklist
-   siqUserBlocklistDeleted (Inbox mobile and legacy desktop apps) - Removed
    anakin@skywalker.com from user blocklist
-   skipAsyncApexValidationOffOn - Organization setup action:
    skipAsyncApexValidationOffOn has changed.
-   skipSFAWhenMFAUILoginOffOn - Organization setup action:
    skipSFAWhenMFAUILoginOffOn has changed.
-   skipSFAWhenMFAUILoginOnOff - Organization setup action:
    skipSFAWhenMFAUILoginOnOff has changed.
-   slackBetaTOSOffOn - Organization setup action: slackBetaTOSOffOn has
    changed.
-   slackRecordChannelsOffOn - Organization setup action:
    slackRecordChannelsOffOn has changed.
-   socialProfilesEnableOffOn - Organization setup action:
    socialProfilesEnableOffOn has changed.
-   socialProfilesEnableOnOff - Organization setup action:
    socialProfilesEnableOnOff has changed.
-   sourceTrackingSandboxesOffOn - Organization setup action:
    sourceTrackingSandboxesOffOn has changed.
-   stackedModalManagerEnabledOffOn - Organization setup action:
    stackedModalManagerEnabledOffOn has changed.
-   standardApprovalsEnabledOffOn - Organization setup action:
    standardApprovalsEnabledOffOn has changed.
-   syncEmailToCoreActivityOffOn - Organization setup action:
    syncEmailToCoreActivityOffOn has changed.
-   tableauPlatformEnabledOffOn - Organization setup action:
    tableauPlatformEnabledOffOn has changed.
-   tableauPlatformEnabledOnOff - Organization setup action:
    tableauPlatformEnabledOnOff has changed.
-   templateEnhancedFolderPrefOffOn - Enable Lightning Email Template Enhanced
    Folder Pref
-   templateEnhancedFolderPrefOnOff - Disable Lightning Email Template Enhanced
    Folder Pref
-   transactableMarketplaceReceivePartnerOffersOffOn (AgentExchange Go-To-Market
    App) - Changed AgentExchange Go-To-Market App Receive Partner Offers from
    off to on
-   transactableMarketplaceReceivePartnerOffersOnOff (AgentExchange Go-To-Market
    App) - Changed AgentExchange Go-To-Market App Receive Partner Offers from on
    to off
-   tspWriteRestrictedOffOn - Organization setup action: tspWriteRestrictedOffOn
    has changed.
-   u2FEnabledOffOn - Organization setup action: u2FEnabledOffOn has changed.
-   unifiedActivitiesForECIOffOn - Organization setup action:
    unifiedActivitiesForECIOffOn has changed.
-   unifiedActivitiesForECIOnOff - Organization setup action:
    unifiedActivitiesForECIOnOff has changed.
-   uoesuloginaccessused - Organization setup action: [Darth Vader, empire.com,
    inc., dvader@empire.com] has changed from {1} to {2}
-   uploadFilesOnAttachmentsOffOn - Organization setup action:
    uploadFilesOnAttachmentsOffOn has changed.
-   uploadFilesOnAttachmentsOnOff - Organization setup action:
    uploadFilesOnAttachmentsOnOff has changed.
-   useApexExceptionEmailOn - Organization setup action: useApexExceptionEmailOn
    has changed.
-   useEmailHeadersForThreadingOffOn - Organization setup action:
    useEmailHeadersForThreadingOffOn has changed.
-   useIntLinkPwdResetPrefOffOn - Organization setup action:
    useIntLinkPwdResetPrefOffOn has changed.
-   useSandboxOrgDomainPrefOffOn - Enabled use of the sandbox org domain
-   useSharingForFlowOrchObjectsOffOn - Organization setup action:
    useSharingForFlowOrchObjectsOffOn has changed.
-   value_ORG_COMM_SVC_PROVIDER_ENABLED - Organization setup action:
    value_ORG_COMM_SVC_PROVIDER_ENABLED has changed from true to false
-   value_RECORDING_FILE_FORMAT - Organization setup action:
    value_RECORDING_FILE_FORMAT has changed from mp3 to mp3
-   value_SENTOS_AUTO_TURN_ON_STATE - Organization setup action:
    value_SENTOS_AUTO_TURN_ON_STATE has changed from SETUP_COMPLETED to SUCCESS
-   value_SENTOS_CRM_ACT_ENABLED - Agentforce Coworker: Whether CRM source
    allows act has changed from false to true
-   value_VIDEO_CONFERENCE_ZOOM_T_O_S - Organization setup action:
    value_VIDEO_CONFERENCE_ZOOM_T_O_S has changed from false to true
-   verifyOn2faRegistrationOffOn - Organization setup action:
    verifyOn2faRegistrationOffOn has changed.
-   verifyOn2faRegistrationOnOff - Organization setup action:
    verifyOn2faRegistrationOnOff has changed.
-   verifyOnEmailChangeOffOn - Organization setup action:
    verifyOnEmailChangeOffOn has changed.
-   verifyOnEmailChangeOnOff - Organization setup action:
    verifyOnEmailChangeOnOff has changed.
-   vertNavThemedIconsEnabledOffOn - Organization setup action:
    vertNavThemedIconsEnabledOffOn has changed.
-   videoConferenceZoomOffOn - Organization setup action:
    videoConferenceZoomOffOn has changed.
-   videoConferenceZoomOnOff - Organization setup action:
    videoConferenceZoomOnOff has changed.
-   workOrdersEnabledOffOn - Organization setup action: workOrdersEnabledOffOn
    has changed.
-   workOrdersEnabledOnOff - Organization setup action: workOrdersEnabledOnOff
    has changed.
-   zeroOIQuantityEnabledOffOn - Organization setup action:
    zeroOIQuantityEnabledOffOn has changed.

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('aCATAcceptedOffOn','aCAutoSendEmailOffOn','accountInspectorPrefOffOn','accountInspectorSetupOffOn','aCTargetAssigneeChangePrefOffOn','adminBlockedSoapLoginOffOn','advancedCMTSecurityOffOn','advancedCMTSecurityOnOff','agentforceFlowAutomationOffOn','agentforceSTDMEnabledOffOn','agentforceSTDMEnabledOnOff','agentHealthMonitoringGAOffOn','agentPlatformEnabledOffOn','agntfrcInteractionExplorerOffOn','agntfrcInteractionExplorerOnOff','aIFeedbackWithDCEnabledOffOn','aIFeedbackWithDCEnabledOnOff','aITrustPIIMaskingEnabledOffOn','alarmResumeSameRunContextOffOn','aLMDevopsCorePrefOffOn','autonomousExperienceOffOn','businessHoursOffOn','bYOLMigrationStatusPrefOffOn','callSummarizationOffOn','cDPEnabledPrefOffOn','changedCFUniqueOffCustom','changedCFUniqueOnCustom','changedOrgWideEmailAddress','chatbotEnabledOffOn','cMSWorkspacesV1CreatePrefOffOn','cMSWorkspacesV1CreatePrefOnOff','codeBuilderOffOn','codeBuilderOnOff','confettiEffectOffOn','configDuringSaleCheckEnabledOffOn','contactInspectorPrefOffOn','contactLeadInspectorSetupOffOn','contactUpdateProfileFLSOffOn','contextualEverywhereEnabledOffOn','conversationPilotPrefOffOn','conversationPilotPrefOnOff','conversationZoomPrefOffOn','conversationZoomPrefOnOff','copilotAnalyticsEnabledOnOff','createIpWhiteList','crossOrgRedirectsEnabledOffOn','crossOrgRedirectsEnabledOnOff','crtSetupLightningUiPrefOffOn','dataCloudReportingPrefOffOn','dataSpacesPlatformSecurityOffOn','dealAgentAutoApproveTasksOffOn','dealAgentAutoApproveTasksOnOff','dealAgentEnabledOffOn','debugFlowAsAnotherUserEnabledOff','debugFlowAsAnotherUserEnabledOn','debugFlowAsAnotherUserOffOn','debugFlowAsAnotherUserOnOff','deferRenderingWorkspacePageOffOn','DELETECallCenter','deleteIpWhiteList','deployEdgeDuringRolloutOffOn','depriveSoqlAccessGuestUserOffOn','depriveSoqlAccessOffOn','diarizationPrefOffOn','diarizationPrefOnOff','diarizationUserDisabled','diarizationUserEnabled','disableParallelApexTestingOffOn','disableSocialProfilesTWOffOn','disableSocialProfilesYTOffOn','disableSocialProfilesYTOnOff','dxGlobalTermsAcceptedOffOn','e360DedicatedUMSOptInOffOn','eACForOpptyScoreOptInOffOn','eCIManualUploadOffOn','eCIManualUploadOnOff','eCIOutOfTheBoxFlowsOffOn','eDCEinsteinFeatureEnabledOffOn','einsteinRAGMonitoringOffOn','empEnblPgmOffOn','Enabled Apply CSP directives for less common browsers in Session Settings.','enablementEnabledOffOn','enablementPartnerPrgmEmailsOffOn','enableOverrideGrantAccessOnOff','enableSIQUserInbox','enhancedUserFieldMaskingOffOn','enhancedUserFieldMaskingOnOff','eventLogGenerationEnabledOffOn','expBundleMetadataPrefOffOn','extensionHostUnrestrictedOffOn','externalRedirectionChange','fastVendorTranscriptOffOn','fastVendorTranscriptOnOff','fedIdCaseInsensitivityEnabled','Fields that display in the Forecasts page opportunity pane','flowBlockAxsToSessionIdOffOn','flowNullPreviousValueFixOffOn','flowsLightningAppOffOn','flowUseApexExceptionEmailOffOn','gaplessTestAutoNumOffOn','gCSCFMigrationMigratedOffOn','genECIOffOn','graphQLApiOrgPrefForGuestUsersOffOn','guidanceCenterAllUsersOffOn','highVelocitySalesPrefOffOn','highVelocitySalesSetupPrefOffOn','inboxUseGraphApiOffOn','inPersonMeetingsOffOn','inPersonMeetingsOnOff','INSERTCallCenter','insightsInTimelineOnOff','inviteCsnUserEnabledOnOff','jSPublicLoggingLibAllowUIOffOn','jSPublicLoggingLibAllowUIOnOff','leadInspectorPrefOffOn','lockerServiceCSPOn','lockerServiceNextControlOn','lockerServiceNextOff','lockerServiceNextOffOn','lockerServiceNextOn','lockerServiceNextOnOff','lWCFileUploadPrefOffOn','mailAppEnabledOffOn','mailAppProductivityEnabledOffOn','manyWhoPreferenceOffOn','ManyWhoReadyOffOn','mFADirectUILoginOptInOffOn','mFADirectUILoginOptInOnOff','multiColumnSortLvOffOn','multiColumnSortRlOffOn','multiLocationFeatureOrgPrefOffOn','multipleCadencesPrefOffOn','multipleSAMLConfigsOffOn','negativeOIQuantityEnabledOffOn','OnlyLLPermUserAllowedChanged','opportunityScorePrefOffOn','optimizerAppEnabledOffOn','optOutEmailForInactiveWebToCaseOffOn','orchestrationInSandboxOffOn','orgWideMergeLeadsOnOff','pipelineInspectionPrefOffOn','pipelineInspectionPrefOnOff','pipelineInspectionSetupPrefOffOn','pipelineInspectorSglRollupOffOn','platformWebIdeOffOn','requireLoginFromOrgDomainOnOff','restrictEmailDomainsEnabledOffOn','restrictEmailDomainsEnabledOnOff','restrictPasswordAuthEnabled','restrictPasswordAuthOffOn','retainloginhintson','rqrEmailChangeConfirmPrefOffOn','rqrEmailChangeConfirmPrefOnOff','rRHInExpAuraSitesPrefOffOn','s1encryptedstoragepref2off','s1encryptedstoragepref2on','s1EncryptedStoragePref2OnOff','salesforceEventsOnlyPrefOffOn','salesforceInboxReadReceiptsOffOn','salesforceInboxReadReceiptsOnOff','salesforceIqOrgBlocklistCreated','salesforceIqOrgBlocklistDeleted','selectNoOpptyOnLeadConvertOffOn','selectNoOpptyOnLeadConvertOnOff','sellerHomePrefOffOn','sellerHomeSetupOffOn','selNoOpptyOnLeadConvertOffOn','selNoOpptyOnLeadConvertOnOff','sendCspForUncommonClientsOffOn','sentOsPrefOffOn','showDeveloperConsoleWithWebIdeOffOn','showDeveloperConsoleWithWebIdeOnOff','showGeneratedEmailCheckboxOffOn','showSalesblazerInGuidanceCenterOffOn','siqOrgProvisionedOffOn','siqUserBlocklistCreated','siqUserBlocklistDeleted','skipAsyncApexValidationOffOn','skipSFAWhenMFAUILoginOffOn','skipSFAWhenMFAUILoginOnOff','slackBetaTOSOffOn','slackRecordChannelsOffOn','socialProfilesEnableOffOn','socialProfilesEnableOnOff','sourceTrackingSandboxesOffOn','stackedModalManagerEnabledOffOn','standardApprovalsEnabledOffOn','syncEmailToCoreActivityOffOn','tableauPlatformEnabledOffOn','tableauPlatformEnabledOnOff','templateEnhancedFolderPrefOffOn','templateEnhancedFolderPrefOnOff','transactableMarketplaceReceivePartnerOffersOffOn','transactableMarketplaceReceivePartnerOffersOnOff','tspWriteRestrictedOffOn','u2FEnabledOffOn','unifiedActivitiesForECIOffOn','unifiedActivitiesForECIOnOff','uoesuloginaccessused','uploadFilesOnAttachmentsOffOn','uploadFilesOnAttachmentsOnOff','useApexExceptionEmailOn','useEmailHeadersForThreadingOffOn','useIntLinkPwdResetPrefOffOn','useSandboxOrgDomainPrefOffOn','useSharingForFlowOrchObjectsOffOn','value_ORG_COMM_SVC_PROVIDER_ENABLED','value_RECORDING_FILE_FORMAT','value_SENTOS_AUTO_TURN_ON_STATE','value_SENTOS_CRM_ACT_ENABLED','value_VIDEO_CONFERENCE_ZOOM_T_O_S','verifyOn2faRegistrationOffOn','verifyOn2faRegistrationOnOff','verifyOnEmailChangeOffOn','verifyOnEmailChangeOnOff','vertNavThemedIconsEnabledOffOn','videoConferenceZoomOffOn','videoConferenceZoomOnOff','workOrdersEnabledOffOn','workOrdersEnabledOnOff','zeroOIQuantityEnabledOffOn')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Password Policies

-   minimumPasswordLifetimeDisable (Password Policies) - Disabled requiring
    minimum password lifetime
-   minimumPasswordLifetimeEnable (Password Policies) - Enabled requiring
    minimum password lifetime
-   obscureSecretAnswerDisable (Password Policies) - Disabled obscuring of
    secret answer
-   obscureSecretAnswerEnable (Password Policies) - Enabled obscuring of secret
    answer
-   passwordcomplexity (Password Policies) - Changed password complexity policy
    from Must include alpha and numeric characters to Must include alpha,
    numeric, and special characters
-   passwordexpiry (Password Policies) - Changed password expiry policy from 90
    days to One year
-   passwordhistory (Password Policies) - Changed password history policy from 3
    passwords remembered to 1 password remembered
-   passwordlockout (Password Policies) - Changed password lockout period policy
    from 15 minutes to 30 minutes
-   passwordmaxinvalid (Password Policies) - Changed password maximum invalid
    attempts policy from 10 to 5
-   passwordminlength (Password Policies) - Changed password minimum length
    policy from 8 characters to 7 characters
-   passwordminlengthForProfile (Password Policies) - Changed profile Sith Lord:
    Changed password minimum length policy from 16 characters to 32 characters
-   passwordquestion (Password Policies) - Changed password question policy from
    Cannot contain password to None
-   selfApiSetPasswordDisable (Password Policies) - Disabled use of API
    setPassword() for self-resets

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('minimumPasswordLifetimeDisable','minimumPasswordLifetimeEnable','obscureSecretAnswerDisable','obscureSecretAnswerEnable','passwordcomplexity','passwordexpiry','passwordhistory','passwordlockout','passwordmaxinvalid','passwordminlength','passwordminlengthForProfile','passwordquestion','selfApiSetPasswordDisable')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Portal

-   AccountPRMEnabled (Partner Relationship Management) - Account Confederacy of
    Independent Systems enabled as a Partner Account
-   CSPAccountDisabled (Customer Portal) - Account Confederacy of Independent
    Systems disabled as a Customer Portal account
-   NetworkMemberGroupAdd (Experiences network Member Group) - Added Sith member
    group to Galactic Empire Community
-   NetworkMemberGroupRemove (Experiences network Member Group) - Removed Sith
    member group from Galactic Empire Community
-   NetworksChangedSendWelcomeEmailOff (Experiences send welcome email pref) -
    Disabled welcome emails for HangarFinder
-   NetworksChangedSendWelcomeEmailOn (Experiences send welcome email pref) -
    Enabled welcome emails for Galactic Empire Community
-   NetworksChangedStatusOff (Experiences network status) - Deactivated
    GalacticEmpire site
-   NetworksChangedStatusOn (Experiences network status) - Activated Galactic
    Empire Community site
-   ootbProfExtUserOpsEnableOffOn - Organization setup action:
    ootbProfExtUserOpsEnableOffOn has changed.
-   ootbProfExtUserOpsEnableOnOff - Organization setup action:
    ootbProfExtUserOpsEnableOnOff has changed.
-   PRMAccountDisabled (Partner Relationship Management) - Account Confederacy
    of Independent Systems disabled as a Partner account
-   sitesRecordReassignOrgPrefOnOff - Organization setup action:
    sitesRecordReassignOrgPrefOnOff has changed.

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('AccountPRMEnabled','CSPAccountDisabled','NetworkMemberGroupAdd','NetworkMemberGroupRemove','NetworksChangedSendWelcomeEmailOff','NetworksChangedSendWelcomeEmailOn','NetworksChangedStatusOff','NetworksChangedStatusOn','ootbProfExtUserOpsEnableOffOn','ootbProfExtUserOpsEnableOnOff','PRMAccountDisabled','sitesRecordReassignOrgPrefOnOff')
ORDER BY CreatedDate DESC LIMIT 1000
```

### SAML Configuration

-   multipleSamlConverted (SAML Configuration) - Converted SAML Configuration as
    Migrated SAML Config
-   multipleSamlEnabled (SAML Configuration) - Enabled Multiple SAML
    Configurations
-   samlEnabled (SAML Configuration) - SAML Enabled
-   samlSsoConfig_audience (SAML Configuration) - Changed Entity Id of Auth0
    SAML from https://galacticempire--uat.sandbox.my.site.com to
    https://galacticempire--uat.sandbox.my.site.com/partners/
-   samlSsoConfig_cert (SAML Configuration) - Uploaded new certificate for
    Migrated SAML Config
-   samlSsoConfig_create (SAML Configuration) - Created SAML Configuration
    Migrated SAML Config
-   samlSsoConfig_delete (SAML Configuration) - Deleted SAML Configuration
    GalacticEmpireRebelsBackdoor
-   samlSsoConfig_issuer (SAML Configuration) - Changed Issuer of Migrated SAML
    Config from exkuGLCFCv7JWbfF9bgj to exkY0xH1wXBtvCYwQBML
-   samlSsoConfig_jitDisabled (SAML Configuration) - Disabled User Provisioning
    for galacticempire_rebels_backdoor
-   samlSsoConfig_jitEnabled (SAML Configuration) - Enabled User Provisioning
    for galacticempire_rebels_backdoor
-   samlSsoConfig_loginUrl (SAML Configuration) - Changed Login URL of Migrated
    SAML Config to
    https://galactic-empire.okta.com/app/salesforce/exkY0xH1wXBtvCYwQBML/sso/saml
-   samlSsoConfig_postBinding (SAML Configuration) - Changed Migrated SAML
    Config V2 to HTTP POST binding
-   samlSsoConfig_redirectBinding (SAML Configuration) - Changed Migrated SAML
    Config V2 to HTTP Redirect binding
-   samlSsoConfig_signCert (SAML Configuration) - Changed Request Signing
    Certificate of galacticempire_rebels_backdoor to galacticempire
-   samlSsoConfig_useConfigSignature - Changed Migrated SAML Config V2 to use
    the selected Request Signature Method for single logout

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('multipleSamlConverted','multipleSamlEnabled','samlEnabled','samlSsoConfig_audience','samlSsoConfig_cert','samlSsoConfig_create','samlSsoConfig_delete','samlSsoConfig_issuer','samlSsoConfig_jitDisabled','samlSsoConfig_jitEnabled','samlSsoConfig_loginUrl','samlSsoConfig_postBinding','samlSsoConfig_redirectBinding','samlSsoConfig_signCert','samlSsoConfig_useConfigSignature')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Sandboxes

-   DeleteSandbox (Sandboxes) - Deleted sandbox, name: Endor, sandboxid:
    07EjmBsp6aT6b6K, sandboxOrgId: 00DmQcvzeE4qs3X, deleted by: 005sj5BbWPDe6wG
-   deleteScratchOrg - Deleted scratch org with ID: "00DTnDHS5NrARAk"
-   deployedchangeset (Inbound Change Sets) - Deployed Change Set: Order 66
-   DiscardSandbox (Sandboxes) - Discarded sandbox, name: Endor, sandboxid:
    07EjmBsp6aT6b6K, sandboxOrgId: null, discarded by: 005sj5BbWPDe6wG
-   InactiveUserSweeperInfo (Sandboxes) - 6 users were frozen in this sandbox
    because they didn't log in within the first 60 days of it being created,
    cloned, or refreshed.
-   SandboxLicenseMatch (Sandboxes) - License match requested, sandboxOrgId:
    00Dq9hewY2gsmhF, requested by: 0052PpCxdC81jGP
-   SandboxLicenseMatchSuccess (Sandboxes) - License match completed,
    sandboxOrgId: 00DRQCeBEF8r5Gp, requested by: 005QZkma5fXCSpf

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('DeleteSandbox','deleteScratchOrg','deployedchangeset','DiscardSandbox','InactiveUserSweeperInfo','SandboxLicenseMatch','SandboxLicenseMatchSuccess')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Security Controls

-   abacRuleCreated (Field Restriction Rule) - Created user rule
    Rule328f676226e236a23e238e3b1c77fc4c011f1bd38f1f34920fbd01f40072e3cf;
    IsActive=true.
-   adddelegatedgroup (Security Controls) - Added new delegated group:
    Confederacy_of_Independent_Systems
-   addedtodelegatedgroup (Security Controls) - Added Geonosis to
    Confederacy_of_Independent_Systems delegated group
-   changeDelegateGroupLoginAccess (Security Controls) - Enabled login access on
    delegated group Confederacy_of_Independent_Systems
-   removedfromdelegatedgroup (Security Controls) - Removed Count Dooku from
    Confederacy_of_Independent_Systems delegated group
-   soapLoginBlockedDormantOrg (User Interface) - Blocked SOAP API login()
    because the org had no recent SOAP API logins
-   updated_policy_rule_version - Record level policies were regenerated
    <a href=/9gZeSXYHewz6WfS>Details</a> status is ACTIVE.
-   value_SECURITY_CONTACT_EMAIL - Security contact email changed from "" to
    {"name":"Darth Vader","email":"darth@vader.com","phone":"+1 555 0100123"}.

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('abacRuleCreated','adddelegatedgroup','addedtodelegatedgroup','changeDelegateGroupLoginAccess','removedfromdelegatedgroup','soapLoginBlockedDormantOrg','updated_policy_rule_version','value_SECURITY_CONTACT_EMAIL')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Session Settings

-   clickjacknoncustomheaderlessoff - Changed clickjack protection for customer
    Visualforce pages with headers disabled attribute from on to off
-   clickjacknoncustomheaderlesson - Changed clickjack protection for customer
    Visualforce pages with headers disabled attribute from off to on
-   clickjacknoncustomoff (Session Settings) - Changed clickjack protection for
    customer Visualforce pages with standard headers attribute from on to off
-   clickjacknoncustomon (Session Settings) - Changed clickjack protection for
    customer Visualforce pages with standard headers attribute from off to on
-   coepHeaderEnabledOffOn - Changed Cross-Origin Embedder Policy from off to on
-   coepHeaderEnabledOnOff - Changed Cross-Origin Embedder Policy from on to off
-   coopHeaderEnabledOffOn - Changed Cross-Origin Opener Policy from off to on
-   coopHeaderEnabledOnOff - Changed Cross-Origin Opener Policy from on to off
-   forcesuloginoff (Session Settings) - Change Relogin After Login-As-User from
    on to off
-   insertAuthSecurityLevel (Session Settings) - Session Security Level for
    Death Star was set to Standard
-   killSessionsOnPwdResetOn - Changed Terminate all of a user’s sessions when
    an admin resets that user’s password from off to on
-   killUISessionsOnPwdResetOffOn - Organization setup action:
    killUISessionsOnPwdResetOffOn has changed.
-   LocalStorageForLogoutUrlOffOn (Session Settings) - Changed Use Local Storage
    for Logout URL from Off to On
-   lockipoff (Session Settings) - Change Lock Session IP from on to off
-   lockipon (Session Settings) - Change Lock Session IP from off to on
-   logoutOnSessionTimeoutoff (Session Settings) - Changed Force Logout on
    Session Timeout from on to off
-   logoutOnSessionTimeouton (Session Settings) - Changed Force Logout on
    Session Timeout from off to on
-   postforsessionson (Session Settings) - Changed Use POST requests for
    cross-domain sessions attribute from off to on
-   requiredSessionLevelForProfile (Session Settings) - Changed profile Admin:
    Changed RequiredSessionLevel Value from None to High Assurance
-   sessiontimeoutForProfile (Session Settings) - Changed profile Droid
    Maintenance: Changed Session Timeout Value from 120 to 240 minutes
-   updateSessionSecurityLevel (Session Settings) - Session Security Level for
    Passwordless Login changed from High Assurance to Standard

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('clickjacknoncustomheaderlessoff','clickjacknoncustomheaderlesson','clickjacknoncustomoff','clickjacknoncustomon','coepHeaderEnabledOffOn','coepHeaderEnabledOnOff','coopHeaderEnabledOffOn','coopHeaderEnabledOnOff','forcesuloginoff','insertAuthSecurityLevel','killSessionsOnPwdResetOn','killUISessionsOnPwdResetOffOn','LocalStorageForLogoutUrlOffOn','lockipoff','lockipon','logoutOnSessionTimeoutoff','logoutOnSessionTimeouton','postforsessionson','requiredSessionLevelForProfile','sessiontimeoutForProfile','updateSessionSecurityLevel')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Transaction Security

-   transactionSecurityPolicyCreatedDisabled (Transaction Security) - Darth
    Vader created a disabled transaction security policy "Block Large Data
    Export".
-   transactionSecurityPolicyCreatedEnabled (Transaction Security) - Darth Vader
    created an enabled transaction security policy "Prevent Large Report
    Download".
-   transactionSecurityPolicyEnabledDisabled (Transaction Security) - Darth
    Vader enabled transaction security policy "Block Large Data Export".
-   transactionSecurityPolicyOffOn - Organization setup action:
    transactionSecurityPolicyOffOn has changed.
-   transactionSecurityPolicyUpdatedFlow (Transaction Security) - Darth Vader
    updated Flow from 301VSvQnHQEunps to 301NXu2LkrkFzcU for transaction
    security policy "Prevent Large Report Download".

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('transactionSecurityPolicyCreatedDisabled','transactionSecurityPolicyCreatedEnabled','transactionSecurityPolicyEnabledDisabled','transactionSecurityPolicyOffOn','transactionSecurityPolicyUpdatedFlow')
ORDER BY CreatedDate DESC LIMIT 1000
```

## Schema

### Big Objects

-   createdBigObj (Big Objects) - Created Big Object: Holocron
-   createdCFBigObjects (Big Objects) - Created custom field Description (Text)
    on Holocrons
-   deletedBigObj (Big Objects) - Deleted Big Object: Holocron
-   hardDeletedBigObj (Big Objects) - Permanently deleted Big Object: Holocron

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('createdBigObj','createdCFBigObjects','deletedBigObj','hardDeletedBigObj')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Custom Fields

-   activatedPicklistValueWithColor (Customize Products) - Activated value
    Blaster to Weapon picklist with color Assigned dynamically
-   activatedPicklistValueWithColorCustom (Custom Objects) - Activated value
    Blaster to Weapon picklist with color Assigned dynamically on Stormtrooper
-   changedCF (Customize Order Items) - Changed label of custom field from
    Spaceship to Battleship
-   changedCF_RSFFilter (Customize Accounts) - Changed filter of rollup summary
    field Planets in the Empire
-   changedCF_RSFFilterCustom (Custom Objects) - Changed filter of rollup
    summary field Planets in the Empire custom field on Galaxies
-   changedCFCustom (Custom Objects) - Changed label of custom field on
    Lightsaber from Owner to
-   changedCFDefault - Changed default value for Is Padawan custom field from
    Checked to Unchecked
-   changedCFDefaultCustom (Custom Objects) - Changed default value for Credit
    Margin custom field on Quotes from Checked to Unchecked
-   changedCFDefaultFormula
-   changedCFDefaultFormulaCustom (Custom Metadata Types) - Changed default
    value for Light Saber Color custom field on Jedi from "Green" to null
-   changedCFDevName (Customize Opportunities) - Changed field name of Sith Lord
    custom field from Jedi_Master to Sith_Lord
-   changedCFDevNameCustom (Custom Metadata Types) - Changed field name of Sith
    Lord custom field on Character from Jedi_Master to Sith_Lord
-   changedCFFieldHelp (Customize Opportunities) - Changed help text of
    Affiliation custom field
-   changedCFFieldHelpCustom (Custom Objects) - Changed help text of Share with
    Hutts custom field on Quotes
-   changedCFFormula (Customize Order Items) - Changed formula of
    Lightsaber_Color custom field from "IF(ISPICKVAL(Affiliation**c, "Jedi"),
    "Blue", "Red")" to "IF(ISPICKVAL(Affiliation**c, "Jedi"), "Green", "Red")"
-   changedCFFormulaCustom (Custom Objects) - Changed formula of
    Lightsaber_Color custom field from "IF(ISPICKVAL(Affiliation**c, "Jedi"),
    "Blue", "Red")" to "IF(ISPICKVAL(Affiliation**c, "Jedi"), "Green", "Red")"
-   changedCFLength (Customize Opportunities) - Changed length of Ship
    restriction background custom field from 32768 to 4000
-   changedCFLengthCustom (Custom Objects) - Changed length of Battleship Name
    custom field on Battleship from 16 to 32
-   changedCFLineCustom (Custom Objects) - Changed # of visible lines for
    Commander Notes custom field on Death Star from 3 to 4
-   changedCFOptionOffOn (Customize Opportunities) - The custom field option
    Required for Lightsaber has changed from off to on
-   changedCFOptionOffOnCustom (Custom Objects) - The custom field option
    Required for Lightsaber on object Character has changed from off to on
-   changedCFOptionOnOff (Customize Opportunities) - The custom field option
    Required for Lightsaber has changed from on to off
-   changedCFOptionOnOffCustom (Custom Objects) - The custom field option
    Required on object Lightsaber has changed from on to off
-   changedCFScale (Customize Opportunities) - Changed decimal places for Max
    Speed custom field from 0 to 2
-   changedCFScaleCustom (Custom Objects) - Changed decimal places for Max Speed
    custom field on Battleship from 0 to 2
-   changedCFType (Customize Campaigns) - Changed field type of Lightsaber
    custom field from Text to Picklist
-   changedCFTypeCustom (Custom Objects) - Changed field type of Lightsaber
    Color custom field on Lightsaber from Text to Picklist
-   changedCFTypeFormula - Changed field type of Lightsaber Color custom formula
    field from Percent to Number
-   changedCFTypeFormulaCustom (Custom Objects) - Changed field type of
    Lightsaber Color custom formula field on Lightsaber from Percent to Number
-   changedCFUniqueOn (Customize Accounts) - Changed unique flag of Battleship
    Factory ID custom field from off to on
-   changedCustEntMaskFromNull (Custom Objects) - Changed record name display
    format for custom object Death Star from blank to DS-{0000}
-   createdCF (Customize Accounts) - Created custom field: Light Saber Color
    (Piklist)
-   createdCF_RSF (Customize Opportunities) - Created roll up summary field:
    Planets in the Empire (count)
-   createdCF_RSFCustom (Custom Objects) - Created roll up summary field Planets
    in the Empire (count) on Galactic Empire
-   createdCFAutoNumCustom (Custom Objects) - Created Mission Number custom
    field (Auto Number: Starting from Roll-Up Summary) on Missions
-   createdCFCustom (Custom Objects) - Created custom field Color (Picklist) on
    Light Saber
-   createdCFFormula (Customize Opportunities) - Created custom formula field:
    Affiliation (Text)
-   createdCFFormulaCustom (Custom Objects) - Created custom formula field
    IsPadawan (Checkbox) on Jedi
-   createdCFLookup (Customize Opportunities) - Created custom lookup
    relationship Padawan (Jedi)
-   createdCFLookupCustom (Custom Metadata Types) - Created custom lookup
    relationship Approver (User) on Death Star Visit
-   createdCFMasterDetailCustom (Custom Objects) - Created master-detail field:
    Padawan (Jedi) on Jedi
-   createdDependency (Field Dependencies) - Created dependency for "Force
    Alignment" controlled by "Force Affinity" on object Jedi Trial
-   dataClassificationNewField (Data Classification) - Set Field Usage to Active
    for the Lightsaber field on Jedi\_\_c
-   dataClassificationUpdate (Data Classification) - Changed the Data Owner
    metadata field from None to None for the Type field on Opportunity
-   deactivatePicklistValueWithColor (Global Value Sets) - Deactivated value
    Blaster from Weapon picklist with color Assigned dynamically
-   deactivatePicklistValueWithColorCustom (Custom Objects) - Deactivated value
    Blaster from Weapon picklist with color Assigned dynamically on Stormtrooper
-   deletedCF (Customize Leads) - Deleted custom field Jedi Master
-   deletedCFCustom (Custom Objects) - Deleted custom field Jedi Master from
    Jedi
-   entity_history_field_tracked (Track Field History) - Track History for Order
    field Opportunity on
-   entity_history_field_untracked (Track Field History) - Track History for
    Order field Opportunity off
-   feed_field_tracked (Feed Tracking) - Feed Tracking for Stormtrooper field
    Blaster on
-   feed_field_untracked (Feed Tracking) - Feed Tracking for Stormtrooper field
    Blaster off
-   filteredLookupActivate (Customize Opportunities) - Activated Lookup Filter
    for Padawan
-   filteredLookupCreate (Customize Opportunities) - Added Lookup Filter to
    Padawan
-   filteredLookupCreateNewField (Customize Opportunities) - Set Lookup Filter
    Error Message for Padawan to Sith cannot be a Padawan.
-   filteredLookupDeactivate (Customize Opportunities) - Deactivated Lookup
    Filter for Padawan
-   filteredLookupDelete (Customize Opportunities) - Deleted Lookup Filter from
    Cantina Account
-   filteredLookupEdit (Customize Opportunities) - Changed Lookup Filter Error
    Message for Capital Planet from Value does not exist to Value does not match
    filter criteria
-   filteredLookupOptional (Customize Opportunities) - Set lookup Filter for
    Padawan to optional
-   filteredLookupRequired (Customize Opportunities) - Set lookup Filter for
    Padawan to required
-   hardDeletedCF (Customize Accounts) - Permanently deleted custom field
    Battleship
-   hardDeletedCFCustom (Custom Objects) - Permanently deleted custom field
    Lightsaber from Jedi
-   removedDependency (Field Dependencies) - Removed dependency for "Force
    Alignment" controlled by "Force Affinity" on object Jedi Trial
-   undeletedCF (Customize Order Items) - Undeleted custom field Jedi Master
-   undeletedCFCustom (Custom Objects) - Undeleted custom field Credit Margin
    from Quotes
-   updatedDependency (Field Dependencies) - Updated dependency rules for "Force
    Alignment" controlled by "Force Affinity" on object Jedi Trial

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('activatedPicklistValueWithColor','activatedPicklistValueWithColorCustom','changedCF','changedCF_RSFFilter','changedCF_RSFFilterCustom','changedCFCustom','changedCFDefault','changedCFDefaultCustom','changedCFDefaultFormula','changedCFDefaultFormulaCustom','changedCFDevName','changedCFDevNameCustom','changedCFFieldHelp','changedCFFieldHelpCustom','changedCFFormula','changedCFFormulaCustom','changedCFLength','changedCFLengthCustom','changedCFLineCustom','changedCFOptionOffOn','changedCFOptionOffOnCustom','changedCFOptionOnOff','changedCFOptionOnOffCustom','changedCFScale','changedCFScaleCustom','changedCFType','changedCFTypeCustom','changedCFTypeFormula','changedCFTypeFormulaCustom','changedCFUniqueOn','changedCustEntMaskFromNull','createdCF','createdCF_RSF','createdCF_RSFCustom','createdCFAutoNumCustom','createdCFCustom','createdCFFormula','createdCFFormulaCustom','createdCFLookup','createdCFLookupCustom','createdCFMasterDetailCustom','createdDependency','dataClassificationNewField','dataClassificationUpdate','deactivatePicklistValueWithColor','deactivatePicklistValueWithColorCustom','deletedCF','deletedCFCustom','entity_history_field_tracked','entity_history_field_untracked','feed_field_tracked','feed_field_untracked','filteredLookupActivate','filteredLookupCreate','filteredLookupCreateNewField','filteredLookupDeactivate','filteredLookupDelete','filteredLookupEdit','filteredLookupOptional','filteredLookupRequired','hardDeletedCF','hardDeletedCFCustom','removedDependency','undeletedCF','undeletedCFCustom','updatedDependency')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Custom Metadata

-   changedCustMdTypeLabel (Custom Metadata Types) - Changed label for custom
    metadata type from Hyperdrive_Configuration to Hyperdrive Configuration
-   changedCustMdTypeToProtected (Custom Metadata Types) - Changed Death Star
    Settings from public to protected
-   changedFieldManageabilityCustom (Custom Metadata Types) - Changed field
    manageability of Star Wars Character from Upgradable to Subscriber editable
-   createdCustMdType (Custom Metadata Types) - Created custom metadata type:
    Star Wars Character
-   deletedCustMdType (Custom Metadata Types) - Deleted custom metadata type:
    Star Wars Character
-   hardDeletedCustMdType - Deleted custom metadata type: Star Wars Character
-   setupEntityObjectCreated (Star Wars Characters) - Anakin Skywalker was
    created
-   setupEntityObjectDeleted (Opportunity Stage Numbers) - Anakin Skywalker was
    deleted
-   setupEntityObjectFieldUpdated (Star Wars Characters) - Anakin Skywalker:
    Affiliation has changed from Jedi to Sith

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('changedCustMdTypeLabel','changedCustMdTypeToProtected','changedFieldManageabilityCustom','createdCustMdType','deletedCustMdType','hardDeletedCustMdType','setupEntityObjectCreated','setupEntityObjectDeleted','setupEntityObjectFieldUpdated')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Custom Objects

-   activateRecordType (Customize Opportunities) - Activated record type:
    Imperial Sales
-   activateRecordTypeCustom (Custom Objects) - Activated record type: Mission
    Imperial Sales on Missions
-   add_external_id (Company Information) - Created external identifier
    designation: Account.Battleship Factory ID
-   changeDataCaptureCreatedWithChannel (Change Data Capture) - Added Change
    Data Capture entity User to channel ChangeEvents
-   changeDataCaptureDeletedWithChannel (Change Data Capture) - Removed Change
    Data Capture entity EmailMessage from channel ChangeEvents
-   changedCustEntActivityOn (Custom Objects) - Changed Track Activities setting
    for custom object Stormtrooper from off to on
-   changedCustEntDeployment (Custom Objects) - Changed deployment status of
    custom object Battleship from In Development to Deployed
-   changedCustEntLabel (Custom Objects) - Changed label for custom object from
    Death Star to Death Star 2
-   changedCustEntMask (Custom Objects) - Changed record name display format for
    custom object Bounty from Bounty-{000000} to B-{000000}
-   changedCustEntName (Custom Objects) - Changed object name of Death Star 2
    custom object from Death_Star to Death_Star_2
-   changedCustEntRecName (Custom Objects) - Changed record name of custom
    object Droid from Droid Name to Droid Serial Number
-   changedCustEntRptOff (Custom Objects) - Changed Enable Reports setting for
    custom object Battleship from on to off
-   changedCustEntRptOn (Custom Objects) - Changed Enable Reports setting for
    custom object Battleship from off to on
-   changedCustEntSearchIndexingOn (Custom Objects) - Changed Search Indexing
    setting for custom object Stormtrooper from off to on
-   changedCustEntTypeAutoNum (Custom Objects) - Changed record name data type
    of custom object Hangar Utility to Auto Number (Starting from 0)
-   createdCustEnt (Custom Objects) - Created custom object: Battleship
-   createdFieldSet (Customize Assets) - Created Field Set Line Editor on Quote
-   createdRecordTypeCustom (Custom Objects) - Created record type: Stormtrooper
    on Trooper
-   deactivateRecordType (Customize Opportunities) - Deactivated record type:
    Imperial Sales
-   deactivateRecordTypeCustom (Custom Objects) - Deactivated record type:
    Mission Imperial Sales on Missions
-   delete_external_id (Company Information) - Dropped external identifier
    designation: Account.Battleship Factory ID
-   deletedCustEnt (Custom Objects) - Deleted custom object: Battleship
-   deletedFieldSet (Customize Cases) - Deleted Field Set Holonet Popover Fields
    on Case
-   feed_entity_untracked (Feed Tracking) - Feed Tracking for Asset off
-   hardDeletedCustEnt - Permanently deleted custom object: Battleship
-   updatedFieldSet (Custom Objects) - Changed Field Set Line Editor on Quote

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('activateRecordType','activateRecordTypeCustom','add_external_id','changeDataCaptureCreatedWithChannel','changeDataCaptureDeletedWithChannel','changedCustEntActivityOn','changedCustEntDeployment','changedCustEntLabel','changedCustEntMask','changedCustEntName','changedCustEntRecName','changedCustEntRptOff','changedCustEntRptOn','changedCustEntSearchIndexingOn','changedCustEntTypeAutoNum','createdCustEnt','createdFieldSet','createdRecordTypeCustom','deactivateRecordType','deactivateRecordTypeCustom','delete_external_id','deletedCustEnt','deletedFieldSet','feed_entity_untracked','hardDeletedCustEnt','updatedFieldSet')
ORDER BY CreatedDate DESC LIMIT 1000
```

### External Objects

-   hardDeletedExtObj (External Objects) - Permanently deleted external object:
    DeathStar
-   xdsDelete (External Objects) - Deleted Datajourney external data source:
    Death Star

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('hardDeletedExtObj','xdsDelete')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Picklists

-   changedPicklist (Customize Opportunities) - Changed Affiliation picklist
    value from Republic to Galactic Empire
-   changedPicklistCustom (Custom Objects) - Changed Affiliation picklist value
    on Droids from Republic to Galactic Empire
-   changedPicklistDefault (Customize Opportunities) - Changed Affiliation
    picklist default value from Republic to none
-   changedPicklistDefaultCustom (Custom Objects) - Changed Affiliation picklist
    default value on Droids from Republic to none
-   changedPicklistPromote (Customize Products) - Promoted picklist field Kyber
    Crystal to new global value set Crystals
-   changedPicklistPromoteCustom (Custom Objects) - Promoted picklist field
    Planets on Galaxy to new global value set Planets
-   changedPicklistReplace (Customize Opportunities) - Replaced Affiliation
    picklist value from Republic to Galactic Empire
-   changedPicklistSort (Customize Opportunities) - Reordered Weapon picklist
-   changedPicklistSortCustom (Custom Objects) - Reordered Weapon picklist on
    Stormtrooper
-   changedPicklistValueApiName (Customize Opportunities) - Changed Affiliation
    picklist value's API name from Republic to Galactic Empire
-   changedPicklistValueApiNameCustom (Custom Objects) - Changed Affiliation
    picklist value on Droids from Republic to Galactic Empire
-   changedPicklistWithColor - Changed Stage picklist value Prospecting color
    from #a845dc to #993399
-   changedRecordTypePicklist (Customize Contracts) - Changed picklist mapping
    for Fleet Type picklist of record type Supply Contract
-   changedRecordTypePicklistCustom (Custom Objects) - Changed picklist mapping
    for Target Planet picklist of record type Hyperdrive Attribute on Hyperdrive
    Attributes
-   changedUniPickDevName (Global Value Sets) - Changed name of Planets in the
    System global picklist from Planets to Planets_in_the_System
-   changedUniPicklist (Global Value Sets) - Changed label of global picklist
    from Planets to Planets in the System
-   createdPicklistWithColor (Customize Opportunities) - Added value Blaster to
    Weapon picklist with color Assigned dynamically
-   createdPicklistWithColorCustom (Custom Objects) - Added value Blaster to
    Weapon picklist with color Assigned dynamically on Stormtrooper
-   createGlobalPicklist (Global Value Sets) - Created global picklist : Planets
    in the System
-   deletedGlobalPicklist (Global Value Sets) - Deleted global picklist :
    Planets in the System
-   deletedPicklistMapWithColor (Customize Accounts) - Deleted value Blaster
    with color Assigned dynamically from Weapon picklist and replaced with value
    Bowcaster
-   deletedPicklistMapWithColorCustom (Custom Objects) - Deleted value Blaster
    with color Assigned dynamically from Weapon picklist on Stormtrooper and
    replaced with value Bowcaster
-   deletedPicklistWithColor (Customize Opportunities) - Deleted value Bowcaster
    from Weapon picklist with color Assigned dynamically
-   deletedPicklistWithColorCustom (Custom Objects) - Deleted value Bowcaster
    from Weapon picklist with color Assigned dynamically on Stormtrooper
-   hardDeletedGlobalPicklist (Global Value Sets) - Permanently deleted global
    picklist : Status

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('changedPicklist','changedPicklistCustom','changedPicklistDefault','changedPicklistDefaultCustom','changedPicklistPromote','changedPicklistPromoteCustom','changedPicklistReplace','changedPicklistSort','changedPicklistSortCustom','changedPicklistValueApiName','changedPicklistValueApiNameCustom','changedPicklistWithColor','changedRecordTypePicklist','changedRecordTypePicklistCustom','changedUniPickDevName','changedUniPicklist','createdPicklistWithColor','createdPicklistWithColorCustom','createGlobalPicklist','deletedGlobalPicklist','deletedPicklistMapWithColor','deletedPicklistMapWithColorCustom','deletedPicklistWithColor','deletedPicklistWithColorCustom','hardDeletedGlobalPicklist')
ORDER BY CreatedDate DESC LIMIT 1000
```

## Data Management

### Case Feeds

-   value_CASE_FEEDS_JOB_STATUS - Case Feeds Job Status
-   value_CASE_FEEDS_PROCESSING_STATE - Case Feeds Processing State

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('value_CASE_FEEDS_JOB_STATUS','value_CASE_FEEDS_PROCESSING_STATE')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Data Governance

-   insertTagAssignment (Data Governance) - Data Governance: created assignment
    from tag Observability.Agentforce to Platform Schema Definition
    AiAgentAction

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('insertTagAssignment')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Einstein

-   activatedmobileconfig (Mobile Administration) - Activated Lightning Sync
    Configuration Holonet Configuration
-   activitySyncEngineEnabledOffOn - Enabled Einstein Activity Capture
-   autoAssociateEventsEnabled (Mobile Administration) - Einstein Activity
    Capture configuration "Test" was saved with Relate synced events to
    Salesforce records enabled.
-   automatedEmailFilterOffOn - Einstein Activity Capture automated email
    filtering was disabled
-   ci_createdNew (Einstein Email Insights) - Created a new custom insight:
    Rebel Alliance
-   ci_updatedCUnknown (Einstein Email Insights) - Organization setup action:
    [Rebel Spy Mentioned] has changed.
-   configProfileAssignment (Mobile Administration) - Einstein Activity Capture
    configuration "Holonet Configuration" was saved with 3 profiles.
-   configUserAssignment (Mobile Administration) - Einstein Activity Capture
    configuration "Holonet Configuration" was saved with 42 users.
-   createdmobileconfiguration (Mobile Administration) - Created Lightning Sync
    Configuration: Test
-   deactivatedmobileconfig (Mobile Administration) - Deactivated Lightning Sync
    Configuration Test
-   deletedmobileconfiguration (Mobile Administration) - Deleted Lightning Sync
    Configuration: Test
-   dSThresholdNotificationOffOn - Einstein Activity Capture configuration: Data
    Source Threshold Notification was turned on.
-   eACForEveryonePrefOffOn - Turned on Activity Sharing with Non–Einstein
    Activity Capture Users setting.
-   eCIAutoOpptyMatchingPrefOffOn - Einstein Conversation Insights
    configuration: Turn On Related Record Matching was turned on.
-   eCIAutoOpptyMatchingPrefOnOff - Einstein Conversation Insights
    configuration: Turn On Related Record Matching was turned off.
-   emailCaptureEnabled (Mobile Administration) - Einstein Activity Capture
    configuration "Holonet Configuration" was saved with Emails enabled.
-   emailStreamPrefOffOn (Inbox mobile and legacy desktop apps) - Enabled
    Einstein Activity Capture
-   enableSIQUserNonEAC (Inbox mobile and legacy desktop apps) - Enabled
    Einstein Activity Capture activity sharing for user: Sith Lord
-   removeDeletedEventsEnabled (Mobile Administration) - Einstein Activity
    Capture configuration "Test" was saved with Remove deleted events enabled.
-   s2XEnableOffOn - Enabled Lightning Sync or Einstein Activity Capture
-   sensitiveEmailFilterOffOn - Einstein Activity Capture sensitive email
    filtering was disabled.
-   syncDirectionContactUpdated (Mobile Administration) - Einstein Activity
    Capture configuration "Holonet Configuration" was saved with the contact
    direction of Don't sync.
-   syncDirectionEventUpdated (Mobile Administration) - Einstein Activity
    Capture configuration "Holonet Configuration" was saved with the event
    direction of Google to Salesforce.
-   syncEventSeriesDisabled (Mobile Administration) - Einstein Activity Capture
    configuration "Test" was saved with Sync recurring event series disabled.
-   syncPrivateEventsDisabled (Mobile Administration) - Einstein Activity
    Capture configuration "Test" was saved with Sync private events disabled.

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('activatedmobileconfig','activitySyncEngineEnabledOffOn','autoAssociateEventsEnabled','automatedEmailFilterOffOn','ci_createdNew','ci_updatedCUnknown','configProfileAssignment','configUserAssignment','createdmobileconfiguration','deactivatedmobileconfig','deletedmobileconfiguration','dSThresholdNotificationOffOn','eACForEveryonePrefOffOn','eCIAutoOpptyMatchingPrefOffOn','eCIAutoOpptyMatchingPrefOnOff','emailCaptureEnabled','emailStreamPrefOffOn','enableSIQUserNonEAC','removeDeletedEventsEnabled','s2XEnableOffOn','sensitiveEmailFilterOffOn','syncDirectionContactUpdated','syncDirectionEventUpdated','syncEventSeriesDisabled','syncPrivateEventsDisabled')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Historical Trending

-   HistoricalTrendingEntityDeleted (Customize Historical Entity Trending) -
    Historical Trending for Droid Upgrade Request deleted
-   HistoricalTrendingEntityTracked (Customize Historical Entity Trending) -
    Historical Trending for Droid Upgrade Request on
-   HistoricalTrendingEntityUnTracked (Customize Historical Entity Trending) -
    Historical Trending for Droid Upgrade Request off
-   HistoricalTrendingFieldDeleted - Historical Trending for Droid Upgrade
    Request field 00Nbwh6CCDjsSbH deleted
-   HistoricalTrendingFieldTracked (Customize Historical Field Trending) -
    Historical for Droid Upgrade Request field 00Nbwh6CCDjsSbH on
-   HistoricalTrendingFieldUnTracked (Customize Historical Field Trending) -
    Historical Trending for Droid Upgrade Request field 00Nbwh6CCDjsSbH off
-   HistoricalTrendingFilterChanged (Customize Historical Entity Trending) -
    Historical data filter for Droid Upgrade Request changed
-   HistoricalTrendingFilterDeleted (Customize Historical Entity Trending) -
    Historical data filter for Droid Upgrade Request deleted

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('HistoricalTrendingEntityDeleted','HistoricalTrendingEntityTracked','HistoricalTrendingEntityUnTracked','HistoricalTrendingFieldDeleted','HistoricalTrendingFieldTracked','HistoricalTrendingFieldUnTracked','HistoricalTrendingFilterChanged','HistoricalTrendingFilterDeleted')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Mass Utility

-   accountteamreassign (Data Management) - Used mass account team reassign
    utility
-   accounttransfer (Data Management) - Used mass account transfer utility
-   emptiedAdminRecycleBin (Data Management) - Emptied 25596 record(s) from the
    organization's Recycle Bin
-   emptiedUserRecycleBin (Data Management) - Emptied 15 record(s) from the
    Recycle Bin
-   forceRecalc_RSFField (Customize Orders) - the RSF field Planets in the
    Empire has been re-calculated
-   forceRecalc_RSFFieldCustom (Custom Objects) - the RSF field Planets in the
    Empire for Accounts has been re-calculated
-   opportunityteamreassign (Data Management) - Used mass opportunity team
    reassign utility

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('accountteamreassign','accounttransfer','emptiedAdminRecycleBin','emptiedUserRecycleBin','forceRecalc_RSFField','forceRecalc_RSFFieldCustom','opportunityteamreassign')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Matching and Duplicate Rules

-   activatedMatchRule (Matching Rule) - Droid matching rule, Droid Serial
    Number Matching Rule, activating by Darth Vader
-   changedDuplicateFilter (Duplicate Rule) - For duplicate rule Standard
    Duplicate Rule for Accounts, changed evaluation criteria.
-   changedDuplicateRule (Duplicate Rule) - For the Account duplicate rule Droid
    Serial Number, changed "Active" from "true" to "false"
-   changedDuplicateRuleMatchRule (Duplicate Rule) - For duplicate rule Standard
    Duplicate Rule for Accounts Extended, changed matching rules.
-   changedMatchRule (Matching Rule) - For matching rule Standard Account
    Matching Rule, changed Advanced Logic from null to 1 AND 2
-   createdDuplicateRule (Duplicate Rule) - Created new 01I7NWeS3hRbn6q
    duplicate rule "Droid Serial Number". Set "Record-Level Security" to
    "Enforce sharing rules"
-   createdMatchRule (Matching Rule) - Created new Account matching rule
    Standard Account Matching Rule
-   createdMatchRuleItem (Matching Rule) - For matching rule Standard Account
    Matching Rule, added matching criteria where matching method is Exact, the
    field is Website and match blank fields is "Does Not Match If Null"
-   setMatchEngine (Matching Rule) - For matching rule Standard Account Matching
    Rule, matching engine set to Fuzzy Match Engine.

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('activatedMatchRule','changedDuplicateFilter','changedDuplicateRule','changedDuplicateRuleMatchRule','changedMatchRule','createdDuplicateRule','createdMatchRule','createdMatchRuleItem','setMatchEngine')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Miscellaneous

-   changedCleanRule (Data Integration Rule) - For Data Integration Rule
    Geocodes for the Address field of Address, changed "Current Status" from
    "Inactive" to "Active"
-   createdqueue (Data Management) - Created Queue Death Star Escalations
-   deletedqueue (Data Management) - Deleted Queue Death Star Escalations
-   deletedReportJob (Reporting Snapshots) - Deleted reporting snapshot Planets
-   export (Data Export) - Requested an export
-   leadassrule (Customize Leads) - Changed Lead Assignment Rule New Default
    Rule
-   ParallelJobAbort (Background Jobs) - Job abort initiated: PkChunked Scrutiny
-   queueMembership (Data Management) - Changed membership for Queue Death Star
    Escalations
-   updatedqueue (Data Management) - Updated Queue Death Star Escalations:
    Changed Name from Death Star Requests to Death Star Escalations

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('changedCleanRule','createdqueue','deletedqueue','deletedReportJob','export','leadassrule','ParallelJobAbort','queueMembership','updatedqueue')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Sharing Defaults

-   defaultCustomEntityAccess (Sharing Defaults) - Changed default internal
    access for Galactic Sector from Public Read Only to Public Read/Write
-   defaultCustomEntityExtAccess (Sharing Defaults) - Changed default external
    access for Stormtrooper from Public Read Only to Private
-   extAccessChanged (Sharing Defaults) - Changed default external access for
    User from Public Read Only to Private
-   intAccessChanged (Sharing Defaults) - Changed default internal access for
    Holocall from Private to Public Read Only
-   NetworkMemberAccessOffOn (Sharing Defaults) - Changed Site User Visibility
    from off to on
-   NetworkMemberAccessOnOff (Sharing Defaults) - Changed Site User Visibility
    from on to off
-   owdExternalUpdateStartedForEntity (Sharing Defaults) - Started default
    external access update for Stormtrooper from Public Read Only to Private
-   owdInternalUpdateStartedForEntity (Sharing Defaults) - Started default
    internal access update for Galactic Sector from Public Read Only to Public
    Read/Write
-   owdUpdateFinished (Sharing Defaults) - Finished Organization-Wide Defaults
    update
-   owdUpdateStarted (Sharing Defaults) - Started Organization-Wide Defaults
    update

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('defaultCustomEntityAccess','defaultCustomEntityExtAccess','extAccessChanged','intAccessChanged','NetworkMemberAccessOffOn','NetworkMemberAccessOnOff','owdExternalUpdateStartedForEntity','owdInternalUpdateStartedForEntity','owdUpdateFinished','owdUpdateStarted')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Sharing Rules

-   createdCustRowCause (Sharing Rules) - Created sharing type: Mission Team
    Member for object : Mission
-   defaultpbkaccess (Sharing Defaults) - Changed default internal access for
    price book from Public Read Only to Public Read/Write
-   deleteRoleSharingRuleCascade (Sharing Rules) - Cascade deleted Opportunity
    Owner Rule Outer Rim due to deletion of role Outer Rim Moff
-   deleteSharingRule (Sharing Rules) - Deleted Opportunity Owner Sharing Rule
    Outer Rim
-   externalSharingModelEnabled (Sharing Defaults) - Enabled External Sharing
    Model
-   insertSharingRule (Sharing Rules) - Created Opportunity Owner Sharing Rule
    Outer Rim
-   insertSharingRuleWithPrincipals (Sharing Rules) - Created Account
    Criteria-Based Sharing Rule Outer Rim Access, shared with Public Group Outer
    Rim (ORIM)
-   noChildImplicitEnabled (Sharing Rules) - Enabled faster account sharing
    recalculation by not storing contact implicit child shares
-   recalcSharingRuleComplete (Sharing Rules) - Completed sharing rule
    recalculation: Account
-   recalcSharingRuleStart (Sharing Rules) - Initiated sharing rule
    recalculation: Opportunity
-   recalcSingleSharingRuleComplete (Sharing Rules) - Completed Opportunity
    Owner Rule recalculation: Outer Rim
-   recalcSingleSharingRuleStart (Sharing Rules) - Initiated Opportunity Owner
    Rule recalculation: Outer Rim
-   secureGuestUserRecordAccessEnabled (Sharing Defaults) - Enabled Secure Guest
    User Record Access
-   updateSharingRule (Sharing Rules) - Updated Opportunity Criteria-Based
    Sharing Rule Owned By Army: Changed Name from Owned By Navy to Owned By
    Army, DeveloperName from Owned_By_Navy to Owned_By_Army
-   updateSharingRuleWithPrincipals (Sharing Rules) - Updated Account
    Criteria-Based Sharing Rule All Except Hidden, shared with All Internal
    Users: Changed Criteria from ((Account: Account.TextName not equal to
    HIDDEN) AND (Account: Owner Subdivision does not contain Outer Rim)) OR
    ((Account: Type equals Smuggler,Bounty Hunter) AND (Account: Owner
    Subdivision does not contain Outer Rim)) OR ((Account: Vertical not equal to
    Imperial Navy) AND (Account: Sub-vertical not equal to
    Stormtroopers,Sith,Clone Troopers,Death Star Crew)) to (((Account:
    Account.TextName not equal to HIDDEN) AND (Account: Owner Subdivision does
    not contain Outer Rim)) OR ((Account: Type equals Smuggler,Bounty Hunter)
    AND (Account: Owner Subdivision does not contain Outer Rim)) OR ((Account:
    Vertical not equal to Imperial Navy) AND (Account: Sub-vertical not equal to
    Stormtroopers,Sith,Clone Troopers,Death Star Crew)) ...

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('createdCustRowCause','defaultpbkaccess','deleteRoleSharingRuleCascade','deleteSharingRule','externalSharingModelEnabled','insertSharingRule','insertSharingRuleWithPrincipals','noChildImplicitEnabled','recalcSharingRuleComplete','recalcSharingRuleStart','recalcSingleSharingRuleComplete','recalcSingleSharingRuleStart','secureGuestUserRecordAccessEnabled','updateSharingRule','updateSharingRuleWithPrincipals')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Sharing Sets

-   insertLpuAccessMapping (Sharing Sets) - Created access mapping for sharing
    set 0H27KnJprECbAyv on 01IaLjnArH9NK4y with access
    Contact.ReportsTo=Owner.Contact(Public Read/Write)
-   insertSharingSets (Sharing Sets) - Created sharing set Stormtroopers
    (0H27KnJprECbAyv )
-   updateLpuAccessMapping (Sharing Sets) - Updated access mapping for sharing
    set 0H27KnJprECbAyv on 01IaLjnArH9NK4y. Changed UserField from
    Contact.ReportsTo to Contact.00NAk31LVze1y6a, Field from Owner.Contact to
    Owner.Account
-   updateProfileMapping (Sharing Sets) - Updated sharing set 0H27KnJprECbAyv
    with profiles 00eQxR7yL0ZkJt6
-   updateSharingSets (Sharing Sets) - Updated sharing set Stormtroopers
    (0H27KnJprECbAyv )

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('insertLpuAccessMapping','insertSharingSets','updateLpuAccessMapping','updateProfileMapping','updateSharingSets')
ORDER BY CreatedDate DESC LIMIT 1000
```

## UI

### Apps, Tabs and Pages

-   changedCustEntTabMotif (Custom Tabs) - Changed style of Death Star custom
    object tab from Boat to Leaf
-   changedCustomTabField (Custom Tabs) - Changed Label of custom Lightning Page
    tab Death Star from DeathStar to Death Star 2
-   changedCustWebTabURL (Custom Tabs) - Changed link URL for Death Star
    Position custom web tab from https://death-star.com/coordinates to
    https://death-star.com/position
-   changedFlexiPage (Lightning Pages) - Changed Lightning Page: Death Star
-   changedTabSetTabs (Custom Apps) - Changed tabs of custom app Death Star
-   createdCustEntTab (Custom Tabs) - Created custom object tab: Death Star
-   createdCustomTab (Custom Tabs) - Created custom Lightning Component tab:
    Death Star Controls
-   createdFlexiPage (Lightning Pages) - Created Lightning Page: Death Star
-   createdTabSet (Custom Apps) - Created custom app Death Star
-   deletedCustEntTab (Custom Tabs) - Deleted custom object tab: Death Star
-   deletedCustomTab (Custom Tabs) - Deleted custom Lightning Component tab:
    Death Star
-   deletedCustWebTab (Custom Tabs) - Deleted custom web tab: Death Star Portal
-   deletedFlexiPage (Lightning Pages) - Deleted Lightning Page: Death Star
-   deletedTabSet (Custom Apps) - Deleted custom app Death Star
-   renamedtab (Rename Tabs and Labels) - Install Processor Log: Changed tab
    name from インストールプロセッサログ to インストールプロセッサーログ

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('changedCustEntTabMotif','changedCustomTabField','changedCustWebTabURL','changedFlexiPage','changedTabSetTabs','createdCustEntTab','createdCustomTab','createdFlexiPage','createdTabSet','deletedCustEntTab','deletedCustomTab','deletedCustWebTab','deletedFlexiPage','deletedTabSet','renamedtab')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Layouts

-   accountlayout (Customize Accounts) - Changed Account page layout Account
    Layout
-   activitylayout (Customize Activities) - Changed Activity page layout Task
    Layout
-   addedFieldToCompactLayout (Custom Objects) - Added Name field to Death_Star
    Compact Layout on Death Star
-   assetlayout (Customize Assets) - Changed Asset page layout Asset Layout
-   campaignlayout (Customize Campaigns) - Changed Campaign page layout Campaign
    Layout
-   caselayout (Customize Cases) - Changed Cases page layout Imperial Support
    Page Layout 2.0
-   contactlayout (Customize Contacts) - Changed Contact page layout Contact
    Layout
-   contractlayout (Customize Contracts) - Changed Contract page layout Contract
    Layout
-   createdaccountlayout (Customize Accounts) - Created Account page layout
    Account page - Imperial Senate
-   createdCompactLayout (Custom Objects) - Created Compact Layout Planet on
    Planet
-   createdcontactlayout (Customize Contacts) - Created Contact page layout
    Contact page Stormtrooper
-   createdcustentlayout (Custom Objects) - Created Planet page layout Death
    Star Layout
-   createdorderlayout (Customize Orders) - Created Order page layout Order
    Layout - Imperial Senate
-   createdproductlayout (Customize Products) - Created Product page layout
    Product Layout - Imperial Senate
-   custentlayout (Custom Objects) - Changed Planet page layout Death Star
    Layout
-   custmdtypelayout (Custom Metadata Types) - Changed Star Wars Character page
    layout Star Wars Character Layout
-   deletedaccountlayout (Customize Accounts) - Deleted Account page layout
    Republic Manager Layout
-   deletedcontactlayout (Customize Contacts) - Deleted Contact page layout
    Republic Contact Layout
-   deletedcustentlayout (Custom Objects) - Deleted Planet page layout Death
    Star Layout
-   deletedopplayout (Customize Opportunities) - Deleted Opportunity page layout
    Hutt Deal Registration - Direct Partner
-   leadlayout (Customize Leads) - Changed Lead page layout Lead
-   oppitemlayout (Customize Opportunity Products) - Changed Opportunity Product
    page layout Opportunity Product Layout - Imperial Navy
-   opplayout (Customize Opportunities) - Changed Opportunity page layout
    Opportunity Layout
-   orderlayout (Customize Orders) - Changed Order page layout Order Layout
-   productlayout (Customize Products) - Changed Product page layout Product
    Layout
-   removedFieldOnCompactLayout (Custom Objects) - Removed 00NDKzvtMzYbvrS field
    from Death_Star Compact Layout on Death Star
-   savedlistlayoutAccount (Customize Accounts) - Changed Account search layout
    Lookup Phone Dialogs
-   savedlistlayoutCase (Customize Cases) - Changed Case search layout Search
    Results
-   savedlistlayoutCustomObject (Custom Objects) - Changed Quote search layout
    Search Results
-   savedlistlayoutOpportunity (Customize Opportunities) - Changed Opportunity
    search layout List View
-   updatedCompactLayoutMapping (Customize Opportunities) - Weapon Compact
    Layout for Blaster Rifle record type was changed from System Default to
    Inherit from Primary
-   updatedDefaultCompactLayoutMapping (Custom Objects) - Weapon primary Compact
    Layout was changed from System Default to Weapon
-   userlayout (Customize Users) - Changed User page layout User Layout
-   wolayout (Customize Work Orders) - Changed Work Order page layout Hyperdrive
    Install Work Order

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('accountlayout','activitylayout','addedFieldToCompactLayout','assetlayout','campaignlayout','caselayout','contactlayout','contractlayout','createdaccountlayout','createdCompactLayout','createdcontactlayout','createdcustentlayout','createdorderlayout','createdproductlayout','custentlayout','custmdtypelayout','deletedaccountlayout','deletedcontactlayout','deletedcustentlayout','deletedopplayout','leadlayout','oppitemlayout','opplayout','orderlayout','productlayout','removedFieldOnCompactLayout','savedlistlayoutAccount','savedlistlayoutCase','savedlistlayoutCustomObject','savedlistlayoutOpportunity','updatedCompactLayoutMapping','updatedDefaultCompactLayoutMapping','userlayout','wolayout')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Lightning Components

-   changedAuraComponent (Lightning Components) - Changed DeathStarPanel Aura
    Component
-   changedLightningWebComponent (Lightning Components) - Changed
    deathStarTargetLookup Lightning Web Component
-   createdAuraComponent (Lightning Components) - Created DeathStarPanel Aura
    Component
-   createdLightningWebComponent (Lightning Components) - Created
    deathStarTargetLookup Lightning Web Component
-   deletedAuraComponent (Lightning Components) - Deleted DeathStarPanel Aura
    Component
-   deletedLightningWebComponent (Lightning Components) - Deleted
    deathStarTargetLookup Lightning Web Component

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('changedAuraComponent','changedLightningWebComponent','createdAuraComponent','createdLightningWebComponent','deletedAuraComponent','deletedLightningWebComponent')
ORDER BY CreatedDate DESC LIMIT 1000
```

### Links, Buttons and Actions

-   changedActionOverrideContent (Customize Accounts) - Changed View standard
    button override content from Account_Record_Page_Imperial_Navy to null
-   changedCustLinkBehavior (Customize Cases) - Changed Activate_Superlaser
    button or link behavior from Display in existing window without sidebar or
    header to Display in existing window with sidebar
-   changedCustLinkContent (Customize Opportunities) - Changed
    Death_Star_Position button or link content
-   changedCustLinkContentCustom
-   changedCustLinkContentCustomPageItem
-   changedCustLinkContentSource (Customize Cases) - Changed Death_Star_Position
    button or link content source from Visualforce Page to URL
-   changedCustLinkContentSourceCustom (Custom Objects) - Changed
    Add_Change_Sector button or link content source on Contract Licenses from
    Visualforce Page to URL
-   changedCustLinkContentSourceCustomPageItem
-   changedCustLinkDisplayType - Changed Death_Star_Position button or link
    display type from Detail Page Button to Detail Page Link
-   changedCustLinkDisplayTypeCustom (Custom Objects) - Changed Galactic_Empire
    button or link display type on Quotes from Detail Page Link to Detail Page
    Button
-   changedCustLinkLabel (Customize Opportunities) - Changed Death_Star_Position
    button or link label from Death Star Coordinates to Death Star Position
-   changedCustLinkLabelCustom (Custom Objects) - Changed Activate_Superlaser
    button or link label on DeathStar from Activate_Superlaser (beta) to
    Activate_Superlaser
-   changedCustLinkLabelCustomPageItem
-   changedQuickActionDefaultFormulaCustom (Customize Opportunities) - Changed
    Send_Email Action predefined formula value for RelationId on Opportunity
    from Opportunity.ds**Contact**c to Opportunity.Holocall_Contact\_\_c
-   changedQuickActionLabelCustom (Customize Cases) - Changed
    Activate_Superlaser Action label on DeathStar from Activate Laser to
    Activate Superlaser
-   changedQuickActionLayout (Customize Opportunities) - Changed Action Layout
    for action: Activate_Superlaser
-   changedQuickActionLayoutGlobal (Global Actions) - Changed Action Layout for
    action: Activate_Superlaser
-   createdActionOverride - Added standard button override: View (Lightning Page
    null)
-   createdActionOverrideCustom (Custom Objects) - Added standard button
    override on Quote Lines: View (Lightning Page null)
-   createdCustLink - Created custom button or link: Character_Promoted (List
    Button)
-   createdCustLinkCustom (Custom Objects) - Created custom button or link on
    DeathStar: Death_Star_Position (Detail Page Button)
-   createdCustLinkCustomPageItem (Customize Home) - Created home page custom
    link: Activate_Superlaser (Detail Page Link)
-   createdQuickAction (Global Actions) - Created Action: Activate_Superlaser
-   createdQuickActionCustom (Global Actions) - Created Action on DeathStar:
    Activate_Superlaser
-   createdQuickActionDefaultCustom (Customize Opportunities) - Created
    Send_Email Action default value on Opportunity: Send_Email
-   deletedActionOverride - Reset standard button override:
    AddAccountDefaultTeam
-   deletedActionOverrideCustom (Custom Objects) - Reset standard button
    override on Battleship: Edit
-   deletedCustLink (Customize Cases) - Deleted custom button or link:
    Death_Star_Position
-   deletedCustLinkCustom (Custom Objects) - Deleted custom button or link on
    DeathStar: Death_Star_Position
-   deletedCustLinkCustomPageItem (Customize Home) - Deleted home page custom
    link: Death_Star_Position
-   deletedQuickAction (Global Actions) - Deleted Action: Activate_Superlaser
-   deletedQuickActionCustom (Customize Cases) - Deleted Action on DeathStar:
    Activate_Superlaser
-   deletedQuickActionDefaultCustom (Customize Opportunities) - Deleted
    Send_Email Action on Opportunity: CcAddress

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('changedActionOverrideContent','changedCustLinkBehavior','changedCustLinkContent','changedCustLinkContentCustom','changedCustLinkContentCustomPageItem','changedCustLinkContentSource','changedCustLinkContentSourceCustom','changedCustLinkContentSourceCustomPageItem','changedCustLinkDisplayType','changedCustLinkDisplayTypeCustom','changedCustLinkLabel','changedCustLinkLabelCustom','changedCustLinkLabelCustomPageItem','changedQuickActionDefaultFormulaCustom','changedQuickActionLabelCustom','changedQuickActionLayout','changedQuickActionLayoutGlobal','createdActionOverride','createdActionOverrideCustom','createdCustLink','createdCustLinkCustom','createdCustLinkCustomPageItem','createdQuickAction','createdQuickActionCustom','createdQuickActionDefaultCustom','deletedActionOverride','deletedActionOverrideCustom','deletedCustLink','deletedCustLinkCustom','deletedCustLinkCustomPageItem','deletedQuickAction','deletedQuickActionCustom','deletedQuickActionDefaultCustom')
ORDER BY CreatedDate DESC LIMIT 1000
```

## Data Cloud

### CRMA

-   crmaDataflowDeleted (CRMA) - Deleted CRMA Dataflow 02KVM2eZgBqJMy6
    ExternalFileDataflow06VM3vsPu71R1As9bk

```
SELECT CreatedDate, CreatedById, CreatedBy.Username, Action, Display, Section, DelegateUser
FROM SetupAuditTrail
WHERE Action IN ('crmaDataflowDeleted')
ORDER BY CreatedDate DESC LIMIT 1000
```

<!-- referencestop -->
