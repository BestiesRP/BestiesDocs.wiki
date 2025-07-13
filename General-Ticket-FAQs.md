## Business Applications

If someone opens a ticket asking **"Can I open a business?"**, here’s the response:

- **Business applications are currently closed.**  
- We’ll make an **announcement when applications reopen**—there’s no set timeline right now.

---

No need to escalate these tickets—just close them after asking them if there's anything else they need.


## Handling Tebex Redemption Issues

If someone opens a ticket saying **"my Tebex code is invalid"**, there are **two common reasons** this happens:

1. **Wrong command used**  
   Unfortunately, about **80% of these tickets are just people using the wrong command**.  
   - If they purchased a **Starter Pack**, they need to use:  
     ```
     /redeem [tebex-id]
     ```
   - If they purchased **BestiesBucks or VIP**, they need to use:  
     ```
     /redeem_tokens [tebex-id]
     ```
   > _(Yes, this is explained on Tebex, but people almost never read it.)_

2. **Timing issue**  
   - Codes can sometimes take **10–15 minutes** to process after purchase.  

---

### Escalating

If you're handling the ticket, please **confirm BOTH of these things first**:

- Have they **waited at least 10–15 minutes** since purchasing?  
- Are they using the **correct command** based on what they bought?

If both are true and it’s still not working, that’s when it would require intervention. Ask for their Tebex purchase ID so someone with database access can check to see if it exists in the `cd_vipshop` table. If it doesn't exist, we can send them the tokens in city with `/viptokens_add` or the Tebex ID can be inserted into the `cd_vipshop` table for them to redeem on their own time.

## Drag RP Requests

If someone requests to do **Drag RP**, please send them these guidelines and **make sure they agree to all of them**:

### Rules

- You are not allowed to do any crime/criminal activities or intentional PVP conflict RP while in drag.
  
- You must always identify yourself as your character when speaking to law enforcement or staff, you cannot use drag as a means to hide your character's identity or pretend to be a different soul.
  
- Drag forms are intended for creative expression, roleplay and fun so it must never be used to offend, discriminate against, or disrespect members of any community.

---

### Next Steps

- **A City Admin will need to give them access to the clothing menu.** Ask them to **ping you when they are in city and in a location where they can safely customize their character.**

- Let them know: **They will need to save their drag outfit in the clothing store to be able to swap back and forth.**

---
