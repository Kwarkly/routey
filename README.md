# Routey

Run AI models on your computer and connect your apps to local and remote models through one API.

## Download Routey

| System | Download | How to install |
| --- | --- | --- |
| **Windows** · x64 | [Routey-win-Setup.exe](https://github.com/Kwarkly/routey/releases/latest/download/Routey-win-Setup.exe) | Run the installer. No administrator rights needed. |
| **macOS 15+** · Apple Silicon | [Routey-osx-Setup.pkg](https://github.com/Kwarkly/routey/releases/latest/download/Routey-osx-Setup.pkg) | Open the installer, then launch Routey from Applications. |
| **Linux** · x64 | [Routey.AppImage](https://github.com/Kwarkly/routey/releases/latest/download/Routey.AppImage) | Run `chmod +x Routey.AppImage`, then `./Routey.AppImage`. |

<details>
<summary>Portable apps and file verification</summary>

- **Windows** · Extract [Routey-win-Portable.zip](https://github.com/Kwarkly/routey/releases/latest/download/Routey-win-Portable.zip) and open `Routey.exe`.
- **macOS** · Extract [Routey-osx-Portable.zip](https://github.com/Kwarkly/routey/releases/latest/download/Routey-osx-Portable.zip) and open `Routey.app`.
- **Linux** · Download [Routey.AppImage.sig](https://github.com/Kwarkly/routey/releases/latest/download/Routey.AppImage.sig) to [verify the AppImage](https://github.com/Kwarkly/routey#verify-the-linux-download).

Routey uses the `.json`, `.json.sig` and `.nupkg` files for updates. The signed `SHA256SUMS` list is for manual verification.

</details>

[All releases and release notes](https://github.com/Kwarkly/routey/releases)

On Linux, use Ubuntu 24.04 or a compatible distribution with Vulkan graphics and FUSE. Keep the AppImage in a folder you can write to so Routey can update it.

## Updates

Routey checks for signed updates automatically. When an update is ready, choose **Restart to update** or quit Routey to install it. To check manually, open **Settings → Automatic updates → Check now**.

## Verify the Linux download

<details>
<summary>Check the AppImage signature with OpenSSL 3</summary>

Save `Routey.AppImage` and `Routey.AppImage.sig` in the same folder. Open a terminal there and run the following commands before launching the app.

```sh
(
  set -eu
  tmp=$(mktemp -d)
  trap 'rm -f "$tmp/key.pem" "$tmp/message" && rmdir "$tmp"' EXIT
  cat > "$tmp/key.pem" <<'KEY'
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAqGHq5IsJkOnB8lGDEdd+FHeT25sM2sOQl8WVB7hp5tE=
-----END PUBLIC KEY-----
KEY
  { printf '%s\n' Routey.AppImage; cat Routey.AppImage; } > "$tmp/message"
  openssl pkeyutl -verify -rawin -pubin -inkey "$tmp/key.pem" \
    -in "$tmp/message" -sigfile Routey.AppImage.sig
)
```

Continue only if OpenSSL reports `Signature Verified Successfully`.

</details>
