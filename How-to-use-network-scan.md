![upsnap-scan](https://github.com/seriousm4x/UpSnap/assets/23456686/2c41bbba-19de-42f1-b40e-baf22d206e38)

# Requirements

* Network scan needs `nmap` to be installed (already included with the Docker image)
* Put in the IP range of your local network (for example `192.168.0.0/24`).
* On Linux, `nmap` network scan requires `NET_RAW` capability, so make sure it is granted to the container/binary.

# Scanning

When you press the button UpSnap will scan your network (it might take some seconds). The results are shown below where you can easily add the found devices.

![upsnap-scan-results](https://github.com/seriousm4x/UpSnap/assets/23456686/1cd1414a-c8cd-4f9e-92ae-4713ee5c5828)
