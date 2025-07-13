## House Storage Ownership Fix

If someone buys a house **from another player**, the **house ownership updates** but the **storage (stash) stays linked to the old owner** in `ox_inventory`.

This causes a **storage access issue** that needs to be manually fixed.

---

### What we need from the ticket:

- **New owner’s name** (CitizenID will have to be retrieved from the database)  
- **House ID** from `/managehomes`

---

### How it’s fixed:

Jenn (or someone with DB access) will:

1. Go into the **ox_inventory** database table
2. Update the stash owner in the house stashes to the **new owner's CitizenID**

Once that’s done, the stash should work **right away**.

---

> **Note:** This only happens with **player-to-player house sales**.
