# ⚡ Admin Quick Reference Cheat Sheet  

## 👥 Who to Ping  

| Situation | Who to Ping | Notes |
|----------|-------------|-------|
| 🐞 **Bug / Technical Issue** | `@devs` | Use for anything broken, scuffed, or technically malfunctioning |
| 🦹 **Crime / Robbery Ticket** | `@crime dev` | For robberies, heists, or crime-related issues |
| 💊 **Drugs** | `@mike` | Issues with drug mechanics, recipes, effects |
| 🏢 **Real Estate / Businesses** | `@tate` / `@sadie` | Properties, housing, business-related tickets |

---

## ⌨️ Common Commands  

| Action | Command | Notes |
|-------|---------|-------|
| 💵 **Give Money** | `/givemoney ID CASH AMOUNT` | Replace `ID` with player’s ID, `CASH` with type, `AMOUNT` with value |
| 🎁 **Give Item** | `/giveitem ID ITEMNAME AMOUNT` | Ask staff for correct spawn name if unknown |
| 💳 **Add Bestie Bucks** | `/viptokens_add ID AMOUNT` | Usually `10` — use only if code is correct and still failing |
| 🧍 **Find Player's Citizen ID** | `/findplayer firstname lastname` | Find a player's citizen id by using their first and last name, usually to then reset that player's location. If this command does not find the player, then either you or they aren't spelling or punctuating their name correctly.|
| 🧭 **Reset Player Position** | `/resetpos CITIZENID` | Use when a player is stuck on the Besties logo (get citizenid via `/characterinfo` in Discord) OR `/findplayer` in-city |
| 🔊 **Broadcast sound to all clients** | `/adminplaysoundtoallclients <NAME (ex "purge")> <YOUTUBE URL> <VOLUME (0-1.0)> <loop (true/false)>  ` | Used when an Admin wants to play a sound to every client in the server, such as in a Purge event. **SHOULD ALMOST NEVER BE USED**|


> 📌 **Tip:** Keep these tables pinned or bookmarked — they save you time and avoid mistakes.

---

# 👋 Hello! Welcome Admins!  

Welcome to your **Admin Guide** – your go-to resource for everything you need to know regarding ticket management, player support, and escalation.  

---

- 🎫 **Ticket Types & Escalation**  
Understand how to categorize tickets and who to ping for help.  

- 🛠 **Restoring Player Items & Money**  
Follow these steps to fairly handle requests for lost items or cash.  

- 💳 **Bestie Bucks Troubleshooting**  
Learn how to assist players with VIP / Bestie Bucks issues.  

- 💬 **Engaging in Tickets**  
Tips for following up, closing tickets, and keeping things organized.  

> `Here, you will find everything you need to make your life easier as an admin and keep things running smoothly here at Besties! 💖`

---

## 🎫 Ticket Types & Escalation  

### 📌 **Bug Reports & Technical Issues**  
- Anything that looks like a **bug, scuff, or technical problem**  
➡️ **Ping:** `@devs`  

### 📌 **Robbery or Crime-Related Tickets**  
- Anything involving **crime, robberies, or heists**  
➡️ **Ping:** `@crime dev`  

### 📌 **Drug-Related Issues**  
- Any tickets involving **drug mechanics, recipes, or drug issues**  
➡️ **Ping:** `@mike`  

### 📌 **Real Estate or Business Tickets**  
- Anything involving **properties, businesses, or housing**  
➡️ **Ping:** `@tate` / `@sadie`  

---

## 🛠 Restoring Player Items & Money  

When someone reports **missing items or money**:  

1. **Verify Their Claim**  
   - Ask for **clips or screenshots** if possible.  
   - If no evidence, you may check logs (when possible).  
   - Ensure they aren’t “pulling a fast one” before granting anything back.  

2. **Refund Money**  
```plaintext
/givemoney ID CASH AMOUNT
```

3. **Refund Items**  
- If you don’t know the item name, ask another staff member for the **spawn name**.  
- Once you have it:  
```plaintext
/giveitem ID ITEMNAME AMOUNT
```

---

## 💳 Bestie Bucks Troubleshooting  

When someone reports an issue with **Bestie Bucks / VIP**:  

1. **Confirm They Are Entering the Right Code**  
   - Many people use the **subscription ID** instead of the **transaction ID**.  
   - Remind them to double-check and refer to `!.vip` for instructions.  

2. **If They Are Entering It Correctly but It Still Fails:**  
```plaintext
/viptokens_add ID AMOUNT
```
*(Usually this amount is `10`)*  

---


---

## 🧭 Fixing Stuck Players (Besties Logo Bug)

If someone says they are **stuck on the Besties logo**, you can now reset their position in-city.  

1. **Get Their CitizenID**  
   - Use the Discord command:  
   ```plaintext
   /characterinfo
   ```

2. **Reset Their Position**  
   - Once you have their citizenid, use the following in-city command:  
   ```plaintext
   /resetpos [citizenid]
   ```

> 📌 **Tip:** This is the fastest way to help players who can't load into the city properly.


## 💬 Engaging in Tickets  

- **Answer what you know** – If you aren’t 100% sure, try to help anyway and ping another admin or senior if you need clarification.  
- **Follow up on tickets** – If a ticket sits too long without a reply, ping the player to see if they still need help.  
- **Close & Delete Tickets** – After resolution, close the ticket. Then select **delete** so it’s cleared from the open tickets list.  
