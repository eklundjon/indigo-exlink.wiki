### Device Actions

Most plugin functionality is exposed via device actions.  Not all TVs support all actions -- for example, if you have a plasma TV, don't expect the backlight controls to work. The sound commands only work when audio is routed to the TV's internal speakers. Some settings might have a different name on your TV (for example, the Surround and Dialog settings may or may not be SRS co-branded), and different models have different names for the various sound and picture modes, or different numbers of supported modes. If you select a mode that's not supported by your TV, expect to see the "Not Available" error briefly appear on the display.

This plugin doesn't expose an "arbitrary ex-link command" API because I've added all the ex-link commands I've been able to find in multiple documentation sources.  If you find any commands that this plugin doesn't support, please send me your documentation and I'll be happy to add them.

* Set Volume
* Set Channel
* Set Picture Mode
* Set Picture Size
* Set Sound Mode
* Set TV Mode Antenna/Cable
* Set Language (English/Spanish/French/Korean/Japanese)
* [Send Picture Command](https://github.com/eklundjon/indigo-exlink/wiki/Action-Picture-Command)
* [Send Sound Command](https://github.com/eklundjon/indigo-exlink/wiki/Action-Sound-Command)
* [Send 3D Command](https://github.com/eklundjon/indigo-exlink/wiki/Action-3D-Command)
* [Send Button Press](https://github.com/eklundjon/indigo-exlink/wiki/Action-Button-Press)
