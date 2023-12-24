ChordataWeb provides a simple wrapper function to send email messages with text and HTML sections with attachments.

## Required configuration fields

`email_host`, `email_port` are required to define the SMTP server to send through.

`email_secured` if set to the value of 'True' a user and password are used to authenticate to the server.

`email_user`, `email_password` - Credentials to authenticate to the SMTP server.

## Email sending function

The email utility function is implemented in `chordataweb.email.send_email()`. Parameters:

* configuration: dict - The global configuration dictionary.
* address_from: str - The from email address.
* address_to: str - To address.
* subject: str - The subject line.
* message_text: str - Raw text version of the email message.
* message_html: str - Optional HTML version of the message.
* attachments: list = [str, ...] - List of file names to attach.

On success returns True.