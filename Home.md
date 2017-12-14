# Account Controller return codes

Коды ответа верхнего уровня:
0 - запрос выполнен успешно
1 - Ошибка валидации полей
2 - Ошибка выполнения запроса в базе данных
5 - Сервис не отвечает.

Пример:
{
    "error_code": 1,
    "error_message": "Ошибка добавления пользователя.",
    "errors": {
        "username_errors": [
            "Такое имя пользователя уже существует."
        ]
    }
}

В структуре errors типы ошибок разделяются по названию полей.
* username_errors
* * "Имя пользователя должно состоять хотябы из 6-ти символов."
* * "Имя пользователя содержит недопустимые символы."
* * "Такое имя пользователя уже существует."
* password_errors
* * "Пароль должен состоять хотябы из 6-ти символов."
* confirmpassword_errors
* * "Пароли не совпадают."
* email_errors
* * "Адрес электронной почты введен некорректно."
* * "Пользователь с таким email уже зарегистрирован."
* DB_errors

В ответе DB_errors возвращается обработанное исключение DbUpdateException.
{
    "error_code": 2,
    "error_message": "Ошибка добавления пользователя.",
    "errors": {
        "db_errors": [
            "2601: Cannot insert duplicate key row in object 'dbo.AspNetUsers' with unique index 'IX_Email'. The duplicate key value is (1@mail.com).\r\nThe statement has been terminated."
        ]
    }
}
номер в начале сообщения "2601" - номер ошибки DbUpdateException, далее идет message.