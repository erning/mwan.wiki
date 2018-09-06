### Firewall

```
set firewall name WAN_LOCAL rule 11 action accept
set firewall name WAN_LOCAL rule 11 description 'allow IKE'
set firewall name WAN_LOCAL rule 11 destination port 500
set firewall name WAN_LOCAL rule 11 protocol udp

set firewall name WAN_LOCAL rule 12 action accept
set firewall name WAN_LOCAL rule 12 description 'allow ESP'
set firewall name WAN_LOCAL rule 12 protocol esp

set firewall name WAN_LOCAL rule 13 action accept
set firewall name WAN_LOCAL rule 13 description 'allow NAT-T'
set firewall name WAN_LOCAL rule 13 destination port 4500
set firewall name WAN_LOCAL rule 13 protocol udp

set firewall name WAN_LOCAL rule 14 action accept
set firewall name WAN_LOCAL rule 14 description 'allow L2TP'
set firewall name WAN_LOCAL rule 14 destination port 1701
set firewall name WAN_LOCAL rule 14 protocol udp
```

### VPN

假设使用 PPPoE 得到动态的外网 IP
```
set vpn ipsec auto-firewall-nat-exclude disable
set vpn ipsec ipsec-interfaces interface pppoe0
set vpn ipsec nat-networks allowed-network 0.0.0.0/0
set vpn ipsec nat-traversal enable

set vpn l2tp remote-access authentication mode local
set vpn l2tp remote-access authentication local-users username <user1> password <password1>
set vpn l2tp remote-access authentication local-users username <user2> password <password2>

set vpn l2tp remote-access client-ip-pool start 192.168.1.101
set vpn l2tp remote-access client-ip-pool stop  192.168.1.199
set vpn l2tp remote-access dns-servers server-1 192.168.0.1

set vpn l2tp remote-access ipsec-settings authentication mode pre-shared-secret
set vpn l2tp remote-access ipsec-settings authentication pre-shared-secret <shared-secret>
set vpn l2tp remote-access ipsec-settings ike-lifetime 3600
set vpn l2tp remote-access ipsec-settings lifetime 3600
set vpn l2tp remote-access idle 1800

set vpn l2tp remote-access outside-address 0.0.0.0
```

> 如果外网是静态 IP 地址，上面最后一行改为
> ```
> set vpn l2tp remote-access outside-address <ip-address>
> ```

> 外网是通过 DHCP 获取的 IP 地址，上面最后一行改为
> ```
> set vpn l2tp remote-access dhcp-interface <ethX>
> ```

### Policy Route
为了让 L2TP 进来的数据也走策略路由，需要手工执行以下命令（可以加到 `/config/scripts/post-config.d/`）
```
$ sudo iptables -t mangle -A VYATTA_FW_IN_HOOK -i l2tp+ -j POLICY_ROUTE
```
