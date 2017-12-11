### Status Requests

When an Indigo sends a Status Request to an Ex-Link device, the plugin is able to query several settings directly from a supported TV:

* Power (boolean)
* Selected Input (TV / HDMI1 / SmartHub / etc)
* Current Volume (integer)
* Current Channel (integer)
* Current Mute State (boolean)
* Picture Mode (Dynamic / Standard / etc)
* Sound Mode (Music / Movie / etc)
* Picture Size (Zoom / Wide Fit / etc)

Unfortunately Ex-Link devices do not provide unsolicited notification of setting changes.  If you expect any of these settings to be changed via other mechanisms, the only way to keep Indigo informed is to periodically poll the device for its current status.