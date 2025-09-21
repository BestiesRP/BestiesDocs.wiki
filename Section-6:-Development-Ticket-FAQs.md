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

### Finding any attribute of a player

If you have a player's first name + last name (AND YOU KNOW THIS FIRST + LAST COMBO IS UNIQUE OR CAN DEDUCE YOU HAVE THE RIGHT PLAYER OTHERWISE), phone number, pretty much any attribute that is **unique** and you want any/all of their other identifiers,

Execute the following SQL query: 

`SELECT *
FROM players
WHERE JSON_UNQUOTE(JSON_EXTRACT(charinfo, '$.firstname')) = 'JOHN' AND JSON_UNQUOTE(JSON_EXTRACT(charinfo, '$.lastname')) = 'DOE';`

KEEP IN MIND `players` IS THE TABLE NAME, `charinfo` is the field name within the `players` table, and `$.firstname` and `$.lastname` are referring to the firstname and lastname json fields within the charinfo field. All of these are changeable if you understand what you are doing and what you are looking for. 


