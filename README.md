# FanVault → DirTree: Blue Chat publishing demo

This is a **fictional, static publishing demonstration**, not an export from an actual FanVault session inspired by Dave Winer of [scripting news] (http://scripting.com/)

1. Create an empty public *test* repository on GitHub.
2. Upload `conversation.md`, `provenance.json`, and this `README.md` to the repository root.
3. On GitHub, open `conversation.md` and click **Raw** to obtain its raw Markdown URL.
4. Paste the raw Markdown URL into [BonBon](https://demo.bonbonweb.org/) to test rendering. Depending on your GitHub host and browser, Markdown MIME type handling can vary.
5. You can share the GitHub Markdown link immediately. A `dirtr.ee/<artist>/...` URL would require a separately implemented DirTree route or redirect; this demo does **not** create one.

## Next live-chat capture experiment (isolated lab only)

With consenting test participants, verify whether existing Backstage Blue chat messages are persisted with session ID, sender ID, server timestamp and sequence. If they are, transform the stored messages into the same `conversation.md` format. If they aren't, add a separate lab-only capture path before claiming complete transcript export.

**Do not publish real fan conversations without appropriate permissions.**
