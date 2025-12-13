```mermaid
sequenceDiagram
title Процесс восстановления пароля
autonumber

actor user as u
participant frontend as f

participant Gateway as g
participant "password-change" as pc
participant "email-sender" as es
participant Database as db

    user ->> frontend : изменить пароль, \nemail
    frontend ->> Gateway : изменить пароль, \nemail
    Gateway ->> email-sender : изменить пароль, \nemail

    email-sender ->> Database : проверить наличие email
    Database ->> email-sender : ответ

alt #LavenderBlush email Не найден
    email-sender -->> Gateway : email НЕ найден
    Gateway -->> frontend : email НЕ найден
    frontend -->> user : email НЕ найден
else #LightCyan email Найден
    email-sender ->> email-sender : сгенерировать ссылку
    email-sender ->> email-sender : отправить ссылку
    email-sender -->> Gateway : ссылка для сброса \nотправлена на email
    Gateway -->> frontend : ссылка для сброса \nотправлена на email
    frontend -->> user : ссылка для сброса \nотправлена на email
    user ->> frontend : новый пароль
    frontend ->> Gateway : новый пароль
    Gateway ->> password-change : новый пароль
    password-change ->> Database : сохранить пароль

    Database -->> password-change : пароль сохранен
    password-change -->> Gateway : пароль сохранен
    Gateway -->> frontend : пароль сохранен
    frontend -->> user : пароль сохранен
end
```