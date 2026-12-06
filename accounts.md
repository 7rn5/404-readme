# Account and UUID guide

## Link a Minecraft account

1. Sign in to your 404 website account.
2. Find **Minecraft accounts** in the account panel.
3. Enter the Minecraft Java username (MCID), then select **Add Minecraft account**.
4. The account service looks up the official profile and resolves its UUID. The profile is saved only after the server accepts the request.

## Limits and duplicate protection

- One 404 account can store **a maximum of two Minecraft Java accounts**.
- One Minecraft UUID can be linked to **only one 404 account**.
- The server checks the resolved UUID, and the database independently enforces uniqueness and the two-account limit.
- You can remove a linked profile from the account panel. After removal, that UUID may be linked to another 404 account.

## Minecraft login

The mod uses the active Minecraft Java session. The account service asks Minecraft Services to verify the session and obtains the UUID from the returned profile. A client-supplied UUID alone is not sufficient.

If the session is invalid, the profile cannot be verified, or the UUID is not linked to the 404 account, authentication is denied.

## AI eligibility

AI is available only when all of the following are true:

- The active Minecraft Java session can be verified.
- The verified UUID is linked to an active 404 account.
- The account has an active **Ultimate** or **Dev** plan.

The check is performed by the account service for every AI request. Knowing the AI service address does not grant access.

## Dev account management

Dev users can inspect and manage linked Minecraft profiles for eligible non-Dev accounts from the account administration panel. The two-profile limit and global UUID uniqueness rules also apply to Dev actions. Dev accounts and the current administrator account cannot be edited through that panel.
