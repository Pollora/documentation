# Login Security (Portcullis)

[`pollora/portcullis`](https://github.com/Pollora/portcullis) protects the WordPress login: a hidden login address, brute-force protection, account enumeration protection and, from 2.3, two-factor authentication (with passkeys from 2.5, and signing in with a passkey alone from 2.7). It runs on Pollora, on a classic WordPress and on Bedrock.

## Install

```bash
composer require pollora/portcullis
```

Nothing to register. Brute-force and enumeration protection are on at once; the hidden login waits for `PORTCULLIS_LOGIN_SLUG`, and two-factor authentication for `PORTCULLIS_2FA`.

Requirements: PHP 8.3, and `ext-sodium` for two-factor authentication.

## Turn two-factor authentication on

Set the encryption key **before anyone enrols**:

```dotenv
PORTCULLIS_SECRET=        # 32 random characters or more
```

Without it, authenticator keys are encrypted with a key derived from the WordPress keys and salts: rotating those, or copying the database to an installation with other keys, breaks every enrolment. Recovery codes keep working.

Then, in `config/pollora/portcullis.php`:

```php
return [
    'two_factor' => [
        'enabled' => true,
        'require_roles' => ['administrator'],
        'grace_days' => 14,          // days they can put it off, from their first sign-in
        'methods' => ['totp', 'passkey'], // add 'email' to allow codes by email
        'trusted_devices_days' => 0, // days a browser can be trusted, 90 at most
    ],
];
```

Outside Pollora, define the same array as the `PORTCULLIS_CONFIG` constant. Each setting can also come from a constant or an environment variable:

| Setting | Variable | Default |
| --- | --- | --- |
| `enabled` | `PORTCULLIS_2FA` | off |
| `require_roles` | `PORTCULLIS_2FA_REQUIRE_ROLES` | none |
| `grace_days` | `PORTCULLIS_2FA_GRACE_DAYS` | 14 |
| `methods` | `PORTCULLIS_2FA_METHODS` | authenticator app, recovery codes and passkeys |
| `trusted_devices_days` | `PORTCULLIS_2FA_TRUSTED_DAYS` | 0 (never) |
| `passwordless` | `PORTCULLIS_PASSWORDLESS` | off (from 2.7: see [Signing in with a passkey alone](#signing-in-with-a-passkey-alone)) |

The first place that has a setting wins: environment, then file, then what was saved from the screen. `PORTCULLIS_2FA=false` therefore turns the second step off whatever else says.

## The settings screen

**Settings › Secure login** (in the network administration on a multisite) saves what the environment and the file leave open, and shows the rest locked. It also shows how many of the accounts concerned are protected, lists who is missing and sends them a reminder.

- Nobody can require a second factor for their own role before having one.
- A change that lowers the protection asks the person saving for their code, or their password when they have no second factor.
- From 2.6, passkeys cannot be turned off here while accounts sign in with passkeys alone: see [Passkeys alone](#passkeys-alone).
- From 2.7, the switch **Allow signing in with a passkey alone** turns on [signing in without a password](#signing-in-with-a-passkey-alone), and asks for the same proof as lowering the protection does.

## What people see

An account with a second factor gets **no session** before passing it. An account of a required role is walked through the setup at sign-in: scan a QR code, confirm, keep ten recovery codes. From 2.6, it can choose a passkey there instead of the app. Everyone can manage theirs on `wp-login.php?action=portcullis_security`, linked from the profile.

Application passwords keep working over REST and XML-RPC; the main password of a protected account is refused there.

## Passkeys

From 2.5, an account that already has a second factor can add passkeys on its security screen: a fingerprint, a face or a device PIN then confirms its sign-in, with a button next to the code field. The code keeps working, and stays the way in for browsers that cannot use passkeys.

From 2.6, a passkey can also be the first second factor of an account: **Use a passkey** is offered next to the authenticator app in the setup at sign-in, and on the security screen after the password. Ten recovery codes come with it, for when the passkey is lost: as with an app, they are shown before a session opens, and the other sessions end. The account then signs in with its passkeys alone.

They need the WebAuthn library and a site served over HTTPS under a domain name (or `localhost`):

```bash
composer require web-auth/webauthn-lib
```

They are allowed as long as `methods` is not set; once it is, list `passkey` in it. **Settings › Secure login** has a switch for them, and says when they are allowed but cannot work here.

- Adding or removing a passkey asks for a code. Adding one signs the other sessions out, forgets the trusted browsers and emails the owner.
- The person is always verified by the authenticator, each challenge answers once, and a key whose counter goes back (a sign that it was copied) is refused. A refused passkey counts like a wrong code.
- Keys belong to the host of `wp-login.php`. To share them with the other subdomains of a domain, set `PORTCULLIS_PASSKEY_DOMAIN=example.com`, before anyone adds one: changing it later leaves the keys made before unusable.
- `wp portcullis 2fa status <user>` lists the passkeys of an account; `reset` removes them with the rest.

## Passkeys alone

From 2.6, an account with a passkey of the site's domain can keep only its passkeys: **Keep only my passkeys** on its security screen removes the authenticator app, the codes by email or the method a plugin added, after the same confirmation. Its recovery codes are kept; when none is left, new ones are made and shown.

- At sign-in, and in the overlay shown when a session expires, the account is offered its passkeys, or a recovery code.
- Removing its last passkey turns two-factor authentication off, which a role that requires it refuses.
- `wp portcullis 2fa status <user>` shows it as "Passkeys only".

Passkeys taken out of `methods` are offered to nobody, not even these accounts. So **Settings › Secure login** refuses to turn passkeys off while they exist, and names up to five of them. Each can set up an authenticator app first, or an administrator can run `wp portcullis 2fa reset <login>`. Settings written in the file or the environment are not refused: when they leave passkeys out (for instance `PORTCULLIS_2FA_METHODS` without `passkey`), or when passkeys are allowed but cannot work, the settings screen names those accounts in a notice instead.

Moving the site to another domain, or changing `PORTCULLIS_PASSKEY_DOMAIN`, has the same effect: the passkeys made before no longer answer. Such an account reads "Your passkeys cannot be used on this site at the moment" at sign-in, and gets in with a recovery code only, until it sets up an authenticator app or is reset.

## Signing in with a passkey alone

From 2.7, a passkey can open the login screen by itself: no username, no password and no code. A passkey that verifies the person (a fingerprint, a face or a device PIN) is two factors in one gesture, so nothing more is asked after it. It is off by default, and needs two-factor authentication on with passkeys among its methods. Turn it on in one of these places, the first that has it winning:

```php
// config/pollora/portcullis.php
return [
    'two_factor' => [
        'enabled' => true,
        'passwordless' => true,
    ],
];
```

- the constant or environment variable `PORTCULLIS_PASSWORDLESS=true`, which locks the switch on the screen;
- the `passwordless` key of the `two_factor` section of the file;
- the **Allow signing in with a passkey alone** switch in **Settings › Secure login**, which is refused while two-factor authentication is off or passkeys are not allowed;
- `wp portcullis passwordless on`, `off` or `status` from a terminal. No code is asked there, and a constant or a file that fixes the setting is not overridden.

The login screen then shows **Sign in with a passkey** under the form, and browsers that can suggest passkeys do so from the login field. The password keeps working: the setting adds a way in, it does not remove one.

- Only passkeys the authenticator keeps itself work this way (so-called discoverable passkeys). From 2.7 a passkey records whether its authenticator keeps it itself. One that says it does not is refused here, and passkeys added earlier, which recorded nothing, are accepted.
- The account is found from the handle the passkey carries. Wrong answers are counted like wrong codes, and by address.
- The page holds no challenge. Its script asks for one, and each address is given 30 per 10 minutes at most. Addresses are counted behind `PORTCULLIS_TRUSTED_PROXIES`, and those of `PORTCULLIS_ALLOWLIST` are not counted. **Behind a reverse proxy or a CDN, list it in `PORTCULLIS_TRUSTED_PROXIES` first**: otherwise every visitor shares one quota, and anyone can use it up.
- An account that keeps only its passkeys is no longer spared the second step on a trusted browser: its passkey signs it in by itself, and its password alone opens nothing.
- Plugins that refuse accounts on `wp_authenticate_user` still can, and only `wp-login.php`, posted to, reads a passkey answer: XML-RPC, REST and AJAX do not.
- **Tools › Site Health** has a test for it. It says when it is on but cannot work (two-factor authentication off, passkeys not allowed, no WebAuthn library, no HTTPS under a domain name), and when a reverse proxy has not been listed. The settings screen shows the same notices.
- The way out is the same as for passkeys alone: a recovery code, then `wp portcullis passwordless off` or `wp portcullis 2fa reset <login>`.

## What it does not cover

- Code that opens a session itself with `wp_set_auth_cookie()` (single sign-on, social login, magic links, WooCommerce registration and checkout) is not asked for a code. After a password reset, no session is opened for an account that owes one.
- From 2.7, **Lost your password?** answers the same for an account that exists and one that does not (it is sent to "check your email"), under `PORTCULLIS_GENERIC_LOGIN_ERRORS`, on by default.
- Code that only checks a password, such as `Auth::once()` or `Auth::validate()`, is satisfied by the password outside XML-RPC, REST and AJAX. Do not grant access on that check alone.

## Multisite

The requirement follows the roles an account holds on **any** site of the network, and super administrators count as administrators.

## Locked out

```bash
wp portcullis 2fa status <user>   # what the account has set up
wp portcullis 2fa unlock <user>   # after too many wrong codes
wp portcullis 2fa reset <user>    # lost phone and recovery codes: back to the password alone
```

## Coming from the Two Factor plugin

Authenticator keys and backup codes are taken over: nobody sets anything up again. **Settings › Secure login** offers the same once the second step is on.

```bash
wp portcullis 2fa import --dry-run   # says who can be taken over, writes nothing
wp portcullis 2fa import
wp plugin deactivate two-factor
```

Sign in to check, then delete the plugin, which erases the keys it kept unencrypted. Deleting it **before** importing loses them.

- Accounts that only received codes by email keep receiving them.
- Accounts with nothing but backup codes, or a method of another plugin, cannot be taken over: the command names them and fails.
- The plugin tolerates a phone clock two minutes off, Portcullis thirty seconds.
- Required roles are not a setting of the plugin: set `require_roles`.

## Adding a method

A plugin or a theme can add a second factor proven by something typed into one field (a code by SMS, a hardware token): implement `Pollora\Portcullis\Port\Out\SecondFactorMethod`, register it with the `pollora/portcullis/second_factor_methods` filter, then **name it in `methods`** to offer it. The [README](https://github.com/Pollora/portcullis#adding-a-method) has a complete example.

## Asking from your own code

`Pollora\Portcullis\TwoFactor` answers questions about the second factor and changes nothing: `isEnabled()`, `isEnrolled($userId)`, `requiredRoles()`, `isRequiredFor($userId)` and `setupUrl()`. From 2.5, `Pollora\Portcullis\AccountEnumeration::isProtected()` says whether visitors are kept from listing the accounts: false when Portcullis is switched off or `PORTCULLIS_HIDE_ACCOUNTS` is. The actions `pollora/portcullis/second_factor_passed` and `pollora/portcullis/second_factor_failed` report what happens at the second step, for a journal or an alert. From 2.7.1, signing in with a passkey alone fires `pollora/portcullis/second_factor_passed` too, with the account and the method `passkey` (the second factor was the passkey itself), so a journal sees every sign-in that passed a second factor. A listener that throws does not break the sign-in. From 2.8, a passkey refused on that sign-in fires `pollora/portcullis/second_factor_failed` with the account and the method `passkey` as a second argument, when the key is one of the account's; a key nobody knows names no account and fires nothing. Nobody typed the password there, so a listener must not read this event as "someone had the password" when the method is `passkey`.

## Going further

Hidden login, brute-force thresholds, trusted proxies, account enumeration and the hooks are described in the [README](https://github.com/Pollora/portcullis#readme).
