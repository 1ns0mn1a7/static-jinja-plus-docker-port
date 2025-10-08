# StaticJinjaPlus Port

Репозиторий-порт предназначен для сборки Docker-образов [StaticJinjaPlus](https://github.com/przmv/StaticJinjaPlus) на базе различных систем — **Ubuntu** и **Python-Slim**, а также различных версий кода источника (latest, 0.1.0, 0.1.1..)

Код [StaticJinjaPlus](https://github.com/przmv/StaticJinjaPlus) в этот репозиторий не включен - он скачивается автоматически из оригинального репозитория при сборке образа.

## Что содержится в порту

- несколько **Dockerfile** для разных базовых образов;
- возможность указать версию **StaticJinjaPlus** через параметры сборки (`--build-arg`);
- файл **README** с инструкциями по сборке всех вариантов образов.

## Как собрать образы

### Образ на базе Ubuntu
```bash
docker build -f Dockerfile.ubuntu \
  -t staticjinja-plus:0.1.1 \
  --build-arg VERSION=0.1.1 \
  --build-arg SHA256=47fe12da6118698bbea0ec1bb6f174b9b33540c1643119d41dd2046d2f37e6c7 .
```

### Образ на базе python-slim
```bash
docker build -f Dockerfile.slim \
  -t staticjinja-plus:0.1.0-slim \
  --build-arg VERSION=0.1.0 \
  --build-arg SHA256=3555bcfd670e134e8360ad934cb5bad1bbe2a7dad24ba7cafa0a3bb8b23c6444 .
```

### Develop & lastest версии

```bash
docker build -f Dockerfile.ubuntu \
  -t staticjinja-plus:develop \
  --build-arg VERSION=main \
  --build-arg SHA256=55c0916551d8e957645da4a0818bf7acb7041307fccc5c0600d1e5f49bd9db87 .
```

### Доступные теги

| Тег            | База        | Источник                   |
| :------------- | :---------- | :------------------------- |
| `0.1.0`        | ubuntu      | релиз v0.1.0               |
| `0.1.1`        | ubuntu      | релиз v0.1.1               |
| `develop`      | ubuntu      | ветка main                 |
| `0.1.0-slim`   | python-slim | релиз v0.1.0               |
| `0.1.1-slim`   | python-slim | релиз v0.1.1               |
| `develop-slim` | python-slim | ветка main                 |
| `latest`       | ubuntu      | последний стабильный релиз |
| `slim`         | python-slim | последний стабильный релиз |


### Пример использования

```bash
docker run --rm staticjinja-plus:0.1.1
```

**Вывод:**

```bash
Rendering index.html...
Rendering faq.html...
```

## Зачем разные базовые образы?

Разные базовые образы дают пользователю выбор между:
- **Ubuntu** - полная среда для отладки и разработки;
- **python-slim** - уменьшенный по весу образ и минимальный размер.

Размер получившихся образов отличается на сотни мегабайт, что важно при загрузке с Docker Hub.

## Зачем нужны разные версии StaticJinjaPlus?

- **Стабильные релизы** (`0.1.0`, `0.1.1`) - для деплоя и стабильности работы.

- **Develop** - для тестирования и работы с последними изменениями.
- **Latest** - для быстрого старта и соответствия официальной документации.

Такой подход позволяет выбрать нужный баланс между стабильностью и актуальностью.

## Как работает порт?

Порт не содержит исходников StaticJinjaPlus - все версии скачиваются из оригинального репозитория при сборке.
Это гарантирует, что новые релизы можно использовать без ручного обновления порта.

