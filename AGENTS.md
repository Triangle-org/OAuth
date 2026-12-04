# Plugin OAuth

## Пакет

Composer-пакет `triangle/oauth`, PHP `^8.2`. Сохраняй совместимость OAuth-потока с объявленными `localzet/http` и Triangle Engine; проверяй обработку redirect и входных данных.

## Проверки

```sh
composer test
```

Команда запускает `tests/oauth_authenticate_redirect.php`. CI дополнительно валидирует Composer, выполняет `composer audit --locked --no-interaction`, проверяет синтаксис PHP и вызывает тестовый скрипт.

## Ограничения

Не используй реальные OAuth credentials или внешние аккаунты для обычных тестов. Команда теста не доказывает интеграцию с живыми провайдерами.
