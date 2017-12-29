**indigo-exlink** is a plugin for the [Indigo](http://www.indigodomo.com/) smart home server that integrates the Samsung Ex-Link serial control protocol for televisions.

## Why ExLink?

The controls available via ExLink differ from those available via IP.  Critically, most TVs can be turned on via ExLink even when their IP controls are only available after the TV is powered on.

## Requirements

1. [Indigo 7](http://www.indigodomo.com/) or later
2. Samsung TV with an [ExLink](http://smartsamsungtv.com/what-is-the-samsung-smarttv-exlink-port/) port
3. Suitable RS232 connection to Indigo server

## Compatible Hardware

This plugin supports any Samsung TV with an Ex-Link port.  Some TVs have obfuscated or disabled ports that can be made to work; Google can help find more details about your specific TV model.  Not all plugin functions are supported on all TVs, and not all TV functions are necessarily available in the plugin.

## Installation Instructions

1. Download the latest stable release from the [Indigodomo plugin store](http://www.indigodomo.com/pluginstore/125/).
2. Follow [standard plugin installation process](http://wiki.indigodomo.com/doku.php?id=indigo_7_documentation:getting_started#installing_plugins_configuring_plugin_settings_permanently_removing_plugins)

Adventurous users may find beta/testing/development releases in [Github](https://github.com/eklundjon/indigo-exlink/releases)

## Usage

Select the appropriate local or remote serial port for your TV when creating the Indigo device.  Use Indigo's
"Send Status Request" function to query the TV and populate the device's [state variables](https://github.com/eklundjon/indigo-exlink/wiki/Status-Requests).  Use [Device Actions](https://github.com/eklundjon/indigo-exlink/wiki/Actions) to your control your TV from control pages or other Indigo devices.

## Issues

If you find a problem, first check and see if it's a [known issue](https://github.com/eklundjon/indigo-exlink/issues).  If you've found a new problem or have information about new device responses, please [open a new issue](https://github.com/eklundjon/indigo-exlink/issues/new).

***

All product names, logos, and brands are property of their respective owners and are used here for identification purposes only. Use of these names, logos, or brands does not imply endorsement.  This project is not affiliated with or supported by Samsung or Indigo Domotics.