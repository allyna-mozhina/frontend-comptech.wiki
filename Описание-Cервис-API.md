#Регистрация в системе

```HTTP
POST http://host:port/connect/registration
Content-Type: application/json

```
Запрос:
```JSON
{
	"userName" : "UserTest",
	"password" : "Test@123"
}
```

Ответ:
```JSON
{
}
```
200 при удачной регистрации и 409 при неудаче (уже занятом логине)

#Аутентификация в системе

```HTTP
POST http://host:port/connect/token
Content-Type: application/x-www-form-urlencoded

grant_type=password&username=UserTest&password=Test@123
```

Ответ будет иметь следующий вид:

```JSON
{
    "token" : ""
}
```
or 409 при неверном логине/пароле



Далее предполагается, что заголовок `Authorization` присутствует.

#Запрос фотографии

```HTTP
POST http://host:port/connect/face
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
         "cordinates": { X:"...", Y:"..."}, 
         "angle": "..." 
}
```
200 при удачной регистрации и 409 при неудаче (уже занятом логине)


#Запрос пульса

```HTTP
POST http://host:port/connect/pulse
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
{         "pulse": "...", 
          "state": {"yes","no"}
}
```
при state == no, pulse==null.
503 при прерывания соединения в БД.
//state - состояние тренировки.

#Выход из системы

```HTTP
POST http://host:port/connect/logout
Content-Type: application/json

```

Запрос:
```JSON
{ 
          "token": "..."
}
```

Ответ:
```JSON
{         
          200
}
```