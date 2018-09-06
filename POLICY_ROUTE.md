### RULES

假设有两条宽带线路，移动和电信，另外还有一条 VPN 通道。并且建立了如下 4 个负载均衡，

lb-group      | description
------------- | ------------------
`WLB-CM`      | 移动为主，电信备份
`WLB-CT`      | 电信为主，移动备份
`WLB-GFW`     | VPN 为主，移动备份
`WLB-DEFAULT` | 移动、电信各 50% 均衡

那么策略路由的规则是

- 来源地址在 `client-prefer-cm` 里的，走移动宽带（`WLB-CM`）
- 来源地址在 `client-prefer-ct` 里的，走电信宽带（`WLB-CT`）
- 来源地址在 `client-prefer-gfw` 里的，走 VPN 通道（`WLB-GFW`）
- 目标地址在 `cm-network` 移动的，走移动宽带（`WLB-CM`）
- 目标地址在 `ct-network` 电信的，走电信宽带（`WLB-CT`）
- 目标地址在 `gfwlist` 里的，走 VPN 通道（`WLB-GFW`）
- 来源地址在 `client-default-gfw` 里的，走（`WLB-GFW`）
- 其余的，走双线负载均衡（`WLB-DEFAULT`）