# Connecting a family app

This is the pattern I use when a family app supports native OIDC. The example is a recipes app (I use Mealie). The same steps apply to any app with a real OIDC client.

## In Authentik

1. Create a provider and an application. The application slug becomes part of the well-known URL, for example `https://auth.example.com/application/o/recipes/.well-known/openid-configuration`.
2. Add the app's redirect URLs, for example `https://recipes.example.com/login`.
3. If the app reads group membership, add the scope mapping that sends an `entitlements` claim. Authentik's default name for this is "OAuth Mapping: Application Entitlements".
4. Create two groups in Authentik, such as `app-users` and `app-admins`. Bind the family group to the users group. Bind the recovery admin account to the admins group.
5. Leave the built-in Authentik admin account in place for recovery.

## In the app

- Turn OIDC on only after a local admin login still works. That is the break-glass path. Don't auto-redirect to Authentik until you've signed in from a browser and from the phone client.
- Sign-up in the app stays off. Only people Authentik admits should get in.
- Put the client id in the environment. Put the client secret in a file, not in git.

A minimal set of settings looks like this:

```bash
OIDC_AUTH_ENABLED=true
OIDC_PROVIDER_NAME=authentik
OIDC_CONFIGURATION_URL=https://auth.example.com/application/o/recipes/.well-known/openid-configuration
OIDC_CLIENT_ID=
# OIDC_CLIENT_SECRET lives in a file, not here
OIDC_USER_GROUP=app-users
OIDC_ADMIN_GROUP=app-admins
OIDC_AUTO_REDIRECT=false
ALLOW_PASSWORD_LOGIN=true
ALLOW_SIGNUP=false
```

## Two gotchas I hit

**`email_verified` can be false.** Authentik's default email mapping can send `email_verified: false` even for a social login you trust. One app refused those logins. Because sign-up was already off, and only Authentik-bound users can use OIDC, it was safe to stop requiring the claim in that app. Check the app's logs before you loosen anything else.

**Group claims don't always assign a household or tenant.** In the recipes app I run, new OIDC users get a default group and household from the app itself. The Authentik groups only decide whether someone may log in, and whether they are an admin. If you need per-household assignment from a claim, check that the app actually supports it. Many don't.

## Rollback

Set `OIDC_AUTH_ENABLED=false` in the app and redeploy. Local password login should still work. Leave the Authentik application in place until you are sure you don't need it.

## Test before you call it done

A browser login proves nothing about phone clients. Test from the native app, on a device that has never signed in, over cellular. If it fails and the app logs are silent, a gate in front of the hostname is usually the cause, not the app.
