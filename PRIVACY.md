# AutoLit privacy

## Sign-in and account access

AutoLit opens [login.autolit.app](https://login.autolit.app) in Chrome. To request an account, you provide a display name and email address and verify the address with a code. Wes sees your verified address, chosen name and request date. Pending requests expire after 30 days. Declining removes the request without sending a message. If approved, you get an email with a code valid for seven days. Email verification and recovery codes last 15 minutes. A pairing code lasts five minutes.

Mailgun delivers account emails from accounts@shinytreecko.com. It receives the destination address and message, including any code in the email. AutoLit turns off open and click tracking for these messages. Cloudflare hosts the account service and processes connection information, including IP addresses used for rate limiting.

The account service stores your name, account ID, time zone, creation date when available, verified email if linked and public passkey information. Your passkey provider keeps your private key. AutoLit never receives your biometric data or device PIN. Existing users can link an email with their passkey. A verified address can authorize a new passkey for that account, so keep your email account secure.

Each computer keeps its own session for up to 30 days in macOS Keychain or Windows Credential Manager. The server stores a digest of the token. Signing out clears this computer’s session and requests revocation. If the service is unreachable, the server session expires on its normal schedule. Removing the Chrome helper doesn't delete your account or passkeys.

## Usage and gameplay

The account service tracks automatic starts across devices using a random run ID, reservation and confirmation requests, time controlled and any daily override. Wes can see display names, account references, sign-up dates when available, time zones, automatic run counts, assisted time and daily allowance usage. Usage records expire after a 48-hour retry period following reservation expiry or the last billed day and are cleared hourly. Pending usage receipts can be queued on your computer. This queue is separate from problem reports.

The helper reads visible PokéLit controls, prompts, results and tab information. It shares game status with the desktop through a local connection. A temporary marker helps match the selected window. The helper keeps connection and session state in Chrome through game refreshes.

**Background movement** is on by default with a compatible helper. Starting with helper 1.16.0 and a matching desktop app, pressing **Turn on** asks Chrome to attach its debugger to the verified game tab to send movement keys. Chrome displays a banner. You can turn this feature off in **Setup**, cancel the banner or choose **Stop background** in the toolbar. If the desktop stops responding, helper 1.16.1 and later can release the keys and keep the debugger idle for up to 15 seconds while verifying the same game window and session again. Canceling the banner or choosing **Stop background** also cancels recovery.

The helper sends the desktop a short status code when background control stops. This code excludes URLs and raw browser errors. Stop all assistance from the desktop. You can remove the helper and its Chrome storage from Chrome’s extensions page. Older helpers through 1.12.0 also offered local video-only tab observation and popup controls.

The desktop processes the selected window locally and holds up to one minute of silent footage in memory. History, settings and calibration stay on your computer. Older builds and the private Mac developer preview can save local clips and training examples. Existing recordings remain in the local data folder. AutoLit does not automatically send gameplay footage, training clips or individual rewards to Wes.

## Optional problem reports in AutoLit 0.16.0 and later

**Report a problem** freezes the available footage at the moment you press it. Review the preview before sending. The selected window can include Chrome tabs, game chat, player names and anything else visible in that window. Leave passwords, account codes and other private information out of the video and comment.

Only **Send report** or **Try again** starts a transfer. Wes receives the silent clip, your comment, the app and Chrome helper versions, operating system, assistance mode and clip duration for review with Codex. Where available the clip includes AutoLit’s movement decisions, movement keys held by AutoLit, processing delays and background control stops and reconnects. This feature doesn't record unrelated keystrokes. Canceling before sending shares nothing.

The sign-in service checks your session and issues a short-lived upload permission bound to the report ID, size and checksums. The private inbox receives a pseudonymous account reference for rate limiting. It does not receive your desktop session token. Cloudflare processes network traffic, including IP addresses, for the account service and encrypted uploads to reports.autolit.app.

The desktop prepares a temporary video when you send. If the upload fails, the form keeps it available for manual retry until you close the form. Closing the form stops further sends and removes the temporary file once the operation ends. Stopping a transfer cannot recall a report the server already received. Incomplete transfers expire after an hour of inactivity. Complete reports share a 25 GB storage budget. When space is needed, reviewed reports are deleted first, then the oldest unreviewed reports. This means there is no fixed deletion date. Temporary review downloads are deleted after analysis. Wes keeps the report ID and a short technical finding. AutoLit does not sell your information.

AutoLit uses information from Chrome APIs in accordance with the Chrome Web Store User Data Policy and its Limited Use requirements. For private support, email [help@autolit.dev](mailto:help@autolit.dev). Only post information you want to share publicly in [GitHub issues](https://github.com/shinytreecko/AutoLit-Releases/issues).
