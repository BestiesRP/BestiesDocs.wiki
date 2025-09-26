## House Storage Ownership Fix

If someone buys a house **from another player**, the **house ownership updates** but the **storage (stash) stays linked to the old owner** in `ox_inventory`.

This causes a **storage access issue** that needs to be manually fixed.

---

### Relevant Information

- **New owner’s name** (CitizenID will have to be retrieved from the database)  
- **House ID** from `/managehomes`

---

### Solution

Jenn (or someone with DB access) will:

1. Go into the **ox_inventory** database table
2. Update the stash owner in the house stashes to the **new owner's CitizenID**

Once that’s done, the stash should work **right away**.

---

> **Note:** This only happens with **player-to-player house sales**.

---

## Finding any attribute of a player

If you have a player's first name + last name (AND YOU KNOW THIS FIRST + LAST COMBO IS UNIQUE OR CAN DEDUCE YOU HAVE THE RIGHT PLAYER OTHERWISE), phone number, pretty much any attribute that is **unique** and you want any/all of their other identifiers,

Execute the following SQL query: 

`SELECT *
FROM players
WHERE JSON_UNQUOTE(JSON_EXTRACT(charinfo, '$.firstname')) = 'JOHN' AND JSON_UNQUOTE(JSON_EXTRACT(charinfo, '$.lastname')) = 'DOE';`

KEEP IN MIND `players` IS THE TABLE NAME, `charinfo` is the field name within the `players` table, and `$.firstname` and `$.lastname` are referring to the firstname and lastname json fields within the charinfo field. All of these are changeable if you understand what you are doing and what you are looking for. 

## Restoring a player's skin when it has changed to a male ped with the correct tattoos 
Search for the player's skin by their citizenid in the playerskins table. 

A. If the citizenid is found having a skin in the playerskins table, check the last column, "active"; if it is set to '0', set it to '1'. This should fix the issue. Make sure the player is offline during editing. 

B. If the player is not found by citizenid in this table, for some reason their skin was deleted. At this point, you require an old backup to restore their values. Contact Jenn or Ryan who one or the other will hopefully have a recent backup. 

1. With the player offline: 

2. THEN, with the values from either Jenn or Ryan, execute the following SQL statement AND REMEMBER DO NOT FORGET THE LAST COLUMN 'ACTIVE' THIS MUST BE SET TO 1, IF IT IS SET TO 0 IT WILL STILL NOT LOAD!!!!! See below for example:

`INSERT INTO playerskins (id, citizenid, model, skin, active) 
VALUES (); ` 

3. After inserting the SQL statement, you can instruct the player to fly in and test. 

WHERE VALUES IS THE VALUES RETRIEVED FROM JENN, AN EXAMPLE BEING: 

`INSERT INTO playerskins (id, citizenid, model, skin, active) 
VALUES (11111, 'ABC2345','mp_f_freemode_01',{"eyeColor":2,"headBlend":{"shapeMix":0.2,"skinFirst":9,"shapeSecond":21,"shapeThird":0,"skinThird":0,"skinMix":0.68,"shapeFirst":45,"thirdMix":0.0,"skinSecond":45},"components":[{"texture":0,"drawable":0,"component_id":0},{"texture":0,"drawable":0,"component_id":1},{"texture":0,"drawable":735,"component_id":2},{"texture":0,"drawable":126,"component_id":3},{"texture":20,"drawable":417,"component_id":4},{"texture":0,"drawable":0,"component_id":5},{"texture":0,"drawable":307,"component_id":6},{"texture":0,"drawable":122,"component_id":7},{"texture":0,"drawable":0,"component_id":8},{"texture":0,"drawable":0,"component_id":9},{"texture":0,"drawable":0,"component_id":10},{"texture":23,"drawable":1307,"component_id":11}],"faceFeatures":{"neckThickness":0.0,"eyeBrownHigh":-0.3,"cheeksWidth":0.2,"jawBoneWidth":-1.0,"nosePeakSize":0.9,"jawBoneBackSize":-0.3,"noseBoneTwist":0.0,"nosePeakLowering":-0.1,"nosePeakHigh":0.0,"eyesOpening":0.4,"chinBoneSize":0.0,"eyeBrownForward":0.0,"cheeksBoneHigh":-0.1,"chinBoneLowering":-0.3,"chinBoneLenght":0.2,"cheeksBoneWidth":0.0,"noseWidth":-0.5,"lipsThickness":-0.2,"noseBoneHigh":1.0,"chinHole":0.0},"props":[{"drawable":-1,"prop_id":0,"texture":-1},{"drawable":-1,"prop_id":1,"texture":-1},{"drawable":-1,"prop_id":2,"texture":-1},{"drawable":-1,"prop_id":6,"texture":-1},{"drawable":-1,"prop_id":7,"texture":-1}],"model":"mp_f_freemode_01","hair":{"texture":0,"color":55,"style":735,"highlight":9},"headOverlays":{"beard":{"opacity":0,"color":0,"style":0,"secondColor":0},"lipstick":{"opacity":0.5,"color":6,"style":7,"secondColor":0},"moleAndFreckles":{"opacity":0,"color":0,"style":0,"secondColor":0},"complexion":{"opacity":0,"color":0,"style":0,"secondColor":0},"blemishes":{"opacity":0,"color":0,"style":0,"secondColor":0},"ageing":{"opacity":0,"color":0,"style":0,"secondColor":0},"eyebrows":{"opacity":1.0,"color":0,"style":2,"secondColor":0},"blush":{"opacity":0.2,"color":8,"style":6,"secondColor":0},"makeUp":{"opacity":0,"color":56,"style":0,"secondColor":56},"sunDamage":{"opacity":0,"color":0,"style":0,"secondColor":0},"chestHair":{"opacity":0,"color":0,"style":0,"secondColor":0},"bodyBlemishes":{"opacity":0,"color":0,"style":0,"secondColor":0}},"tattoos":[]}, 1); `


C. Worst case scenario, we have their values and they will have to see a plastic surgeon/be given the character menu to manually re-do their characters. 

