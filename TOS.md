# Terms of Service Addendum — SSO Account-Linking

This applies to any app ("App") that connects to our SSO Account-Linking API to log players in.

## 1. Who this applies to

This is about what happens on the **second or later app start** — after the player has already linked their account once, and your App has something saved from that first link.

There are two ways to handle it:

- **Option A:** SSO code (saved locally) → resolve to UUID via the API → log in using the UUID on your servers. *Not covered by this rule.*
- **Option B:** UUID (saved directly, no code involved) → log in using the UUID on your servers. *Covered by this rule.*

If your App re-resolves the code every time (Option A), you don't need to do anything extra — the user is already protected, because they can regenerate or lock their code at any time to cut off access.

This addendum only applies if your App skips that step and logs in directly with a saved **UUID** (Option B).

## 2. What you have to tell your users

If your App saves the UUID, you must clearly tell users:

1. You're storing a permanent ID for their account, not their SSO code.
2. Regenerating or locking their SSO code will **not** remove your App's access — the UUID keeps working regardless.
3. How they can unlink their account or ask you to delete their stored UUID.

## 3. Where to tell them

Say this in two places:
- Your app's privacy policy / terms of service, and
- Right when they first link their account — a short note on that screen is enough.

### Example wording you can use:

> "After you link your account, we save your player ID so you don't have to enter your SSO code again. Changing your SSO code later won't disconnect us. You can unlink your account anytime via [option/contact]."

## 4. Why this matters

Normally, users can revoke an app's access just by regenerating their code. But if an app stores the UUID instead, that trick stops working — so users need to be told clearly, and given another way to disconnect.

## 5. If you don't follow this

Apps that store the UUID without telling users properly can have their API access suspended or revoked.