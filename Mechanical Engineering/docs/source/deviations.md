# Joshua rev-A Enclosure Deviations

| ID | Item | Change / status | Smallest rev-B fix |
|---|---|---|---|
| DEV-01 | ⚠ Purchased sensor module, M12 lens, FPC antennas, vent, gaskets, cord, heater, inserts, screws | Reference MPNs/examples listed; vendor drawings required before production tooling | Confirm drawings/dimensions with supplier; update YAML/params if needed |
| DEV-02 | Front cap window/print ring AR coating, acoustic membrane vents, antenna pads | Called out on drawings/labels; not all modelled as separate solids | Add detailed cap insert model if mould tool requires |
| DEV-03 | Rear plate corner screws / gasket groove | Modelled as simple plate with openings; gasket groove and screw holes are drawing callouts | Add groove and counterbores to CNC model |
| DEV-04 | Sunshield | Simple 1.5 mm shell above fins with 10 mm gap | Add clip geometry on production drawing |
| DEV-05 | Die-cast draft/internal radii | Prototype CNC 6061 from same model; production quotes require die-cast tooling design | Add 1.5 deg draft and radii in tooling CAD |
| DEV-06 | Vibration FEM | Plate estimate +18% boss factor gives ~190 Hz; prototype test required | FEA and fifth boss if test <150 Hz |
| ⚠-1 | Window heater film 5 V 5 W / Gore vents / inserts | Vendor parts ⚠ | Confirm vendor drawings before tooling |
