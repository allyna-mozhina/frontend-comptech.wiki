#Регистрация в системе

```HTTP
POST http://host:port/connect/registration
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
GET http://host:port/connect/face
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
         "cordinates": { x:"...", y:"..."},
         "angle": "..." 
}
```


#Запрос пульса

```HTTP
GET http://host:port/connect/pulse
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
          "state": {"yes","no"}
}

или 503 при прерывании соединения в БД.
(при state == no: pulse==null)
```

#Выход из системы

```HTTP
DELETE http://host:port/connect/logout
Content-Type: application/json

```

Запрос:
```JSON
{ 
          "token": "..."
}
```

Ответ:
```
200
```