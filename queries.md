# Queries

## Get the total commission from each collective hosted on BrusselsTogether

```sql
SELECT MAX(g.slug), SUM("hostFeeInTxnCurrency") / 100 as "commission" 
FROM "Transactions" t LEFT JOIN "Groups" g ON t."GroupId" = g.id 
WHERE "GroupId" in (
  SELECT g.id as "GroupId" 
  FROM "Groups" g LEFT JOIN "UserGroups" ug ON ug."GroupId" = g.id 
  WHERE ug."UserId"=1635 AND ug.role='HOST'
) 
GROUP BY "GroupId" 
ORDER BY commission DESC
```

## Get all donors to the BrusselsTogether Collective

```sql
SELECT MAX(u."firstName"), MAX(u."lastName"), sum(t.amount) / 100 as "totalDonations" 
FROM "Transactions" t LEFT JOIN "Users" u ON t."UserId" = u.id 
WHERE "GroupId" = 207 and type='DONATION' 
GROUP BY "UserId" 
ORDER BY "totalDonations" desc
```