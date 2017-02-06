#Регистрация в системе

```HTTP
POST http://host:port/connect/register
Content-Type: application/json

```
Запрос:
```JSON
{
	"userName" : "...",
	"password" : "..."
}
```

Ответ:
```
200 (при удачной регистрации)  

409 (при уже занятом логине)
```

#Аутентификация в системе

```HTTP
POST http://host:port/connect/token
Content-Type: application/x-www-form-urlencoded

grant_type=password&username=UserTest&password=Test@123
```

Ответ будет иметь следующий вид:

```JSON
{
    "token_type": "Bearer",
    "access_token": "CfDJ8Pw0mjRsRL5JrfxFs1Ptz97mypVySuD5mLFw907kKoTUK8v7m0had5T6G5IjgfcPt-W09q1PXjOLJo_aXsMZBBF2VoeS0YvO7gy007CjH-fqFqOf8-4CCk1DKgAzbpratvfBa5oLpX25Icc62aA3iVFoIct5ohHZjIRr_luTFA0zbzYpklugDsLArMF2QaxKpb_DFyYAaO1YXQsv1BpsXf8rgRodqIYyuw9eoF0hFjwumRtoRCzv9Vhc3Ent7kBSiVNEeFOTThRCE4WjagTfl-87D_BxuJOf815vFr8QaO0dcyw8dB7TvNPUFNo03hGSc83LRdi7NRGSy6UTsPOh_ZL85_A003XW67gg-UgfVJOthlpJATTWRyYPQ26judblhJ-7WW7w2lI-4hpJ3NKYHSPclYfNIcsDVjOjiCDhWNNaCVq3gvnW436ORjC9n5NxMbDU0bnImM7BOQgSwRv6oZ8W2cxu8284-tZeSxH9dkaN25VW5j4DLwC_bWqgn1nXW_n4fQedrS8w_mt-e6rdurUZq_suFmCKi-QzCxTRqPgnzfFE8SpTSsAfCpt5O3-4rTRrdBVHJb81baAUZCIlF0ahCMf-YHIDT-UnYEdKiQXr",
    "expires_in": 1800
}

409 при неверном логине/пароле
```

#Запрос фотографии

```HTTP
GET http://host:port/rest/photo
Accept: application/json
Authorization : Bearer [...]  //token type [token symbols]

```

Ответ:
```JSON
{
    "photo": "...",
    "recognitionResult": 
    {
        "valid": "...",
        "coordinates": 
        {
            "topLeft": 
            { 
                "x": "...", 
                "y": "..."
            },
            "bottomRight": 
            {
                "x": "...", 
                "y": "..."
            }
        }
    }
}

Если recognitionResult: null, то ведется опрос по запросу ниже
```

#Запрос результата распознавания

```HTTP
GET http://host:port/rest/photo/result
Accept: application/json
Authorization : Bearer [...]  //token type [token symbols]

```

Ответ:
```JSON
{
    "recognitionResult": 
    {
        "valid": "...",
        "coordinates": 
        {
            "topLeft": 
            { 
                "x": "...", 
                "y": "..."
            },
            "bottomRight": 
            {
                "x": "...", 
                "y": "..."
            }
        }
    }
}
```

#Запрос пульса

```HTTP
GET http://host:port/rest/pulse
Accept: application/json
Authorization : Bearer [...]  //token type [token symbols]
```


Ответ:
```JSON
{         
          "pulse": "...", 
          "state": "..."
}

или 503 при прерывании соединения в БД.
state принимает значения "yes"/"no" 
(при state == no: pulse==null)
```
