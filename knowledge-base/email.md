# FleetTrack e-pošta in MCP

**Stanje 3. decembra 2026.** Predal `info@fleettrack.eu` je ustvarjen pri Domenci. Dostava med njim in Gmailom `uros@majeric.si` je bila preverjena v obe smeri. Gmail je za sporočilo iz FleetTracka potrdil SPF, DKIM in DMARC.

## Dostop in upravljanje

- [Spletna pošta FleetTrack](https://webmail.fleettrack.eu/) odpira prijavo prek HTTPS. Uporabniško ime je celoten naslov `info@fleettrack.eu`.
- [Portal Domenca](https://www.domenca.com/portal/prijava/) → **Gostovanja** → **fleettrack.eu** → **Prijava** → **Email Accounts** za upravljanje predala. Za trenutni javni ključ odpri **Email Deliverability** → **Manage** → **DKIM**.
- [Cloudflare DNS za fleettrack.eu](https://dash.cloudflare.com/a3f34e2bdfa869651e27fe2f87ddafd8/fleettrack.eu/dns/records) je mesto za spremembe javnih zapisov. Avtoritativna strežnika sta `bonnie.ns.cloudflare.com` in `hunts.ns.cloudflare.com`.

## Objavljeni DNS-zapisi

| Tip | Ime v coni | Cilj ali vrednost |
| --- | --- | --- |
| MX | `@` | `fleettrack.eu.mcp.controlpanel.si`, prioriteta 0 |
| TXT | `@` | `v=spf1 mx a ip4:212.44.113.203 include:_spf.controlpanel.si ~all` |
| TXT | `default._domainkey` | Javni DKIM ključ iz cPanela za izbirnik `default` |
| TXT | `_dmarc` | `v=DMARC1; p=none;` (spremljanje) |
| CNAME | `mail`, `webmail`, `autoconfig`, `autodiscover`, `cpcalendars`, `cpcontacts` | Vsak kaže na `fleettrack.eu.mcp.controlpanel.si`. Vsi so **DNS only**. |
| SRV | `_autodiscover._tcp` | `cpanelemaildiscovery.cpanel.net`, vrata 443, prioriteta 0, utež 0 |

## Dostop iz Codexa prek MCP

- Lokalni strežnik `fleettrack-mail` je registriran v uporabniški konfiguraciji Codexa in uporablja skripto [fleettrack_mail_mcp.py](../fleettrack_mail_mcp.py).
- Povezuje se z `mcp-13.controlpanel.si:993` prek IMAP in TLS. Geslo pridobi iz macOS Keychaina pod storitvijo `fleettrack-imap` za račun `info@fleettrack.eu`.
- `search_mail` išče po prejetih sporočilih. `read_mail` prebere izbrano sporočilo brez spremembe oznake prebranosti. `create_draft` shrani neposlano sporočilo v `INBOX.Drafts`, ki je mapa **Osnutki** v Roundcubu. Pošiljanje se opravi v Roundcubu.
- Preverjeni so bili prijava v IMAP, poizvedba po prejeti pošti ter zapis in ponovno branje testnega osnutka **Fleettrack – preizkus osnutka MCP**.
- Če povezava v obstoječem klepetu ni vidna, odpri nov klepet v Codexu. Registracijo preveriš z `codex mcp get fleettrack-mail`. Primer zahteve je »Poišči neprebrana sporočila v FleetTracku.«

Po spremembi gesla posodobi vnos v Keychainu. Ukaz spodaj geslo zahteva v Terminalu.

```bash
/usr/bin/security add-generic-password -a info@fleettrack.eu -s fleettrack-imap -U -w
```
