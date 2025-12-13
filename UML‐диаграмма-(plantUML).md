
<img width="1000" height="1003" alt="image" src="https://github.com/user-attachments/assets/2dacda8a-a449-4cf8-88f0-25a12e387a0d" />

@startuml

title Процесс восстановления пароля

autonumber

actor user as u
participant frontend as f

box Система #Ivory

participant Gateway as g

participant "password-change" as pc

participant "email-sender" as es

database Database as db

end box

u -> f ++ : изменить пароль, \nemail

f -> g ++ : изменить пароль, \nemail

g -> es ++ : изменить пароль, \nemail

es -> db ++ : проверить наличие email

es <-- db -- : ответ

alt #LavenderBlush email Не найден

    g <-- es : email НЕ найден

    f <-- g : email НЕ найден

    u <-- f : email НЕ найден

else #LightCyan email Найден

    es -> es : сгенерировать ссылку

    es -> es : отправить ссылку

    g <-- es -- : ссылка для сброса \nотправлена на email

    f <-- g -- : ссылка для сброса \nотправлена на email

    u <-- f -- : ссылка для сброса \nотправлена на email

    u -> f ++ : новый пароль

    f -> g ++ : новый пароль

    g -> pc ++ : новый пароль

    pc -> db ++ : сохранить пароль

    pc <-- db -- : пароль сохранен

    g <-- pc -- : пароль сохранен

    f <-- g -- : пароль сохранен

    u <-- f -- : пароль сохранен

end

@enduml