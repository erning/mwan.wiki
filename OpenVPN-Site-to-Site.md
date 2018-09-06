### Shared Key

```
generate vpn openvpn-key /config/openvpn/shared.key
```

### Site A

```
set interfaces openvpn vtun9 firewall in name RAN_IN
set interfaces openvpn vtun9 firewall local name RAN_LOCAL
set interfaces openvpn vtun9 firewall out name RAN_OUT

set interfaces openvpn vtun9 mode site-to-site
set interfaces openvpn vtun9 protocol udp

set interfaces openvpn vtun9 local-port 1195
set interfaces openvpn vtun9 local-address 192.168.255.1
set interfaces openvpn vtun9 remote-address 192.168.255.2

set interfaces openvpn vtun9 remote-host <FQDN of Site B>
set interfaces openvpn vtun9 remote-port 1195

set interfaces openvpn vtun9 shared-secret-key-file /config/openvpn/shared.key
```

### Site B

```
set interfaces openvpn vtun9 firewall in name RAN_IN
set interfaces openvpn vtun9 firewall local name RAN_LOCAL
set interfaces openvpn vtun9 firewall out name RAN_OUT

set interfaces openvpn vtun9 mode site-to-site
set interfaces openvpn vtun9 protocol udp

set interfaces openvpn vtun9 local-port 1195
set interfaces openvpn vtun9 local-address 192.168.255.2
set interfaces openvpn vtun9 remote-address 192.168.255.1

set interfaces openvpn vtun9 remote-host <FQDN of Site A>
set interfaces openvpn vtun9 remote-port 1195

set interfaces openvpn vtun9 shared-secret-key-file /config/openvpn/shared.key
```

### Other Options

```
set interfaces openvpn vtun9 openvpn-option "--float"
set interfaces openvpn vtun9 openvpn-option "--ping 10"
set interfaces openvpn vtun9 openvpn-option "--ping-restart 20"
set interfaces openvpn vtun9 openvpn-option "--ping-timer-rem"
set interfaces openvpn vtun9 openvpn-option "--persist-tun"
set interfaces openvpn vtun9 openvpn-option "--persist-key"
set interfaces openvpn vtun9 openvpn-option "--user nobody"
set interfaces openvpn vtun9 openvpn-option "--group nogroup"
```