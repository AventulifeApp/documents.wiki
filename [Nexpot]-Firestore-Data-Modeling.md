# Nexpot Firestore Data Modeling

## 🗂 Docs

| Name | Description | Path |
| --- | --- | --- |
| Company | 契約会社 | `/companies/${companyId}` |
| Store | 店舗 | `/stores/${storeId}` |
| RentalCyclePlace | レンタサイクル置場 | `/rentalCyclePlaces/${rentalCyclePlaceId}` |
| OriginalSightseeingSpot | オリジナル観光スポット | `/originalSightseeingSpots/${originalSightseeingSpotId}` |
| SightseeingRoute | 観光ルート | `/sightseeingRoutes/${sightseeingRouteId}` |
| SightseeingSpot | 観光スポット | `/sightseeingRoutes/${sightseeingRouteId}/sightseeingSpots/${sightseeingSpotId}` |
| UserRole | ユーザー権限 | `/userRoles/${mailAddress}` |
| User | アプリ利用ユーザー | `/users/${userId}` |
| SightseeingRouteUsingOfHistory | 観光ルート利用履歴 | `/users/${userId}/sightseeingRouteUsingOfHistories/sightseeingRouteUsingOfHistoryId` |
| SightseeingRouteUsingOfHistoryDetail | 観光ルート利用履歴詳細 | `/users/${userId}/sightseeingRouteUsingOfHistories/${sightseeingRouteUsingOfHistoryId}/details/${detailId}` |
| LatestAppVersion | アプリ最新バージョン | `/latestAppVersion/v1` |

### 📒 Company

契約会社の情報

#### Document path

