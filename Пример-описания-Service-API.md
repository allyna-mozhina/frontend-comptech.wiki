#Регистрация в системе

```HTTP
POST http://host:port/connect/register
Content-Type: application/json

```
В теле запроса:
```JSON
{
	"email" : "test@mail.ru",
	"userName" : "UserTest",
	"password" : "Test@123",
 	"confirmPassword" : "Test@123"
}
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
```

Содержимое access_token нужно прикладывать в заголовки дальнейших запросов:
```HTTP
POST http://host:port/api/Containers/
Authorization : Bearer [token symbols]

...
```

Далее предполагается, что заголовок `Authorization` присутствует.

#Регистрация устройства

```HTTP
POST http://host:port/api/Devices/
Content-Type: application/json
```
В теле:
```JSON
{
	"uniqueName" : "device_mac_or_complex_name",
	"friendlyName" : "human_readable_device_name"
}
```

#Запись контейнера с данными
```HTTP
POST http://host:port/api/Containers/
Content-Type: application/json
```
В теле:
```JS
{
	"typeId" : 0, // or another prebuilt type
	"device" : "device_mac_or_complex_name",
	"data" :
	{
		"start" : "dd-MM-yyyy HH.mm.ss.fff", // **
		"points" :
		[
			{ "x" : 0, "y" : 0 },
			{ "x" : 1, "y" : 5 }
		]
	}
}