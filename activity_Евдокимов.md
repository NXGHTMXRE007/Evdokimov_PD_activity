# Диаграмма деятельности: Процесс регистрации пользователя на сайте – ввод данных, проверка уникальности email, отправка подтверждения, активация аккаунта.
## Описание процесса
    Пользователь вводит данные, после чего система проверяет уникальность email и отправляет письмо с подтверждением. При переходе по ссылке аккаунт активируется, а при ошибке или таймауте процесс прерывается.
## Диаграмма
```mermaid
graph TD
    Start([Начало]) --> EnterData(Ввод данных: имя, email, пароль)
    EnterData --> CheckEmail{Email уникален?}
    CheckEmail -- Нет --> ShowError(Сообщение об ошибке)
    ShowError --> EnterData
    CheckEmail -- Да --> SendConfirm(Письмо с подтверждением)
    SendConfirm --> WaitActivation(Ожидание активации)
    WaitActivation --> ClickLink{Переход по ссылке?}
    ClickLink -- Время вышло --> TimeoutFail([Конец])
    ClickLink -- Все в порядке --> ActivateAccount(Активировать аккаунт)
    ActivateAccount --> Fork
    Fork --> SetStatus(Установить статус Активен)
    Fork --> SendWelcome(Отправить приветственное письмо)
    SetStatus --> Join
    SendWelcome --> Join
    Join --> Success([Конец: регистрация завершена])
```