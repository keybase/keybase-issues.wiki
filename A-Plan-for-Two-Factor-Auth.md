## Current implementation:

As announced in the blog entry [Keybase's New Key Model](https://keybase.io/blog/keybase-new-key-model) the new key model doubles as two-factor authentication: For authentication you need the device-key (that normally should only on one machine per key) **and** the passphrase with which the key is encrypted.

-----

## Out of date
... according to @oconnor663 ([source](https://github.com/keybase/keybase-issues/issues/808#issuecomment-123740368))

> We're not working on 2fac directly right now, and that wiki article is kind of out of date. [...]
>
> So long story short, we will end up with something that looks a lot like 2fac, but it will probably not involve Google Authenticator.

-----

There's been a lot of interest in 2FA (see [#77](https://github.com/keybase/keybase-issues/issues/77) and [#347](https://github.com/keybase/keybase-issues/issues/347)). We've been thinking about how best to do this, since our authentication process is different from most other sites.

## How Keybase Authentication Works

We've detailed the keybase authentication statement in our [API docs](https://keybase.io/__/api-docs/1.0), but here is a quick summary:

1. The user's client asks the server for the user's _salt_ and a short-lived _login_session_ token, which we can think of as a random-challenge token.
1. The server replies
1. The user's client prompts the user for the user's password; call it _p_
1. The user's client computes _c_ = **scrypt**(_salt_,_p_), computes the substring _k_ = _c_[192:224], then computes _h_ = **HMAC**(_k_,_login_session_), and sends _h_ to the server.
1. The server computes _h_ as well (it knows _k_ since the user gave it to the server on signup), and checks equality.
1. If equal, the server sends back a session token.

Keybase reserves the bytes _c_[0:192] as key-material for encrypting secret keys (if users choose that option).  Therefore, these bytes are never to be shared with the server or anyone else.

## Goals and Limitations of 2FA

2FA protocols cannot protect the user from a malicious server; rather they depend upon honest server participation.  But they are useful for protecting a user against password loss and theft.  If Bob uses his keybase password on LinkedIn, and Mallory steals LinkedIn's password database, 2FA gives Bob extra security --- Mallory still needs Bob's 2FA device or token to establish a session with Keybase's servers. 

Note that if Mallory ever got her hands on Bob's encrypted secret key, she could decrypt it because she knows Bob's password; 2FA isn't involved in the encryption or decryption of Bob's secret key.  Similarly, if Mallory installs a rootkit/keylogger on Bob's machine, 2FA won't offer much protection.  Mallory can MITM Bob's authentication session and recover his secret key.

## Proposed 2FA Protocol

The only change in the login protocol is in Steps 4 and 5:

* Step 4. The user's client prompts for the user's 2FA token; call it _a_; it computes _c_ and _k_ as before; then computes _h_ = **HMAC**((_k_ || _a_), _login_session_); and sends (_a_,_h_) to the server.
* Step 5. The server computes _h_, and checks for equality with the user's _h_.  It also checks that _a_ is an acceptable 2FA token for the user.

## Other 2FA Details

Users who enable 2FA can only turn it off once they've established a valid 2FA-authorized session.  Furthermore, they must present a valid 2FA token before using the password reset feature.
