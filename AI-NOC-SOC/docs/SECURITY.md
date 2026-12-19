# Security controls and publication boundaries

The lab uses a segmented virtual network, VPN access and SSH local forwards, loopback monitoring interfaces, a read-only security-index data source, authenticated APIs and a persistent nftables rule protecting the NetAlertX API's non-loopback listener.

The Windows client reachability test confirmed SSH access and blocked direct access to the seven tested web/API/metrics ports. The firewall counter did not increment during that specific test; upstream filtering or routing may have blocked the probe. This evidence does not establish absence of exposure from every network or interface.

## Publication rules

- Never publish raw .env, private keys, WireGuard profiles, access tokens, cookies, bearer headers, credentials or live data-source secrets.
- Review exported dashboard URLs, queries, UIDs, internal names, IP addresses, MACs and screenshots. Publish only redacted copies.
- Keep raw evidence and the original SHA-256 manifest private; build a separate manifest for redacted derivatives.
- Rotate any previously disclosed secret before release, verify the old secret no longer works and retest integrations. Do not place the replacement in chat, shell history, Git or screenshots.
- Use least privilege for data-source and administrative accounts; retain local service isolation.

Reference: [GitHub sensitive-data guidance](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).
