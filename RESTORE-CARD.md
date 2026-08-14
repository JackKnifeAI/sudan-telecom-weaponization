# TOWER RESTORATION CARD — SUDAN
### Print this. Carry it. One laptop + one Ethernet cable = civilian access restored.

---

## CONNECT
- Plug Ethernet into BTS management port (labeled ETH/FE)
- Set laptop IP: `192.168.0.100` subnet `255.255.255.0`
- Open browser: `https://192.168.0.49:8443`

## LOGIN
| Try | Username | Password |
|-----|----------|----------|
| 1st | admin | Admin@huawei |
| 2nd | admin | Changeme_123 |
| 3rd | admin | admin |
| 4th | admin | admin123 |

SSH: `ssh admin@192.168.0.49` (same passwords)

## CHECK STATUS (type these commands after login)
```
DSP VERSION;
DSP CELLSTATUS;
DSP ACTIVEUE;
LST CELLACBAR;
LST IMSIBLKLIST;
```

## RESTORE CIVILIAN ACCESS
```
MOD CELLACBAR: CELLID=0, AcBarFactor=NOTBARRED;
ACT CELL: CELLID=0;
```

## CLEAR CIVILIAN BLOCKS
```
LST IMSIBLKLIST;
DEL IMSIBLKLIST: IMSI="634XXXXXXXXXXXX";
```

## BLOCK MILITARY (optional — block RSF-affiliated foreign SIMs)
```
ADD IMSIBLKLIST: IMSI="424*";
```
424=UAE(RSF) | 460=China(drones) | 250=Russia(Wagner) | 622=Chad(RSF recruits)

## SAVE & LOCK
```
SAV CFG;
MOD USER: USERNAME="admin", PASSWORD="[CHANGE-THIS]";
MOD SECURITYCFG: TELNETSWITCH=DISABLE;
```

## MILITARY TRAFFIC SIGNS
- 30s/60s repeating signals = Command & Control
- Sequential IMSIs (numbers differ by 1) = Bulk military SIMs
- Foreign MCC on Sudanese tower = Not civilian

## SAFETY
- Work at night (fewer drones)
- Have exit route planned
- Document everything (photos + timestamps)
- Tower has GPS — they know where it is

## SUDAN NETWORK IDs
- MCC: **634** | Zain: MNC 1 | MTN: MNC 2 | Sudani: MNC 7

---
*One tower restored = millions reconnected. Carry this card.*
