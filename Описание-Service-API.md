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
Content-Type: application/json

grant_type=password&username=....&password=...
```

Ответ:

```JSON
{
    "token" : "..."
}

или 409 при неверном логине/пароле
```


#Запрос фотографии

```HTTP
GET http://host:port/rest/faces
Content-Type: application/json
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
```


#Запрос пульса

```HTTP
GET http://host:port/rest/pulse
Content-Type: application/json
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
