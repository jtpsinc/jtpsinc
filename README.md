# Hi, I'm jtpsinc

I work on Linux graphics and firmware for RISC-V boards, mostly on a StarFive VisionFive 2 running Ubuntu 24.04.

## From a blank screen to a RISC-V desktop

My monitor went dark as soon as Ubuntu took over from the bootloader. Getting the picture back led me from the HDMI driver to an XFCE desktop, experimental PowerVR graphics and hardware video decoding.

| Project | What you can try |
| --- | --- |
| [HDMI and audio](https://github.com/jtpsinc/jh7110-hdmi-ubuntu-24.04) | Boot once with a patched kernel for HDMI video and sound. Ubuntu's kernel stays the default. |
| [XFCE desktop](https://github.com/jtpsinc/jh7110-desktop-ubuntu-24.04) | Install XFCE and browse the web using software rendering. |
| [PowerVR graphics](https://github.com/jtpsinc/jh7110-gpu-ubuntu-24.04) | Run Vulkan applications and use OpenGL through Zink with a separate Mesa build. |
| [Hardware video decoding](https://github.com/jtpsinc/jh7110-video-ubuntu-24.04) | Decode H.264 and H.265 with the Wave511 using FFmpeg or GStreamer. [Desktop playback](https://github.com/jtpsinc/jh7110-video-ubuntu-24.04#showing-video) is still limited by the display driver. |

## The fifth core

Ubuntu runs on four of the JH7110's cores. The fifth, a SiFive S7, normally sleeps after power-on. My [fifth-core project](https://github.com/jtpsinc/jh7110-fifth-core-ubuntu-24.04) lets you build and launch bare-metal programs on the S7 from Ubuntu. One [timing test](https://github.com/jtpsinc/jh7110-fifth-core-ubuntu-24.04#steady-pulses) toggles a GPIO pin every 100 microseconds while all four Linux cores are busy.

This experiment replaces the board's boot firmware. Read the [recovery instructions](https://github.com/jtpsinc/jh7110-fifth-core-ubuntu-24.04#the-way-back) before trying it.

## Other projects

- **[Mac System Dashboard](https://github.com/jtpsinc/mac-system-dashboard)** shows live CPU, memory, temperature and network readings in a browser. You can look back through 30 days of history to see when a change started.
- **[Streamline](https://github.com/jtpsinc/Streamline)** is a World of Warcraft: Forever addon that helps you decide which loot to keep, tracks items and auction prices across characters, and cuts down on repetitive quest clicks.

## XFCE on the VisionFive 2

[![XFCE at 2560 × 1440 on the VisionFive 2](https://raw.githubusercontent.com/jtpsinc/jh7110-desktop-ubuntu-24.04/main/docs/screenshot.png)](https://github.com/jtpsinc/jh7110-desktop-ubuntu-24.04)

The screenshot shows XFCE at 2560 × 1440. In a separate [graphics test](https://github.com/jtpsinc/jh7110-gpu-ubuntu-24.04#status) on the 8 GB v1.3B board, `kmscube` ran directly on the display at **24 fps at 3840 × 2160**, matching the monitor's 24 Hz refresh rate in that mode.
