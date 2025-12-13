```mermaid
sequenceDiagram
title Процесс восстановления пароля
autonumber

actor user as u

participant frontend as f

    u ->> f : изменить пароль, \nemail
    f ->> g : изменить пароль, \nemail
    g ->> es : изменить пароль, \nemail

    es ->> db : проверить наличие email
    db ->> es : ответ

alt #LavenderBlush email Не найден
    esg -->> g : email НЕ найден
    g -->> gf : email НЕ найден
    f -->> fu : email НЕ найден
else #LightCyan email Найден
    es ->> es : сгенерировать ссылку
    es ->> es : отправить ссылку
    es -->> g : ссылка для сброса \nотправлена на email
    g -->> f : ссылка для сброса \nотправлена на email
    f -->> u : ссылка для сброса \nотправлена на email
    u ->> f : новый пароль
    f ->> g : новый пароль
    g ->> pc : новый пароль
    pc ->> db : сохранить пароль

    db -->> pc : пароль сохранен
    pc -->> g : пароль сохранен
    g -->> f : пароль сохранен
    f -->> u : пароль сохранен
end
```