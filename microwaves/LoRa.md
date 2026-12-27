### Meshtastic

[Meshtastic](https://meshtastic.org/) is an open-source project that uses low-power LoRa radios to exchange short messages and GPS positions without cell service or an internet connection. A phone connects to a nearby radio over Bluetooth, and that radio sends messages over the air. Other nodes can relay them, extending coverage beyond a single radio link.

I’m experimenting with a SenseCAP T1000‑E around Rome to see which nodes I can reach directly, how messages travel through the local mesh, and how buildings and terrain affect reception.

#### Adding a channel (December 2026)

Adding a channel allows to experiment with specific devices.  

A channel has:

- a name: e.g. IK0YUP-ch01
- PSK: A Pre-Shared key to exchange messages and precise GPS location.  The name and PSK has to be the same in all the nodes of the channel.  In italy it is forbidden to use encrypted messages by hamradio, so this feature will be deactivated for this experiment using AQ== for the PSK key, which is the standard for MediumFast channel.
- Position enabled: yes/no
- Precise location: yes/no, to send precise (15bit) location. To send the 15bit location, the channel has to be primary and not secondary.  The secondary channels are limited to 12bit accuracy.
 
