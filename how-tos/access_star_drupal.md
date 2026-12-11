How to Access STAR Drupal via SSH Tunneling (SOCKS5 Proxy)
========================================================

*Last tested: December 9, 2026. Updated instructions by Ding Chen, based on Subhash's original one-page slide from his discussion with Rich.*

## Download the two handouts

| Handout | What it covers |
| --- | --- |
| [Updated one-page A4 quick start (PDF)](files/STAR_Drupal_macOS_one_page_A4.pdf) | The macOS procedure updated for Ed25519 SSH keys, a tested campus gateway route, Firefox settings, and Chrome/Chromium browser options. |
| [Subhash's original one-page slide (PDF)](files/Access_Drupal_Subhash_original.pdf) | The original SSH SOCKS-tunnel approach and Firefox proxy settings. Preserved unchanged for reference. |

Start with the **updated A4 quick start** for the tested macOS setup. The original slide is included to credit and preserve the approach on which these instructions build.

## What worked in the December 9 test

The setup used an Ed25519 SSH key and an SSH SOCKS5 tunnel listening on **127.0.0.1:1080**.

- The selected campus backend, **cssh01.sdcc.bnl.gov**, recognized the public key and supported the working tunnel.
- The same public key was declined by **cssh02.sdcc.bnl.gov** during preliminary checks. The underlying cause was not established.
- An HTTPS request through the tunnel returned **HTTP 200 with valid TLS**, and Drupal loaded in the browser.
- Firefox and Chrome alternatives were checked against their documentation, but were not separately live-tested in this session. Successful Drupal account login was not separately confirmed.

This is **one user's verified workaround**, not a guarantee for every account or a permanent gateway recommendation. Backend availability and account authorization may change.

## Before starting

Use a valid SDCC account and a registered Ed25519 public key. Register **only the public .pub file** through the [SDCC key portal](https://useraccount.sdcc.bnl.gov/ssh-key); private keys and passphrases stay on your own computer.

The quick start assumes the private key is stored at **~/.ssh/id_ed25519** and that a verified host key is already saved for **cssh.sdcc.bnl.gov**. If the host key is unknown or has changed, verify it with SDCC before proceeding. Keep strict host-key checking enabled.

Run the macOS commands in a **local Mac terminal**, not at a remote STAR-node prompt.

## Terminal commands: macOS step by step

Run these commands in a **local Mac terminal using Zsh**. Do not run them at a remote prompt such as **[starsub02]**. You will use two terminal windows: one for the tunnel and another for verification and the browser.

### 1. Check your existing key - Mac terminal 1

These commands check the files and display the **public key's** fingerprint; they do not print the private key:

```zsh
ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

If this is your registered key, keep using it. If you need to register it, copy **only the public key** on your Mac:

```zsh
pbcopy < ~/.ssh/id_ed25519.pub
```

Paste it into the [SDCC key portal](https://useraccount.sdcc.bnl.gov/ssh-key), together with the fingerprint requested by the portal. If you do not have an Ed25519 key yet, follow the [SDCC key instructions](https://docs.sdcc.bnl.gov/access/ssh/ssh-key-utilities/) first; do not overwrite an existing key.

The tunnel command below also requires a verified saved host key for **cssh.sdcc.bnl.gov**. To check whether an entry exists:

```zsh
ssh-keygen -F cssh.sdcc.bnl.gov
```

An entry's presence does not independently verify its authenticity. If no entry exists, or SSH warns that the key has changed, verify the expected host key with SDCC before proceeding. Keep strict host-key checking enabled.

### 2. Check whether port 1080 is already occupied - Mac terminal 1

```zsh
lsof -nP -iTCP:1080 -sTCP:LISTEN
```

No output means no listener was found. If your own working SSH tunnel is already listening there, keep it open and continue with the curl check in step 4. Identify other listeners before starting another tunnel.

### 3. Start the tunnel - Mac terminal 1

Replace **YOUR_SDCC_USERNAME** in the assignment below with your own SDCC username, then run the commands:

```zsh
SDCC_USER="YOUR_SDCC_USERNAME"
ssh -C -N -T -S none \
  -i ~/.ssh/id_ed25519 \
  -o IdentitiesOnly=yes \
  -o HostName=cssh01.sdcc.bnl.gov \
  -o HostKeyAlias=cssh.sdcc.bnl.gov \
  -o StrictHostKeyChecking=yes \
  -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=60 \
  -o ServerAliveCountMax=3 \
  -D 127.0.0.1:1080 \
  "${SDCC_USER}@cssh.sdcc.bnl.gov"
```

Enter your **SSH key passphrase locally** if prompted. A foreground tunnel normally remains quiet after authentication. **Leave this terminal open while browsing.** Control-C stops the tunnel.

This selects the campus backend **cssh01**, while retaining **cssh.sdcc.bnl.gov** as the saved host-key identity. It is the route that worked in the December 9 test. This single-hop tunnel does not require agent forwarding with -A.

### 4. Verify Drupal through the tunnel - Mac terminal 2

Open a second **local Mac terminal**, leaving terminal 1 running:

```zsh
curl -q --noproxy '' \
  --socks5-hostname 127.0.0.1:1080 \
  --connect-timeout 10 --max-time 30 \
  -sS -o /dev/null -w 'HTTP %{http_code}\n' \
  https://drupal.star.bnl.gov/STAR/
```

The tested setup returned **HTTP 200**. This check sends destination DNS through the SOCKS proxy and verifies HTTPS normally. An HTTP redirect or 401/403 response still establishes a web response through the tunnel, but not Drupal account authorization. HTTP 000 with a curl error means the check did not complete.

### 5A. Chrome or another Chromium-based browser - Mac terminal 2

Set **BROWSER_APP** to an installed Chromium-based app name. The example uses **Google Chrome**; another example is **Microsoft Edge**. This opens a **fresh, separate browser profile** with its own proxy settings rather than changing macOS system-wide proxy settings.

```zsh
BROWSER_APP="Google Chrome"
DRUPAL_PROFILE=$(mktemp -d /tmp/star-drupal.XXXXXX)
DRUPAL_DNS_RULES="MAP * ~NOTFOUND, EXCLUDE 127.0.0.1, EXCLUDE localhost"
open -na "$BROWSER_APP" --args \
  "--user-data-dir=$DRUPAL_PROFILE" \
  "--proxy-server=socks5://127.0.0.1:1080" \
  "--host-resolver-rules=$DRUPAL_DNS_RULES" \
  --no-first-run \
  "https://drupal.star.bnl.gov/STAR/"
```

**Keep EXCLUDE 127.0.0.1 in the resolver rule.** An exception for localhost alone did not cover the actual proxy address in the tested setup. Use the newly opened browser window. These command-line flags are for Chromium-based browsers, not Firefox.

### 5B. Firefox - configure its browser proxy, then open Drupal

In **Firefox Settings**, open **Proxy / Connection Settings / Configure proxy**; the location varies by Firefox version. Choose **Manual proxy configuration** and set:

| Setting | Value |
| --- | --- |
| SOCKS Host | 127.0.0.1 |
| Port | 1080 |
| SOCKS version | SOCKS v5 |
| Proxy DNS when using SOCKS v5 | Enabled |
| HTTP / HTTPS proxy fields | Leave blank |

After saving these Firefox settings, you can open Drupal from Mac terminal 2:

```zsh
open -a "Firefox" "https://drupal.star.bnl.gov/STAR/"
```

The command opens the page; it **does not configure Firefox's proxy**. Complete the browser settings above first. The Firefox and Chrome options are documented alternatives, not separately live-tested browser results from this session.

### 6. Sign in and finish

If Drupal asks you to sign in, use your normal account login/2FA. Your SDCC/Kerberos account password and local SSH key passphrase serve different purposes.

When finished, close the dedicated Chromium window or restore Firefox's previous proxy setting. Then return to **terminal 1** and press **Control-C** to stop the SSH tunnel. Existing temporary browser profiles are not removed automatically.

### If something fails

- **Permission denied (publickey):** check the username, registered key and exact gateway/backend. In the December 9 test, cssh01 accepted the key while cssh02 declined it; the cause was not established.
- **Address already in use:** run the lsof command in step 2. Reuse your own verified tunnel or stop your own old tunnel before restarting.
- **ERR_PROXY_CONNECTION_FAILED:** keep terminal 1 running, repeat the curl check, and check the browser's SOCKS address and resolver exception. An older Chromium window retains its old settings.
- **Unknown or changed host key:** stop and verify the expected key with SDCC. Do not disable strict checking to bypass the error.
- **Direct HTTP 503:** compare the same URL through SOCKS. In this test, direct requests returned 503 while the campus tunnel returned 200; the direct response alone did not establish a global Drupal outage.

## Related documentation

- [SDCC SSH gateways](https://docs.sdcc.bnl.gov/access/ssh/ssh-gateways/)
- [SDCC SSH key registration and utilities](https://docs.sdcc.bnl.gov/access/ssh/ssh-key-utilities/)
- [SDCC SSH troubleshooting](https://docs.sdcc.bnl.gov/access/ssh/troubleshooting/)
- [Firefox connection and proxy settings](https://support.mozilla.org/en-US/kb/connection-settings-firefox)
- [Chromium SOCKS proxy configuration](https://www.chromium.org/developers/design-documents/network-stack/socks-proxy/)
- [Logging into RCF](rcf_generic_login.md)

[Back to the group home page](../)

