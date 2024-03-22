# Initial Assembly 

## General advice
1. Have a wrench or adjustable crescent wrench, one isn't included but you will need one.
2. The 1.5 & 2.0 Allan wrenches don't always fit the bolts for them well. Recommend using better quality ones from your local hardware store.
3. Good scissors, or better a small pair of diagonal cutters to cut zip ties. Bonus for using small flush cutters.
4. Possibly a pair of decent needle nose pliers. 

## Specific Notes and Advice
1. 3.1: Pillars
   1. Pillar bolts can screwed in various amounts, ensure they are all sufficiently unscrewed to slide into the slots. Both the top and bottom.
   2. For mine, I found I had to tighten the bottom 2 bolts first on each pillar.
   3. **NOTE:** I also had, on a few pillars, the Allen wrench get stuck in when tightening the bottom bolts. Gently tap with a wrench or small hammer or something while wiggling. If that fails, turn to loosen very slightly while tapping and wiggling.
   4. **NOTE:** Ensure you leave the packing tape/zip ties/etc on the carriages for now to keep them in place. 
2. 3.2: Top Frame
   1. For mine, the top left front pillar wasn't quite square/even to fit the top frame down onto it. If you have an issue with a corner pillar getting it down, recommend you somewhat line it up with the rest of the pillars, then gently the pillar in the direction it needs to go. to fit the top down.
   2. If you need to do this, likely the bolt hole won't quite line up. Recommend you get this bolt started first, not completely tightened though, and then go around and get the rest of the bolts started. Then proceed to tighten them all down.
3. 3.4: Print Bed
   1. Need to use the small spacer inserts as shown, between the print bed and the ball that the bolt goes through.
   2. The flat head & socket head on the back are 2 different hex sizes, so have both Allen wrenches checked and know which one goes to which.
4. 3.5: Back Panel
   1. Line 1 actually refers to Image A
      1. **NOTE:** The PTFE tube holders only need to be installed if you plan on using the back mounted spool holders. If you have another printer and want to print up the internal spool holders as mentioned in 3.16 (or print the pillar mounted ones by discord user `bmitch`), then this can be skipped. If you are going to print these with this printer, then you need to install these in order to print them. Thereafter they can be removed.
   2. Line 2 actually refers to Image B
      2. **NOTE:** The T nuts goes on the opposite side as the fans, the fans are actually outside the enclosure when assembled.
   3. Foam strips are not pre-cut, will need to cut to length. Better slightly long and have to re-cut, then far too short.
   4. 2 strips on each side of the center pillar, and 1 strip on the outer sides of the left/right pillars.
   5. **TIP:** Take off only a short (1-3 inches) of the backing, get the end of the foam positioned and stuck, and then as you peel off the backing use your other hand to guide the foam down the pillar and get the strip centered, then run your finger along the foam to ensure it's stuck down well.
   6. **NOTE:** Ensure you don't tighten down the bolts too much and start to bend/deflect/deform the plexi sheet. Should be firm, but not deformed. 
