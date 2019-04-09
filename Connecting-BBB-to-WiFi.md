Not all versions of BBB have a WiFi module.

* Run `connmanctl technologies` on the BBB root to see current wireless status.
* `sudo connmanctl`
* `enable wifi`
* `scan wifi` You should get a scan complete message. If there is an error run `tether wifi disable`
* `services`
* `agent on`
* `connect <wifiname>`
* `config <wifiname> --ipv4 manual <BBB wifi IP> 255.255.255.0 <router IP> --nameservers 8.8.8.8`
* `quit`
* Note that the BBB Wifi IP should belong to the Wifi subnet and is different from 192.168.7.2 that is used to connect to BBB over USB. 