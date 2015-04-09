
### 全体の構造
```json
{
    "me": "自分の情報、名前、写真のURL",
    "status": "状態",
    "my_coupon": "取得しているクーポンについて",
    "matching": "マッチングした相手について"
}
```
### クーポン未取得 
```json
{
    "me": {
      "name": "陸　経路",
      "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
    },
    "status": "root",
    "coupon": null,
    "matching": null

}
```

### マッチング待ち 
```json
{
    "me": {
      "name": "陸　経路",
      "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
    },
    "status": "pre_matching",
    "my_coupon": {
      "id": 2,
      "store_name": "TECK LAB PAAK",
      "contents": "コーラ　100円引き",
      "address": "東京都渋谷区神南1-20-9-6F",
      "latitude": 35.6619661,
      "longitude": 139.699851,
      "limit": 1424998800,
      "tel": "080-8096-6255",
      "store_image_url": "https://s3-ap-northeast-1.amazonaws.com/lunchwith/img/logo_paak.png",
      "usage_time": {
        "from": 1425002400,
        "to": 1425020400
      },
      "friends": [
        {
          "name": "空　太郎",
          "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
        },
        {
          "name": "海　太郎",
          "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xap1/v/t1.0-1/c128.37.463.463/s50x50/224769_160920580638702_6577818_n.jpg?oh=e30f834ac26ba2d1c93f1a0103dca46c&oe=555A90BD&__gda__=1431562680_1709624a1e9514c665776ebfa53373d1"
        }
      ]
    },
    "matching": null
}
```
### 時間入力画面 
```json
{
    "me": {
      "name": "陸　経路",
      "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
    },
    "status": "arrange_time",
    "my_coupon": {
      "id": 2,
      "store_name": "TECK LAB PAAK",
      "contents": "コーラ　100円引き",
      "address": "東京都渋谷区神南1-20-9-6F",
      "latitude": 35.6619661,
      "longitude": 139.699851,
      "limit": 1424998800,
      "tel": "080-8096-6255",
      "store_image_url": "https://s3-ap-northeast-1.amazonaws.com/lunchwith/img/logo_paak.png",
      "usage_time": {
        "from": 1425002400,
        "to": 1425020400
      },
      "friends": [
        {
          "name": "空　太郎",
          "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
        },
        {
          "name": "海　太郎",
          "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xap1/v/t1.0-1/c128.37.463.463/s50x50/224769_160920580638702_6577818_n.jpg?oh=e30f834ac26ba2d1c93f1a0103dca46c&oe=555A90BD&__gda__=1431562680_1709624a1e9514c665776ebfa53373d1"
        }
      ]
    },
    "matching": {
      "is_match_time": null,
      "name": "空　太郎",
      "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61",
      "time_from": null,
      "time_to": null
    }
}
```
### 時間入力後 

時間を入力したが、マッチング相手はまだ入力していない状態。statusがpost_arrange_timeになった以外、arrange_timeと同じ。
```json
{
    "me": {
      "name": "陸　経路",
      "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
    },
    "status": "post_arrange_time",
    "my_coupon": {
      "id": 2,
      "store_name": "TECK LAB PAAK",
      "contents": "コーラ　100円引き",
      "address": "東京都渋谷区神南1-20-9-6F",
      "latitude": 35.6619661,
      "longitude": 139.699851,
      "limit": 1424998800,
      "tel": "080-8096-6255",
      "store_image_url": "https://s3-ap-northeast-1.amazonaws.com/lunchwith/img/logo_paak.png",
      "usage_time": {
        "from": 1425002400,
        "to": 1425020400
      },
      "friends": [
        {
          "name": "空　太郎",
          "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
        },
        {
          "name": "海　太郎",
          "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xap1/v/t1.0-1/c128.37.463.463/s50x50/224769_160920580638702_6577818_n.jpg?oh=e30f834ac26ba2d1c93f1a0103dca46c&oe=555A90BD&__gda__=1431562680_1709624a1e9514c665776ebfa53373d1"
        }
      ]
    },
    "matching": {
      "is_match_time": null,
      "name": "空　太郎",
      "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61",
      "time_from": null,
      "time_to": null
    }
}
```
### メッセージ入力画面 
```json

{
    "me": {
      "name": "陸　経路",
      "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
    },
    "status": "post_matching",
    "my_coupon": {
      "id": 2,
      "store_name": "TECK LAB PAAK",
      "contents": "コーラ　100円引き",
      "address": "東京都渋谷区神南1-20-9-6F",
      "latitude": 35.6619661,
      "longitude": 139.699851,
      "limit": 1424998800,
      "tel": "080-8096-6255",
      "store_image_url": "https://s3-ap-northeast-1.amazonaws.com/lunchwith/img/logo_paak.png",
      "usage_time": {
        "from": 1425002400,
        "to": 1425020400
      },
      "friends": [
        {
          "name": "空　太郎",
          "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
        },
        {
          "name": "海　太郎",
          "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xap1/v/t1.0-1/c128.37.463.463/s50x50/224769_160920580638702_6577818_n.jpg?oh=e30f834ac26ba2d1c93f1a0103dca46c&oe=555A90BD&__gda__=1431562680_1709624a1e9514c665776ebfa53373d1"
        }
      ]
    },
    "matching":  {
      "is_match_time": true,
      "name": "空　太郎",
      "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61",
      "time_from": 1425020400,
      "time_to": 1425020400
    }
}

```

