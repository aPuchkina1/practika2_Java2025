# Рейтинг ресторанов

REST API для работы с ресторанами, посетителями и отзывами. Можно получить списки, добавить ресторан и оставить оценку от 1 до 5. Проект вырос из учебной практики по Java.

**Стек:** Java 17, Spring Boot, Spring Data JPA, H2, Swagger UI, JUnit 5, Mockito.

## Запуск

Установите JDK 17 и укажите путь к нему в переменной JAVA_HOME. В PowerShell из корневой папки проекта:

```powershell
& "$env:JAVA_HOME\bin\java.exe" -version
.\mvnw.cmd spring-boot:run
```

Откройте [Swagger UI](http://localhost:8080/swagger-ui/index.html). При первом запуске Maven загрузит зависимости. Также можно открыть `pom.xml` в IntelliJ IDEA, выбрать JDK 17 и запустить `RestaurantRatingApplication`.

## Демонстрация

| Метод | Путь | Что проверить |
| --- | --- | --- |
| GET | `/api/restaurants` | Список ресторанов |
| GET | `/api/users` | Список посетителей |
| POST | `/api/reviews` | Создание отзыва с оценкой от 1 до 5 |
| GET | `/api/reviews/{visitorId}/{restaurantId}` | Отзыв конкретного посетителя о ресторане |

Для запроса на создание отзыва используйте идентификаторы из ответов API. Оценка вне допустимого диапазона возвращает ошибку валидации. H2 работает в памяти, поэтому локальные изменения доступны до остановки сервера.

## Тесты

```powershell
.\mvnw.cmd test
```

В проекте есть тесты HTTP-контроллеров, бизнес-логики и загрузки контекста Spring.

## Демонстрация

![Swagger UI](docs/image-1.png)
*Страница Swagger UI.*

![Ответ API со списком ресторанов в Swagger UI](docs/image-2.png)
*Запрос `GET /api/restaurants` возвращает список ресторанов. В Swagger UI видны статус ответа и данные в JSON.*