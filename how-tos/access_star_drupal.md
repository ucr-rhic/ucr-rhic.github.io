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

## Workflow

1. Follow the updated PDF to start the SSH tunnel in terminal 1, replacing the example username with your own. Keep that terminal open.
2. In your browser, configure a **SOCKS5** proxy at **127.0.0.1**, port **1080**, with destination DNS resolved through the proxy. The PDF provides Firefox settings and a separate-profile launch command for Chrome or another Chromium-based browser.
3. For the Chromium resolver rule, retain **EXCLUDE 127.0.0.1**. An exception for localhost alone did not cover the proxy address in this test.
4. Open [STAR Drupal](https://drupal.star.bnl.gov/STAR/). Page access and normal Drupal account login/2FA are separate checks.
5. When finished, close the dedicated Chromium window or restore Firefox's previous proxy setting, then stop your tunnel with Control-C.

The PDF also includes a curl check that sends DNS and HTTPS through the SOCKS tunnel. A direct HTTP 503 response alone does not establish a global Drupal outage: in this test, the campus tunnel returned HTTP 200.

## Related documentation

- [SDCC SSH gateways](https://docs.sdcc.bnl.gov/access/ssh/ssh-gateways/)
- [SDCC SSH key registration and utilities](https://docs.sdcc.bnl.gov/access/ssh/ssh-key-utilities/)
- [SDCC SSH troubleshooting](https://docs.sdcc.bnl.gov/access/ssh/troubleshooting/)
- [Firefox connection and proxy settings](https://support.mozilla.org/en-US/kb/connection-settings-firefox)
- [Chromium SOCKS proxy configuration](https://www.chromium.org/developers/design-documents/network-stack/socks-proxy/)
- [Logging into RCF](rcf_generic_login.md)

[Back to the group home page](../)

