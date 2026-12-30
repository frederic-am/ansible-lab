# proxmox-network

Configure le pare-feu natif de Proxmox (backend nftables), le NAT du lab et le routage IPv4 de l'hôte.

> **Attention :** ce rôle remplace tout le pare-feu de l'hôte. Il ne s'exécute que si `proxmox_dedicated_host` vaut `true`. Sur un hôte qui porte aussi d'autres réseaux, laisser `false` et reprendre les règles du lab dans la configuration existante.

## Pare-feu

- `templates/host.fw.j2` : flux autorisés vers l'hôte et entre les VLAN.
- Politique de transfert par défaut : `DROP`, définie dans `/etc/pve/firewall/cluster.fw`.
- Les connexions déjà établies sont gérées par le backend `proxmox-firewall`.

| Source | Destination | Port | Usage |
|---|---|---|---|
| Bastion | Tous les VLAN | 22/tcp | SSH |
| Bastion | VLAN 50 | 3389/tcp | Bureau à distance Windows |
| Proxy | Applications | 3000/tcp | Gitea |
| Proxy | Supervision | 3000, 9090/tcp | Grafana, Prometheus |
| Supervision | Tous les VLAN | 9100, 18080/tcp | Node Exporter, cAdvisor |
| Supervision | Proxy | 8082/tcp | Métriques Traefik |
| Sauvegarde | Applications, proxy | 22, 873/tcp | SSH, rsync |
| Serveur AD | Internet | 123/udp | NTP |
| Tous les VLAN | Résolveur DNS | 53/tcp, 53/udp | DNS |
| Tous les VLAN | Internet | 80, 443/tcp | Mises à jour |

## NAT

Le NAT est indépendant du pare-feu Proxmox. La table `ip lab_nat` masque `10.35.0.0/16` derrière `vmbr0`.

- `files/lab-nat.nft` : règle de NAT, validée avec `nft --check` au déploiement.
- `files/lab-nat.service` : chargement au démarrage.

Aucun `flush ruleset` n'est utilisé, pour ne pas effacer les règles gérées par Proxmox.

## Amélioration prévue

- [ ] Limiter les flux HTTP et HTTPS à la sortie vers Internet (`vmbr0`), au lieu de toutes les destinations.
