# nodeterm-pair

Host-side pairing helper for [nodeterm mobile](https://nodeterm.dev): run one
command on your Mac or Linux box, scan the QR with the nodeterm iOS app, and
your phone gets its own SSH key installed — no passwords typed, no keys
copied around.

```bash
brew tap nodeterm/tap
brew trust nodeterm/tap   # Homebrew ≥6 asks once for third-party taps
brew install nodeterm-pair
nodeterm-pair host setup
```

## What it does

1. Detects your LAN IP and machine name, generates a one-time token.
2. Starts a single-request HTTP listener on a random port (2-minute timeout).
3. Prints a QR code in your terminal encoding `{host, port, user, token, …}`.
4. The phone scans it, generates an Ed25519 keypair **on-device**, and POSTs
   the public key back with the token. The script verifies the token, appends
   the key to `~/.ssh/authorized_keys`, and exits.

The private key never leaves the phone. Nothing secret is in the QR except
the one-time pairing token, which dies with the listener.

## Requirements

- macOS or Linux with `python3` (stdlib only)
- SSH server enabled (macOS: System Settings → General → Sharing → Remote Login)
- `qrencode` for the inline QR (installed automatically by the brew formula)

## License

MIT
