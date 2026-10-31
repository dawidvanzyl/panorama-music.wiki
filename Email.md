# Email

The API sends email for password resets. It sends it through an SMTP relay that you provide.

## What the SMTP support does

- It opens a plain connection to `Smtp__Host` on `Smtp__Port`.
- It does not use TLS.
- It does not sign in.

This means most hosted SMTP services do not work directly. They need sign-in, TLS, or both.

## What to run

Run a small relay on a network that only your containers can reach. The relay accepts mail from the API without credentials. It then sends the mail on to the outside world, with its own sign-in and TLS if needed. Postfix, or any relay with a "trusted network" setting, does this job.

Set `Smtp__Host` to the name of the relay. If the relay runs on the same Docker network as the API, use its service name.

## Sender settings

`Email__From` is the sender address. Make sure the relay is allowed to send for that domain. If it is not, other mail servers can mark the messages as spam.

## What happens without a working relay

The stack starts and works. Password-reset email is not delivered. The first admin sign-in does not need email: the app sends the admin to the password reset directly.

## Links in messages

Reset links use `AppBaseUrl`. If the value is wrong, the links in messages are wrong.
