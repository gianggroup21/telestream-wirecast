<h1 align="center">Telestream Wirecast - Live Streaming and Production Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ff8c00?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><i>Telestream Wirecast - live video production, multi-camera switching, broadcast streaming, RTMP output</i></p>

<p align="center"><img src="./assets/cover.png" alt="Telestream Wirecast on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Quick Setup for Windows</h2>

<p align="center">
  <a href="https://gianggroup21.github.io/telestream-wirecast/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Telestream Wirecast

Telestream Wirecast is a live video production and streaming application from Telestream. It mixes multiple camera and media sources on a single Windows workstation and sends the program feed to platforms such as YouTube, Facebook, and Twitch, or to a local recorder.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 1909 or later) | Windows 11 64-bit, current build |
| CPU | Intel Core i5 or AMD equivalent, 4 cores | Intel Core i7/i9 or AMD Ryzen 7/9, 8+ cores |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable, 2 GB VRAM | Discrete GPU with 4 GB+ VRAM and hardware encoding |
| Storage | 5 GB free for install, SSD for recording | Separate SSD for recordings and replays |
| Network | 5 Mbps upload per stream destination | 20 Mbps upload, wired Ethernet |

## Recipes

### Recipe 1: Add a camera and send it live

Get a single camera source visible on the program output and streaming.

1. Open **File > New Document** and pick a canvas size matching your stream (for example 1920x1080).
2. In the **Layer 1** source panel, click the **+** button and choose **Video Capture**.
3. Select the camera from the **Device** dropdown and confirm the preview appears in the source preview.
4. Click the **Live** button in the master layer to push the camera to the program canvas.
5. Open **Output > Output Settings**, pick your destination, and click **Start Streaming**.

**Gotcha:** If the camera shows a black frame, close any other app holding the capture device, then reopen the Video Capture source.

### Recipe 2: Switch between two cameras with a transition

Move cleanly from one camera to a second without a hard cut.

1. Add a second camera to a source panel with **+ > Video Capture** and a different device.
2. Drag that panel into the **Shot Layers** list so it sits below the live shot.
3. Open the transition dropdown at the bottom of the main window and pick **Cross Dissolve**.
4. Click the second shot, then click **Go** to trigger the transition.
​
**Gotcha:** The transition duration is set per transition in its settings, not by how long you hold the button.
​
### Recipe 3: Add a lower third with name and title

Place a broadcast-style name graphic over the live shot.

1. Click **+ > Title** in a source panel and choose the lower-third template.
2. Edit the name and title fields in the Title Editor, then click **Done**.
3. Drag the title to the top of the live shot in the Shot Layers stack.
4. Set the title layer to **Live** to reveal it over the shot.

**Gotcha:** Title text scales with the canvas size, so a title tuned for 720p will look oversized after switching to 1080p.

### Recipe 4: Stream to YouTube and Twitch at the same time

Broadcast a single program feed to two destinations simultaneously.

1. Open **Output > Output Settings** and click the **+** to add a destination.
2. Choose **YouTube**, paste the stream key, and set the encoder preset to Hardware.
3. Add a second destination for **Twitch** with its own stream key.
4. Confirm both destinations show a green connection status, then click **Start Streaming**.

**Gotcha:** Two simultaneous encodes can saturate a weak CPU, so enable hardware encoding on both outputs before going live.

### Recipe 5: Record a local backup while streaming

Capture a full-quality master file for later editing.

1. In **Output > Output Settings**, enable the **Record to disk** output.
2. Set the file format (MP4 or MOV) and the target folder on a fast drive.
3. Start streaming as usual; recording begins with the same program feed.
4. Click **Stop Recording** before closing the document to finalize the file.

**Gotcha:** An MP4 left unfinalized by a crash may be unreadable, so prefer MOV or keep a battery backup in place during long events.

### Recipe 6: Bring in a remote guest over video

Add a remote interviewee to the production without extra hardware.

1. Click **+ > Rendezvous** in a source panel to create or join a Rendezvous session.
2. Copy the invite link and send it to the guest; they join in a browser.
3. Once connected, drag the Rendezvous source into your shot as a layer.
4. Adjust the guest layer position in the canvas editor and set it Live.

**Gotcha:** Rendezvous quality depends on the guest's upload speed, so ask them to use wired internet where possible.
​
## FAQ

### Can Wirecast decode NDI sources from other machines?
​
Yes. Use **+ > NDI** in a source panel to browse for published NDI sources on the local network and add them as layers.

### How do I keep the stream from dropping frames?

Lower the output resolution or bitrate in Output Settings, and switch the encoder to hardware acceleration if your GPU supports it.

### Does Wirecast support ISO recording of each source?

Wirecast can record the program feed, and ISO recording of individual sources is handled through the per-source recording options on supported licenses.

### Where are my recorded files saved?

Recordings land in the folder set under **Output Settings > Record to disk**. Check that path before each event so a full drive does not halt recording.

## Notes

Telestream Wirecast is a commercial product of Telestream, LLC. Windows is a trademark of Microsoft Corporation. All product names and stream platforms mentioned are the property of their respective owners and are referenced only for identification.

<!-- m:c02ebced77 -->

