# Login Security (Portcullis)

[`pollora/portcullis`](https://github.com/Pollora/portcullis) protects the WordPress login: a hidden login address, brute-force protection, account enumeration protection and, from 2.3, two-factor authentication (with passkeys from 2.5). It runs on Pollora, on a classic WordPress and on Bedrock.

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

The first place that has a setting wins: environment, then file, then what was saved from the screen. `PORTCULLIS_2FA=false` therefore turns the second step off whatever else says.

## The settings screen

**Settings › Secure login** (in the network administration on a multisite) saves what the environment and the file leave open, and shows the rest locked. It also shows how many of the accounts concerned are protected, lists who is missing and sends them a reminder.

- Nobody can require a second factor for their own role before having one.
- A change that lowers the protection asks the person saving for their code, or their password when they have no second factor.

## What people see

An account with a second factor gets **no session** before passing it. An account of a required role is walked through the setup at sign-in: scan a QR code, confirm, keep ten recovery codes. Everyone can manage theirs on `wp-login.php?action=portcullis_security`, linked from the profile.

Application passwords keep working over REST and XML-RPC; the main password of a protected account is refused there.

## Passkeys

From 2.5, an account that already has a second factor can add passkeys on its security screen: a fingerprint, a face or a device PIN then confirms its sign-in, with a button next to the code field. The code keeps working, and stays the way in for browsers that cannot use passkeys.

They need the WebAuthn library and a site served over HTTPS under a domain name (or `localhost`):

```bash
composer require web-auth/webauthn-lib
```

They are allowed as long as `methods` is not set; once it is, list `passkey` in it. **Settings › Secure login** has a switch for them, and says when they are allowed but cannot work here.

- Adding or removing a passkey asks for a code. Adding one signs the other sessions out, forgets the trusted browsers and emails the owner.
- The person is always verified by the authenticator, each challenge answers once, and a key whose counter goes back (a sign that it was copied) is refused. A refused passkey counts like a wrong code.
- Keys belong to the host of `wp-login.php`. To share them with the other subdomains of a domain, set `PORTCULLIS_PASSKEY_DOMAIN=example.com`, before anyone adds one: changing it later leaves the keys made before unusable.
- `wp portcullis 2fa status <user>` lists the passkeys of an account; `reset` removes them with the rest.

## What it does not cover

- Code that opens a session itself with `wp_set_auth_cookie()` (single sign-on, social login, magic links, WooCommerce registration and checkout) is not asked for a code. After a password reset, no session is opened for an account that owes one.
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

`Pollora\Portcullis\TwoFactor` answers questions about the second factor and changes nothing: `isEnabled()`, `isEnrolled($userId)`, `requiredRoles()`, `isRequiredFor($userId)` and `setupUrl()`. From 2.5, `Pollora\Portcullis\AccountEnumeration::isProtected()` says whether visitors are kept from listing the accounts: false when Portcullis is switched off or `PORTCULLIS_HIDE_ACCOUNTS` is. The actions `pollora/portcullis/second_factor_passed` and `pollora/portcullis/second_factor_failed` report what happens at the second step, for a journal or an alert.

## Going further

Hidden login, brute-force thresholds, trusted proxies, account enumeration and the hooks are described in the [README](https://github.com/Pollora/portcullis#readme).
