### Selenoid
**Selenoid**- это реализация Selnium hub с использованием Docker-контейнеров для запуска браузеров

### Установка Selenoid
1. Выкачать конфигуратор в папку C:\selenoid
2. Запустить его командой. Он подготовит среду для запуска тестов.

`cm_windows_amd64.exe selenoid configure`


3. Перейти в папку C:\Users\%UserName%\.aerokube\selenoid и запустить selenoid командой

`selenoid_windows_amd64.exe -conf browsers.json -disable-docker -limit 30 -session-delete-timeout 300s`
