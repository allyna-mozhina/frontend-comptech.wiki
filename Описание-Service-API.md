#Регистрация в системе

```HTTP
POST http://host:port/rest/registration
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
POST http://host:port/rest/token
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

```JSON
{
    "token" : "..."
}

или 409 при неверном логине/пароле
```


#Запрос фотографии

```HTTP
GET http://host:port/rest/face
Content-Type: application/json

```
Запрос:
```JSON
{
	"id" : "...",
	"token" : "..."
}
```

Ответ:
```JSON
{
         "valid": "...",
         "foto": "..." , 
         "cordinates": { "x": "...", "y": "..."},
         "angle": "..." 
}
```


#Запрос пульса

```HTTP
GET http://host:port/rest/pulse
Content-Type: application/json

```

Запрос:
```JSON
{
          "id": "...", 
          "token": "..."
}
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
