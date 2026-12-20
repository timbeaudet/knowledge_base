# Dual PC Streaming Setup

The Source Rig is the gaming PC or where game development will happen from, while the Streaming Rig is where the final OBS scenes get processed sent to twitch.

On macOS (which for me is the Streaming Rig)

1. Install the latest OBS software.
2. Install [DistroAV](https://github.com/DistroAV/DistroAV)
3. Install [NDI Runtime](https://github.com/DistroAV/DistroAV/discussions/831)
4. I had also installed [NDI Tools](https://ndi.video/tools/) but that is not necessary on the Streaming Rig.

On the Source Rig:

1. Install [NDI Tools](https://ndi.video/tools/)
2. Run NDI Launcher, choose Screen Capture (which runs in the System Tray)
3. Probably use the cog wheel to Launch (Screen Capture) at Startup
4. In System Tray, Right-click audio source and send the System Audio
5. (for Falcon other machines may want to send the screen too?).
