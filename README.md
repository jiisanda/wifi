# Wifi discovery

## SSID 

* wifi n/ws identifiers
* this is used to help wireless devices identify and connect to a particular n/w.
* this is basically wifi names `Home` `Cafe_Guest` `Airport_WiFi`
* up to 52 bytes long can have letters, numbers, spaces and special characters
* ssids are just identifiers and provides no security or internet connectivity

## how wifi ssid work?

* routers or ap (access points) advertise their ssids via `beacon frames` these are management frames.

* becon frames allow nearby wireless devices to discover available networks.

the connection process generally works as:
* a wireless access point advertises its n/w informations
* your smartphone or device scans for nearby wireless n/ws
* available ssids appear in your device's wifi settings
* we select a n/w we want to connect to.
* device completes the required authentication and connection process.
* if everything is well... we start browsing...

## in get-ssid

1. iw reports frequencies not channels
2. if we do `./get-ssid -d <device>` -> `print_result` runs in `sudo iw dev <device>` and greps -o kepp only four kinds of lines for each access point:
```
BSS aa:bb:cc:dd:ee:ff ->the access point's MAC address
freq: 23437 -> frequency
signal: -52 dBm -> signal strength
SSID: Cafe_Guest -> network name
```
3. check_interface: checks and makes sure the interface state is up, if its not it cleares the interface address, brings it up, and asks dhcpcd for an IP address. 
