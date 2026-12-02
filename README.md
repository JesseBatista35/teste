
[p585600@caddeapllx1790 ~]$ sudo ls -l --time-style=full-iso /etc/NetworkManager/system-connections/
[sudo] senha para p585600:
total 8
-rw------- 1 root root 415 2026-10-05 09:11:26.224645432 -0300 VMware-customization-ens192.nmconnection
-rw------- 1 root root 393 2026-10-05 09:11:26.231645433 -0300 VMware-customization-ens224.nmconnection
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ sudo journalctl -u NetworkManager --since "2026-11-01" | grep -iE "10\.188|ens256" | head -50
nov 24 16:54:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550042.0956] device (eth0): interface index 5 renamed iface from 'eth0' to 'ens256'
nov 24 16:54:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550042.1044] device (ens256): state change: unmanaged -> unavailable (reason 'managed', sys-iface-state: 'external')
nov 24 16:54:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550042.1119] settings: (ens256): created default wired connection 'Conexão cabeada 1'
nov 24 16:54:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550042.1123] device (ens256): carrier: link connected
nov 24 16:54:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550042.1125] device (ens256): state change: unavailable -> disconnected (reason 'carrier-changed', sys-iface-state: 'managed')
nov 24 16:54:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550042.1139] device (ens256): Activation: starting connection 'Conexão cabeada 1' (9a38dcf1-6763-37a2-82ef-f6eba0acb2f1)
nov 24 16:54:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550042.1140] device (ens256): state change: disconnected -> prepare (reason 'none', sys-iface-state: 'managed')
nov 24 16:54:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550042.1143] device (ens256): state change: prepare -> config (reason 'none', sys-iface-state: 'managed')
nov 24 16:54:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550042.1153] device (ens256): state change: config -> ip-config (reason 'none', sys-iface-state: 'managed')
nov 24 16:54:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550042.1161] dhcp4 (ens256): activation: beginning transaction (timeout in 45 seconds)
nov 24 16:54:47 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550087.1584] device (ens256): state change: ip-config -> failed (reason 'ip-config-unavailable', sys-iface-state: 'managed')
nov 24 16:54:47 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <warn>  [1795550087.1588] device (ens256): Activation: failed for connection 'Conexão cabeada 1'
nov 24 16:54:47 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550087.1590] device (ens256): state change: failed -> disconnected (reason 'none', sys-iface-state: 'managed')
nov 24 16:54:47 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550087.1660] dhcp4 (ens256): canceled DHCP transaction
nov 24 16:54:47 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550087.1661] dhcp4 (ens256): activation: beginning transaction (timeout in 45 seconds)
nov 24 16:54:47 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550087.1661] dhcp4 (ens256): state changed no lease
nov 24 16:54:47 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550087.1673] device (ens256): Activation: starting connection 'Conexão cabeada 1' (9a38dcf1-6763-37a2-82ef-f6eba0acb2f1)
nov 24 16:54:47 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550087.1673] device (ens256): state change: disconnected -> prepare (reason 'none', sys-iface-state: 'managed')
nov 24 16:54:47 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550087.1675] device (ens256): state change: prepare -> config (reason 'none', sys-iface-state: 'managed')
nov 24 16:54:47 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550087.1679] device (ens256): state change: config -> ip-config (reason 'none', sys-iface-state: 'managed')
nov 24 16:54:47 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550087.1689] dhcp4 (ens256): activation: beginning transaction (timeout in 45 seconds)
nov 24 16:55:32 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550132.1583] device (ens256): state change: ip-config -> failed (reason 'ip-config-unavailable', sys-iface-state: 'managed')
nov 24 16:55:32 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <warn>  [1795550132.1593] device (ens256): Activation: failed for connection 'Conexão cabeada 1'
nov 24 16:55:32 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550132.1595] device (ens256): state change: failed -> disconnected (reason 'none', sys-iface-state: 'managed')
nov 24 16:55:32 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550132.1681] dhcp4 (ens256): canceled DHCP transaction
nov 24 16:55:32 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550132.1682] dhcp4 (ens256): activation: beginning transaction (timeout in 45 seconds)
nov 24 16:55:32 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550132.1683] dhcp4 (ens256): state changed no lease
nov 24 16:55:32 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550132.1697] device (ens256): Activation: starting connection 'Conexão cabeada 1' (9a38dcf1-6763-37a2-82ef-f6eba0acb2f1)
nov 24 16:55:32 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550132.1698] device (ens256): state change: disconnected -> prepare (reason 'none', sys-iface-state: 'managed')
nov 24 16:55:32 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550132.1701] device (ens256): state change: prepare -> config (reason 'none', sys-iface-state: 'managed')
nov 24 16:55:32 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550132.1705] device (ens256): state change: config -> ip-config (reason 'none', sys-iface-state: 'managed')
nov 24 16:55:32 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550132.1714] dhcp4 (ens256): activation: beginning transaction (timeout in 45 seconds)
nov 24 16:56:17 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550177.1589] device (ens256): state change: ip-config -> failed (reason 'ip-config-unavailable', sys-iface-state: 'managed')
nov 24 16:56:17 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <warn>  [1795550177.1598] device (ens256): Activation: failed for connection 'Conexão cabeada 1'
nov 24 16:56:17 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550177.1600] device (ens256): state change: failed -> disconnected (reason 'none', sys-iface-state: 'managed')
nov 24 16:56:17 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550177.1671] dhcp4 (ens256): canceled DHCP transaction
nov 24 16:56:17 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550177.1672] dhcp4 (ens256): activation: beginning transaction (timeout in 45 seconds)
nov 24 16:56:17 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550177.1672] dhcp4 (ens256): state changed no lease
nov 24 16:56:17 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550177.1685] device (ens256): Activation: starting connection 'Conexão cabeada 1' (9a38dcf1-6763-37a2-82ef-f6eba0acb2f1)
nov 24 16:56:17 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550177.1686] device (ens256): state change: disconnected -> prepare (reason 'none', sys-iface-state: 'managed')
nov 24 16:56:17 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550177.1688] device (ens256): state change: prepare -> config (reason 'none', sys-iface-state: 'managed')
nov 24 16:56:17 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550177.1692] device (ens256): state change: config -> ip-config (reason 'none', sys-iface-state: 'managed')
nov 24 16:56:17 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550177.1701] dhcp4 (ens256): activation: beginning transaction (timeout in 45 seconds)
nov 24 16:57:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550222.1593] device (ens256): state change: ip-config -> failed (reason 'ip-config-unavailable', sys-iface-state: 'managed')
nov 24 16:57:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <warn>  [1795550222.1597] device (ens256): Activation: failed for connection 'Conexão cabeada 1'
nov 24 16:57:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550222.1599] device (ens256): state change: failed -> disconnected (reason 'none', sys-iface-state: 'managed')
nov 24 16:57:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550222.1741] dhcp4 (ens256): canceled DHCP transaction
nov 24 16:57:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550222.1741] dhcp4 (ens256): activation: beginning transaction (timeout in 45 seconds)
nov 24 16:57:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550222.1741] dhcp4 (ens256): state changed no lease
nov 24 17:02:02 caddeapllx1790.agil.nprd.caixa.gov.br NetworkManager[824]: <info>  [1795550522.1601] device (ens256): Activation: starting connection 'Conexão cabeada 1' (9a38dcf1-6763-37a2-82ef-f6eba0acb2f1)
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ udo grep -rl "10.188.15.58" /etc 2>/dev/null
^C
[p585600@caddeapllx1790 ~]$ sudo grep -rl "10.188.15.58" /etc 2>/dev/null
[p585600@caddeapllx1790 ~]$
