# proxmox-host-network

Déploie `/etc/network/interfaces` sur l'hôte Proxmox : le pont du LAN (`vmbr0`) et le pont du lab (`vmbr2`), avec une passerelle par VLAN.

> **Attention :** ce rôle remplace toute la configuration réseau de l'hôte. Il ne s'exécute que si `proxmox_dedicated_host` vaut `true`.

| VLAN | Rôle | Réseau | Passerelle |
|---|---|---|---|
| 10 | Proxy, bastion | 10.35.10.0/24 | 10.35.10.1 |
| 20 | Applications | 10.35.20.0/24 | 10.35.20.1 |
| 30 | Supervision | 10.35.30.0/24 | 10.35.30.1 |
| 40 | Sauvegarde | 10.35.40.0/24 | 10.35.40.1 |
| 50 | Postes, Windows | 10.35.50.0/24 | 10.35.50.1 |

Les adresses du LAN viennent de `inventory/dev/group_vars/all/local.yml`.