```
/companies/${companyId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| id | string | 5lTrCLIHYehE9qExXMTSKeVSQG72 | 自動発行させるドキュメントID |
| uid | string | k1Dk7OpWv2QTpogiQKKZHCdgcsX2 | 登録する管理画面ユーザーのUID |
| name | string | 吉野家 | - |
| phone | string | 08011112222 | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |
| deletedAt | timestamp,nullable | null | - |

### 📒 Store

店舗の情報

#### Document path

```
/stores/${storeId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| id | string | 5lTrCLIHYehE9qExXMTSKeVSQG72 | 自動発行させるドキュメントID |
| uid | string | k1Dk7OpWv2QTpogiQKKZHCdgcsX2 | 登録する管理画面ユーザーのUID |
| companyId | string | ${companyId} | - |
| name | string | 西日暮里店 | - |
| companyName | string | 吉野家 | - |
| address | string |　`${postCode} ${prefecture} ${municipality} ${block} ${buildingName}` | - |
| postCode | string | 211-0015 | - |
| prefecture | string | 神奈川県 | - |
| municipality | string | 横浜市中原区木月 | - |
| block | string | 3-35-19 | - |
| buildingName | string | ROOK 303 | - |
| g | map | ※1 | - |
| position | map | ※1 | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |
| deletedAt | timestamp,nullable | null | - |

※1

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| geohash | string | ttnfv2u | - |
| geopoint | geopoint | [35.65803°N, 139.701636°E] | - |

### 📒 RentalCyclePlace

レンタサイクル置場の情報

#### Document path

```
/rentalCyclePlaces/${rentalCyclePlaceId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| id | string | 5lTrCLIHYehE9qExXMTSKeVSQG72 | 自動発行させるドキュメントID |
| uid | string | k1Dk7OpWv2QTpogiQKKZHCdgcsX2 | 登録する管理画面ユーザーのUID |
| storeId | string | `${storeId}` | - |
| companyId | string | ${companyId} | - |
| name | string | 正面口 | - |
| companyName | string | 吉野家 | - |
| storeName | string | 西日暮里店 |  |
| sightseeingRouteLimit | number | 5 | - |
| g | map | ※1 | - |
| position | map | ※1 | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |
| deletedAt | timestamp,nullable | null | - |

※1

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| geohash | string | ttnfv2u | - |
| geopoint | geopoint | [35.65803°N, 139.701636°E] | - |

### 📒 OriginalSightseeingSpot

オリジナル観光スポットの情報

#### Document path

```
/originalSightseeingSpots/${originalSightseeingSpotId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| id | string | `5lTrCLIHYehE9qExXMTSKeVSQG72` | 自動発行させるドキュメントID |
| uid | string | k1Dk7OpWv2QTpogiQKKZHCdgcsX2 | 登録する管理画面ユーザーのUID |
| gmpPlaceId | string | GoogleMaps DetailAPIで利用するplace_id | - |
| name | string | 平等院鳳凰堂 | - |
| nameI18n | map | ※3 | - |
| description | string | 平安時代に戻れる気がします。 | - |
| descriptionI18n | map | ※3 | - |
| shortDescriptionI18n | map,nullable | ※3 | 自動音声読み上げ時に使用する簡易説明文 |
| g | map | ※1 | - |
| position | map | ※1 | - |
| avelageStayingTime | number | 10 | 分単位での保存 |
| categoryId | array | [1] | 将来的に複数持つ可能性が存在するためにArray |
| openingHour | Map,nullable | ※1 | - |
| photo | string,nullable | ※2 | - |
| prefecture | string | 京都府 | - |
| municipality | string | 京都市西京区 | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |
| deletedAt | timestamp,nullable | null | - |

※3

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| defaultLang | string | ja | "ja" \| "en" \| "zhCn" |
| ja | string | 福岡で有名な観光地です。 | value（日本語） |
| en | string | It is a famous tourist attraction in Fukuoka. | value（英語） |
| zhCn | string | 它是福冈有名的旅游胜地。 | value（簡体字） |

### 📒 SightseeingRoute

観光ルートの情報

#### Document path

```
/sightseeingRoutes/${sightseeingRouteId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| id | string | 5lTrCLIHYehE9qExXMTSKeVSQG72 | 自動発行させるドキュメントID |
| uid | string | k1Dk7OpWv2QTpogiQKKZHCdgcsX2 | 登録する管理画面ユーザーのUID |
| storeId | string | `${storeId}` | - |
| rentalCyclePlaceId | string | `${rentalCyclePlaceId}` | - |
| name | string | ワクワク歴史巡りコース | - |
| nameI18n | map | ※2 | - |
| description | string | 歴史スポットを1時間で探索できるコースです。最後は美味しいご飯が食べることが出来ます。 | - |
| descriptionI18n | map | ※2 | - |
| targetUser | TargetUser | ※1 | - |
|　　rentalCyclePlaceToSpot1Time | number | 20 | 分単位の保存 |
| spot1To2Time | number | 40 | 分単位の保存 |
| spot2To3Time | number,nullable | 80 | 分単位の保存 |
| spot3To4Time | number,nullable | 80 | 分単位の保存 |
| spot4To5Time | number,nullable | 80 | 分単位の保存 |
| finalSpotToRentalCyclePlaceTime | number| 300 | 分単位の保存 |
| totalTime | number | 300 | 分単位の保存 |
| activeLevelId | ActiveLevel | 1 | - |
| spot1Name | string | 平等院鳳凰堂 | - |
| spot1CategoryId | array | [1] | - |
| spot2Name | string | 日光東照宮 | - |
| spot2CategoryId | array | [3] | - |
| spot3Name | string,nullable | 関ヶ原跡地 | - |
| spot3CategoryId | array,nullabke | [2] | - |
| spot4Name | string,nullable | 小田原城 | - |
| spot4CategoryId | array,nullabke | [2] | - |
| spot5Name | string,nullable | 伊達政宗グッズ販売所 | - |
| spot5CategoryId | array,nullabke | [1] | - |
| waypoints | map | ※3, ※4 | 各spotまたはレンタサイクル置場間の経由地 |
| maxSightseeingSpotNumber | int | 5 | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |
| deletedAt | timestamp,nullable | null | - |

#### SubCollection

| CollectionName | Type | Example | Remarks |
| --- | --- | --- | --- |
| sightseeingSpots | SightseeingSpot | - | 観光スポット |

※2

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| defaultLang | string | ja | "ja" \| "en" \| "zhCn" |
| ja | string | 福岡で有名な観光地です。 | value（日本語） |
| en | string | It is a famous tourist attraction in Fukuoka. | value（英語） |
| zhCn | string | 它是福冈有名的旅游胜地。 | value（簡体字） |

※3 mapのkeyが0→レンタサイクル置場からspot1、{n}→spot{n}からspot{n+1}までor後続spotがない時はレンタサイクル置場までの間にある経由地を表している

※4 各keyに対応するvalueの中身はmapを格納するarrayとする

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| position | geopoint | [35.65803°N, 139.701636°E] | 経由地の緯度経度 |

### 📒 SightseeingSpot

観光スポットの情報

#### Document path

```
/sightseeingRoutes/${sightseeingRouteId}/sightseeingSpots/${sightseeingSpotId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| id | string | `1` | 観光ルートからみた観光地の順序 |
| uid | string | k1Dk7OpWv2QTpogiQKKZHCdgcsX2 | 登録する管理画面ユーザーのUID |
| originalSightseeingSpotId | string | 5lTrCLIHYehE9qExXMTSKeVSQG72 | オリジナル観光スポットID |
| sightseeingRouteId | string | `${sightseeingRouteId}` | - |
| name | string | 平等院鳳凰堂 | - |
| nameI18n | map | ※2 | - |
| description | string | 平安時代に戻れる気がします。 | - |
| descriptionI18n | map | ※2 | - |
| shortDescriptionI18n | map,nullable | ※3 | 自動音声読み上げ時に使用する簡易説明文 |
| useOriginalDescription | boolean | true | オリジナル観光スポットの説明文・簡易説明文を使用するかどうか |
| readingAreaRadius | number,nullable | 100 | 自動音声読み上げを開始する基準となるpositionからの距離（単位：メートル）、nullは読み上げ無効 |
| position | map | ※1 | - |
| avelageStayingTime | number | 10 | 分単位での保存 |
| openingHour | Map,nullable | ※1 | - |
| photo | string,nullable | ※2 | - |
| categoryId | array | [1] | 将来的に複数持つ可能性が存在するためにArray |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |
| deletedAt | timestamp,nullable | null | - |

※1

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| geohash | string | ttnfv2u | - |
| geopoint | geopoint | [35.65803°N, 139.701636°E] | - |

※2

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| defaultLang | string | ja | "ja" \| "en" \| "zhCn" |
| ja | string | 福岡で有名な観光地です。 | value（日本語） |
| en | string | It is a famous tourist attraction in Fukuoka. | value（英語） |
| zhCn | string | 它是福冈有名的旅游胜地。 | value（簡体字） |

### 📒 UserRole

ユーザーの権限情報

#### Document path

```
/userRoles/${mailAddress}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| mailAddress | string | `sample@gmail.com` | - |
| adminAuthId | number | 1 | - |
| storeId | string | 1 | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |
| deletedAt | timestamp,nullable | null | - |

### 📒 User

アプリユーザーの情報

#### Document path

```
/users/${userId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| id | string | `DocumentId` | Authenticationで発行したUID |
| userTypeId | number,nullable | 1 | - |
| myFavoriteSpotCategoryIds | array,nullable | [1,3] | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |
| deletedAt | timestamp,nullable | null | - |

### 📒 SightseeingRouteUsingOfHistory

観光ルート利用履歴の情報

#### Document path

```
/appUsers/${appUserId}/sightseeingRouteUsingOfHistories/${sightseeingRouteUsingOfHistoryId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| id | k1Dk7OpWv2QTpogiQKKZHCdgcsX2 | 自動発行させるドキュメントID | - |
| appUserId | string | ${appUserId} | - |
| sightseeingRouteId | string | ${sightseeingRouteId} | - |
| nextPlaceId | string |  | - |
| nextPlaceNumber | number | 2 | レンタサイクル置場の場合は99、完走した場合は100 |
| guiding | boolean | true | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |
| deletedAt | timestamp,nullable | null | - |

### 📒 SightseeingRouteUsingOfHistoryDetail

観光ルート利用履歴詳細の情報

#### Document path

```
/appUsers/${appUserId}/sightseeingRouteUsingOfHistories/${sightseeingRouteUsingOfHistoryId}/details/${detailId}
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| sightseeingRouteUsingOfHistoryId | string | ${sightseeingRouteUsingOfHistoryId} | - |
| appUserId | string | ${appUserId} | - |
| sightseeingRouteId | string | ${sightseeingRouteId} | - |
| longitude | double | 35.6778614 | - |
| latitude | double | 139.7703167 | - |
| last | boolean | true | - |
| createdAt | timestamp | `2021-09-16T13:10:52+09:00` | - |
| updatedAt | timestamp,nullable | `2021-09-16T13:10:52+09:00` | - |
| deletedAt | timestamp,nullable | null | - |

### 📒 LatestAppVersion

アプリ最新バージョンの情報

#### Document path

```
/latestAppVersion/v1
```

#### Data field

| Name | Type | Example | Remarks |
| --- | --- | --- | --- |
| Android | string | 1.0.1 | - |
| iOS | string | 1.0.1 | - |
| forced | boolean | true | - |

