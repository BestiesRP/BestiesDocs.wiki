### Get User from Twitter Account
```sql
SELECT 
    a.username,
    a.phone_number,
    p.owner_id,
    pl.name,
    pl.license
FROM bestiesrp.phone_twitter_accounts a
JOIN bestiesrp.phone_phones p
    ON a.phone_number = p.phone_number
JOIN bestiesrp.players pl
    ON p.owner_id = pl.citizenid
WHERE a.username = 'USERNAME';```