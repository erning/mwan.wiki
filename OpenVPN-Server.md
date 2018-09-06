```
set interfaces openvpn vtun8 mode server

set interfaces openvpn vtun8 description VPN-SERVER
set interfaces openvpn vtun8 firewall in modify POLICY_ROUTE

set interfaces openvpn vtun8 encryption aes256
set interfaces openvpn vtun8 hash sha256

set interfaces openvpn vtun8 local-port 1194
set interfaces openvpn vtun8 protocol udp
set interfaces openvpn vtun8 replace-default-route
set interfaces openvpn vtun8 server name-server 192.168.0.1
set interfaces openvpn vtun8 server push-route 192.168.0.1/24
set interfaces openvpn vtun8 server subnet 192.168.1.1/24

set interfaces openvpn vtun8 openvpn-option '--script-security 3'
set interfaces openvpn vtun8 openvpn-option '--client-cert-not-required'
set interfaces openvpn vtun8 openvpn-option '--auth-user-pass-verify /config/openvpn/server/auth.sh via-env'
set interfaces openvpn vtun8 openvpn-option '--duplicate-cn'
set interfaces openvpn vtun8 openvpn-option '--user nobody'
set interfaces openvpn vtun8 openvpn-option '--group nogroup'

set interfaces openvpn vtun8 tls ca-cert-file '/config/openvpn/server/ca.pem'
set interfaces openvpn vtun8 tls cert-file    '/config/openvpn/server/server.crt.pem'
set interfaces openvpn vtun8 tls dh-file      '/config/openvpn/server/dh2048.pem'
set interfaces openvpn vtun8 tls key-file     '/config/openvpn/server/server.key.pem'
```

----

#### Create CA
```
/usr/lib/ssl/misc/CA.sh -newca
```

#### Server Certificate
```
/usr/lib/ssl/misc/CA.sh -newreq
/usr/lib/ssl/misc/CA.sh -sign
```

```
mv newcert.pem server.crt.pem
mv newkey.pem server.key.pem
rm newreq.pem
openssl rsa -in server.key.pem -out server-decrypted.key.pem
```

#### DH Param
```
openssl dhparam -out dh2048.pem -2 2048
```
takes loooong time, 20 minutes?

#### Client Certificate
```
/usr/lib/ssl/misc/CA.sh -newreq
/usr/lib/ssl/misc/CA.sh -sign
```

```
mv newcert.pem client.crt.pem
mv newkey.pem client.key.pem
rm newreq.pem
openssl rsa -in client.key.pem -out client-decrypted.key.pem
```

### Client config
```
client
dev tun
proto udp
remote <FQDN or WANIP of the Edgerouter> 1194
cipher AES-256-CBC
auth SHA256
resolv-retry infinite
redirect-gateway def1
nobind
persist-key
persist-tun
user nobody
group nogroup
verb 3
auth-user-pass

<ca>
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
</ca>

<cert>
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
</cert>

<key>
-----BEGIN RSA PRIVATE KEY-----
-----END RSA PRIVATE KEY-----
</key>
```