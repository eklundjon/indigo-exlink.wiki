### Device Actions

Most plugin functionality is exposed via device actions.  Not all TVs support all actions -- for example, if you have a plasma TV, don't expect the backlight controls to work. The sound commands only work when audio is routed to the TV's internal speakers. Some settings might have a different name on your TV (for example, the Surround and Dialog settings may or may not be SRS co-branded), and different models have different names for the various sound and picture modes, or different numbers of supported modes. If you select a mode that's not supported by your TV, expect to see the "Not Available" error briefly appear on the display.

This plugin doesn't expose an "arbitrary ex-link command" API because I've added all the ex-link commands I've been able to find in multiple documentation sources.  If you find any commands that this plugin doesn't support, please send me your documentation and I'll be happy to add them.

* Set Input
* Set Volume
* Set Channel
* Set Picture Mode
* Set Picture Size
* Set Sound Mode
* Send Picture Command
  * Set Black Tone (Off/Dark/Darker/Darkest)
  * Set Dynamic Contrast (Off/Low/Medium/High)
  * Set RGB-Only Mode (Red/Green/Blue/Off)
  * Set Color Space (Auto/Native/Custom)
  * Set Edge Enhancement (On/Off)
  * Set xvYCC (On/Off)
  * Set Motion Lighting (On/Off)
  * Set LED Motion Plus (Off/Normal/Cinema/Ticker)
  * Set Color Tone (Cool/Normal/Warm1/Warm2)
  * Set Digital Noise Filter (Off/Low/Medium/High/Auto/Auto Visualizer)
  * Set MPEG Noise Filter (Off/Low/Medium/High/Auto)
  * Set HDMI Black Level (Low/Normal)
  * Set Film Mode (Off/Auto1/Auto2)
  * Set Auto-Motion Plus (Off/Smooth/Standard/Clear/Custom/Demo)
  * Set Backlight Level (0-20)
  * Set Contrast Level (0-100)
  * Set Brightness (0-100)
  * Set Sharpness (0-100)
  * Set Color (0-100)
  * Set Tint (G50-0-R50)
  * Set Shadow Detail (-2 - 2)
  * Set Gamma (-2 - 2)
  * Set White Balance (RGB offsets, RGB gains)
  * Reset Picture
  * Reset White Balance
* Send Sound Command
  * Set SRS Surround (On/Off)
  * Set SRS Dialog Enhancement (On/Off)
  * Set Multi-Track Sound (MTS) Source (SAP/Stereo/Mono)
  * Set Auto-Volume (Off/Normal/Night)
  * Select Speakers (Internal/External)
  * Set Balance (Left/Right)
  * Set Graphic EQ 100Hz/300Hz/1Khz/3Khz/10Khz (+/- 10)
  * Reset Sound
  * Reset Graphic EQ
* Send 3D command
  * Set 3D Mode
  * Set 3D->2D
  * Set Auto-View
  * Set Viewpoint (-5 - 5)
  * Set Depth (1-10)
  * 3D Picture Correction
* Set TV Mode Antenna/Cable
* Set Language (English/Spanish/French/Korean/Japanese)
* Send button press
  * Menu
  * Up
  * Down
  * Left
  * Right
  * Enter
  * Exit
  * Mute
  * Vol+
  * Vol-
  * Ch+
  * Ch-
  * PrevCh
  * FavCh
  * ChAdd
  * Caption
  * Sleep
  * Guide
  * Info
  * Return
  * Tools
  * Red
  * Green
  * Yellow
  * Blue
  * Play
  * Pause
  * Stop
  * Rewind
  * FFwd
  * Skip Fwd
  * Skip Back
  * Source
  * Picture Mode
  * Sound Mode
  * Channel List
  * Digits 0 - 9
