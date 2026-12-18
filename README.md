# MSV WiFi Bridge

**Android file sharing and media viewing** · Kotlin · React · HTTP

I built WiFi Bridge to watch videos stored on my phone from a laptop without copying them first. The Android app hosts selected folders. A second device can pair through a browser to transfer a file or view media in place.

## Android app gallery

| **Start the server** | **Choose a folder** | **Connect a device** |
|:---:|:---:|:---:|
| <a href="./bridge-host.webp"><img src="./bridge-host.webp" width="238" alt="Running service with an idle shutdown timer and pause and stop controls"></a> | <a href="./bridge-folders.webp"><img src="./bridge-folders.webp" width="238" alt="Android folder authorization, search and file types with names obscured"></a> | <a href="./bridge-pair.webp"><img src="./bridge-pair.webp" width="238" alt="Host address field with the address obscured and a Watch Access pairing button"></a> |

Select any screenshot to enlarge it. The host screen shows the service running while the phone has no local network route. The Connect screen shows the Android client’s watch-access option.

<details>
<summary>More screens · Startup, transfer queue and settings</summary>

| **Before startup** | **Transfer queue** | **Settings** |
|:---:|:---:|:---:|
| <a href="./bridge-overview.webp"><img src="./bridge-overview.webp" width="238" alt="Stopped service and authorized folder controls"></a> | <a href="./bridge-transfers.webp"><img src="./bridge-transfers.webp" width="238" alt="Empty transfer queue with instructions for starting a transfer"></a> | <a href="./bridge-settings.webp"><img src="./bridge-settings.webp" width="238" alt="Appearance settings and remote mode turned off"></a> |

The queue is empty in this capture. The settings screen shows the remote access option switched off.

</details>

## Browser workflow

```mermaid
flowchart TD
    A["Android host"] --> B["Browser opens host URL"]
    B --> C["Pair with a code"]
    C --> D["Transfer a file"]
    C --> E["View selected media"]
```

### Transfer or view in place

A transfer creates a local copy. For a one-time viewing session, the host can instead make media in selected folders available in the browser. The Android project includes separate storage, session and transfer components, plus HTTP range handling for media requests.

The host must be reachable from the browser. Remote access requires a configured network route, such as a Tailscale connection. A pairing code controls the pairing step. It does not by itself guarantee transport encryption.

## Demo checklist

1. Share a folder containing a sample video and a text file.
2. Pair a second device and play the video in the browser. Seek to a later point.
3. Transfer the text file and compare it with the original. End the session and check access again.

## Repository scope

This repository documents the Android interface and browser workflow. The screenshots show the Android app only. The source project, APK and live host details are private.

[Sri Vinay Menni](https://github.com/mennisrivinay-gif) · [Portfolio](https://mennisrivinay-gif.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/menni-sri-vinay-95a76a35a/)
