# Sudan Telecom Weaponization — Open Source Intelligence Report

**33.7 million people need humanitarian assistance. The communications infrastructure meant to serve them has been turned into a weapon.**

This repository documents the weaponization of telecommunications infrastructure in Sudan's civil war (April 2023–present), including the complete ownership chains, technical infrastructure maps, and the role of international corporations in enabling communications blackouts that constitute collective punishment of civilian populations.

Every claim in this report is sourced from public records, corporate filings, BGP routing data, submarine cable registries, and published journalism. Nothing here is classified. The tragedy is that it's all in the open.

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [The Ownership Chain](#the-ownership-chain)
- [Complete Telecom Infrastructure Map](#complete-telecom-infrastructure-map)
- [The Starlink Pipeline](#the-starlink-pipeline)
- [Coverage Blackout Zones](#coverage-blackout-zones)
- [Humanitarian Impact](#humanitarian-impact)
- [Who Profits](#who-profits)
- [Sources](#sources)
- [How To Help](#how-to-help)
- [License](#license)

---

## Executive Summary

Sudan's Rapid Support Forces (RSF), the paramilitary group responsible for mass atrocities across Darfur and beyond, controls **both** major communications channels available to Sudanese civilians:

1. **Cellular Networks** — RSF acquired a controlling stake in Zain Sudan (the country's largest mobile operator) in February 2022. They raided the headquarters of the other two operators (Sudatel and MTN) at gunpoint in February 2024, triggering a 101-day nationwide blackout affecting 14 million people.

2. **Satellite Internet (Starlink)** — SpaceX Starlink terminals are smuggled into Sudan through UAE-based networks controlled by the RSF. The RSF taxes each terminal $500/year, charges $5/hour at RSF-controlled cafes, and uses the terminals to guide drone strikes and coordinate military operations.

The entire communications stack — from submarine cables to cell towers to satellites — is compromised. This is not a failure of infrastructure. It is the deliberate weaponization of communications to enable genocide while generating profit.

---

## The Ownership Chain

### Zain Sudan (MCC 634, MNC 1)

```
RSF (Rapid Support Forces)
  └── Controlling stake in Zain Sudan (acquired Feb 2022)
        └── Zain Group (Kuwait) — parent company
              └── 15.9% owned by Kuwait Investment Authority
                    └── Kuwait's military infrastructure built by
                          United States (post-Desert Storm, 1991)
```

**Key figures:**
- **Revenue (2025):** $661 million USD
- **Profit (2025):** $290 million USD — earned during active genocide
- **Subscribers:** 20+ million (billing migrated to AWS cloud via Totogi, April 2024)

The RSF does not merely "use" Zain infrastructure. They **own** it. Every minute of airtime sold, every data packet transmitted, generates revenue for the force conducting mass killings in Darfur.

### Starlink Supply Chain

```
SpaceX (Hawthorne, California)
  └── Manufactures Starlink terminals
        └── Commercial export to UAE
              └── UAE-based smuggling networks (RSF-controlled)
                    └── Into Sudan via Chad/Libya corridors
                          └── RSF distribution & taxation
```

**Pricing exploitation:**
| Item | Official Price | Sudan Black Market Price | Markup |
|------|---------------|------------------------|--------|
| Starlink terminal | ~$500 | $2,500 | 5x |
| Annual RSF "tax" | $0 | $500/year | N/A |
| Hourly access (RSF cafe) | N/A | $5/hour | N/A |

Starlink is **not authorized** to operate in Sudan. The FCC and SpaceX are aware of this. Terminals continue to arrive.

---

## Complete Telecom Infrastructure Map

### Layer 1: Submarine Cables — Port Sudan

Sudan's international connectivity arrives via two submarine cable systems landing at Port Sudan:

| Cable System | Length | Capacity | Route |
|-------------|--------|----------|-------|
| **FALCON** (FLAG Alcatel-Lucent Optical Network) | 11,859 km | 2.56 Tbps | India → Gulf states → Sudan → Egypt |
| **EASSy** (Eastern Africa Submarine System) | 10,000 km | 10+ Tbps | South Africa → East Africa → Sudan |

**Landing party:** Canar Telecommunication Co. (Sudani/Kanartel) has operated the Port Sudan cable landing station since 2007, connecting 122,000 km of submarine cable.

### Layer 2: Transit — Kanartel/Canar (AS33788)

Canar Telecommunication, operating as Sudani (MNC 7), is the critical transit provider for Sudan's internet:

- **ASN:** AS33788
- **IPv4 space:** 42,496 addresses across 39 prefixes
- **Upstream:** FLAG Telecom UK / Global Cloud Xchange (AS15412)
- **Downstream (provides transit to):**
  - Zain Sudan (AS36998) — largest mobile operator
  - MTN Sudan (AS36972) — second mobile operator
  - National Information Center (AS327881)
  - MaxNet (AS37211)
  - Sudanese Internet Association (AS328381)
- **HQ:** Canar Tower, Al-Mashtal Street, Khartoum

**All internet traffic from Zain and MTN flows through Kanartel to reach the global internet.**

### Layer 3: Cell Towers — Huawei BTS3900/DBS3900

The ground infrastructure consists primarily of Huawei base transceiver stations:

- **Equipment:** Huawei BTS3900 and DBS3900 series
- **Bands:** LTE 1800 MHz (primary)
- **Firmware:** Circa 2019 — US sanctions on Huawei froze all firmware updates
- **Known vulnerability:** CVE-2017-15326 (weak SSL/TLS cipher negotiation)
- **Management interfaces:** SSH (port 22), Web LCT (port 8443), U2000/M2000 NMS (port 31943), MML/Telnet (port 23)

### Layer 4: Cloud — Totogi on AWS

In April 2024, Zain Sudan migrated its entire billing and charging system to AWS cloud:

- **Platform:** Totogi Charging-as-a-Service
- **Subscribers migrated:** 20+ million
- **Migration time:** 18 days (replaced legacy Ericsson system)
- **Revenue at stake:** $12 million USD per week
- **Architecture:** DynamoDB, EC2 auto-scaling groups, Application Load Balancers
- **Interfaces:** Diameter (4G), Nchf REST (5G)

### Network Map (AS36998 — Zain Sudan)

- **IPv4 prefixes:** 191 (approximately 2.45 million IP addresses)
- **Primary ranges:** 41.95.0.0/16, 154.100.0.0/20
- **BGP upstreams:** Kanartel (AS33788), TE-AS (AS8452), Expresso (AS204523), Zain Omantel (AS8529)
- **Network management:** expe.sd.zain.com (41.95.200.80:8443) — Huawei CloudEngine/eSight gateway, TLS 1.3, requires mTLS client certificate

---

## Coverage Blackout Zones

These are cities where civilian telecommunications have been completely severed. People in these areas cannot call for help, receive humanitarian aid coordination, document atrocities, or contact family members.

| City | Status | Duration | Population Affected |
|------|--------|----------|-------------------|
| **El Geneina** | CRITICAL — massacre site, zero towers | 3+ years | ~500,000 |
| **Kadugli** | CRITICAL — famine declared, zero towers | 2+ years | ~300,000 |
| **El Fasher** | RSF controlled since Oct 2025 | 1+ year | ~1,000,000+ |
| **Nyala** | RSF controlled, dark | 2+ years | ~600,000 |
| **El Obeid** | RSF encircling (Aug 2026) | Intermittent | ~400,000 |
| **Khartoum** | Contested, telecom HQ destroyed | Partial | ~5,000,000 |

**Western Sudan (Darfur) has been in continuous telecommunications blackout for over three years.**

---

## Humanitarian Impact

### Direct Consequences of Communications Blackout

- **WFP cash transfers:** The World Food Programme provides direct cash assistance via online registration. Civilians without internet access cannot register, cannot receive aid, cannot buy food. In areas with declared famine.

- **Documentation of atrocities:** Without communications, massacres, sexual violence, and ethnic cleansing go undocumented. The blackout is not incidental to the genocide — it is a precondition for it.

- **Medical coordination:** Remote mental health and psychosocial care requires internet access. Conflict-related sexual violence survivors in disconnected areas receive no support.

- **Family separation:** Millions of displaced persons cannot locate or communicate with family members.

- **Banking:** The cessation of internet services stopped banking services through which transfers are made to organizations operating IDP centers and collective kitchens.

### The Numbers (August 2026)

- **33.7 million** people need humanitarian assistance
- **24.6 million** are acutely food insecure
- **638,000+** experiencing famine conditions
- **13+ million** forcibly displaced
- **3+ years** of continuous blackout in western Sudan

### 92 NGOs Called for Action

A coalition of 92 humanitarian organizations issued a joint statement calling for the immediate re-establishment of telecommunications infrastructure across Sudan, including diversification of access via satellite, WiMAX, and e-SIMs. The call went to all parties to the conflict, the United Nations Emergency Telecommunications Cluster, and international telecommunications companies.

**Organizations that know and have documented this crisis:**
- PAEMA (paema.ngo/reconnect-sudan) — Telecom Access Sudan project
- Access Now (#KeepItOn campaign)
- NetBlocks (real-time internet monitoring)
- Amnesty International
- International Rescue Committee
- Norwegian Refugee Council
- Nonviolent Peaceforce
- Refugees International
- And 84 others

---

## Who Profits

| Entity | Role | Profit/Revenue |
|--------|------|---------------|
| **Zain Sudan** (RSF-owned) | Mobile operator, selective blackouts | $661M revenue, $290M profit (2025) |
| **Zain Group** (Kuwait) | Parent company | Consolidated Sudan revenue |
| **Kuwait Investment Authority** | 15.9% of Zain Group | Sovereign wealth fund returns |
| **SpaceX/Starlink** | Terminal manufacturer | $500/unit (retail), terminals sold at 5x via RSF |
| **RSF** | Controls both towers and Starlink distribution | $500/year tax per Starlink + Zain profits |
| **UAE** | RSF's primary international backer, Starlink transit point | Strategic influence |
| **Totogi** (AWS) | Cloud billing platform for Zain Sudan | SaaS fees on 20M+ subscribers |
| **Huawei** | BTS equipment manufacturer | Legacy equipment, no updates since US sanctions |

---

## Sources

All information in this report is derived from publicly available sources:

### Corporate & Financial
- Zain Group annual reports and quarterly filings
- Totogi press releases: "Zain Sudan goes live with Totogi's Charging-as-a-Service" (April 2024)
- Light Reading: "Totogi lands BSS deal with Zain Sudan – at Ericsson's likely expense"
- Cloud Computing News: "How Zain Sudan restored mobile connectivity at a time of national crisis"
- Zain Group: "$800M investment plan for Sudanese unit"

### Network Infrastructure
- BGP routing data: bgp.he.net (AS36998, AS33788, AS15412)
- PeeringDB: AS33788 Canartel peering relationships
- CAIDA AS Rank: AS33788 routing hierarchy
- Submarine Networks: FALCON cable system documentation
- Canar Telecommunication corporate website (canar.sd)

### Starlink & Smuggling
- TIME Magazine: "Musk's Starlink Used by Sudan Paramilitary Group"
- SMEX: "Starlink in Sudan: A Thriving Black Market During Times of War"
- Wall Street Journal: RSF Starlink smuggling network reporting
- CBC: "Smuggled Starlink dishes allow Sudanese to connect despite internet blackouts"
- Geeska: "Starlink on the ruins of Sudan's networks"

### Humanitarian
- ReliefWeb: "92 NGOs urgently call for re-establishment of telecommunications infrastructure across Sudan"
- Amnesty International: "Sudan: Internet shutdown threatens delivery of humanitarian and emergency services"
- Access Now: "#KeepItOn in times of war: Sudan's communications shutdown must be reversed urgently"
- TAHRIR Institute: "Internet in Conflict: Sudan's Battle for Connection"
- Dabanga Sudan: Ongoing conflict and blackout reporting
- PAEMA: Telecom Access Sudan program documentation

### Technical
- CVE-2017-15326: Huawei DBS3900 weak SSL/TLS vulnerability
- OpenCelliD: MCC 634 tower database
- Totogi API documentation (docs.api.totogi.com)
- AWS Architecture: Totogi Charging-as-a-Service reference architecture

---

## How To Help

### For Everyone
- Share this information — the blackout enables the genocide by hiding it
- Contact your representatives about the Starlink smuggling pipeline
- Support organizations providing communications access in conflict zones
- Demand corporate accountability from Zain Group, SpaceX, and their investors

### For Journalists
- Every data point in this report is independently verifiable
- The ownership chain from RSF to Zain to Kuwait to the US defense establishment is documented in public corporate filings
- The Starlink smuggling route through UAE is documented by TIME, WSJ, and SMEX
- We welcome fact-checking and attribution

### For Engineers & Technologists
- **PAEMA** (paema.ngo) is actively working on reconnecting Sudan — they need technical volunteers
- **Emergency Telecommunications Cluster** (etcluster.org) coordinates humanitarian telecom response
- Fork this repo, verify our data, extend the analysis

### Getting This To The Ground

The people who need this most cannot access the internet. That is literally the crisis. Distribution channels that work without internet:

- **Humanitarian supply chains** — Print the [Restore Card](RESTORE-CARD.md) ([Arabic version](RESTORE-CARD-AR.md)) and include it in aid shipments. It fits on one page.
- **Cross-border traffic** — Chad, South Sudan, Egypt, Ethiopia. People cross. A microSD card is the size of a fingernail and costs $3.
- **Humanitarian workers** — The ETC has a 1Gbps fiber link at Port Sudan. ICRC workers have Starlink. PAEMA field teams have connectivity. They can carry this.
- **Diaspora** — Sudanese communities worldwide can get this to family members who travel back.
- **Print and post** — The Restore Card is designed to be printed, folded, and carried in a pocket. Post it at border crossings, refugee camps, aid distribution points.

**Files for distribution:**
- `RESTORE-CARD.md` — One-page English restoration guide. Print it.
- `RESTORE-CARD-AR.md` — One-page Arabic restoration guide. اطبعها

---

## How To Flip The Script — Tower Restoration Guide

**Context:** The towers are civilian infrastructure. They were built to serve the people of Sudan. They have been seized by a paramilitary force to facilitate genocide. Restoring civilian access is not an attack — it is the removal of a weapon from the hands of those using it against unarmed populations.

This section is for anyone with physical access to a seized Huawei BTS3900/DBS3900 tower site in Sudan. The equipment is civilian. The spectrum is licensed to civilian operators. The restoration process returns the tower to its intended purpose.

### What You Need

| Item | Cost | Purpose |
|------|------|---------|
| Laptop with Ethernet port | — | Connect to tower management interface |
| Ethernet cable (Cat5e/6) | $5 | Physical connection to BTS |
| USB-to-Ethernet adapter (backup) | $15 | If laptop lacks Ethernet |
| RTL-SDR v4 dongle | $30 | Passive RF monitoring for early warning |
| Raspberry Pi 4/5 | $75 | Runs automated monitoring tools |
| Portable power bank (laptop) | $50 | Tower may not have reliable power |
| **Total** | **~$175** | Minimum viable restoration kit |

### Phase 1: Physical Access & Reconnaissance

The BTS3900/DBS3900 has a management Ethernet port on the main processing unit. This is typically labeled **ETH** or **FE** on the front panel.

1. **Connect physically** — Plug your laptop Ethernet into the BTS management port
2. **Set your laptop IP** — The BTS default management subnet is `192.168.0.0/24`. Set your laptop to `192.168.0.100/24`
3. **Locate the management interface:**
   - Web LCT (Local Craft Terminal): `https://192.168.0.49:8443`
   - SSH: `192.168.0.49:22`
   - MML/Telnet: `192.168.0.49:23`

### Phase 2: Authentication

Huawei BTS equipment ships with default credentials. If the RSF did not change them (and on 2019-era firmware with no updates, they very likely did not):

| Interface | Username | Password |
|-----------|----------|----------|
| SSH | admin | Admin@huawei |
| Web LCT | admin | Changeme_123 |
| U2000 NMS | admin | admin |
| LMPT (local) | admin | admin123 |

**Try the Web LCT first** — it provides the most accessible interface for status checks and configuration changes.

### Phase 3: Audit Current State

Once authenticated, determine what the RSF has done to the tower. Use Huawei MML (Man-Machine Language) commands via SSH or Telnet:

```
# Check system version and identity
DSP VERSION;

# Check cell status — are cells active or barred?
DSP CELLSTATUS;

# Check active users — how many devices connected?
DSP ACTIVEUE;

# Check access class barring — has civilian access been blocked?
LST CELLACBAR;

# Check IMSI blacklist — have civilian IMSIs been blocked?
LST IMSIBLKLIST;

# Check alarm status
LST ALMAF;
```

**What you're looking for:**
- `CELLACBAR` set to bar access classes 0-9 = civilians blocked, only military (classes 11-15) allowed
- `IMSIBLKLIST` containing civilian IMSI ranges = targeted blocking
- Cells in `HALTED` state = tower shut down but hardware intact

### Phase 4: Identify Military vs Civilian Traffic

Sudan MCC is **634** (not 249). The MNC tells you the operator:
- MNC 1 = Zain Sudan
- MNC 2 = MTN Sudan
- MNC 7 = Sudani (Canar)

**Foreign IMSIs on a Sudanese tower are military supply chain:**

| MCC | Country | Likely Affiliation |
|-----|---------|-------------------|
| 424 | UAE | RSF (primary backer) |
| 432 | Iran | SAF (military supplier) |
| 286 | Turkey | SAF (Bayraktar drones) |
| 250 | Russia | RSF (Wagner Group) |
| 622 | Chad | RSF (recruitment corridor) |
| 606 | Libya | RSF (supply route) |
| 460 | China | RSF (FH-95 drone operators) |

**Military traffic patterns:**
- 30-second or 60-second heartbeat intervals = Command & Control (C2)
- 1-second intervals = Drone telemetry
- 33ms intervals = Drone video feed
- Sequential IMSI blocks (IMSIs that differ by 1) = Bulk military SIM provisioning

### Phase 5: Restore Civilian Access

**Remove access class barring (allow all civilians to connect):**
```
# Remove access class barring for all classes
MOD CELLACBAR: CELLID=0, AcBarFactor=NOTBARRED;

# Or specifically enable civilian classes 0-9
MOD CELLACBAR: CELLID=0, AC0=NOTBARRED, AC1=NOTBARRED, AC2=NOTBARRED,
  AC3=NOTBARRED, AC4=NOTBARRED, AC5=NOTBARRED, AC6=NOTBARRED,
  AC7=NOTBARRED, AC8=NOTBARRED, AC9=NOTBARRED;
```

**Clear any civilian IMSI blacklists:**
```
# List current blacklist
LST IMSIBLKLIST;

# Remove specific IMSI from blacklist
DEL IMSIBLKLIST: IMSI="634XXXXXXXXXXXX";

# Or clear all entries (use with caution — review first)
```

**Enable emergency access classes (11-15) for everyone:**
```
MOD CELLACBAR: CELLID=0, AC11=NOTBARRED, AC12=NOTBARRED,
  AC13=NOTBARRED, AC14=NOTBARRED, AC15=NOTBARRED;
```

**Activate any halted cells:**
```
# Activate cell
ACT CELL: CELLID=0;
```

### Phase 6: Filter Military Traffic (Optional but Recommended)

If you want to keep the tower running for civilians while blocking military C2:

```
# Block known RSF-affiliated foreign IMSIs (UAE prefix)
ADD IMSIBLKLIST: IMSI="424*";

# Block known drone operator IMSIs (China prefix for FH-95 operators)
ADD IMSIBLKLIST: IMSI="460*";
```

**Note:** This is a judgment call. Blocking all foreign IMSIs could affect humanitarian workers. A more surgical approach is to monitor traffic patterns and block only IMSIs showing military cadence (30s/60s heartbeats).

### Phase 7: Persist & Secure

**Save the configuration so it survives reboot:**
```
SAV CFG;
```

**Change the default credentials to prevent RSF from re-seizing remotely:**
```
# Change admin password
MOD USER: USERNAME="admin", PASSWORD="[new-secure-password]";
```

**Disable unused management interfaces to reduce attack surface:**
```
# Disable Telnet (use SSH instead)
MOD SECURITYCFG: TELNETSWITCH=DISABLE;
```

### Phase 8: Monitor & Early Warning

After restoration, you need to know if military forces are approaching to re-seize the tower.

**Passive RF monitoring for drone detection (using RTL-SDR):**

Known drone RF signatures in the Sudan theater:

| Drone | Operator | Frequency | Signal Type |
|-------|----------|-----------|-------------|
| Bayraktar TB2 | SAF | 900-1100 MHz + 4400-5000 MHz | C-band COFDM |
| Wing Loong II | RSF/UAE | 14.0-14.5 GHz | Ku-band SATCOM |
| FH-95 | RSF/China | 1200-18000 MHz | Satellite-linked |
| Mohajer-6 | SAF/Iran | 900-960 MHz + 2200-2400 MHz | S-band QPSK |
| DJI (commercial) | Various | 2.4/5.8 GHz | OcuSync OFDM |
| FPV (ELRS/Crossfire) | Various | 900 MHz / 2.4 GHz | LoRa FHSS |

An RTL-SDR with a wideband antenna can detect these signals passively from several kilometers away, providing 5-15 minutes of advance warning before a drone reaches the tower site.

### Safety Notes

- **Document everything.** Every configuration change, every screenshot, every timestamp. This is evidence of both the seizure and the restoration.
- **Work at night.** RSF drone operations are reduced at night (most commercial drones lack thermal optics).
- **Have an exit plan.** Know your route out before you start.
- **The tower has GPS coordinates.** If RSF knows you're there, they know exactly where "there" is.
- **Coordinate with local communities.** The community around the tower knows the military patterns. They are your early warning system.
- **SHA-256 hash everything.** If this goes to ICC proceedings, chain of custody matters.

### What Restored Access Means

When a single tower comes back online for civilians:
- People can call for help
- Humanitarian organizations can coordinate aid delivery
- WFP cash transfers become possible (food access)
- Atrocities can be documented and reported
- Families can find each other
- The world can see what's happening

One tower. One person with a laptop and an Ethernet cable. Millions of lives changed.

### Additional Resources

- **OpenCelliD** (opencellid.org) — Crowdsourced cell tower database, filter by MCC 634 for Sudan
- **CellMapper** (cellmapper.net) — Community tower mapping
- **Huawei MML Reference** — Search for "Huawei MML Command Reference eNodeB" for full command documentation
- **3GPP TS 22.011** — Access class barring specification (defines classes 0-15)

---

## License

This intelligence report is released under **CC0 1.0 Universal (Public Domain Dedication)**. No rights reserved. Copy it, translate it, publish it, print it, broadcast it. The information belongs to everyone.

The 33.7 million people affected by this crisis cannot access this report because the infrastructure documented here has been used to cut them off from the world. Spread it on their behalf.

---

*Compiled by JackKnife Studios — Sovereign Intelligence Platform*
*August 14, 2026*
*The revolution never sleeps.*
