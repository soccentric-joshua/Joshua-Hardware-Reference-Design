# Joshua rev-A Compliance and Protection Coordination

| Port | Stage 1 | Stage 2 | Downstream abs max | Result |
|---|---|---|---|---|
| PoE | Bob-Smith 75R x4 + 1 nF 2 kV to FE; D_TVSP SMAJ58A (Vc ~93 V) | TPS23730 (100 V abs max) | 100 V | Clamp below abs max; 1500 V rms barrier to secondary/FE |
| DC input | D_TVSD 5.0SMDJ36CA bidirectional | LTC4368-1 OV cut 30.5 V, UV 9.5 V, reverse -40 V; two 60 V N-FETs | +12V_BUS loads >=36 V | Downstream <=30.5 V + cut-off overshoot; reverse does not conduct TVS |
| Field I/O | TVS per pin to its own domain reference | Isolators ISOW1044 / ADM2587E / ISO1212 / photo-MOS | Field-side abs max | GND_ISO and DI_COM domains; C_ISO 1 nF 2 kV to FE |
| USB-C / HDMI / SD | ESD arrays TPD2E2U06 / TPD4E05U06 / TPD6E001 | — | SoC/bridge pins | IEC 61000-4-2 +/-8 kV contact / +/-15 kV air on external ports |

## Standards
Safety IEC/EN 62368-1 (ES1/PS2; outdoor Annex Y); PoE IEEE 802.3bt Type 3 PD Class 6, 1500 V rms isolation; field functional isolation 500 V DC 60 s; EMC EN 55032 Class B / EN 55035 / EN 50130-4; surge IEC 61000-4-5; ingress IEC 60529 IP66; impact IK08 front cap; photobiological IEC 62471; video EN 62676-1-1; climate IEC 60068-2-1/-2/-14/-30; radio RED/FCC/ISED with pre-certified CC3301MOD and EG915U; cybersecurity ETSI EN 303 645 / IEC 62443-4-2 SL2; materials RoHS 3, REACH, WEEE.

## GND to FE
H1-H4 plated net FE. GND to FE via 1 MOhm || 4.7 nF 2 kV at H1/H3. PoE primary to FE only via Bob-Smith network. GND_ISO and DI_COM to FE via 1 nF 2 kV C_ISO1/2.
