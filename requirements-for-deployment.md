# Руководство по развертыванию (Deployment Guide)

## 1. Требования к окружению
Для запуска сервиса на сервере должны быть установлены и настроены следующие компоненты:
*   **Java Development Kit (JDK) 17** (или выше).
*   **PostgreSQL 14+** (база данных для динамических правил).
*   **Файл базы данных H2** (`transaction.mv.db`), размещенный в корневой папке приложения (для чтения транзакций).

## 2. Сборка приложения
Для сборки проекта в исполняемый JAR-архив необходимо выполнить команду в корневой папке проекта:

```bash
./mvnw clean package
```
*После успешной сборки в папке `target/` появится файл `recommendation-service-0.0.1-SNAPSHOT.jar`.*

## 3. Переменные среды
Приложение использует переменные среды для безопасного хранения данных. Это касается следующих переменных, и их можно установить перед запуском, создав файл .env.properties в корне проекта:

| Переменная | Свойство | Описание | Пример значения |
| :--- | :--- | :--- | :--- |
| DB_URL | spring.datasource.url | JDBC URL для PostgreSQL | jdbc:postgresql://localhost:5432/rules_db |
| DB_USER | spring.datasource.username | Логин пользователя БД | postgres |
| DB_PASSWORD | spring.datasource.password | Пароль пользователя БД | password |
| TELEGRAM_BOT_USERNAME | telegram.bot.username | Имя Telegram-бота | servise132_bot |
| TELEGRAM_BOT_TOKEN | telegram.bot.token | Токен Telegram-бота | 8984316182:AAGOWWdeVg7CX1FP1lbABIoD1Rl1btievN8 |

Или их можно прописать в саму команду запуска.

## 4. Запуск приложения
Запуск осуществляется из командной строки:

```bash
java -jar target/recommendation-service-0.0.1-SNAPSHOT.jar
```

Если вы не создавали файл .env.properties, пропишите данные в конце команды запуска через пробел в формате `--свойство=значение`:

```bash
java -jar target/recommendation-service-0.0.1-SNAPSHOT.jar \
  --spring.datasource.url={подставляемое значение} \
  --spring.datasource.username={подставляемое значение} \
  --spring.datasource.password={подставляемое значение} \
  --telegram.bot.username={подставляемое значение} \
  --telegram.bot.token={подставляемое значение}
```

## 5. Проверка работоспособности
После запуска проверьте доступность сервиса:
*   **Проверка статуса:** `GET http://localhost:8080/management/info` (должен вернуть название и версию).
*   **Swagger UI:** Откройте в браузере `http://localhost:8080/swagger-ui.html` для просмотра API.