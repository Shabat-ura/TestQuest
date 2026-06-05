# Задача 3.1. REST API регистрации пользователя

## Допущение по интерфейсу

Из текста задания известно, что фронтенд вызывает backend при нажатии кнопки `Register`. Так как само изображение формы не приложено в репозиторий, API описан для типовой формы регистрации пользователя:

- email;
- password;
- firstName;
- lastName;
- phone;
- согласие с условиями сервиса.

## Метод

`POST /api/v1/users/register`

Метод создает нового пользователя и возвращает данные созданного пользователя без пароля, hash пароля и технических токенов. Метод не требует авторизации, поэтому на нем обязательны rate limit, валидация входных данных и защита от повторного создания учетной записи.

## Headers

| Наименование | Тип | Обязательность | Ограничения |
| --- | --- | --- | --- |
| `Content-Type` | string | Да | Только `application/json` |
| `Accept-Language` | string | Нет | Используется для локализации сообщений об ошибках |
| `X-Request-Id` | string | Нет | UUID или другой correlation id; если не передан, backend генерирует самостоятельно |

## Входные параметры

| Наименование | Тип | Обязательность | Ограничения |
| --- | --- | --- | --- |
| `email` | string | Да | Валидный email, максимум 254 символа, приводится к lowercase, должен быть уникален |
| `password` | string | Да | 8-64 символа, минимум 1 буква и 1 цифра |
| `firstName` | string | Да | 1-50 символов, буквы, пробел, дефис |
| `lastName` | string | Да | 1-50 символов, буквы, пробел, дефис |
| `phone` | string | Нет | Формат E.164, например `+79991234567`, должен быть уникален если передан |
| `termsAccepted` | boolean | Да | Должно быть `true` |

## Нормализация входных данных

- `email` очищается от пробелов по краям и приводится к lowercase.
- `firstName` и `lastName` очищаются от пробелов по краям, внутренние пробелы нормализуются по правилам продукта.
- `phone` хранится в формате E.164.
- `password` не логируется и не возвращается ни в одном ответе.

## Успешный ответ

HTTP status: `201 Created`

| Наименование | Тип | Обязательность | Ограничения |
| --- | --- | --- | --- |
| `id` | string | Да | UUID созданного пользователя |
| `email` | string | Да | Email пользователя |
| `firstName` | string | Да | Имя пользователя |
| `lastName` | string | Да | Фамилия пользователя |
| `phone` | string/null | Да | Телефон пользователя или `null` |
| `status` | string | Да | `active` или `pending_email_confirmation` |
| `createdAt` | string | Да | ISO 8601 date-time |
| `requestId` | string | Да | Correlation id запроса |

## Ошибочный ответ

Формат ответа с ошибкой единый для клиентских и серверных ошибок.

| Наименование | Тип | Обязательность | Ограничения |
| --- | --- | --- | --- |
| `error.code` | string | Да | Машинный код ошибки |
| `error.message` | string | Да | Текст ошибки для пользователя или фронтенда |
| `error.fields` | array | Нет | Массив ошибок по конкретным полям |
| `error.fields[].field` | string | Да, если есть `fields` | Имя поля |
| `error.fields[].message` | string | Да, если есть `fields` | Текст ошибки поля |
| `requestId` | string | Да | Correlation id запроса для диагностики |

## Коды ошибок

| HTTP status | Код | Сообщение | Когда возникает |
| --- | --- | --- | --- |
| `415 Unsupported Media Type` | `UNSUPPORTED_MEDIA_TYPE` | `Content-Type must be application/json` | Передан неподдерживаемый `Content-Type` |
| `400 Bad Request` | `VALIDATION_ERROR` | `Request validation failed` | Невалидный JSON, неверные типы, не пройдены ограничения полей |
| `409 Conflict` | `EMAIL_ALREADY_EXISTS` | `User with this email already exists` | Email уже зарегистрирован |
| `409 Conflict` | `PHONE_ALREADY_EXISTS` | `User with this phone already exists` | Телефон уже зарегистрирован |
| `422 Unprocessable Entity` | `TERMS_NOT_ACCEPTED` | `Terms must be accepted` | Пользователь не принял условия |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` | `Too many registration attempts` | Превышен лимит попыток регистрации |
| `500 Internal Server Error` | `INTERNAL_ERROR` | `Internal server error` | Непредвиденная ошибка backend-сервиса |
| `503 Service Unavailable` | `SERVICE_UNAVAILABLE` | `Service temporarily unavailable` | Недоступна БД или критичная зависимость |

## Пример запроса

```http
POST /api/v1/users/register HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "email": "ivan.petrov@example.com",
  "password": "Password123",
  "firstName": "Ivan",
  "lastName": "Petrov",
  "phone": "+79991234567",
  "termsAccepted": true
}
```

## Пример успешного ответа

```json
{
  "id": "7b4f91f2-2b8d-4d41-8b37-83e2d2d8d74d",
  "email": "ivan.petrov@example.com",
  "firstName": "Ivan",
  "lastName": "Petrov",
  "phone": "+79991234567",
  "status": "pending_email_confirmation",
  "createdAt": "2026-06-05T14:20:00Z",
  "requestId": "0f5c3d4a-6f7b-45a8-8c68-94d6f6fd4c79"
}
```

## Пример ответа с ошибкой валидации

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "fields": [
      {
        "field": "email",
        "message": "Email has invalid format"
      },
      {
        "field": "password",
        "message": "Password must contain at least 8 characters, one letter and one digit"
      }
    ]
  },
  "requestId": "0f5c3d4a-6f7b-45a8-8c68-94d6f6fd4c79"
}
```

## Пример ответа при конфликте

```json
{
  "error": {
    "code": "EMAIL_ALREADY_EXISTS",
    "message": "User with this email already exists"
  },
  "requestId": "0f5c3d4a-6f7b-45a8-8c68-94d6f6fd4c79"
}
```

## Замечания по безопасности

- Пароль передается только по HTTPS.
- Пароль не хранится в открытом виде, backend сохраняет только password hash.
- Для публичного endpoint регистрации нужен rate limit по IP, email и fingerprint устройства.
- В логах допускается хранить только технический `requestId`, результат операции и обезличенные диагностические признаки.
- Сообщения об ошибках должны быть достаточно понятными для UX, но не должны раскрывать внутреннюю инфраструктуру.

## OpenAPI

Спецификация приложена отдельным файлом: `api/user-registration-openapi.yaml`.
