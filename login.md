#login機能
ユーザー登録は、
```
POST /api/v1/user
PUT /api/v1/user
```
の二回に分けてで行う。
POSTメソッドでは、facebook tokenを渡し、PUTメソッドではuniversity idを渡す。

端末からは、facebook id、facebook tokenと、university idを送信する。
レスポンスとしてaccess tokenを発行し渡しているので、これをユーザーの識別に用いる。

HTTP Header のAuthorizationにセットしてアクセスする。
私はよくわからないが、以下のようなサイトに紹介されている。より良い方法があれば、知らせて欲しい。

http://stackoverflow.com/questions/14256763/afhttpclient-sets-authorization-header-field-like-token-token-75845hjhrtje84

## Request
```
POST /api/v1/user
```

```json
{
    "facebook_token": "CAAW9XnSoox4BAGwQCpwFE8IM861s93366HtSBQyZANdBvQZBvDU6JecfXZBdyXrzloUb9ZBAsMgeYX9RAq06X5CWKQ9D2TFZBKz4uv4ZALenhfiwM0rNaEt9EXzsKvJjtjclKEhuf91fyUVmpOO7zZAlyVVRMb17DMMz1YrZC30raGePBwowIt6ZCYWqcGL3Es4vH5MrhuKKPVlpzSNZCt9G0655sdbgHcXEkZD",
    "device_token": "8f19d43234ea8a26027bd839769e5c7db66f16182b954c537f7c258530bfaf58"
}
```

## Response 成功
```json
{
    "access_token": "e0136971686bf4a1e6600fc6e20ebdd7", 
    "created_at": 1424135179, 
    "facebook_id": "1391097244534679", 
    "facebook_img": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfa1/v/t1.0-1/p50x50/10993405_1392124051098665_1243366470582216707_n.jpg?oh=379c4b007103f3f10d36ccac807b7fcc&oe=55514050&__gda__=1431345366_58899a9788413dd9444a85f0907964a9", 
    "facebook_token": "CAAW9XnSoox4BAGwQCpwFE8IM861s93366HtSBQyZANdBvQZBvDU6JecfXZBdyXrzloUb9ZBAsMgeYX9RAq06X5CWKQ9D2TFZBKz4uv4ZALenhfiwM0rNaEt9EXzsKvJjtjclKEhuf91fyUVmpOO7zZAlyVVRMb17DMMz1YrZC30raGePBwowIt6ZCYWqcGL3Es4vH5MrhuKKPVlpzSNZCt9G0655sdbgHcXEkZD", 
    "id": 5, 
    "name": "陸　経路", 
    "university_id": null, 
    "updated_at": 1424135179

}
```
## Response 失敗
```json
{
    "error": 1,
    "message": "facebook error"
}
```
## Request
```
PUT /api/v1/user
```
```json
{
    "university_id": 1
} 
```
## Response
```json
{
    "created_at": 1424135179, 
    "facebook_id": "1391097244534679", 
    "facebook_img": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xfa1/v/t1.0-1/p50x50/10993405_1392124051098665_1243366470582216707_n.jpg?oh=379c4b007103f3f10d36ccac807b7fcc&oe=55514050&__gda__=1431345366_58899a9788413dd9444a85f0907964a9", 
    "facebook_token": "CAAW9XnSoox4BAGwQCpwFE8IM861s93366HtSBQyZANdBvQZBvDU6JecfXZBdyXrzloUb9ZBAsMgeYX9RAq06X5CWKQ9D2TFZBKz4uv4ZALenhfiwM0rNaEt9EXzsKvJjtjclKEhuf91fyUVmpOO7zZAlyVVRMb17DMMz1YrZC30raGePBwowIt6ZCYWqcGL3Es4vH5MrhuKKPVlpzSNZCt9G0655sdbgHcXEkZD", 
    "id": 5, 
    "name": "陸　経路", 
    "university_id": 1, 
    "updated_at": 1424135201
}
```

# loginに関するフィルター機能に関して
Authorizationが正常に設定されている場合
```json
GET /api/v1/home HTTP/1.1
Accept: application/json
Accept-Encoding: gzip, deflate, compress
Authorization: Token token=b4a21ec4f7a49bfdbf2bd2571dc84a43
Content-Type: application/json; charset=utf-8
Host: localhost:3000
User-Agent: HTTPie/0.9.1



HTTP/1.1 200 OK
Cache-Control: max-age=0, private, must-revalidate
Connection: Keep-Alive
Content-Length: 317
Content-Type: application/json; charset=utf-8
Date: Sat, 14 Feb 2015 08:51:19 GMT
Etag: "7cff493dd873487fb2db9458569e45ad"
Server: WEBrick/1.3.1 (Ruby/2.0.0/2014-05-08)
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
X-Request-Id: 5e876f54-e56e-4d1c-9944-b3736b6254d5
X-Runtime: 0.135695
X-Xss-Protection: 1; mode=block

{
    "coupons": [
        {
            "description": "100円引き", 
            "id": 1, 
            "limit": 1423825200, 
            "name": "coupon1", 
            "shop_name": "hoge shop"
        }, 
        {
            "description": "100円引き", 
            "id": 2, 
            "limit": 1423827000, 
            "name": "coupon2", 
            "shop_name": "hoge shop"
        }
    ], 
    "status": "pre_matchig"
}

```
Authorizationが正常に設定されていない場合
```json
GET /api/v1/home HTTP/1.1
Accept: application/json
Accept-Encoding: gzip, deflate, compress
Content-Type: application/json; charset=utf-8
Host: localhost:3000
User-Agent: HTTPie/0.9.1



HTTP/1.1 401 Unauthorized
Cache-Control: no-cache
Connection: Keep-Alive
Content-Length: 27
Content-Type: text/html; charset=utf-8
Date: Sat, 14 Feb 2015 08:53:59 GMT
Server: WEBrick/1.3.1 (Ruby/2.0.0/2014-05-08)
WWW-Authenticate: Token realm="Application"
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
X-Request-Id: 6fe47930-aa18-4fc1-9090-305a72ef7808
X-Runtime: 0.007217
X-Xss-Protection: 1; mode=block

HTTP Token: Access denied.

```


