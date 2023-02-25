## 一覧
### 観光ルート案内画面に進んだ数が多い観光ルートを調査するクエリ
```sql
SELECT count(*) AS result, B.id
FROM nexpot-dev.firestore_export.sightseeingRouteUsingOfHistories_schema_sightseeingRouteUsingOfHistories_latest AS A
INNER JOIN
nexpot-dev.firestore_export.sightseeingRoutes_schema_sightseeingRoutes_latest AS B
ON
A.sightseeingRouteId = B.id
INNER JOIN
nexpot-dev.firestore_export.stores_schema_stores_latest AS C
ON
B.storeId = C.id
WHERE
C.municipality LIKE '%木月%'
GROUP BY 
B.id
ORDER BY 
result DESC
LIMIT
100
```