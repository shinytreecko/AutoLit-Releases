# AutoLit Chrome helper privacy

AutoLit uses the PokéLit game tab to help you run a solo session and observe regular rifts. The helper reads visible game controls, run results and the state of the selected tab. In standalone observation mode, it processes video frames from the game tab on your computer. It requests video only.

The helper checks the game page address and active tab to match the selected window. Visible game frames can contain player names and in-game chat. The app processes those pixels as part of the game view. Manually saved clips can retain everything visible in that window.

When paired, the helper sends game status and session results to AutoLit desktop through a local connection on the same computer. A temporary on-screen marker identifies the window. The helper keeps connection and session state in Chrome so that a game page refresh or a suspended extension worker can recover. The desktop can keep your run history, gameplay clips you choose to save, and training examples if you enable collection on Mac.

AutoLit does not upload game frames, clips, training examples or session results to a developer or analytics server. It does not sell this information. You can stop a session from the desktop or paired popup. To remove the helper and its Chrome storage, remove AutoLit in Chrome’s extension settings. Recordings and history saved by the desktop app are stored separately in its local data folder.

AutoLit uses information from Chrome APIs in accordance with the Chrome Web Store User Data Policy and its Limited Use requirements.

For questions about the helper, open an issue in the AutoLit-Releases repository. Include only information you want to share publicly.

[AutoLit support](https://github.com/shinytreecko/AutoLit-Releases/issues)
