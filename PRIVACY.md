# AutoLit privacy

## Passkeys and daily usage in desktop version 0.15.16 and later

To enable assistance, AutoLit opens [login.autolit.app](https://login.autolit.app) in Chrome. When you create a passkey, the account service stores your chosen display name, an account identifier, your time zone, and the public information needed to verify the passkey. Your passkey provider keeps the private key. AutoLit does not receive your device PIN or biometric data. Reuse the same passkey on each computer to access the same account.

Each computer stores a separate session in macOS Keychain or Windows Credential Manager for up to 30 days. The service stores a digest of each session token. Signing out clears that computer’s session and requests revocation online. If the service is unreachable, the app warns you and the server session expires on its normal schedule. Removing the Chrome helper does not delete the account or its passkey.

The desktop contacts the account service to share the daily auto-start allowance. It sends a random run identifier, reservation and confirmation requests, controlled time and whether the daily override was used. This lets the service count a run once even if a message is retried. The service stores timing information and clears these records in its hourly cleanup after the 48-hour retry period following the reservation expiry or last billed day. Pending receipts may be queued locally for retry. The account and public passkey information are retained so you can return.

The account service records when new accounts are created. The AutoLit administrator can see display names, an account reference, signup dates when available, time zones, and each account’s automatic run count, assisted time and allowance used today. The dashboard uses the same daily reset time as your account.

Cloudflare hosts the service and processes connection information, including IP addresses used for rate limiting. Do not share passkeys, session tokens, or sign-in links in support requests.

## Chrome helper and gameplay


AutoLit uses the PokéLit game tab to help you run a solo session and observe regular rifts. The helper reads visible game controls, run results and the state of the selected tab. In standalone observation mode, it processes video frames from the game tab on your computer. It requests video only.

The helper checks the game page address and active tab to match the selected window. Visible game frames can contain player names and in-game chat. The app processes those pixels as part of the game view. Manually saved clips can retain everything visible in that window.

When paired, the helper sends game status and session results to AutoLit desktop through a local connection on the same computer. A temporary on-screen marker identifies the window. The helper keeps connection and session state in Chrome so that a game page refresh or a suspended extension worker can recover. The desktop can keep your run history, gameplay clips you choose to save, and training examples if you enable collection on Mac.

AutoLit does not upload game frames, clips, training examples or detailed results such as rewards to a developer or analytics server. It does not sell this information. You can stop a session from the desktop or paired popup. To remove the helper and its Chrome storage, remove AutoLit in Chrome’s extension settings. Recordings and history saved by the desktop app are stored separately in its local data folder.

AutoLit uses information from Chrome APIs in accordance with the Chrome Web Store User Data Policy and its Limited Use requirements.

For questions about the helper, open an issue in the AutoLit-Releases repository. Include only information you want to share publicly.

[AutoLit support](https://github.com/shinytreecko/AutoLit-Releases/issues)
