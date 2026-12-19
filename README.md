# Hi, I'm jtpsinc

I work on Linux graphics for RISC-V boards and hardware monitoring for macOS.

## From Ubuntu Server to a RISC-V desktop

On my StarFive VisionFive 2, the screen went dark as soon as Ubuntu took over from the bootloader. These three projects show how I got from that blank screen to a working XFCE desktop with experimental PowerVR acceleration.

| Project | What you can try |
| --- | --- |
| [HDMI and audio](https://github.com/jtpsinc/jh7110-hdmi-ubuntu-24.04) | Boot a patched kernel once, keeping Ubuntu's kernel as the default. |
| [XFCE desktop](https://github.com/jtpsinc/jh7110-desktop-ubuntu-24.04) | Log in on the monitor and browse the web using software rendering. |
| [PowerVR graphics](https://github.com/jtpsinc/jh7110-gpu-ubuntu-24.04) | Run Vulkan applications and OpenGL through Zink with a separate Mesa build. |

[![XFCE at 2560 × 1440 on the VisionFive 2](https://raw.githubusercontent.com/jtpsinc/jh7110-desktop-ubuntu-24.04/main/docs/screenshot.png)](https://github.com/jtpsinc/jh7110-desktop-ubuntu-24.04)

On the 8 GB v1.3B board, `kmscube` ran at **24 fps at 3840 × 2160**, matching the display's 24 Hz refresh rate. See the [test results and limitations](https://github.com/jtpsinc/jh7110-gpu-ubuntu-24.04#status) before trying the GPU kernel.

## Mac System Dashboard

I built [a browser dashboard](https://github.com/jtpsinc/mac-system-dashboard) to see what my Mac mini is doing, from individual temperature sensors to UPS battery life. It uses Python's standard library and two small C helpers.
