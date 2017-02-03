### 1) Установить Node JS

По ссылке https://nodejs.org/en/download/ находится подходящий для вашей системы установщик

### 2) Клонировать/Обновить репозиторий

Получится такой набор каталогов (со временем изменится):

```
    ────frontend-comptech
    └───src
        └───app
            ├───components
            │   └───questions-list
            ├───config
            ├───dashboard
            ├───directives
            ├───layout
            ├───questions
            └───services
```

### 3) Запуск

В командной строке на уровне репозитория выполнить команды:

```
npm install
```
Cоздаст каталог node_modules, куда загрузятся все библиотеки

```
npm install grunt -g
```

```
grunt dev
```

Запуск приложения. В браузере доступно по адресу [http://localhost:3000/](http://localhost:3000/). 

Командую строку не закрывать, т.к.  Grunt работает над задачей 'watch'. Можно изменять исходный код frontend-comptech\src\app и наблюдать изменения на localhost:8080, сборка проекта автоматическая.
