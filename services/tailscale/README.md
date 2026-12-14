# tailscale

Peer-to-peer VPN.

## Web console

The web console can be accessed at `https://console.tailscale.com`.

## Homelab settings

To remove key expiry for the homelab device, in the web console go to:

```bash
Network->Machines
```

Click on the three dots of the homelab device and `Disable key expiry`.

This guarantees that the device does not drop off from the tailnet.

## DNS settings

To modify the DNS, in the web console go to:

```bash
Network->DNS
```

Here add the IP address of the DNS server (`100.67.231.32`) as global nameserver and tick `Override DNS servers`.

## SNAT settings

To disable SNAT, run:

```bash
sudo tailscale set --snat-subnet-routes=false
```

This avoids that Tailscale rewrites the source IP of the device that sent the packet. In this way, Adguard logs will show the correct IP of the device in the tailnet network and it will not display the rewritten one (Docker Bridge: `172.18.0.1`).
