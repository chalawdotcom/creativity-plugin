# Security

## Reporting a vulnerability

Email **support@creativity.run** with "Security" in the subject, what you found and how to reproduce it. Please
do not post details publicly before we have answered. The same contact is in
https://www.creativity.run/.well-known/security.txt.

In scope: this plugin's files, and the Creativity connector it uses (`mcp.creativity.run`) and its sign-in.

## What the plugin can do

- It reads, through the Creativity connector, the workspaces you own or administer in Creativity. It never
  changes anything in Meta: Creativity's access to Meta is read-only.
- It writes only your saved reports in Creativity, and the feedback you choose to send.
- It holds no credentials. You sign in to Creativity in your browser; Claude keeps the connection.

## Supported versions

Only the latest version receives fixes. Installs from this repository or from Claude's plugin directory update
themselves; see [CHANGELOG.md](CHANGELOG.md).
