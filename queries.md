# Queries

Get the total commission from each collective hosted on BrusselsTogether

```sql
SELECT MAX(g.slug), SUM("hostFeeInTxnCurrency") / 100 as "commission" 
FROM "Transactions" t LEFT JOIN "Groups" g ON t."GroupId" = g.id 
WHERE "GroupId" in (
  SELECT g.id as "GroupId" 
  FROM "Groups" g LEFT JOIN "UserGroups" ug ON ug."GroupId" = g.id 
  WHERE ug."UserId"=1635 AND ug.role='HOST'
) 
GROUP BY "GroupId" 
ORDER BY commission DESC```