# Routey

Run AI models on your computer and connect your apps to local and remote models through one API.

![Routey showing five models across three example computers, with load switches and memory usage for each model](assets/routey.png)

## Download Routey

| System | Download | How to install |
| --- | --- | --- |
| **Windows** · x64 | [Routey-win-Setup.exe](https://github.com/Kwarkly/routey/releases/latest/download/Routey-win-Setup.exe) | Run the installer. No administrator rights needed. |
| **macOS 15+** · Apple Silicon | [Routey.dmg](https://github.com/Kwarkly/routey/releases/latest/download/Routey.dmg) | Open the disk image and drag Routey into Applications. Eject the image, then open Routey from Applications. |
| **Linux** · x64 | [Routey.AppImage](https://github.com/Kwarkly/routey/releases/latest/download/Routey.AppImage) | Run `chmod +x Routey.AppImage`, then `./Routey.AppImage`. |
| **Linux** · arm64 | [Routey-linux-arm64.AppImage](https://github.com/Kwarkly/routey/releases/latest/download/Routey-linux-arm64.AppImage) | Run `chmod +x Routey-linux-arm64.AppImage`, then `./Routey-linux-arm64.AppImage`. |

<details>
<summary>Windows portable app and file verification</summary>

- **Windows** · Extract [Routey-win-Portable.zip](https://github.com/Kwarkly/routey/releases/latest/download/Routey-win-Portable.zip) and open `Routey.exe`.
- **Linux** · Download [Routey.AppImage.sig](https://github.com/Kwarkly/routey/releases/latest/download/Routey.AppImage.sig) or [Routey-linux-arm64.AppImage.sig](https://github.com/Kwarkly/routey/releases/latest/download/Routey-linux-arm64.AppImage.sig) to [verify the AppImage](https://github.com/Kwarkly/routey#verify-the-linux-download).

Routey uses the `.json`, `.json.sig` and `.nupkg` files for updates. The signed `SHA256SUMS` list is for manual verification.

</details>

[All releases and release notes](https://github.com/Kwarkly/routey/releases)

On Linux, use Ubuntu 24.04 or a compatible distribution with Vulkan graphics and FUSE. Keep the AppImage in a folder you can write to so Routey can update it.

## Updates

Routey checks for signed updates automatically. When an update is ready, choose **Restart to update** or quit Routey to install it. To check manually, open **Settings → Automatic updates → Check now**.

## Verify the Linux download

<details>
<summary>Check the AppImage signature with OpenSSL 3</summary>

Save the AppImage and its matching `.sig` file in the same folder. Open a terminal there. For arm64, change the first line to `app=Routey-linux-arm64.AppImage`. Run the commands before launching the app.

```sh
app=Routey.AppImage
(
  set -eu
  tmp=$(mktemp -d)
  trap 'rm -f "$tmp/key.pem" "$tmp/message" && rmdir "$tmp"' EXIT
  cat > "$tmp/key.pem" <<'KEY'
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAqGHq5IsJkOnB8lGDEdd+FHeT25sM2sOQl8WVB7hp5tE=
-----END PUBLIC KEY-----
KEY
  { printf '%s\n' "$app"; cat "$app"; } > "$tmp/message"
  openssl pkeyutl -verify -rawin -pubin -inkey "$tmp/key.pem" \
    -in "$tmp/message" -sigfile "$app.sig"
)
```

Continue only if OpenSSL reports `Signature Verified Successfully`.

</details>