## Matching失敗例

### マッチングする相手がいない 
```json
{
    "me": {
      "name": "陸　経路",
      "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
    },
    "status": "matching_failed",
    "my_coupon": {
      "id": 2,
      "store_name": "TECK LAB PAAK",
      "contents": "コーラ　100円引き",
      "address": "東京都渋谷区神南1-20-9-6F",
      "latitude": 35.6619661,
      "longitude": 139.699851,
      "limit": 1424998800,
      "tel": "080-8096-6255",
      "store_image_url": "https://s3-ap-northeast-1.amazonaws.com/lunchwith/img/logo_paak.png",
      "usage_time": {
        "from": 1425002400,
        "to": 1425020400
      },
      "friends": [
        {
          "name": "空　太郎",
          "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
        },
        {
          "name": "海　太郎",
          "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xap1/v/t1.0-1/c128.37.463.463/s50x50/224769_160920580638702_6577818_n.jpg?oh=e30f834ac26ba2d1c93f1a0103dca46c&oe=555A90BD&__gda__=1431562680_1709624a1e9514c665776ebfa53373d1"
        }
      ]
    },
    "matching": {
      "is_match_time": false,
      "name": null,
      "image_url": null,
      "time_from": null,
      "time_to": null
    }
}
```

### 時間が合わずmatching失敗
```json

{
    "me": {
      "name": "陸　経路",
      "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
    },
    "status": "matching_failed",
    "my_coupon": {
      "id": 2,
      "store_name": "TECK LAB PAAK",
      "contents": "コーラ　100円引き",
      "address": "東京都渋谷区神南1-20-9-6F",
      "latitude": 35.6619661,
      "longitude": 139.699851,
      "limit": 1424998800,
      "tel": "080-8096-6255",
      "store_image_url": "https://s3-ap-northeast-1.amazonaws.com/lunchwith/img/logo_paak.png",
      "usage_time": {
        "from": 1425002400,
        "to": 1425020400
      },
      "friends": [
        {
          "name": "空　太郎",
          "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61"
        },
        {
          "name": "海　太郎",
          "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xap1/v/t1.0-1/c128.37.463.463/s50x50/224769_160920580638702_6577818_n.jpg?oh=e30f834ac26ba2d1c93f1a0103dca46c&oe=555A90BD&__gda__=1431562680_1709624a1e9514c665776ebfa53373d1"
        }
      ]
    },
    "matching":  {
      "is_match_time": false,
      "name": "空　太郎",
      "image_url": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfp1/v/t1.0-1/c15.0.50.50/p50x50/10354686_10150004552801856_220367501106153455_n.jpg?oh=d1b249dee67d136b8ffe3f1a8b006073&oe=555C1C2F&__gda__=1432407769_d1bdf1bd786151f62fbe372052d84a61",
      "time_from": null,
      "time_to": null
    }
}

```