# Изучение mock и их использование с Playwright

## Описание задачи
Необходимо написать API тест на следующий сервис https://www.openbrewerydb.org/documentation используя Playwright. При написании сценария необходимо замокать ендпоинт: GET https://api.openbrewerydb.org/v1/breweries?per_page=3 и вернуть в ответе следующий stub:

```json
[
    {
        "id": "test_id",
        "name": "test"
    }
]
```

__Сценарий:__
- Отправляем следующий запрос GET https://api.openbrewerydb.org/v1/breweries?per_page=3
- Получаем случайный объект из списка и его id
- Отправляем следующий запрос GET https://api.openbrewerydb.org/v1/breweries/<id из предыдущего шага>
- Мокаем запрос GET https://api.openbrewerydb.org/v1/breweries?per_page=3 и возвращаем список объектов из описания данной задачи
- Отправляем запрос GET https://api.openbrewerydb.org/v1/breweries?per_page=3
- Проверяем, что в ответе получаем список объектов из описания задачи

## Definition of Done
- Сценарий автоматизированы
- Все шаги проходят и реализованы
- Есть возможность запуска тестов на разных тестовых стендах с разными хостами

## Материалы
- https://playwright.dev/python/docs/api/class-playwright
- https://docs.pytest.org/en/stable/contents.html
- https://playwright.dev/docs/api-testing
- https://playwright.dev/python/docs/mock#mock-api-requests
- https://ru.hexlet.io/courses/python-advanced-testing/lessons/mocking/theory_unit