5. 3.6: Cable Management
   1. I found it was easier to just start to get the zip ties started, and then leave loose loops to get the main wiring harnesses held somewhat in place, and then run the individual smaller wires to where they should go, and then secure those and then the main wiring harnesses.
   2. The wire for the Z-axis motor(Image E, #6) goes around the back of the motor through a hole in the plate assembly. 
6. 3.7: Cable Management Print Heads
   1. The print head case pulls straight up and off.
   2. This is where a better 2.0 Allan wrench is better, the included one doesn't fit all that well, or not at all sometimes. Even the non-ball end. 
   3. Can put the screws at the bottom magnet for the door closure magnet, to keep them in one place held together.
   4. Attaching the wiring to the carrier board on the tool heads sometimes is very difficult. Looks like a ATX Molex power connector, but does NOT plug in anywhere nearly as easily. I had to use some wide mouth needle nose pliers to get the connectors fully in place and latched. 
   5. Ensure that all of the pins are fully engaged. I had a GND not making contact, and had to push it in with a tiny screw driver in order to get things fully working.
7. 3.8: PTFE Tubes
   1. If you are going to use the rear mounted spool holders, you need to run these as instructed. Otherwise, if you already have the spool holders printed as mentioned in 3.16, run them as per shown 3.16. 
8. 3.9 & 3.10 & 3.11: Side Panels & front doors
   1. The come with protective film over top of them, you need to remove this as part of your assembly **before** you put the bolts through and put the T nuts on
   2. **NOTE:** Again, ensure that when tightening down the bolts on the side panels, that the plexi doesn't warp/deform/bend due to the pressure. Should be firmly in place against the foam, but not deforming.
9. 3.12: Feet and Handles
   1. The handles are potentially optional, although I'd recommend them at least until you move it into it's final location.
10. 3.13: TFT
   1. Be very careful of the ribbon cable. You can use the included small plastic pen to help get it into position and fully inserted, and then close the connector to ensure it's held in place. 
11. 3.14: Top Hut Assembly
   1. Again, the plexi comes with protective coating, be sure to remove it before putting any bolts on.
   2. Easiest order is the top plexi (largest piece) bolted to the top corners.
   3. Bottom corners have some small plastic bumpers, the top corners have holes to bolt the top cover on.
12. 3.16: Spool Holders
   1. The unit comes with some good spool holders mounted on the back in conjunction with the back mounted PTFE tube holders from 3.5. If you are using these, mount them now. 
   2. If you are using the included internal spool holders, or the bmitch designed back pillar mounts, install those now. 
      1. If using the bmitch pillar mounts, ensure there is enough room to hold the spool up at least 5mm off the floor of the enclosure, recommend 10-20mm. 
      2. Also have ~200mm space between the bottom of the spool and the PTFE tube holder that mounts to the pillar. This tube holder comes from the included internal spool holder design.

# Initial Setup

## General Advice
1. Regardless of whether you are going to connect via SSH to setup the WiFi via the LAN/ethernet port, or you are able to do so via the touch front touch screen, I **HIGHLY** recommend you connect via SSH to change the password. See the SSH instructions **INSERT LINK HERE LATER**.
2. Unfortunately the firmware it comes with has problems with a WiFi password that contains spaces. See [Setting up WiFi over SSH](https://github.com/Drizzt321/MarathonIdexInfo/wiki/Setting-up-WiFi-over-SSH) to set this up via SSH separately.

## Specific Notes and Advice
1. 4.4: Home, Z-Tilt, Probe (Z) Offset 
   1. Recommend using standard plain printer paper
   2. Go slowly, don't make big jumps as the nozzle approaches the bed, you don't want to damage the bed.
2. 4.6: Print Head Z-Leveling
   1. **TIP:** Unscrew the 4 bolts from the front fans and let the fans dangle makes for a MUCH easier method to loosen the set-screw
   2. **TIP:** Don't fully remove the set-screw, just loosen it up until you see it partially backing out from the fins
   3. Go slow as you approach the bed, don't want to damage the bed.
   4. I found success loosening up both, and then twisting/pulling a bit to ensure they both are down a bit, and then slowly bringing bed back up until the first nozzle was touching, then tweaking it slightly upward, rinse and repeat until both nozzles are just touching the bed. It's finicky, and you may need to lower the bed significantly, twist/pull one of the hotends some, and then repeat until you get both just right.
   5. **NOTE:** Recommend setting Probe Offset again, as per instructions in 4.4
3. 4.8: Slicer Profiles
   1. Recommend connecting [Formbot3d Discord](https://discord.gg/spAGFK2PnN) to the [klipper-configs](https://discord.com/channels/1128985970486816788/1212332065735974972) Marathon channel and using those latest profiles. 
4. 4.9 Orbiter 2.0 Extruders
   1. The front of the toolheads do unclip/pull forward to come off and access the extruder tensioner screw. There is a small white plastic washer on the extruder side of the spring. **Do not lose this** if you have to remove the tensioner screw.
5. 4.10 Orbiter Filament Sensors
   1. To unload, you either have to trigger this via Mainsail, or by pressing the `Unload` button on the extruder. Wait for it to heat up, and you see the filament back out some. Only then can you pull the filament the rest of the way out. If you pull on it with a fair bit of force, and it still doesn't come out, check Mainsail/KlipperScreen to see the temp, it might not have finished heating up. There's no visual indicator to show that it's completed it's unload cycle. 
   2. When loading the filament, and the runout sensor turns green, the filament is **not yet in far enough** to finish loading. There's a small 3D printed nozzle guide the filament needs to be forced past _after_ the runout sensor turns green. You need to push hard until you feel it get past this guide, and then you'll feel it stop again. The filament is now at the extruder gears. Wait for the nozzle to heat up and the extruder starts to load.
      1. I've found sometimes the filament isn't quite in far enough for the extruder gears to grab it. After it heats up and reports the filament has finished inserting, if you don't see any filament extruded, you may need to initiate extruding (might be 15-25mm to get any to come out) while gently pushing on the filament while the nozzle is hot. You'll feel it start to move as it begins to extrude, and you can let go then. If you don't see any filament come out yet, trigger another extrude until it flows out through the nozzle smoothly.
