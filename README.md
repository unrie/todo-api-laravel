# To-Do List REST API

## Использование

### Создание задачи
```bash
curl -X POST -H "Content-Type: application/json" -d '{
  "title": "Моя задача",
  "description": "Описание задачи",
  "status": "pending"
}' http://localhost:8000/api/tasks
```

### Обновление задачи
```bash
curl -X PUT -H "Content-Type: application/json" -d '{
  "status": "completed"
}' http://localhost:8000/api/tasks/1
```

### Удаление задачи
```bash
curl -X DELETE http://localhost:8000/api/tasks/1
```

### Получение всех задач
```bash
curl -X GET http://localhost:8000/api/tasks
```
