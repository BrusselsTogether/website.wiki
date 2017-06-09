# Export data

## All donors for a given month for all collectives on BrusselsTogether

```sql
SELECT g.slug as collective, max(t."createdAt") "lastDonationAt", sum(t."amount") / 100 as "totalDonations", max(t."currency") as currency, max(u."firstName") as "firstName", max(u."lastName") as "lastName", string_agg(t.description, ', ') as "description"
FROM "Groups" g 
LEFT JOIN "Transactions" t ON t."GroupId" = g.id
LEFT JOIN "Users" u ON t."UserId" = u.id
WHERE g.tags @> '{#brusselstogether}' 
AND t.type='DONATION'
AND t."deletedAt" IS NULL
AND t."createdAt" >= '2017-05-01'AND t."createdAt" <= '2017-06-01'
GROUP BY u.id, g.slug
```

## All expenses for a given month for all collectives on BrusselsTogether

```sql
SELECT g.slug as collective, max(t."createdAt") "lastDonationAt", sum(t."amount") / 100 as "totalDonations", max(t."currency") as currency, max(u."firstName") as "firstName", max(u."lastName") as "lastName", string_agg(t.description, ', ') as "description"
FROM "Groups" g 
LEFT JOIN "Transactions" t ON t."GroupId" = g.id
LEFT JOIN "Users" u ON t."UserId" = u.id
WHERE g.tags @> '{#brusselstogether}' 
AND t.type='EXPENSE'
AND t."deletedAt" IS NULL
AND t."createdAt" >= '2017-05-01'AND t."createdAt" <= '2017-06-01'
GROUP BY u.id, g.slug
```