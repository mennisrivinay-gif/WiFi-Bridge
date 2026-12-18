# WiFi Bridge

I wanted to play videos from my phone on a laptop without copying them first. I built an Android host that lets a second device open a browser URL, pair using a code and access selected files.

**Technology** · Kotlin · Android foreground service · HTTP · React browser interface

## How it works

```mermaid
flowchart TD
    A["Android host"] --> B["Browser opens host URL"]
    B --> C["Pair with a code"]
    C --> D["Transfer a file"]
    C --> E["View selected media"]
```

### Choosing between transfer and viewing

A transfer creates a local copy. For a one-time viewing session, the host can instead make media in selected folders available in the browser. The Android project includes separate storage, session and transfer components, plus HTTP range handling for media requests.

The host must be reachable from the browser. Remote access requires a configured network route, such as a Tailscale connection. A pairing code controls the pairing step. It does not by itself guarantee transport encryption.

## Demo checklist

1. Share a folder containing a sample video and a text file.
2. Pair a second device and play the video in the browser. Seek to a later point.
3. Transfer the text file and compare it with the original. End the session and check access again.

## Repository scope

Project walkthrough of the Android host and web client. No live personal server, pairing credentials or installable build is provided.

[Sri Vinay Menni](https://github.com/mennisrivinay-gif) · [Portfolio](https://mennisrivinay-gif.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/menni-sri-vinay-95a76a35a/)
