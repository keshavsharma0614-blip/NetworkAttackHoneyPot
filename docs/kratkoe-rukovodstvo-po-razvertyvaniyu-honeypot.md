# Краткое руководство по развёртыванию HoneyPot

## Требования

Убедитесь, что у вас установлены:

- Git
- Docker
- Docker Compose

---

## Клонирование репозитория

```bash
git clone https://github.com/SHVDmitry/NetworkAttackHoneyPot
cd NetworkAttackHoneyPot
```

---

## Запуск HoneyPot

```bash
docker compose up -d
```

---

## Проверка контейнеров

```bash
docker ps
```

---

## Открытие панели управления

Откройте браузер и перейдите по адресу:

```text
http://localhost:3000
```

---

## Остановка HoneyPot

```bash
docker compose down
```

---

## Устранение проблем

### Порт уже используется

Остановите конфликтующие сервисы или измените порт в `docker-compose.yml`.

### Docker не запущен

Перед запуском убедитесь, что Docker Desktop или Docker daemon работает.
