# GodGuide Firestore Data Modeling

## 🗂 Docs

| Name | Description | Path |
| --- | --- | --- |
| Company | 契約会社 | `/companies/${companyId}` |
| Store | 店舗 | `/stores/${storeId}` |
| RentalCyclePlace | レンタサイクル置場 | `/rentalCyclePlaces/${rentalCyclePlaceId}` |
| SightseeingRoute | 観光ルート | `/sightseeingRoutes/${sightseeingRouteId}` |
| SightseeingSpot | 観光スポット | `/sightseeingRoutes/${sightseeingRouteId}/sightseeingSpots/${sightseeingSpotId}` |
| AdminUserAuth | 管理画面ユーザー権限 | `/adminUserAuths/${adminUserAuthId}` |
| User | アプリ利用ユーザー | `/users/${userId}` |
| SightseeingRouteUsingOfHistory | 観光ルート利用履歴 | `/users/${userId}/sightseeingRouteUsingOfHistories/sightseeingRouteUsingOfHistoryId` |
| SightseeingRouteUsingOfHistoryDetail | 観光ルート利用履歴詳細 | `/users/${userId}/sightseeingRouteUsingOfHistories/${sightseeingRouteUsingOfHistoryId}/details/${detailId}` |

### 📒 Company

契約会社の情報

#### Document path

```
/companies/${companyId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| companyId | string | `DocumentId` | 自動発行させるドキュメントID |
| name | string | 吉野家 | - |
| phone | string | 08011112222 | - |

### 📒 Store

店舗の情報

#### Document path

```
/stores/${storeId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| storeId | string | `DocumentId` | 自動発行させるドキュメントID |
| companyId | string | ${companyId} | - |
| name | string | 西日暮里店 | - |
| companyName | string | 吉野家 | - |
| address | Map | ※1 | - |
| longitude | double | 経度 | - |
| latitude | double | 緯度 | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |

### 📒 RentalCyclePlace

レンタサイクル置場の情報

#### Document path

```
/rentalCyclePlaces/${rentalCyclePlaceId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| rentalCyclePlaceId | string | `DocumentId` | 自動発行させるドキュメントID |
| storeId | string | `${storeId}` | - |
| companyId | string | ${companyId} | - |
| name | string | 正面口 | - |
| companyName | string | 吉野家 | - |
| storeName | string | 西日暮里店 |  |
| sightseeingRouteLimit | number | 5 | - |
| longitude | double | 経度 | - |
| latitude | double | 緯度 | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |

### 📒 SightseeingRoute

観光ルートの情報

#### Document path

```
/sightseeingRoutes/${sightseeingRouteId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| sightseeingRouteId | string | `DocumentId` | 自動発行させるドキュメントID |
| rentalCyclePlaceId | string | `${rentalCyclePlaceId}` | - |
| name | string | ワクワク歴史巡りコース | - |
| description | string | 歴史スポットを1時間で探索できるコースです。最後は美味しいご飯が食べることが出来ます。 | - |
| targetUser | TargetUser | ※1 | - |
| spot1To2Time | number | 40 | 分単位の保存 |
| spot2To3Time | number | 80 | 分単位の保存 |
| totalTime | number | 150 | 分単位の保存、Spot2 or 3 → レンタサイクル置場迄も含める |
| activeLevelId | ActiveLevel | 1 | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |

#### SubCollection

| CollectionName | Type | Example | Remarks |
| --- | --- | --- | --- |
| sightseeingSpots | SightseeingSpot | - | 観光スポット |

### 📒 SightseeingSpot

観光スポットの情報

#### Document path

```
/sightseeingRoutes/${sightseeingRouteId}/sightseeingSpots/${sightseeingSpotId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| sightseeingSpotId | string | `DocumentId` | 自動発行させるドキュメントID |
| sightseeingRouteId | string | `${sightseeingRouteId}` | - |
| name | string | 平等院鳳凰堂 | - |
| description | string | 平安時代に戻れる気がします。 | - |
| longitude | double | 35.6778614 | - |
| latitude | double | 139.7703167 | - |
| avelageStayingTime | number | 10 | 分単位での保存 |
| openingHour | OpeningHour,nullable | ※1 | - |
| photo | Photo,nullable | ※2 | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |

### 📒 AdminUserAuth

管理画面ユーザーの権限情報

#### Document path

```
/adminUserAuths/${adminUserAuthId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| mailAddress | string | `sample@gmail.com` | - |
| adminAuthId | number | 1 | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |

### 📒 User

アプリユーザーの情報

#### Document path

```
/users/${userId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| userId | string | `DocumentId` | 自動発行させるドキュメントID |
| languageId | number | 1 | - |
| userTypeId | number | 1 | - |
| myFavoriteSpotCategoryIds | array | [1,3] | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |

### 📒 SightseeingRouteUsingOfHistory

観光ルート利用履歴の情報

#### Document path

```
/users/${userId}/sightseeingRouteUsingOfHistories/${sightseeingRouteUsingOfHistoryId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| sightseeingRouteUsingOfHistoryId | `DocumentId` | 自動発行させるドキュメントID | - |
| userId | string | ${userId} | - |
| sightseeingRouteId | string | ${sightseeingRouteId} | - |
| reachedSightseeingSpotNumber | number | 2 | 観光スポット1未到達はnull,完走した場合は99 |
| guiding | boolean | true | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |

### 📒 SightseeingRouteUsingOfHistoryDetail

観光ルート利用履歴詳細の情報

#### Document path

```
/users/${userId}/sightseeingRouteUsingOfHistories/${sightseeingRouteUsingOfHistoryId}/details/${detailId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| detailId | `DocumentId` | 自動発行させるドキュメントID | - |
| sightseeingRouteUsingOfHistoryId | string | ${sightseeingRouteUsingOfHistoryId} | - |
| userId | string | ${userId} | - |
| sightseeingRouteId | string | ${sightseeingRouteId} | - |
| longitude | double | 35.6778614 | - |
| latitude | double | 139.7703167 | - |
| last | boolean | true | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |

