# 🚦 In-City Admin & Mod Commands (Besties RP)

A consolidated, copy‑friendly reference for common **server commands** available to Admins/Mods.  
If someone is **stuck on the Besties logo**, get their `citizenid` via Discord `/characterinfo`, then run:
```plaintext
/resetpos CITIZENID
```

---

## ⚡ Quick Reference Table

| Command | Permission | Usage | What it does |
|---|---|---|---|
| `/afk` | admin | `/afk` | Toggle AFK admin mode (keeps vitals topped up every 60s) |
| `/ffo` | admin | `/ffo` | Prints first network owner of nearest vehicle (≤4.5m) |
| `/verifyuser` | admin | `/verifyuser APP USERNAME` | Verify a phone app user (birdy, instapic, trendy) |
| `/resetplayerbucket` | admin | `/resetplayerbucket ID` | Reset player’s routing bucket to `0` |
| `/getcid` | admin | `/getcid ID` | Output player’s CitizenID to you (copy event) |
| `/clearobj` | mod | `/clearobj RADIUS` | Delete objects within radius |
| `/clearall` | mod | `/clearall` | Clear **everyone’s** chat |
| `/clearpeds` | mod | `/clearpeds RADIUS` | Delete peds within radius |
| `/fixhacker` | mod | `/fixhacker` | ⚠️ Deletes all peds/vehicles/objects (emergency) |
| `/unban` | mod | `/unban LICENSE` | Remove ban by license from DB |
| `/movepos` | admin | `/movepos DISCORD_ID POSITION` | Set queue position via snipe-queue |
| `/playerWalk` | admin | `/playerWalk ID` | Prints player’s walkstyle state |
| `/raidtransferveh` | admin | `/raidtransferveh PLATE CID` | Transfer a vehicle to CitizenID |
| `/giveaccfunds` | admin | `/giveaccfunds ACCOUNT AMOUNT` | Add funds to Renewed-Banking account |
| `/resetpos` | admin | `/resetpos CITIZENID` | Write fixed coords to DB for stuck players |
| `/namechange` | group.admin | `/namechange ID FIRST LAST` | Change character name & save |
| `/removevehicle` | admin | `/removevehicle` | Opens plate input UI to delete a vehicle |
| `/find_net_obj` | server | `/find_net_obj` | Print all network objects to server console |
| `/doorlock` | group.admin | `/doorlock [closest]` | Trigger ox_doorlock command (create/modify lock) |
| `/additem` `/giveitem` | group.admin | `/additem TARGET ITEM [COUNT] [TYPE]` | Give item (ox_inventory) |
| `/removeitem` | group.admin | `/removeitem TARGET ITEM COUNT [TYPE]` | Remove item(s) (ox_inventory) |
| `/setitem` | group.admin | `/setitem TARGET ITEM COUNT [TYPE]` | Set exact item count (ox_inventory) |
| `/takeinv` | group.admin | `/takeinv TARGET` | Confiscate target inventory |
| `/restoreinv` `/returninv` | group.admin | `/restoreinv TARGET` | Restore previously confiscated inventory |
| `/clearinv` | group.admin | `/clearinv INV_ID|me` | Wipe inventory by id or self |
| `/saveinv` | group.admin | `/saveinv [lock]` | Persist pending inventory changes (lock optional) |
| `/viewinv` | group.admin | `/viewinv INV_ID` | Inspect inventory (read‑only) |
| `/tp` | group.admin | `/tp ID` or `/tp X Y Z` | TP to player or to coords |
| `/tpm` | group.admin | `/tpm` | TP to map marker |
| `/togglepvp` | group.admin | `/togglepvp` | Toggle global PVP (GlobalState) |
| `/addpermission` | group.admin | `/addpermission ID PERMISSION` | Grant a permission |
| `/removepermission` | group.admin | `/removepermission ID PERMISSION` | Revoke a permission |
| `/openserver` | group.admin | `/openserver` | Open server (if closed) |
| `/closeserver` | group.admin | `/closeserver REASON` | Close server & drop non‑whitelisted |
| `/car` | group.admin | `/car MODEL [keep]` | Spawn vehicle (delete current unless keep) |
| `/dv` | group.admin | `/dv [RADIUS]` | Delete current vehicle or all within radius |
| `/givemoney` | group.admin | `/givemoney ID TYPE AMOUNT` | Add money to player (cash/bank/crypto) |
| `/setmoney` | group.admin | `/setmoney ID TYPE AMOUNT` | Set money amount for player |
| `/job` | any | `/job` | Show your job info |
| `/setjob` | group.admin | `/setjob ID JOB [GRADE]` | Set job & grade for player |
| `/changejob` | group.admin | `/changejob ID JOB` | Change primary job in DB |
| `/addjob` | group.admin | `/addjob ID JOB [GRADE]` | Add secondary job |
| `/removejob` | group.admin | `/removejob ID JOB` | Remove secondary job |
| `/gang` | any | `/gang` | Show your gang info |
| `/setgang` | group.admin | `/setgang ID GANG [GRADE]` | Set gang & grade for player |
| `/adblacklist` | group.admin | `/adblacklist LICENSE` | Block `/ad` usage for license |
| `/removeblacklist` | group.admin | `/removeblacklist LICENSE` | Unblock `/ad` usage for license |
| `/adminjail` | admin | `/adminjail ID TIME` | Send player to admin jail |
| `/unjail` | admin/LEO | `/unjail ID` | Unjail player (requires LEO on duty or admin) |
| `/kill` | group.admin | `/kill [ID]` | Kill target or self |
| `/revive` | group.admin | `/revive [ID]` | Revive target or self |
| `/reviveall` | group.admin | `/reviveall` | Revive everyone |
| `/revivenear` | group.admin | `/revivenear RADIUS` | Revive players nearby |
| `/rez` | group.admin | `/rez [ID]` | Revive + set armor 100 (target or self) |
| `/fixdbplayer` | group.admin | `/fixdbplayer CITIZENID` | Reset health/death flags in DB (offline only) |
| `/newobject` | group.admin | `/newobject` | Start object‑spawn workflow |
| `/removeobject` | group.admin | `/removeobject` | Delete closest admin‑spawned object |
| `/printers` | allowed job | `/printers` | Open printers admin menu |
| `/fix` | group.admin | `/fix` | Vehicle repair (admin) |
| `/wash` | group.admin | `/wash` | Vehicle wash (admin) |
| `/setfuel` | group.admin | `/setfuel LEVEL` | Set vehicle fuel level |


